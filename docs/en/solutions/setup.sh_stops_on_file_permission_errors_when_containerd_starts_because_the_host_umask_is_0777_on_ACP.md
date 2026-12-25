---
kind:
  - Troubleshooting
products:
  - Alauda Container Platform
ProductsVersion:
  - 4.3.x
---

# setup.sh stops on file permission errors when containerd starts because the host umask is 0777 on ACP

## Issue

During an ACP installation (for example ACP 4.3.3), after the initial configuration is complete, `setup.sh` stops every time it is run. The failure is a file permission problem at the point where the installer starts the `containerd` service: binaries that the installer has just added cannot be executed, and `containerd` does not start. Errors are `permission denied` on runtime binaries, for example `containerd-shim-runc-v2` or CNI plugin binaries.

Running `setup.sh` again stops at the same point.

## Root Cause

### Cause 1: the umask of the shell that runs setup.sh is 0777

The umask removes permission bits from every file and directory that a process creates. With a umask of `0777`, all bits are removed: files and directories that the installer writes without setting their mode explicitly are created with no permission bits, so they cannot be read or executed. When the installer starts `containerd`, the service cannot run these binaries and the installation is interrupted.

A umask of `0777` is not a Linux default. It is usually set by host hardening in a shell startup file or in `/etc/login.defs`, and `setup.sh` inherits it from the shell that starts it. Host security software can cause similar permission errors, which makes this cause easy to miss.

## Resolution

### Cause 1: the umask of the shell that runs setup.sh is 0777

1. Check the umask in the shell that runs the installer:

   ```bash
   umask
   ```

   `0777` (or any value that removes the owner's read or execute bit) matches this cause.

2. Set the umask to `0022` in that shell and run the installation script again:

   ```bash
   umask 0022
   umask
   ```

   Then run `setup.sh` from the same shell, as described in the installation documentation. With the umask at `0022`, the installer creates its binaries with normal permissions, `containerd` starts, and the installation continues.

3. Find where `0777` is configured, so that a new login shell does not bring it back during the installation or on other nodes:

   ```bash
   grep -rn -i umask /etc/profile /etc/bashrc /etc/profile.d/ /etc/login.defs ~/.bashrc ~/.bash_profile 2>/dev/null
   ```

   Change that line to `0022`, or follow the host hardening policy to exempt the account that runs the installation. Repeat the check on every node that the installer prepares.

## Diagnostic Steps

1. Read the umask of the installing shell and of a fresh login shell:

   ```bash
   umask
   bash -lc umask
   ```

   Expected for this cause: `0777`.

2. Look at the permissions of the binaries named in the error:

   ```bash
   ls -l /usr/bin/containerd-shim-runc-v2
   ls -l <path-from-the-error>
   ```

   Expected for this cause: files that the installer has just created lack read or execute bits (for example `----------`). Binaries with normal modes such as `-rwxr-xr-x` that still fail point at something else, for example a `noexec` mount (`findmnt -T <path>`) or host security software that blocks execution.

3. Check why `containerd` stopped:

   ```bash
   systemctl status containerd --no-pager
   journalctl -u containerd -n 80 --no-pager
   ```

   Expected for this cause: `permission denied` when `containerd` or its shim executes a binary.
