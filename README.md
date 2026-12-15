# virt-v2v 2.7.1 for EL9 with ten fixes (branch `el9-backports`)

## In short

This branch is the source code of a rebuild of the virt-v2v package that AlmaLinux 9 ships
(`virt-v2v-2.7.1-19.el9_7`), with ten fixes added. The rebuilt package is
`virt-v2v-2.7.1-19.el9_7.v2k5`.

It is not an AlmaLinux or Red Hat product. AlmaLinux, Red Hat and the libguestfs project do
not support it.

Each fix is one commit on top of Red Hat's `rhel-9.8` branch, the code that AlmaLinux's package
is built from. Eight fixes are the same as changes already merged upstream. Two are small fixes
that have not been proposed upstream.

## Why it exists

virt-v2v converts virtual machines from VMware and other hypervisors so that they run on KVM.
The version in EL9 (2.7.1) is older than upstream and lacks fixes that matter in practice, for
example:

- a converted Windows Server 2025 guest can restart over and over on its first start, because
  one driver that always fails to install keeps the setup from finishing;
- a converted Debian 11, 12 or 13 guest that starts with UEFI can fail to start at all;
- the step that trims unused space in the guest's disks can take a long time on large disks,
  and the EL9 version has no way to skip it.

A newer upstream virt-v2v cannot simply be installed on EL9, because it needs a newer
libguestfs than EL9 has. This rebuild adds the fixes to EL9's own version instead.

This rebuild is used in the V2K Worker. Its source is published here so that anyone can
see exactly how it differs from AlmaLinux's package, and rebuild it.

## Words used here

- **Backport**: a fix taken from a newer version of the program and applied to an older one.
- **First boot**: scripts that virt-v2v leaves inside a converted guest, which run once when the
  guest first starts on KVM (for example to install drivers).
- **UEFI fallback loader**: the boot file `\EFI\BOOT\BOOTX64.EFI`, which the firmware starts
  when it has no boot entry for the installed system.
- **fstrim**: the step that tells the disk which blocks the guest's filesystems do not use, so
  they are not copied or stored.
- **common**: shared code from the libguestfs-common project. virt-v2v includes it as a git
  submodule in the `common/` directory.

## The ten changes

Upstream state checked on 15 December 2026. In upstream virt-v2v, an odd middle number
(2.11.x, 2.13.x) is a development release and an even one (2.12.0) is a stable release.

