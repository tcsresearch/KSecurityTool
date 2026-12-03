<img src="https://github.com/tcsresearch/KSecurityTool/blob/main/KSecurityTool_Logo.jpg">

# KSecurityTool - Kernel Security Tool

<h3>Project Status</h3>
<p>
  <!-- SHELLCHECK_COMPLIANCE_START --> <strong>Shellcheck Date Of Compliance:</strong> Pending Execution <!-- SHELLCHECK_COMPLIANCE_END -->
</p>

<hr>

### General Info
 
KSecurityTool-v2.sh works under initial testing, but use at your own risk!

<br>

KSecurityTool-v4.sh will NOT run yet!  SplitConfig is enabled, but there is an issue sourcing the $KST_ColorsFile.

KSecurityTool-v3.sh is NOT ready yet - bugs exist with new features incl sudo elevation for value display.  
 Improvements in v3 also include additional config values, color support, a few new functions, and untested friendly display of data values.

<br>

sysctl-util.sh is currently untested.

<hr>

### More Restrictions for ptrace, BPF, and Linux Kernel Symbol Access
#### Fedora 45 (released Oct/Nov 2026) decided to flip a few kernel parameters to strengthen security. Here’s the gist:

<hr>

####	kernel.yama.ptrace_scope

 This parameter restricts debugging tools like ptrace from attaching to processes unless explicitly allowed. The new default likely sets this to 1 (some discussions even lean towards 2 for stricter enforcement).

 Why? ptrace is a doorway that attackers have leveraged to spy on or manipulate processes. Tightening this forcefully shuts that door unless you consciously open it.

<hr>

####	kernel.kptr_restrict

 This parameter limits access to kernel symbol memory addresses in /proc/kallsyms. These symbols often help attackers craft kernel exploits using leaked information. By default, Fedora will likely set this to 1 (possibly 2 for those who love stronger fortifications).

<hr>

####	net.core.bpf_jit_harden

 This adds security to the JIT (just-in-time) compilation used by the Berkeley Packet Filter (BPF). A default of 1 enables hardening for unprivileged users, though Fedora might go for 2, which applies the same protections to privileged users—locking things down tightly.

<hr>

##### These individual changes target real-world threats, all while aligning Fedora with security best practices already embraced by other distributions like Arch and Ubuntu.

<hr>

<p> <h4> ShellCheck Compliance </h4>
  :white_check_mark: This code was verified as ShellCheck compliant as of 10/27/2026. <br>
  &nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Code added after this date may or may not remain in compliance.
</p>
<hr>
