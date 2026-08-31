# Read-Only Linux Process Access Under Proton/Wine

## Decision

An opt-in local provider may use only `process_vm_readv` against a user-selected
host PID after it validates that PID's process instance. It must not attach,
stop, signal, modify, or attempt to gain additional access to the target. A
denied or unavailable live target is a normal, recoverable provider state, not
a reason to change credentials or system policy. A deterministic fixture
provider may be selected explicitly as a separate source of observations.

## Linux Access Contract

`process_vm_readv` copies from the remote process into the caller and requires
`flags == 0`. Its permission check is
`PTRACE_MODE_ATTACH_REALCREDS`; therefore being able to see a PID does not
imply that it can be read.[^process-vm]

Yama can add system-wide restrictions to that ptrace access check. Its
documented modes range from the classic same-UID-and-dumpable rule to
descendant-only access, `CAP_SYS_PTRACE`-only access, or no attach at all.
Under restricted mode, an inferior can name a permitted debugger with
`PR_SET_PTRACER`; Yama specifically identifies Wine as using this so Wine
processes may ptrace one another.[^yama] That relationship is not a permission
grant for an unrelated provider. Treat `EPERM` as the final answer for this
launch.

The provider must run in the intended user/session with its ordinary
credentials. It must not invoke `ptrace`, request `CAP_SYS_PTRACE`, run via
`sudo`, modify `kernel.yama.ptrace_scope`, or ask the target to relax its
policy. This leaves access decisions with the kernel, LSMs, and target process.

Proton documents that it runs Windows-exclusive games on Linux by using Wine.
It does not document a separate process-memory access API or permission model,
so this provider must apply the Linux contract above to the selected host
process rather than infer an extra Proton permission.[^proton]

The syscall is not atomic, and a successful return can be shorter than the
requested byte count. Remote vectors are processed in order; a failed remote
element stops subsequent processing. The documentation recommends splitting
unknown-length reads at page boundaries to make partial results
unambiguous.[^process-vm]

## Target Instance Validation

The provider's target identity is the tuple:

```text
(host PID, /proc/PID/stat starttime, /proc/PID/exe device+inode, /proc/PID/exe link target)
```

Validate it in this order before the first read and again immediately before
publishing a sample:

1. Read `/proc/PID/stat` and record field 22 (`starttime`), the number of clock
   ticks after boot at which this process began. Parse the field list after the
   closing `)` of `comm`; `comm` is parenthesized and is not a reliable
   whitespace-delimited prefix.[^proc-stat]
2. Use `readlink` and `stat` on `/proc/PID/exe`, reject a missing link or a
   target ending in ` (deleted)`, and record its link target plus device and
   inode. The kernel documents this link as the actual pathname of the executed
   host command; readlink/dereference is itself subject to
   `PTRACE_MODE_READ_FSCREDS`.[^proc-exe]
3. Match the recorded host executable identity to an operator-configured
   allow-list for the selected Wine/Proton runtime. Do not use a process name
   or command line as executable identity. In Wine/Proton, this validates the
   host-side executed command, not a Windows guest executable path.
4. Re-read `starttime` and `/proc/PID/exe` identity after the sample. If any
   element differs, discard the sample, clear cached addresses, and return to
   discovery. This prevents PID reuse from turning a stale PID into a new
   target.

An unreadable `/proc/PID/exe` is an identity-validation failure, even if a
memory read would otherwise succeed. The provider should report that precise
state rather than substitute a weaker name-based check.

## Recoverable Provider States

| Observation | Provider state and action |
| --- | --- |
| `/proc/PID/*` disappears or `process_vm_readv` returns `ESRCH` | `target-exited`. Discard the identity and cached addresses; retry only through fresh discovery and validation. |
| `process_vm_readv` returns `EPERM`, or `/proc/PID/exe` cannot be read due to its ptrace-governed check | `access-denied`. Do not retry with changed privileges or policy; wait for an explicit new live-provider selection. |
| A read returns fewer bytes than requested | `partial-read`. Do not publish a mixed sample. Use page-bounded remote iovecs, discard the incomplete record, and retry on a later poll after validating identity. |
| `process_vm_readv` returns `EFAULT` for remote memory | `address-unavailable`. Invalidate the affected address/cache and return to the provider's normal resolution step; do not retain the old value. |
| `EINVAL` (invalid flags, oversized vectors, or length overflow) | `provider-invalid-request`. This is a local validation/configuration defect, not a target failure; reject the request before publishing. |
| `ENOMEM` | `provider-resource-unavailable`. Drop the poll and retry later with bounded buffers; do not publish stale data. |

`EFAULT` can also describe an invalid local buffer. The implementation must
validate its own local allocation before calling the syscall so that it can
report a local defect separately from a remote address change. `process_vm_readv`
documents `EFAULT`, `EINVAL`, `ENOMEM`, `EPERM`, and `ESRCH` as its failure
results.[^process-vm]

## Fixture Fallback

Fixture fallback is for development and demonstration, not a way to conceal a
live-access failure. Expose two explicit selections: `live-read-only` and
`fixture`. A product may offer an opt-in `fallback_to_fixture` setting, but it
must switch source only after reporting the live failure and must label every
fixture observation with `source=fixture` and fixture version/provenance.

The fixture provider reads only application-owned, versioned test data. It has
no PID, no remote address, no permission probe, and makes no
`process_vm_readv` call. This keeps its output deterministic and prevents
fixture observations from being represented as live process observations.

## Scope Boundary

This note covers documented, opt-in, read-only Linux process access and
fixture behavior for local compatibility work. It excludes memory writes,
anti-cheat bypass or evasion, and multiplayer behavior.

## Sources

[^process-vm]: [Linux `process_vm_readv(2)`](https://man7.org/linux/man-pages/man2/process_vm_readv.2.html), Linux man-pages project, accessed 2026-08-30.
[^yama]: [Yama](https://www.kernel.org/doc/html/latest/admin-guide/LSM/Yama.html), Linux kernel documentation, accessed 2026-08-30.
[^proc-stat]: [Linux `proc_pid_stat(5)`](https://man7.org/linux/man-pages/man5/proc_pid_stat.5.html), Linux man-pages project, accessed 2026-08-30.
[^proc-exe]: [Linux `proc_pid_exe(5)`](https://man7.org/linux/man-pages/man5/proc_pid_exe.5.html), Linux man-pages project, accessed 2026-08-30.
[^proton]: [Proton README](https://github.com/ValveSoftware/Proton/blob/proton_10.0/README.md), Valve Software, accessed 2026-08-30.