| Patch | What it fixes | Upstream | Upstream state |
|---|---|---|---|
| 9001 | Adds the option `--no-fstrim` to `virt-v2v`, `virt-v2v-in-place` and `virt-v2v-inspector`, so the fstrim step can be skipped. | [commit 25163945](https://github.com/libguestfs/virt-v2v/commit/251639458907f06148ecdd5acbac5c43136e7662) (first proposed as [#121](https://github.com/libguestfs/virt-v2v/pull/121)) | Merged; in 2.11.5 and stable 2.12.0 |
| 9002 | Debian 12 guests that start with UEFI get their boot setup fixed during the conversion, so they start on KVM. | [#126](https://github.com/libguestfs/virt-v2v/pull/126) | Merged; in 2.11.2 and stable 2.12.0 |
| 9003 | The same for Debian 11. | [#195](https://github.com/libguestfs/virt-v2v/pull/195) | Merged; in 2.13.7 |
| 9004 | The same for Debian 13. | [#201](https://github.com/libguestfs/virt-v2v/pull/201) | Merged; in 2.13.8 |
| 9005 | For these Debian guests (and Ubuntu 14), the first boot keeps the UEFI fallback loader unless the new boot entry was created, so the guest still starts after its first start. Needed together with 9002-9004. | [#207](https://github.com/libguestfs/virt-v2v/pull/207) (issue [#206](https://github.com/libguestfs/virt-v2v/issues/206)) | Merged in an equivalent, reformatted version; in 2.13.9 |
| 9006 | Windows: the first-boot driver install no longer restarts the guest forever when one driver fails. It installs every driver and lists the ones that failed. | [#202](https://github.com/libguestfs/virt-v2v/pull/202) (issue [#178](https://github.com/libguestfs/virt-v2v/issues/178)) | Merged; in 2.13.8 |
| 9007 | Windows: a first-boot step that keeps asking to be run again is tried at most 3 times, so the steps after it still run. | libguestfs-common [#54](https://github.com/libguestfs/libguestfs-common/pull/54) | Merged; in virt-v2v 2.13.8, through its `common/` submodule |
| 9008 | Windows: the check for "Windows is waiting for a restart after updates" now works on 64-bit Windows, so drivers are installed after that restart. | [#211](https://github.com/libguestfs/virt-v2v/pull/211) (issue [#210](https://github.com/libguestfs/virt-v2v/issues/210)) | Merged; in 2.13.9 |
| 9009 | Windows: before the QEMU guest agent is installed, a leftover "QEMU Guest Agent VSS Provider" service from an earlier agent is removed. Otherwise the agent install fails every time. | None. QEMU fixes the same problem inside the agent ([commit 55dc0aec](https://gitlab.com/qemu-project/qemu/-/commit/55dc0aecb86b7327c3b6c183001699e98ae9b553), qemu-ga 110.2.4). | Not proposed upstream |
| 9010 | Windows: a driver that failed because Windows was still busy setting up devices (error 0xE0000223) is tried once more after the next restart. | None | Not proposed upstream |

Patches 9007 and 9009 change the `common/` code. They are commits on the `el9-backports` branch of
[openvddk/libguestfs-common](https://github.com/openvddk/libguestfs-common/tree/el9-backports), and the
matching commits here move the `common` submodule to them.

## How this branch is made

- **Base:** `rhel-9.8` of [libguestfs/virt-v2v](https://github.com/libguestfs/virt-v2v/tree/rhel-9.8),
  commit `6c4ca646` ("RHEL: output/output.ml: Remove cache=none"). Red Hat keeps the package's
  patches on this branch. Its 63 commits after `v2.7.1` correspond, in order, to the 63 patches
  in AlmaLinux's `virt-v2v-2.7.1-19.el9_7`, and its last commit is the package's last
  changelog entry.
- **Common base:** libguestfs-common commit `742c5f8b` (Red Hat's branch `rhel-9.8-virt-v2v`),
  the submodule commit that `rhel-9.8` uses.
- **Ten commits,** one per patch, in the package's order 9001 to 9010.
  - A commit that cherry-picks an upstream change keeps that change's author and
    `Signed-off-by` (9001 to 9004).
  - Backports rewritten by hand, and the two fixes not proposed upstream, are by Andrija Panic.
  - Every commit message ends with an `Upstream:` line: the upstream link and its state.
- **Two repository-only commits** at the end: `.gitmodules` points the `common` submodule at
  the libguestfs-common fork, and this README. They are not part of the package.

## See the difference

- On GitHub: https://github.com/openvddk/virt-v2v/compare/rhel-9.8...el9-backports
- In `common/`: https://github.com/openvddk/libguestfs-common/compare/rhel-9.8-virt-v2v...el9-backports
- Locally:

  ```
  git clone --recurse-submodules -b el9-backports https://github.com/openvddk/virt-v2v.git
  cd virt-v2v
  git log --oneline origin/rhel-9.8..el9-backports
  git diff --submodule=diff origin/rhel-9.8 el9-backports
  ```

## How to rebuild the package

The package is built from the packaging repository
[openvddk/virt-v2v-el9](https://github.com/openvddk/virt-v2v-el9): the spec file and the ten patch files, plus the
signed RPMs and the source RPM of each release. Its README has the build steps.

The ten patch files there are exactly the files in the source RPM
`virt-v2v-2.7.1-19.el9_7.v2k5.src.rpm`. Each commit here
contains the same code change as its patch file. Only the headers differ: the patch files name
Andrija Panic as the author of all ten, and they have no `Upstream:` line.

To make the patch files from this branch yourself:

```
git -c core.abbrev=8 format-patch -N --submodule=diff --start-number 9001 origin/rhel-9.8..el9-backports~2
```

## Licence

virt-v2v is free software under the GNU General Public License, version 2 or later
(GPL-2.0-or-later); some parts are under the GNU Lesser General Public License, version 2 or
later. See `COPYING` and the header of each file. The ten changes are under the same licence
as the files they change.

## No warranty

This is provided as is, without any warranty, as sections 11 and 12 of the GPL say. It is not
affiliated with, endorsed by or supported by Red Hat, AlmaLinux or the libguestfs project.

A problem that also happens with upstream virt-v2v belongs in
[libguestfs/virt-v2v](https://github.com/libguestfs/virt-v2v/issues). A problem with one of
these ten changes belongs in [openvddk/virt-v2v-el9](https://github.com/openvddk/virt-v2v-el9/issues).

## Where the base came from

| Part | Source |
|---|---|
| virt-v2v code | [libguestfs/virt-v2v](https://github.com/libguestfs/virt-v2v), branch `rhel-9.8`, commit `6c4ca6464d8e955bdef9b5b6cdabdffe59931bc0` |
| `common/` code | [libguestfs/libguestfs-common](https://github.com/libguestfs/libguestfs-common), commit `742c5f8b03152ff43781f29c93d1b395b678e514` (branch `rhel-9.8-virt-v2v`) |
| Package (spec, Red Hat's 63 patches) | AlmaLinux dist-git [rpms/virt-v2v](https://git.almalinux.org/rpms/virt-v2v), branch `c9`, tag `imports/c9/virt-v2v-2.7.1-19.el9_7` |

## Not covered

- Built for x86_64 on AlmaLinux 9 only.
- This repository holds the code only. It has no test results.
