---
layout: post
title: "The Wall Held — A Technical Report on Bootloader-Unlock and Kernel R/W Research for a Locked Huawei Kirin 810"
date: 2026-11-29 12:00:00
description: "A detailed field report from 338 commits of research on a Huawei BAH3-W09 (Kirin 810) tablet: DirtyFrag code execution, 36 closed kernel/policy candidates, runtime GhostLock/TCP/XFRM probes, the pre-kernel bootloader trust boundary, and a native Debian userspace."
tags: security research kernel bootloader huawei arm64
categories: security-research
giscus_comments: true
related_posts: false
citation: true
toc:
  beginning: true
mermaid:
  enabled: true
  zoomable: false
---

**Report date: 2026-11-29** — the date of the newest committed research artifact
(`research/evidence/lsprivilege-20261129/FINDINGS.md`). Source record: an internal
research workspace (`Unlock-Huawei`, commit `3368a58`, 338 commits between
2026-11-11 and 2026-11-29, 140 research documents, 86 evidence directories,
7,641 tracked files, 131 exploit source files). All artifact paths below are
relative to that workspace.

This is an end-to-end technical report: what was tried, how each method worked,
what the device actually does in the relevant kernel paths, and what each result
means. It is deliberately as complete about the **negative** results as the
positive ones — on a fully patched, verified-boot device, proving _why_ a route
fails turns out to be most of the work.

**Log conventions.** Unless stated otherwise, quoted logs, register dumps and
command outputs are copied verbatim from the evidence files named above each
block (timestamps and line prefixes preserved; long lines wrapped where marked).
Paths starting with `research/`, `exploit/`, `scripts/` or `evidence/` are
artifact paths inside the research workspace. Addresses are link-time unless
followed by a slide; `ffffffffffffffff`-style values are `-errno` as printed by
the probes. A raw-log appendix at the end collects the longer excerpts.

**Redaction note.** Personal and deployment-specific identifiers have been
redacted for publication: the device serial number is replaced by
`<device-serial>`; Tailnet/LAN addresses appear as `<device-tailnet-ip>`,
`<host-tailnet-ip>` or example ranges; account names, host names, SSH key
material and local home paths are omitted. Technical specifics needed for
reproducibility (model numbers, build IDs, kernel version, symbol names,
offsets, hash values) are retained.

### Document control

| Field                    | Value                                                                                                                                                                                                                                                             |
| ------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Document type            | Technical report — hardware/software security assessment                                                                                                                                                                                                          |
| Report date              | 2026-11-29 (matches the newest research artifact)                                                                                                                                                                                                                 |
| Version                  | 1.0                                                                                                                                                                                                                                                               |
| Target                   | HUAWEI MatePad 10.4 `BAH3-W09` (Kirin 810 "orlando")                                                                                                                                                                                                              |
| Software baseline        | Android 10 / EMUI 12, kernel `4.14.116` built 2024-05-28, AVB 1.1, bootloader locked, SELinux enforcing                                                                                                                                                           |
| Scope                    | Black-box/white-box analysis of bootloader unlock and kernel R/W routes; delivery-chain development; post-exploitation environment                                                                                                                                |
| Approval/safety envelope | No `boot`/`vbmeta`/`hhee`/`teeos`/`secure_storage` writes in the campaign; the only pre-campaign exceptions are the documented, backed-up 2026-11-01 plaintext NV/oeminfo experiments and two small scratch status writes to `misc`; device recoverable by reboot |
| Primary source baseline  | Research workspace commit `3368a58`; 338 commits (2026-11-11 → 2026-11-29); 140 research documents; 86 evidence directories; 7,641 tracked files                                                                                                                  |
| Result                   | Kernel R/W **not achieved**; bootloader **still locked**; detailed positive and negative findings below                                                                                                                                                           |

---

## 1. Abstract

The target was a retail **HUAWEI MatePad 10.4 (BAH3-W09)** with a locked
bootloader, Android Verified Boot 1.1 in the green state, SELinux enforcing, and
a vendor-modified **Linux 4.14.116** kernel built in May 2024. The question was
whether a software-only path — starting from ADB access and no unlocked
bootloader — could reach either **kernel read/write (R/W)** or **bootloader
unlock**.

The final answer is **no**: no kernel R/W and no bootloader unlock was achieved.
But the work produced a substantial, independently re-audited record:

- **Privileged code execution was achieved** via a page-cache write primitive
  (**CVE-2026-43284, "DirtyFrag"**): arbitrary writes into page cache that let us
  patch `android::base::LogMessage::~LogMessage` in `libbase.so` and run code in
  `init`, `netd`, `system_server` and `bluetooth` domains — including a uid-0
  shell in `u:r:shell:s0`.
- **36 numbered kernel/policy/delivery candidates** were investigated and
  closed with binary-level or empirical ground truth. The closures include
  the x_tables compat bug, the whole Mali family, Dirty Pipe, nftables, the
  vendor HWLog driver family, the BPF verifier route, and more.
- **Three modern candidates** were taken from "interesting" to hard verdicts:
  - **CVE-2026-98432** (TCP request-socket UAF): the vulnerable state was
    reached at runtime (D1 raw-capable execution + D2 `ireq_opt` population),
    then closed for exploitation because there is no post-`kfree` allocation
    window.
  - **CVE-2026-43499** ("GhostLock", futex PI waiter stack UAF): a **read-side
    UAF was proven at runtime** — a forged waiter was consumed by a kernel
    priority-inheritance walk and caused a controlled translation fault — but
    every path to convert it into a write is blocked.
  - **CVE-2026-98364 / CVE-2026-64580** (XFRM `dst.dev` UAF): a working
    VpnService device-teardown lever was built and run four ways; **no**
    `-ENODEV`/bundle-error signature was ever observed.
- **The bootloader trust boundary was separated from kernel R/W**: the unlock
  decision is an RSA-signed RDLOCK verified _before the kernel exists_. Kernel
  R/W would **not** unlock this bootloader. The realistic unlock route is the
  physical BootROM/xmodem chain (test point + resistive "Harmony TP" cable +
  Windows host), which requires hardware access.
- **After** the kernel campaign, a native Debian 12 userspace was built on the
  same device (no `proot`, no `chroot`) with working `apt`, a unified
  `LD_PRELOAD` shim, Dropbear SSH, and Tailscale connectivity — and the
  remaining `chroot`/alternative-runtime paths (Shroot, LSPrivilege, LSPrivilege's
  kernel requirement, Droidspaces-style namespace runtimes) were evaluated and
  closed.

The short version: **the wall held, and the campaign mapped every brick.**

### What was proven vs. what was not

| Claim                                                                            | Status                        | Evidence anchor                                         |
| -------------------------------------------------------------------------------- | ----------------------------- | ------------------------------------------------------- |
| DirtyFrag page-cache write gives code execution in `init`/`netd`/`system_server` | **Demonstrated**              | `research/engagement-final-summary.md` §2.2, §6.1       |
| Persistent uid-0 shell (`u:r:shell:s0`, uid 0, all caps in `CapEff`)             | **Demonstrated**              | live sessions; `device-facts.txt`                       |
| Kernel read/write primitive                                                      | **Not achieved**              | ledger §3; summary §6.1                                 |
| Bootloader unlock                                                                | **Not achieved**              | `evidence/unlock-report-20261101.md`                    |
| TCP UAF reachability (D1+D2)                                                     | **Demonstrated**, no exploit  | `research/cve-reachability-20261118.md`                 |
| GhostLock read-side UAF (forged waiter consumption)                              | **Demonstrated**, no write    | `research/analysis/ghostlock-20261118/*`                |
| XFRM device-lifetime UAF                                                         | **Built & run; no trigger**   | `research/evidence/xfrm-*-20261119/20/*`                |
| Kernel R/W is needed for unlock                                                  | **No** — unlock is pre-kernel | `research/analysis/bootloader-trust-20261119/REPORT.md` |
| Native Debian userspace with apt + SSH                                           | **Demonstrated**              | `research/evidence/debian-native-20261119/README.md`    |

---

## 2. Target, threat model and the defensive wall

### 2.1 Device facts (all read-only except where noted)

**Hardware / firmware**

| Item                   | Value                                                                                 |
| ---------------------- | ------------------------------------------------------------------------------------- |
| Model                  | HUAWEI MatePad 10.4, `BAH3-W09`, product name `BAH3-W09NM`                            |
| SoC / board            | Kirin 810 (`ro.board.platform=orlando`, `androidboot.hardware=kirin810`)              |
| OS                     | Android 10, EMUI (`EmotionUI_12.0.0`), display build `BAH3-W09 2.0.0.280(C636E1R1P1)` |
| Android security patch | `2020-11-01`                                                                          |
| Kernel                 | `Linux 4.14.116 #1 SMP PREEMPT Tue May 28 19:17:51 CST 2024 aarch64`                  |
| KASLR                  | `CONFIG_RANDOMIZE_BASE=y` (KASLR slide per boot)                                      |
| Compiler               | Android clang 9.0.3 (LTO + CFI)                                                       |

**Lock / verified boot state**

| Property / command line           | Value                                                   |
| --------------------------------- | ------------------------------------------------------- |
| `ro.boot.vbmeta.device_state`     | `locked`                                                |
| `ro.boot.verifiedbootstate`       | `green`                                                 |
| `ro.boot.veritymode`              | `enforcing`                                             |
| `ro.boot.selinux`                 | `enforcing`                                             |
| `ro.boot.flash.locked`            | `1`                                                     |
| `ro.boot.vbmeta.avb_version`      | `1.1`                                                   |
| `ro.oem_unlock_supported`         | `1` (capability flag only)                              |
| `sys.oem_unlock_allowed`          | `0`                                                     |
| `bootlock` / `userlock` (cmdline) | `locked` / `locked`                                     |
| `efuse_status` (cmdline)          | `0`                                                     |
| `ro.boot.bootreason`              | `kernel_panic,null` / `abnormal` after recovery reboots |

**Partitions of interest**

| by-name          | device       | size    | role in the trust chain                      |
| ---------------- | ------------ | ------- | -------------------------------------------- |
| `frp`            | `mmcblk0p1`  | 512 KiB | factory reset protection                     |
| `oeminfo`        | `mmcblk0p10` | 96 MiB  | plaintext records + RDLOCK signature storage |
| `secure_storage` | `mmcblk0p11` | 32 MiB  | TEE-sealed blobs (not plaintext keys)        |
| `misc`           | `mmcblk0p24` | 2 MiB   | `bootonce-bootloader` BCB only               |
| `hhee`           | `mmcblk0p35` | 4 MiB   | encrypted/compressed HHEE hypervisor         |
| `teeos`          | `mmcblk0p42` | 8 MiB   | encrypted TEE OS                             |
| `boot`           | `mmcblk0p48` | 25 MiB  | `ANDROID!` boot image + appended AVB         |
| `vbmeta`         | `mmcblk0p68` | 4 MiB   | top-level AVB0 metadata                      |

**Relevant kernel configuration** (`research/kernel/config.gz`)

```
CONFIG_HKIP_SELINUX_PROT=y        CONFIG_HKIP_PRMEM=y
CONFIG_HKIP_XOM_CODE=y            CONFIG_HKIP_CFI_HARDEN=y
CONFIG_HKIP_EARLY_RODATA_PROTECTION=y
CONFIG_HKIP_PROTECT_BPF=y         CONFIG_HKIP_PROTECT_BPF_CAP=2
CONFIG_HKIP_SELINUX_POLDB_SIZE_MB=8
# CONFIG_HKIP_PROTECT_CRED is not set
CONFIG_CFI_CLANG=y                CONFIG_LTO_CLANG=y
CONFIG_ARM64_PAN=y                CONFIG_HARDENED_USERCOPY=y
CONFIG_REFCOUNT_FULL=y            CONFIG_SLAB_FREELIST_RANDOM=y
CONFIG_STRICT_KERNEL_RWX=y        CONFIG_MODULE_SIG_FORCE=y
CONFIG_KALLSYMS=y / _ALL=y / _BASE_RELATIVE=y
CONFIG_FUTEX_PI=y                 CONFIG_SECCOMP=y / _FILTER=y
CONFIG_BPF_SYSCALL=y              CONFIG_CGROUP_BPF=y
# CONFIG_BPF_JIT is not set
CONFIG_NF_TABLES=y                CONFIG_NET_SCHED=y
# CONFIG_NAMESPACES is not set    # CONFIG_USER_NS is not set
# CONFIG_DEVMEM is not set        # CONFIG_SECURITY_SELINUX_DEVELOP not set
```

Other runtime facts: `/dev/mem`, `/dev/kmem`, `/proc/kcore` absent;
`kptr_restrict=2`, `dmesg_restrict=0`; SELinux policy version 31, enforcing,
with **zero** permissive domains or `typepermissive` declarations; `setenforce`
returns `EINVAL` (`CONFIG_SECURITY_SELINUX_DEVELOP` off ⇒ the `selinux_enforcing`
symbol does not even exist in the binary; the check is constant-folded).

**Raw device reads.** From `research/artifacts/device-facts.txt` (2026-11-02):

```text
uname -a:
  Linux localhost 4.14.116 #1 SMP PREEMPT Tue May 28 19:17:51 CST 2024 aarch64
ro.product.model            BAH3-W09
ro.product.name             BAH3-W09NM
ro.board.platform           orlando
ro.build.display.id         BAH3-W09 2.0.0.280(C636E1R1P1)
ro.build.version.release    10
ro.build.version.security_patch  2020-11-01
ro.boot.vbmeta.device_state locked
ro.boot.verifiedbootstate   green
ro.boot.veritymode          enforcing
ro.boot.selinux             enforcing
efuse_status=0
```

From `research/kernel/cmdline.txt` (selected tokens; the full line is one
space-separated string):

```text
... androidboot.selinux=enforcing buildvariant=user androidboot.swtype=normal
fastboot_version=Chipset-orlando102.0.0.(1SYE)_FASTBOOT ...
androidboot.serialno=<device-serial> ... bootlock=locked ...
androidboot.hardware=kirin810 ... oba_version=20240528190630_OBA_VERSION ...
androidboot.verifiedbootstate=green androidboot.veritymode=enforcing efuse_status=0
androidboot.vbmeta.device_state=locked androidboot.vbmeta.avb_version=1.1
androidboot.vbmeta.hash_alg=sha256 androidboot.vbmeta.size=27264
androidboot.huawei_vbmeta.digest=ea09ed04e25563d7109775fa9091ed943a6cc2ad80d8384d608a7beda8926d17
androidboot.vbmeta.invalidate_on_error=yes
```

The root shell identity, as printed by `id` over the port-4444 shell
(`research/evidence/d2-rr11-20261118T194050Z/final-device-state.txt`):

```text
:/ # uid=0(root) gid=0(root) groups=0(root),3001(net_bt_admin),3002(net_bt),3003(inet),3004(net_raw),3006(net_bw_stats) context=u:r:shell:s0
Enforcing
```

### 2.2 The trust chain

The boot chain is the standard Huawei Kirin one, split into two trust roots that
the campaign kept separate throughout:

```
BootROM (LPMCU)  →  xloader (signed + encrypted)  →  fastboot/BL2
       →  TEE / HHEE (hypervisor, EL2/EL3)  →  kernel (EL1)  →  Android
```

- **xloader** on Kirin 810 is signed _and encrypted_; the decryption key is
  reachable only through the crypto engine (not in fuses). TASZK's Hexacon 2022
  work showed this, and that the BootROM USB/xmodem path can be exploited
  blindly — but that is a hardware-and-firmware path (bootROM USB download
  mode), not something reachable from a running OS.
- **Verified boot (AVB 1.1)** verifies the `boot`/`vbmeta` descriptors _and_
  the signature appended to `boot.img` against Huawei's public key **before the
  kernel starts**. A modified boot image produces an invalid signature and
  `invalidate_on_error=yes` → no boot, not an unlock.
- **The persistent lock decision** is not a plaintext writable flag. On
  Android 10/EMUI 10+ the authorized service path is an **RSA-signed RDLOCK**
  record verified against a Huawei public key in `oeminfo`; `secure_storage` is
  TEE-sealed and `hhee`/`teeos` are encrypted. Our own experiments confirmed
  that plaintext NV/oeminfo writes persist but **do not** change
  `get-bootinfo`.
- **The SELinux wall** (below) is a userspace constraint layered on top of all
  this; it is not the bootloader lock, but it is what makes the post-exploitation
  environment interesting.

### 2.3 SELinux: the wall around the wall

Full policy extraction (`/system/etc/selinux/plat_sepolicy.cil`, 2.1 MB;
vendor CIL 578 KB; versioned public CIL 780 KB) turned every later reachability
question into a grep. The decisive patterns:

- **`sys_chroot` is available to only `init`, `vold`, `otapreopt_chroot`.**
  `(allow init self (capability (sys_chroot)))` and the same for `vold`,
  `otapreopt_chroot`.
- **Only `shell` may execute `shell_data_file`** — the label that files created
  under `/data` get. `(allow shell shell_data_file (file (... execute ...)))`
  (and no other domain).
- **No domain has both.** `init` cannot execute data-labelled binaries; the
  `shell` domain cannot chroot. That single fact explains nearly every
  environment limitation in §13.
- `init` holds `process setexec` on itself
  (`(allow init self (process (setexec setfscreate setsockcreate)))`) and can
  write an exec context such as `u:r:shell:s0`; the transition only lands in
  the requested domain if the executed file is a valid **entrypoint** for it.
  `shell` holds `entrypoint` only on `shell_exec` (`plat_sepolicy.cil:15418`,
  `18614`) — which is why `/system/bin/sh` works in the init payload, while a
  data-labelled `/bin/bash` does not (see the failed chroot attempt in §13.1).
- `init` can transition to a set of domains, including **`bpfloader`**
  (`(allow init bpfloader (process (transition)))` at `plat_sepolicy.cil:18607`)
  — relevant to §11 because `bpfloader` is the only domain with BPF program-load
  rights (`(allow bpfloader self (bpf (map_create map_read map_write prog_load
prog_run)))`, `:17460`).
- **`link` is not granted** on `shell_data_file` (it is on the "allowed" list
  only via `unlink`/`rename`/`create`, but not `link`), a corner that later
  breaks `dpkg` (see §13).
- `shell` lacks `net_bind_service`, `sock_file { create bind }` on data
  directories, and `chmod`/`chown` on `devpts` — details that matter for SSH and
  for any daemon.
- Every other "can X reach Y" question in this report was answered by
  grepping this policy, then confirmed empirically wherever a device was
  available.

---

## 3. Timeline: 338 commits over 19 days

Commit count by date (from `git log --date=short`):

| Date       | Commits | Milestone                                                                                            |
| ---------- | ------: | ---------------------------------------------------------------------------------------------------- |
| 2026-11-01 |       — | First bootloader-unlock attempts (NV/oeminfo/fastbootd/TEE); unchanged lock                          |
| 2026-11-02 |       — | TEE/SELinux reachability write-up; "no runtime policy change" proof                                  |
| 2026-11-11 |       2 | Workspace seeded; initial CVE-2021-22555 **"Stage B PASSED — GO"** hypothesis (later disproved)      |
| 2026-11-12 |       8 | Symbol/CFI evidence stage; early probes                                                              |
| 2026-11-13 |      56 | Root chain + CVE triage sprint; DirtyFrag delivery                                                   |
| 2026-11-15 |      41 | Kernel candidate closures (Mali, x_tables, nft, etc.)                                                |
| 2026-11-16 |      95 | Consolidation: _Engagement final summary_ (128 commits at that point)                                |
| 2026-11-17 |      27 | TCP/UAF thread; libbase/hiview work                                                                  |
| 2026-11-18 |      79 | TCP UAF G3 D1/D2; GhostLock oracle; XFRM design; policy audits                                       |
| 2026-11-19 |      18 | GhostLock oracle positive + write-feasibility; strategy shift to vendor/bootloader; native Debian v1 |
| 2026-11-20 |       9 | XFRM arrangement tests; init-domain syscall probes; init→bpfloader transition                        |
| 2026-11-21 |       1 | Shroot evaluation                                                                                    |
| 2026-11-22 |       1 | Init-domain chroot attempt (denied at exec)                                                          |
| 2026-11-29 |       1 | LSPrivilege evaluation (confirms GhostLock, requires 5.x/6.x)                                        |

The short-lived early hypothesis deserves a note: an initial subtree checked
`SET_REPLACE` compatibility and appeared to confirm CVE-2021-22555, but the
exact-image disassembly later showed the vulnerable `memset` was dead-code
eliminated. The commit history intentionally preserves that reversal rather
than hiding it. Every later phase follows the same rule: **the final verdict
must come from the exact vendor binary or a runtime experiment, not from a
source-version inference.**

**Selected commit trail** (date, hash, subject; verbatim from
`git log --date=short`, long subjects shortened with `…`):

```text
2026-11-11 3fa51a7  Unlock-Huawei: BAH3-W09 research workspace (bootloader unlock routes, kernel R/W verdicts, HKIP endgame, tooling)
2026-11-12 af77253  Stage B PASSED: compat SET_REPLACE alive, kernel vanilla — CVE-2021-22555 GO
2026-11-13 e86cdb6  Stage C CLOSED: CVE-2021-22555 absent on device (binary ground truth: no pad memset, memcpy bounded); kernel Image symbol/disasm capability established
2026-11-13 54e0daf  Mali triage: /dev/mali0 open from app domain; CVE-2021-39793 absent (device has post-fix two-bit write test)
2026-11-13 79f7442  mali: CVE-2023-4211 (P0 in-the-wild) CLOSED - device enforces single-page tracking VMA
2026-11-15 1ca3f40  kernel: the toybox splice = HARD-BLOCKED (the 8-cycle campaign = the cbc silent fail; the rc = the ok but the bytes = the never land; …)
2026-11-16 ed40a82  CVE-2026-98222 audit: encrypted-key datablob_len u16 truncation IS present, but NO-GO — no reachable domain holds a key-class write permission
2026-11-16 e53ed93  xfrm CVE audit: 2026-98364 (bundle-create dev UAF) and 2026-64580 (xfrm6 double put) BOTH PRESENT
2026-11-16 786dc0c  XfrmOracle app harness (pure-Java: v6 ESP transform + O_SYNC errno oracle + AF_UNIX skb spray) built+signed; …
2026-11-18 c9fe389  D2 PROVEN: RR len=11 echoes in SYN-ACK, ireq_opt populated in system_server
2026-11-18 0c26058  GhostLock final oracle: capability-free sched_setattr nice=19 consumer
2026-11-18 900e983  Record GhostLock ORACLE POSITIVE: controlled forged-waiter consumption proven
2026-11-18 ee2a62b  XFRM oracle: rapid tun cycle for device-lifetime race safe oracle
2026-11-19 2fb27d1  Consolidate strategy shift: vendor ioctl audit closed; bootloader unlock needs signed RDLOCK/TEE exploit, not kernel R/W
2026-11-19 9c949bd  Native Debian 12 (bookworm) userspace on device: rootfs, loader wrappers, launcher, SELinux chroot analysis
2026-11-20 338c734  Demonstrate init -> bpfloader domain transition; document BPF prog-load path
2026-11-20 63ca7b2  XFRM persistent-route experiment: 2000 tun cycles, 8379 sends, zero ENODEV/bundle errors
2026-11-20 d9ce23d  XFRM third arrangement: transform created while tun up; 2000 cycles, 4353 sends, zero ENODEV
2026-11-20 dec7f32  Isolate bpfloader stage-2: property-only path also triggers RDR reset; document terminal block
2026-11-21 f342e24  Evaluate Shroot: static binary runs but ENOSYS on kernel 4.14 (requires 5.15); no kernel R/W value
2026-11-22 cbf0e9d  Test init-domain chroot payload; true chroot closed (see §13.1)
2026-11-29 3368a58  Evaluate LSPrivilege: confirms GhostLock primitive but requires kernel 5.x/6.x, unusable on 4.14
```

---

## 4. Methodology: how the answers were obtained

Four disciplines carried the campaign. Each exists because the cheaper
alternative had already produced a wrong answer.

### 4.1 Exact-image binary triage

1. Pull `boot.img` read-only from `mmcblk0p48` (the initial unstaged copy came
   through a read-only init-domain file server; `dfget`).
2. Parse the `ANDROID!` header: `kernel_size = 17,834,099`, `ramdisk_size = 62`
   (an **empty** cpio — not corruption, an EMUI split-boot artifact),
   `second_size = 0`. Kernel at offset `0x800`, gzip.
3. Decompress to a 52,631,564-byte AArch64 `Image` (`vmlinux`), reconstruct
   symbols with `vmlinux-to-elf` 1.4.0 → `research/kernel/vmlinux.elf`
   (`_text = 0xffffff8008080000`, ~173k symbols). The trailing vendor container
   also contains a full 520,160-byte DTB and an appended `AVB0` block + `AVBf`
   footer.
4. Disassemble with `llvm-objdump` and with the workspace's
   `research/toolchain/disasm.py` (Capstone-based, follows this Huawei kernel's
   4-byte **CFI trampolines** `b #...cfi` into the real function body).
5. Scan for HVC/ROP gadgets (`gadgetscan.py`, `findgadgets.py`) and commit the
   inventory.
6. Ground every global-variable claim with an `ADRP × immediate` cross-reference
   scan over the whole image (e.g. proof that a `ctx+0xad8` field is referenced
   exactly twice, both inside `hcfgk_set_cfg`).

This exact-image rule reversed several source-based conclusions — most
notably CVE-2021-22555 (device has **no** pad `memset`; user-length `memcpy` is
bounded) and CVE-2022-22252 (initial register read suggested vulnerability; a
full re-audit proved the post-fix ordering is present). Both corrections are in
the record.

### 4.2 Delivery under `u:r:shell:s0`

Probes could not just run as an app. Delivery used the DirtyFrag chain (§5):

- **Stage 1, `libbase`:** patch `android::base::LogMessage::~LogMessage` file
  offset `50004`; entry `ret`, branch, payload at function+16.
- **Stage 2, `netd`:** same `libbase` slot with a netd payload; a logging call
  in `netd` forks and execs a system binary → code execution as `u:r:netd:s0`.
- **Stage 3, target entry splice:** write a freestanding AArch64 probe at the
  ELF entry of a disposable system binary (`/system/bin/tc`, later `toybox`,
  `hiview`). The ELF entry is on the page cache, so the kernel's `execve` maps
  the modified page and the probe runs in the target's domain.

Hard-won rules (all committed as code):

- **Strings must be stack-constructed** (`char s[] = "..."`). `.rodata` is not
  mapped in the splice context; static `.text` string literals break once the
  compiler emits an absolute literal-pool reference. Build with `-O2`, no
  `.bss`, mmap'd work buffers.
- **The entry function must be first in `.text`** (with `-Os` emission order
  follows source order; an earlier probe accidentally executed a syscall
  wrapper as its entry).
- **File descriptors must be separated** (report fd ≠ device fd). A reused fd
  produced the false "netd dies in `openat`" conclusion; corrected later.
- **Report files must be domain-writable and uniquely named** (DF/page-cache
  reads can return stale views; per-PID names remove interleaving).
- **`cbc_write_bytes` places stage-3 blobs at the ELF entry directly.** The
  `+16` slot is specific to the `libbase` destructor layout, not a general rule.
  (Misreading this explained the `noop2` crash and produced the correct
  `noop5.bin` pristine bytes `e0030091 01000014`.)

### 4.3 Reachability triage

Before any exploit work: an ABI inventory of 483 binaries in `/system/bin` and
`/vendor/bin` (only **five** 32-bit executables exist: `app_process32`,
`crash_dump32`, `dalvikvm32`, `linker`, `linker_asan`; no stock 32-bit
`net_admin` daemon), a `/dev` inventory (200 nodes with DAC mode + SELinux
label), empirical `open()` attempts from each reachable domain, and
`/proc/config.gz` (which killed whole families at once: no namespaces, no
SysV IPC, no nft set types, no `cls_route`, no `SECURITY_SELINUX_DEVELOP`, etc.).

### 4.4 Adversarial re-audit and an explicit corrections ledger

Late in the campaign the remaining surface was handed to a structured,
adversarial re-audit campaign (fixed brief: _find the reachable path, or prove
there is none_). It produced ~11,000 lines across 15 documents (including the
865-line `ab04-get-cfg-deep-audit.md` and the 1,215-line
`cve-2022-22252-set-reaudit.md`). Its most important output was not only new
negatives but the **retraction of headline claims**:

| Claim                                                                                                                      | Correction                                                                                                                                                                     |
| -------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `fdleak_process_onoff` (0xac01) has a controlled-index OOB write and a controllable 64-bit pointer at `+0x840` (doc §6.38) | The block is a fixed `0x68`-byte struct, insert is guarded by `pid_cnt >= 5`, the vmalloc is static `nr_probes × 10328`; `+0x840` is `current->real_parent`. **No OOB write.** |
| CVE-2022-22252 `hcfgk_set_cfg` rechecks a stale value and frees the published buffer (§6.29)                               | There is a **fresh** recheck at `0x5f58`; the failure branch frees the new, never-published buffer; 16/16 ticket lock; 11 variants absent. **Not vulnerable.**                 |
| The toybox splice is page-cache only and vanishes on reboot                                                                | `/system` is ext4 mounted read-only, not EROFS; the dirty page is written back to the partition. The splice **persisted**.                                                     |
| `cbc_write` blobs land at entry+16                                                                                         | Stage-3 blobs land at the **entry**; the +16 is libbase-only.                                                                                                                  |
| "netd dies in `openat`"                                                                                                    | Report/device fd confusion artifact; the real wall is the per-command SELinux xperm.                                                                                           |
| "id 0 → `-22`"                                                                                                             | Probe artifact: the value sent was `0x5366fefa`, producing index 51050 and the 600-entry bound. The id filter is not enforced.                                                 |
| "config-driven `__access_remote_vm` cross-process reader"                                                                  | It unwinds the **current** task's user frame pointer; `__access_remote_vm` does no ptrace check there.                                                                         |
| "toybox applets are available"                                                                                             | With the toybox entry-splice in place, every toybox applet segfaults; "empty report" conclusions were toybox blindness.                                                        |

The report keeps the retractions prominently; they are part of the evidence,
not an embarrassment.

---

## 5. The root foothold: DirtyFrag (CVE-2026-43284)

### 5.1 The bug

**DirtyFrag** is the publicly documented "Dirty Frag" vulnerability class
(Hyunwoo Kim / `@v4bel`, public since 2026-05-07), a kernel
page-cache write. Its two members are **CVE-2026-43284** (xfrm-ESP page-cache
write) and **CVE-2026-43500** (RxRPC page-cache write); the upstream write-up
notes that the xfrm-ESP variant is a powerful arbitrary 4-byte/page write that
does not depend on a timing window. On Ubuntu it needs a user namespace; the
RxRPC variant doesn't. Our device's `CONFIG_AF_RXRPC` was not set, but the
**xfrm-ESP path was reachable** on this kernel through the app's normal
`IpSecManager` API — no user namespace is required for the ESP page-cache write
itself (and `CONFIG_NAMESPACES` is unset on this device anyway).

In our own notes the primitive is summarized as:

> the page-cache write is **offset/length-arbitrary** and is **not** checked
> against the file's write permission.

That makes the exploit chain deterministic logic rather than a race: there is
no window to lose, and a failed attempt does not panic the kernel by itself.

### 5.2 The delivery chain

The research delivery pipeline is the DirtyFrag **DirtyTest** app (package
`org.local.huawei.dirtytest`), a racer, and payloads:

```mermaid
flowchart LR
  A["DirtyTest app<br/>CVE-2026-43284 page-cache write"] --> B["splice libbase.so<br/>LogMessage::~LogMessage<br/>file offset 50004"]
  B --> C["init payload<br/>pid==1 + .df_go gate"]
  C --> D["setexeccon u:r:shell:s0"]
  D --> E["exec /data/local/tmp/.dfserver<br/>uid 0 shell, TCP :4444"]
  B --> F["netd payload via LogMessage"]
  F --> G["stage-3: splice a system binary entry"]
  G --> H["u:r:netd:s0 code execution"]
```

Key mechanics as documented:

- **`libbase` patch layout**: the `~LogMessage` function is at file offset
  `50004`; the patcher writes a `ret` there and a payload at function+16; the
  practical blob limit is **16 + blob ≤ 1016 bytes** (`blob ≤ 1000`) because the
  patch must fit the destructor's code area.
- **The init payload** runs only when `getpid() == 1` and
  `/data/local/tmp/.df_go` exists (a gate file, created by `get-root.sh` and
  removed after triggering). Depending on payload generation, it forks a
  shell-stage (writing `u:r:shell:s0` to `/proc/self/attr/exec` and exec'ing
  `/data/local/tmp/.dfserver`), and/or an init-domain server on an abstract
  Unix socket (`@dfdeb`, `@dffile`, `@dfcmd2`) for read-only file access and an
  oeminfo command proxy.
- **The racer**: `racer` runs under the app UID and uses `renameat` to keep the
  app's `files/rootshell.bin` pointing at `payload.new` while the app's
  embedded patcher runs. This is the only nondeterministic race in the chain;
  `report.txt` says which side won (`payload_len=`, `PATCHED`).
- **Report fields** from the patcher include `payload_len=`, `PATCHED`,
  `phase1 ret / phase2 payload / phase3 branch`, and `file_off=50004`.
- **`systemless overlay`**: a second init payload (`initpayload6.S`, 320 B)
  mounted a tmpfs over `/vendor/etc/init` as a proof:
  `/proc/mounts` showed `tmpfs /vendor/etc/init tmpfs rw,seclabel,relatime,size=1024k`
  — a runtime-only change, no verified partition written. This was a test, not
  a persistent modification.
- **The cost**: the page-cache write is persistent on ext4. A stage-3 toybox
  entry splice eventually wrote back to `mmcblk0` and left every toybox applet
  segfaulting (`ff4303d1 fcffff17`: `stp` + `b -4` into NX zero padding). Eight
  repair cycles failed because the CBC/XFRM transport silently failed on
  toybox (the patcher reported `PATCHED64B` but the bytes never changed). The
  correct pristine bytes (`noop5.bin`) were identified, but the transport
  remained the blocker. This is a **real, permanent scar** on that device's
  `/system`; the device still boots, and root can be re-armed with
  `get-root.sh`.

**A real DirtyFrag patcher transcript** (`report.txt` after a successful
`libbase` arm; verbatim from
`research/evidence/logserver-exec/report-cycle9-PATCHED_PROP.txt`, unchanged
lines only, long value trimmed at `…`):

```text
patcher=/data/user/0/org.local.huawei.dirtytest/files/dflibbase size=92224 exec=true
payload=/data/user/0/org.local.huawei.dirtytest/files/rootshell.bin size=344
ipsec encapPort=50614 spi=930713673 senderPort=50344
patcher output:
rc=0
symbol=_ZN7android4base10LogMessageD2Ev vaddr=54c3000000000000
 file_off=50004 size=1016
payload_len=344
phase1 ret
phase2 payload
phase3 branch
entry_block=c0035fd604000014fa6703a9f85f04a9
PATCHED
…
sh-target=/system/bin/sh
elf64 entry vaddr=00b0000000000000
 file_off=45056
…
payload_sh_len=596
entry_sh_block=88e9001401000014ffc300d1fd7b02a9
cave_sh_block=ff0740d1ff0740d1e9858cd2a9ccaef2
PATCHED_SH
…
PATCHED_PROP
DONE: libbase patched (payload armed for init)
```

The fields tell the whole story of a successful arm: the `ipsec` line (an
encap port, SPI and sender port) confirms the app really is using an
IpSecManager ESP association; `file_off=50004` and `file_off=45056` are the
`libbase` `LogMessage` slot and the `/system/bin/sh` ELF entry; `phase1 ret`,
`phase2 payload`, `phase3 branch` show the staged write; and `PATCHED` /
`PATCHED_SH` / `PATCHED_PROP` are the patcher's phase acknowledgements. A
"payload_len=889" or "payload_len=892" line instead of `344` is how later
arming runs are identified (the payload is copied out of `rootshell.bin`).

### 5.3 What root actually is

The root shell is uid 0 in `u:r:shell:s0`:

```
uid=0(root) gid=0(root) groups=0(root),3001,3002,3003,3004,3006
context=u:r:shell:s0   CapEff=0000007fffffffff
```

Group AIDs include `net_bt_admin`, `net_bt`, `inet`, `net_raw`, `net_bw_stats`.
It is a real uid-0 capability-bearing shell — but SELinux still blocks
`chroot`, `mount`/`unshare` (policy), raw sockets from certain domains (context
dependent), `dac_override`-like cross-domain access (no `CAP_DAC_OVERRIDE`
enforcement), `ctl.*` properties, binding privileged ports, and more. The
"all capabilities" line is about **capabilities**, not about SELinux
permissions. `getenforce` says `Enforcing`; there is no permissive domain.

---

## 6. The 2026-11-01 unlock attempts (all negative)

Before the kernel campaign, a complete read/write path to NV items and OEMINFO
existed through the init-domain `@dfcmd2` proxy (an `oeminfo_nvm` relay). With
it, the following were tested and logged in `evidence/unlock-report-20261101.md`:

1. **NV item `FBLOCK` (id `0x138`)**: `/dev/block/mmcblk0p8` (`nvme`) holds 7
   copies at `0x20000` intervals. The NV ABI is
   `open("/dev/nve0", O_RDWR)` + `ioctl(0xc07c4d19, struct)` with
   `{u32 op; u32 id; char name[7]; u8 pad; u32 len; u8 data[0x68]}` (op 0 =
   write, 1 = read). `FBLOCK` was `0x01`. Writing a genuine `0x00` (taken from
   `HWHASH`, id `0x173`) returned status 1 (OK) and **persisted** — the primary
   and two other copies changed, metadata/CRC updated. Reboot:
   `fastboot oem get-bootinfo` still `locked`.
2. **OEM-info `USR_FASTBOOT_UNLOCK` (v6 index `0x61`, external `0xc3`)**:
   absent before, wrote a 1-byte `0x00`, read-back returned data, rebooted:
   still `locked`. A plaintext 0 is not the encrypted/signed credential the
   bootloader expects.
3. **Userspace fastbootd**: `adb reboot fastboot` enters AOSP fastbootd; the
   whitelist replies:
   `FAILED (remote: 'Unrecognized command flashing unlock')`,
   `Not support to do OEM command`, `flashing get_unlock_ability -> Unrecognized command`.
4. **Bootloader/TEE storage inspection**: `bl2`, `teeos`, `modem_secure` had
   no plaintext lock logic; `fastboot` is 12 MiB of high-entropy data;
   `vrl`/`vrl_backup` are hash tables (partition names + 64-byte hashes);
   `secure_storage` is an ext4 store of TEE-sealed blobs beginning with
   `ef d1 48 fd 7b 9a 7d 82` + version/length + an ASCII key id + encrypted
   payload. The state is sealed in the TEE; from the AP it cannot be forged.
5. **OEMINFO boot-state policy table (v6 `0x0c`)**: a 3,584-byte table at
   oeminfo offset `0xb000` with 17 entries (`usb-debug`, `verifyboot`,
   `verity-enable`, `key-files`, `verified-state`, `fblock`, `userlock`,
   `check-su`, `eima`, `kcode`, `kcode-syscall`, `se-hook`, `root-prop`, `sysrw`,
   `setids`, `se-enforcing`, `root-procs`), each a 0x20-byte
   `{char name[16]; u32 rsv0; u32 rsv1; u32 id; u32 value}`. This is an
   Android-side policy record, **not** a verified-bootloader control, and was
   deliberately not modified.

**Raw fastboot transcripts.** From `evidence/nv-fblock-zero-20261101-223310.log`
(after the FBLOCK write) :

```text
=== fastboot oem get-bootinfo ===
(bootloader)  locked
OKAY [  0.001s]
Finished. Total time: 0.001s
=== fastboot oem get-product-model ===
(bootloader) BAH3-W09
OKAY [  0.007s]
Finished. Total time: 0.007s
```

From `evidence/fastbootd-unlock-20261101-225314.log` (userspace fastbootd):

```text
FAILED (remote: 'Unrecognized command flashing unlock')
fastboot: error: Command failed
```

and, from the unlock report's other fastbootd probes:

```text
fastboot oem unlock                 -> Not support to do OEM command
fastboot flashing get_unlock_ability -> Unrecognized command
```

**TEE detours.** `teeos` firmware build strings read from the image were
`inse2022-07-19 20:30:38`; plausible TEE CVEs (CVE-2021-39994, -40022, -40036)
could not be confirmed against encrypted firmware. An init-domain test
(`initpayload5.S`, 576 B) tried to query the TEE service through the abstract
socket `@tc_ns_socket`; result `misc[0x1000] = 01 00 00 00` with the AVC:

```
avc: denied { connectto } for pid=8084
  path=0074635F6E735F736F636B6574
  scontext=u:r:init:s0 tcontext=u:r:tee:s0
  tclass=unix_stream_socket
```

The TEE socket is restricted to specific non-`coredomain` clients; `init` is
`coredomain` and explicitly excluded. Later audit concluded a real TEE route
would need a whitelisted HAL or a kernel LPE first.

**Why runtime policy changes are impossible** (from the same session):

- `CONFIG_SECURITY_SELINUX_DEVELOP` and `_DISABLE` are off → `setenforce 0`
  returns `EINVAL`;
- the compiled policy has **no** `security { load_policy }` allow rule (only a
  `neverallow` for the kernel), and `read_policy` is granted only to `adbd`;
- `/sys/fs/selinux/policy` is unreadable from the shell.

**Verdict of 2026-11-01: no unlock.** Unlock needs a Huawei-signed RDLOCK
credential or a bootloader/TEE exploit; neither is producible from the running
OS. The plaintext writes are inert (but were left in place; backups exist).

---

## 7. The kernel CVE ledger (what was closed, and why)

The governing four-evidence checklist for a candidate was: implementation
present in the vendor kernel, reachable interface, runtime-vulnerable behaviour,
and demonstrated impact. A candidate was not promoted on version numbers; every
"not vulnerable" below rests on a specific instruction in `vmlinux.elf`.

### 7.1 nftables / x_tables

| Candidate                                                 | Finding                                                                                                                                                                                                                                                                     |
| --------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| CVE-2022-1015 — nf_tables register OOB                    | Callers truncate the register index to `u8` **before** validation; post-5.12 helpers absent; no 32-bit wrap.                                                                                                                                                                |
| CVE-2022-1016 — uninitialised `nft_regs`                  | `nft_do_chain` prologue zeroes the full `0x50`-byte `regs.data`.                                                                                                                                                                                                            |
| **CVE-2021-22555** — x_tables compat pad OOB zero-write   | Device `xt_compat_target_from_user` has **no pad `memset` at all** (dead-code eliminated); `pad` only feeds size accounting; user-length `memcpy` fully bounded. Also no 32-bit `CAP_NET_ADMIN` context exists (netd is 64-bit; only five 32-bit binaries, all app-domain). |
| CVE-2023-35001 — nft_byteorder OOB                        | Device codegen uses the correct 2-byte stride; not vulnerable.                                                                                                                                                                                                              |
| CVE-2023-32233 and the post-2022 nft set-lifecycle family | **No nft set types are compiled at all** (`nf_tables_set_types` empty; no `NFT_SET_HASH/RBTREE/BITMAP`). Structurally unreachable.                                                                                                                                          |

**The exact-image evidence for CVE-2021-22555**, quoted from the committed
ground-truth note `research/evidence/stage-c-probe-20261112/README-cve-22555-analysis.txt`:

```text
Stage C / CVE-2021-22555 binary ground truth (2026-11-13)

Source data: boot partition dump boot_dump.img (read-only via dfget
init-domain server, /dev/block/mmcblk0p48) -> gzip kernel at 0x800 ->
/tmp/opencode/kernel.bin (52,631,564 B arm64 Image) -> vmlinux-to-elf
1.4.0 (base ffffff8008080000) -> llvm-objdump.

Key facts (see doc 6.5):
- xt_compat_target_from_user.cfi @ ffffff8009993508: memcpy length is
  USER tsize-32 (sub x2, x21, #0x20 after ldrh w21,[x0]); NO pad memset
  anywhere in the function (no pad computation, no bl memset).
- Same for xt_compat_match_from_user.cfi @ ffffff8009993a38.
- xt_compat_check_entry_offsets.cfi @ ffffff8009993f54: tsize >= 32 and
  target_offset + tsize <= next_offset enforced (unsigned).
- Vanilla v4.14.1..v4.14.116 upstream x_tables.c HAVE the pad memset in
  both functions; the device lacks it => Huawei base diverges from
  vanilla 4.14. Saved local xt_tables_414y.c matches the DEVICE.
=> CVE-2021-22555 OOB write primitive absent on this device; K3 CLOSED.
```

### 7.2 Mali GPU (nine candidates)

All closed on exact binary code and, where possible, empirical probes:

- **CVE-2021-39793** (userbuf RO import): `kbase_jd_user_buf_pin_pages` uses
  the post-fix two-bit `CPU_WR|GPU_WR` test (`tst x9,#0x6`), not the vulnerable
  single-bit `tst #0x4`.
- **CVE-2021-28663** (alias/flags-change): tree GPU-maps eagerly at alias time;
  `MEM_FLAGS_CHANGE` refuses when `gpu_mappings > 1`.
- **CVE-2021-28664** (alias + MEM_COMMIT shrink): guard refuses on
  `gpu_alloc->gpu_mappings > 1`; empirically `-EINVAL` after alias.
- **CVE-2022-36449** (imported userbuf stale CPU mapping):
  `kbase_jd_user_buf_unmap` calls `unmap_mapping_range` over the exact
  `vm_pgoff` range **before** `put_page` (the Huawei equivalent of the fix).
- **CVE-2022-38181** (JIT dangling `jit_alloc`): the `invalid_or_free` mask
  includes bit 24 `NO_USER_FREE`; JIT regions can never be evictable.
- **CVE-2023-4211** (tracking-VMA UAF): `kbase_context_mmap` requires exactly
  one page (`cmp x8,#0x1000; b.ne`), so the VMA-split precondition is
  uncreatable — confirmed empirically.
- **CVE-2023-6241** (JIT grow race): no CSF fault worker and no growth in
  either fault handler on this JM build — upstream trigger closed.
- **CVE-2022-46395** (`kbase_vmap_prot` UAF write): `kbase_vmap_prot` accepts
  `KBASE_MEM_TYPE_NATIVE` only; userbuf regions cannot be vmap'd.
- **GHSL-2023-005** (JIT grow vs MEM_COMMIT shrink): `MEM_COMMIT` shrink on a
  live JIT region returns `-EINVAL`; same `NO_USER_FREE` gate.

### 7.3 Other kernel candidates

- **CVE-2022-0847 "Dirty Pipe"**: `copy_page_to_iter` pipe-fill path zeroes
  `buf->flags` (the upstream fix); the full PoC flow runs but the overwrite does
  not land.
- **BPF verifier (CVE-2021-3444/3600)**: `bpf(PROG_LOAD)` returns `EACCES` from
  shell, netd-splice and `runas_app`; only `u:r:bpfloader:s0` has
  `bpf{prog_load,map_create,prog_run}`. (The verifier code was not disproven;
  the route is closed by domain permissions — see §11 for a runtime twist.)
- **Binder family (CVE-2019-2215, CVE-2020-0423, CVE-2022-2588)**: tmpref fixes
  present; `binder_release_work` reads `w->type` under the lock; `cls_route` not
  compiled.
- **CVE-2022-22252** (HWLog zrhung vmalloc read): _re-audited to not
  vulnerable_ — see §4.4. The post-fix ordering (fresh recheck, failure frees
  the new buffer, ticket spinlock) is present.
- **CVE-2022-22253 / -22256** (HWLog memcheck): symbols absent.
- **CVE-2025-31172/31173** (futex write-permission bypass): HarmonyOS 5.0.0
  scope; 8,889 futex instructions contain zero `hvc`/HKIP/PRMEM references;
  only a `kshield_chk_futex` statistics hook exists.
- **CVE-2026-53264** (tc action UAF): requires `clsact` + `flower` +
  `DOIT_UNLOCKED`; absent here; the datapath race did not fire in 3,000–4,000
  add/delete pairs.
- **CVE-2026-98222** (encrypted-keys `datablob_len` overflow): arithmetic
  present, but 15 key-class allow rules exist and **none** for shell/appdomain/
  logserver/su; first `add_key` is `EACCES`.
- **CVE-2023-0266** (ALSA UAF): fix is 5.13+ and the 4.14 compat path already
  takes `controls_rwsem`; `audio_device` is neverallowed for appdomain.
- **CVE-2026-53256** (RFCOMM): `CONFIG_BT` not set; zero rfcomm symbols.
- **CVE-2026-23240** (kTLS delayed-work UAF): symbols absent (6.x TX workqueue
  shape).
- **DMA-BUF RSS / rhashtable** (2026-58xxx/64563): underlying feature/regression
  absent; `rhashtable` walker always clears `iter->p`.
- **Dirty Cow-era / misc**: `CONFIG_MODULE_SIG_FORCE=y`; `CONFIG_KEXEC`
  disabled; `CONFIG_DEVMEM` unset; no loadable vendor modules (monolithic
  kernel), so no module attack surface.

### 7.4 Vendor surfaces (HWLog / zrhung / ioctls / parsers)

The single richest vendor surface was the HWLog/`zrhung` exception device
(`/dev/hwlog_exception`, `/dev/hwlog_dubai`, `/dev/hwlog_jank`) and the
adjacent exception-device ioctl space. What the audits found:

- **`fdleak` family (0xac01–0xac03)** decoded completely:
  `0xac01/0xac02` = `fdleak_process_onoff(enable/disable)`; 12-byte user struct
  `{magic 0x5366fefa, count, bitmap}`; `0xac03` = collect (fixed 31,248-byte
  vmalloc, memset, `copy_from_user`, same validation, then the fd-table scan).
  The per-type block is a fixed `0x68`-byte struct with guarded `pid_cnt >= 5`
  insert; the vmalloc is static `nr_probes × 10328`. **No OOB write.**
  - **F7 (latent):** the `nr_probes ≤ 3` bound is enforced by _data_ (the
    static vmalloc size), not code — a fourth probe slot would create a
    0x2800-byte vmalloc OOB write.
  - **F8 (real capability):** `0xac01/0xac03` accept an arbitrary `tgid`
    without any `current->tgid` check and return that process's **user PC + LR
    chain** (captured on its next socket/pipe2/ion/sw_sync syscall) with **no
    `ptrace_may_access`**. A cross-process userspace-ASLR oracle. Novel
    relative to the public advisory — but again, logserver-only.
- **`hcfgk` full-family audit:** four real bugs — **F1** (`0xab01` payload
  lengths `0x3ff1..0x4000` produce a header one past the reader bound →
  permanent ring wedge, a logserver-domain DoS), **F3** (fastboot-log needle at
  offset `> 0x1000` underflows length → over-copy into a `0x40`-byte stack
  buffer), **F5** (`0xab08` missing return falls through into
  `xcollie_get_stack`), **F6** (stage-1 recovery has no iteration bound; a
  fully tiled ring with `rd > wr` spins at boot). None is a general
  memory-corruption primitive, and all require logserver-context reachability.
- **`0xae05`** — a previously unmapped ioctl (`EngineEventSource`, NULL
  argument) surfaced by the faultlogger dataflow audit; recorded as the top
  item for any future driver audit, exception-device-gated.
- **Weak-quoting builders** (latent): `hiview` contains
  `system("mv \"%s\" \"%s\"")`, `popen("dumpsys meminfo " + s)` and
  `echo ... >> %s` that are not safely quoted, any one of which would be
  instant code execution in `u:r:logserver:s0` if attacker text ever flows into
  it. The one app-reachable candidate (LogTask filter) is sanitized by an
  allowlist `isalnum ∪ {' ', ':', '_', '|'}` before any builder sees it.
- **Vendor ioctl audit** (`acm_ioctl` "crown" + `thp`, `flp`, `ar`): all
  bounded (index masks `&0x1ff`, compile-time constant sizes, safe
  insert/delete lifecycle); no defect surviving compilation.

### 7.5 The logserver wall (why decoded bugs weren't usable)

Every one of those latent capabilities is gated on code execution in
`u:r:logserver:s0` — the only domain with the full `exception_device` ioctl range
(`allowx logserver exception_device (ioctl chr_file (range 0x0 0xffff))`). The
audits established **thirteen independent walls** against reaching it:

1. the xperm is logserver-only; every other domain gets only the six-command
   whitelist `{0xab01, 0xab04, 0xab09, 0xad01, 0xaf06-7}` (empirically `-EACCES`
   for app/shell/netd);
2. `/system/bin/logserver` **does not exist** (`dfget` returns `ERR`), so its
   init service never runs;
3. the init→logserver transition is allowed by policy but **unfireable**: the
   exec target would need `execute` in the logserver domain and all executable
   paths are read-only `/system`;
4. CVE-2022-22252 is not vulnerable, so its read primitive isn't there;
5. `system_app` is unreachable (two independent gates: uid 1000 +
   `seinfo=platform`; zero type transitions; `run-as` excluded);
6. the `memfd` / `execveat` route is denied (no `execute_no_trans` on tmpfs
   types anywhere in policy; empirically `EACCES`);
7. `dubaid` is inert (`/dev/dubai` ≠ `hwlog_dubai`; no fdleak powers, no
   `ctl.*`);
8. `0xab09` `xcollie_get_stack` is same-process only and emits symbolised frames,
   no raw PCs;
9. the binder `hiviewdfx_faultlogger` path is app-callable but `onTransact`
   exposes only four codes, the fdleak parameters come from the internal
   `/proc` ring, and the ioctl is issued in a child that `setcon`s to
   `u:r:dumpstate:s0` (where `0xac0x` is `EPERM`);
10. the GET/sibling commands are clean (`0xab04` safe, `0xab06/7/8` no
    corruption, `0xab01` inert `-ENOMEDIUM` unless `htrans_stage == 3`, which
    only logserver-only `0xab05` can set);
11. `hilogd`/`powerlogd` parsers are AOSP `logd` derivatives; the hiview
    `ZRHungServer` is system_app/system_server-only; the faultlogger
    deserialiser is bounded;
12. the `popen` injection is sanitized (allowlist);
13. the toybox is crash-spliced and permanent.

Each was checked in policy text and/or the device binary, and most were
confirmed empirically. This is not a single check that might be bypassed; it is
an interlocking set.

---

## 8. CVE-2026-98432 — TCP request-socket UAF

### 8.1 The bug

A TCP request socket (`struct request_sock`) has an options blob `ireq_opt`,
allocated on an incoming SYN with IP options and freed in plain `kfree` from
two destructors:

- `tcp_v4_reqsk_destructor.cfi` at `0x99e122c`: `ldr x0,[x0,#0x108]` (`ireq_opt`)
  then `bl kfree.cfi` at `0x99e1238`;
- `inet_sock_destruct.cfi`: `ldr x0,[x19,#0x358]` → `bl kfree` at `0x9a05618`.

The fix (`kfree_rcu`) is absent. The reader path is a duplicate-SYN retransmit:
`tcp_v4_send_synack` at `0x99e1038` → `ip_options_build` (`memcpy` at
`0x99acb5c`). The race: `tcp_v4_reqsk_destructor` frees `ireq_opt` while a
retransmit SYN-ACK still reads it.

### 8.2 What was demonstrated

The vulnerable state was reached at runtime from a privileged context:

- **D1 — raw-capable execution.** Fires in `u:r:system_server:s0` (pid 1632)
  and `u:r:bluetooth:s0`. `rawsock_success_fire.bin` records a valid raw-IP
  socket fd 1523 and an `AF_PACKET` fd 32; `rawsyn_option_syn_sent.bin` records
  `sendto=52` with `OutRsts` confirming kernel processing.
- **D2 — `ireq_opt` population.** The EMUI-specific `tcp_v4_init_req`
  (`0xffffff80099e0de8`) `kmalloc`s `ireq_opt` and calls `__ip_options_echo`.
  With an RR option of `len=9`, `__ip_options_echo` returned `-EINVAL`
  (`soffset+3 > optlen`: 8+3 > 9), freeing the buffer → `ireq_opt = NULL`. With
  **RR len=11** (`07 0B 04 …`, 12 option bytes, still a 52-byte packet) the
  echo succeeds; a captured SYN-ACK carried
  `07 0B 0C 7F000001 7F000001 00` (RR echoed, pointer advanced 4→12, both slots
  filled). That is direct proof that `ireq_opt` was allocated and populated.

**The captured D2 proof**, verbatim from
`research/evidence/d2-rr11-20261118T194050Z/epoch1-decode-immediate.txt`
(the 980-byte `d2_rr11.bin`; one raw-capable record decoded):

```text
=== probe_exfil_3903.bin len=328 ===
  PRB5: id0=0(0x0) id1=723(0x2d3) id2=0(0x0) id3=724(0x2d4) id4=1953724787(0x74737973) id5=19117(0x4aad)
  ** RAW-CAPABLE ** domain=syst rawfd=724 inject=52 port=19117 bind=0 listen=0 snifffd=726
    recvfrom[0]: len=52 flags=0x02 sport=0x419c
    recvfrom[1]: len=56 flags=0x12 sport=0xad4a
    recvfrom[2]: len=122 flags=0x00 sport=0x0000
    capture[0:60] = 4800003800004000400623b57f0000017f000001070b0c7f0000017f000001004aad9c41555a2df4123456796012fffffe2000000204ffd779000000
    SYN-ACK IP IHL = 32 B ; first-24-bytes u32s = 0x48000038 0x00004000 0x400623b5 0x7f000001 0x7f000001 0x070b0c7f
    capture TCP sport = 0xad4a (probe port 0xAD4A) ; 07 0B at IP-options offset 20? True (IHL>5: True)
    RR11 ECHO (D2)? True   |   07 09 anywhere? False
    matched SYN-ACK recvs: [(56, 18, 44362)]
    >>> D2 PROVEN: RR(len=11) echoed in SYN-ACK IP options <<<

========== SUMMARY ==========
files=4 raw_capable_records=1 probe_port_SYNACKs=1 RR11_echo_records=1
```

The packet builder's self-check (`d2-rr11-20261118T194050Z/verifier-output.txt`)
before injection confirms the RR option really was 11 bytes and checksums
valid:

```text
packet len = 52
packet hex = 480000341234400040061c827f0000017f000001070b040000000000000000019c414aad12345678000000005002000062450000
IP  header (32 B) = 480000341234400040061c827f0000017f000001070b04000000000000000001
TCP header (20 B) = 9c414aad12345678000000005002000062450000
stored IP checksum  = 0x1c82
stored TCP checksum = 0x6245
IP  header sum (32 B) = 0xffff
TCP pseudo+header sum = 0xffff
ALL CHECKS PASS
```

`d2_rr11.bin` is 980 bytes (md5 `147ced2e1b78218874a85495289499cd`) — inside
the 1000-byte `libbase` blob budget.

### 8.3 Why it was closed for exploitation

- The race is a true **~100–500 ns** window (`tcp_v4_send_synack` path) with a
  **500 ms** per-request rate limit (`HZ/2`; `CONFIG_HZ=250`), and a payload
  size budget of 980/1000 B.
- `ip_options_build` only **reads** the freed bytes into a fresh skb. There is
  no write into the freed object, and the fragment-memset branch is dead
  (`is_frag=0`; both memsets skipped at `0x99acb78`).
- The post-`kfree` allocation graph was audited (`ALLOC-GRAPH.md`): after the
  `kfree`, only frees/accounting follow (`__call_rcu` ×2, `cgroup_sk_free`,
  `mem_cgroup_sk_free`, SELinux hooks, `module_put`, `iput`,
  `eventpoll_release_file`) — **no `kmalloc`/`kzalloc` in the window**. With no
  post-free writer, the slot retains the original bytes and a UAF echo would be
  byte-identical to D2's normal echo.
- The second (migration-based) variant is **absent** on 4.14: no
  `tcp_migrate_req`, no `inet_reqsk_clone`, no `reqsk_migrate_reset`.

**Verdict: CLOSED for impact/leak.** G3 (reachability) was demonstrated (D1+D2);
G4 (bug) is real but has no practical weaponization path under the current
constraints. It was a research milestone, not a write primitive.

---

## 9. CVE-2026-43499 — "GhostLock" futex PI UAF

### 9.1 The bug

In the `FUTEX_CMP_REQUEUE_PI` → `rt_mutex_start_proxy_lock()` path, the
`-EDEADLK` rollback runs `remove_waiter()` (or its inlined rollback): it clears
the requeuer's `current->pi_blocked_on` instead of the sleeping waiter's
`waiter->task->pi_blocked_on`. When `current != waiter->task`, the pointer to a
waiter on **another task's kernel stack** is left behind — a stack UAF. The bug
was introduced in 2.6.39 (`8161239a8bcc`) and fixed in 6.6.140/7.1
(`3bfdc63936dd`); it was never backported to 4.14.

On the exact image, the vulnerable form was verified in the binary:
`str xzr,[x19,#0xad8] @0xffffff800822691c` with `x19 = SP_EL0 = current`, then
`bl remove_waiter @0xffffff8008227ea8`; `remove_waiter` itself is at
`0xffffff8008226874`, `rt_mutex_adjust_prio_chain` at `0xffffff8008226ca8`.

Trigger requirements, established structurally: **3 tasks, 3 futex words, 2 PI
chains, 1 CPU**, no privilege, no namespaces, no robust list. `CMP_REQUEUE_PI`
returns **`-35` = `EDEADLK`** (not EAGAIN — an early mislabeling corrected in
commit `fa85d29`) on every run, confirming the full-chainwalk rollback path.

### 9.2 From read-side UAF to controlled consumption

The freed 0x50-byte waiter sits in a caller's `stack_fds` region on a sibling
thread's kernel stack. The geometry was derived from the CFI frames:
`pselect6`'s wrapper uses `sub sp,#0xa0` and `core_sys_select` has a `0x1c0`
frame; `stack_fds` starts at `S-0x210`; the inlined `futex_wait_requeue_pi`
waiter occupies `[S-0x1e0, S-0x190)`; with `n_fds=320` (40-byte bitmaps) the
waiter falls at `stack_fds+0x30`, inside the user-copied `outp` and `exp`
bitmaps (`outp[0x08..0x28)` + `exp[0x00..0x28)`), exactly the range where the
kernel reads `task`, `lock`, `prio`, `deadline`. The byte map was built with
marker qwords: `0x4141414141414141` for tree_entry parent, `0x4242…`, `0x4343…`,
`0x4444…`, `0x4545…`, `0x4646…`, `0x4747…` (task), `0x4848…` (lock), `0x4949…`
(prio).

The consumer: `sched_setattr(SCHED_NORMAL, nice=19)` → `rt_mutex_adjust_pi` →
`rt_mutex_adjust_prio_chain`. The forged waiter is consumed and the kernel
faults at `rt_mutex_adjust_prio_chain+0x160` (`ldaxr w8,[x24]`), oops code word
`885fff08` = **translation fault**, in a new panic epoch (1795051793, slide
`0xb46600000`). The oracle was run with an unmapped `lock = 0x414140` and with
a mapped writable address patched for the live slide; both faulted identically. Later runtime
readback of the waiter task's stack during an IPI stop found the stamped
`0x4949494949494949` marker at `0xfffffffca0e1bee8` (prio), giving
`waiter base = 0xfffffffca0e1bea8` — a **direct runtime readback** that the
stamp writes attacker bytes into the waiter slot.

Two important corrections were recorded in the evidence:

- the `.lock` field at waiter+0x38 did **not** hold the stamped
  `0x4848484848484848` value; at runtime it held `0x230a90` (a userspace
  pointer). The exact runtime placement of the forged fields was therefore
  not what the static byte-map assumed.
- the faulting `x24` was 0 (a NULL deref of the caller-supplied chain-lock
  argument in `rt_mutex_adjust_prio_chain`), not the forged lock value; an
  earlier claim that `+0x160` dereferences `x3` was wrong and retracted in the
  x24 findings.

**The positive oracle's stdout.** The final `sched_setattr(nice=19)` oracle
(`ghostlock-sched-consumption-20261119T012917Z/sched-run1-stdout.txt`) printed
until the kernel died (the connection was cut at `CONSUMER_GO`):

```text
=== GHOSTLOCK ORACLE (PoC-faithful) ===
STAGE_B_ORACLE_DEADLOCKSEEN_PSELECT
WAITER_TID=0000000000003807
LOCK_PI_CHAIN=0000000000000000
LOCK_PI_TARGET=0000000000000000
PARENT_READY
CMP_REQUEUE_PI=ffffffffffffffdd
DEADLOCK_SEEN_SET
WAIT_REQUEUE_PI=ffffffffffffff92
WAITER_SAW_DEADLOCK
```

`CMP_REQUEUE_PI = -35 = -EDEADLK`; the consumer's `sched_setattr` then walked
the stale chain and faulted. The later mapped-lock run (same fault site, slide
made explicit in the log) gives the full register/stack picture
(`mapped-lock-run-20261119T032849Z/panic-kmsg-verbatim.txt`; excerpt, line
prefix trimmed at the timestamp):

```text
[  331.563232s][pid:8609,cpu3,glmapped,0][<ffffff8515026e08>] rt_mutex_adjust_prio_chain+0x160/0xde4
[  331.563232s][pid:8609,cpu3,glmapped,1][<ffffff8515027c0c>] rt_mutex_adjust_pi+0x15c/0x1cc
[  331.563262s][pid:8609,cpu3,glmapped,2][<ffffff8514fbb030>] __sched_setscheduler+0xfe0/0x16e4
[  331.563293s][pid:8609,cpu3,glmapped,3][<ffffff8514fc3998>] SyS_sched_setattr+0x2a4/0x374
[  331.563629s][pid:8609,cpu3,glmapped,7]Code: b9400388 11000508 b9000388 f9800311 (885fff08)
[  331.563659s][pid:8609,cpu3,glmapped,9]Kernel panic - not syncing: Fatal exception
…
[  331.575469s][pid:8609,cpu3,glmapped,6]Kernel Offset: 0x50ce00000 from 0xffffff8008000000
```

And the waiter-task stack dump from the same run
(`research/evidence/waiter-readback-20261119/FINDINGS.md`), showing the stamped
`prio` marker actually present on the waiter's kernel stack:

```text
    bec0: 0  0x230a50  1  0xa
    bee0: 0x230a90  0  4949494949494949  0      <-- forged prio marker
    bf00: 0x40  0x2208c7  0  0
```

```text
waiter base = prio_addr - 0x40 = 0xfffffffca0e1bea8
lock @ waiter+0x38 = 0xfffffffca0e1bee0 = 0x0000000000230a90 (from dump)
```

The earlier register/stack walk-through that produced the `x24 = 0` correction
(and the `PSELECT6_FIRST=fffffffffffffff7` = `-EBADF` run where the forged
waiter was never reached) is kept in the same evidence directory for
provenance.

**What this proves:** a genuine read-side UAF with attacker-controlled stack
data on this exact vendor build. **What it does not prove:** any kernel write,
any KASLR leak, any mitigation bypass.

### 9.3 The write chain that was designed, and why it is blocked

The only complete arbitrary-write chain identified:

1. The `rb_erase_cached` call in `rt_mutex_adjust_prio_chain` performs a
   constrained 8-byte store `W2`: `*(C) = V`, where `C = (forged
__rb_parent_color & ~3) + {8,16}` and `V` is a forged child pointer that must
   be a valid kernel address. With the KASLR slide known, this can aim at a
   chosen 8-byte-aligned writable kernel VA — but the _value_ is limited to
   `(kernel data address)|0..3` or a 2-bit integer.
2. A concrete data-only chain was found: aim `W2` at **`kern_table[17].data`**
   (the `kernel.core_pattern` write destination; link `0xffffff800b02d870`,
   plain `.data`, not ROWM/HKIP), setting it to a chosen kernel address `D`.
   An `init`-domain write to `/proc/sys/kernel/core_pattern` then goes through
   `_proc_do_string` and copies ≤127 attacker bytes to `D` — a genuine
   arbitrary kernel write that bypasses CFI because the data is used as a
   `memcpy` destination, not a checked code pointer. (NEVER RUN; design only.)

**The blocker is `W`** — the waiter task's kernel-stack base. Reaching the `W2`
store without faulting requires, beyond the slide, `T->lock == lock` with a
self-consistent lock/waiter layout, and no slide-derived global satisfies it;
an exhaustive ELF search found zero usable layouts; an all-zero `.bss` faults.
`W` is not derivable from the slide: across four panic dumps with known
slides, `task.stack − slide` was not constant; stack addresses were re-randomized
on every one of 20+ captured dumps. Both W-leak routes were closed:

- **WARN printers**: only WARN/softlockup/oops print `task.stack`; there is no
  user-triggerable non-fatal WARN in the stamp path.
- **`futex.c` "refusing to wake PI futex" WARN**: studied as a `FUTEX_WAKE`
  path; an earlier guard (`futex.c:1712-1715`) returns `-EINVAL` before
  `mark_wake_futex`; the WARN is dead-code-eliminated in this build.

Other constraints: PAN (no user-VA write), non-permissive LLVM CFI (the 68 legal
`inet6_protos` targets are not write primitives), and HKIP XOM/ROWM around the
most interesting globals. **Verdict: HOLD — read-side UAF proven at runtime;
no write achievable under current constraints.** A later attempt to map the
waiter readback (wider stack dump) would require another faulting run.

---

## 10. XFRM `dst.dev` UAF — CVE-2026-98364 / CVE-2026-64580

### 10.1 The bugs

- **CVE-2026-98364** (`xfrm6_fill_dst @0x9ad3218`): the error path does a
  single `dev_put`; `dst.dev` is never cleared. In the bundle-fill loop
  (`xfrm_resolve_and_create_bundle`, fill loop at `0x9a4f33c`), the device
  pointer captured before the credential is dereferenced again after an
  implicit `dst_release` — a stale `dst.dev` read/use. The vendor `dst_dev_put`
  (`0x98df988`) is exactly the upstream transform; `dst_destroy`
  (`0x98df4e8`) does `if (dst->dev) dev_put(dst->dev)`.

- **CVE-2026-64580**: same error-path structure, but the second `dev_put` is a
  clean double-put (refcount underflow). `addrconf_ifdown` in this vendor
  kernel does clear `ip6_ptr` (`str xzr,[x20,#0x2e0] @0x9a87e74`), so the
  kernel state it needs is constructible.

Both are present in the exact binary (pre-fix). The XFRM path itself was
runtime-proven (`XfrmOracle`: ~550k `errno-0` sends after SA + per-socket
policy). `CONFIG_NAMESPACES` is unset so the upstream `unshare -Urn` trigger is
mechanism-absent; the spliced-blob netlink vector was closed by an
unconditional message-level gate (`-2`/`-95`), not by a caller-context gate —
the earlier "netd lacks `nlmsg_read`" explanation was falsified. The legitimate
VpnService teardown was the remaining lever.

### 10.2 The harness and the four arrangements

`XfrmOracle` (`org.local.huawei.xfrmoracle`) is a single app that is sender,
oracle logger and kmalloc-4096 spray. It builds an IPv6 transport-mode ESP
transform (`IpSecManager`), sends UDP to a chosen destination via an unconnected
socket, and logs `<seq> <errno> <ns>` to `oracle.log`. Config keys: `dst`,
`port`, `spray` (`churn`, `hold`, `off`), `chunks`, `chunklen`, `T`
(0 = "P2"), `seconds`. Constants: `DFLT_DST = fe80::1%dummy0`, `port 9999`,
`chunks 32`, `chunklen 3776` (+320 shinfo = 4096), `OFF_IP6PTR = 0x2e0`,
`OFF_PCPUREF = 0x4a8`. The spray is an AF_UNIX `SOCK_DGRAM` socketpair pool;
each `write` allocates a kmalloc-4096 skb with payload at object offset 0, so
`obj+0x2e0`/`obj+0x4a8` are attacker-controlled. Errno semantics: **0** =
bundle created (success), **101** = `ENETUNREACH` (route gone mid-cycle),
**19** = `ENODEV` (the oracle — a freed/zeroed device reached `xfrm6_fill_dst`),
**17** = baseline `EEXIST`/route fallback. A test hook (`TUNBOUND_SPRAY`) lets
the transform be created while a VpnService `tun0` is up; a companion
`XfrmTunService` creates/closes a tun (RTM_NEWLINK / RTM_DELLINK) in a 2000-cycle
loop.

**The four ranks of evidence:**

1. **Single VpnService teardown** (`VpnService` tun up → send → tear down):
   errno oscillates 0↔101; no `-ENODEV`, no bundle-gen error, no panic.
2. **Rapid tun cycle** (726 cycles, `XfrmTunService`): 22,684 × errno 0,
   298,536 × errno 17 (baseline), 1,207 × errno 101; **zero 19**;
   `XfrmOutBundleGenError=0`, `XfrmOutBundleCheckError=0`, no panic.
3. **Persistent dummy0 route + cycled tun** (`63ca7b2`, 2026-11-20): a
   long-lived route `fe80::/64 dev dummy0 table 1002`; 2000/2000 successful tun
   create/delete cycles; **8,379 sends, all errno 0**; zero `ENODEV`, zero
   `ENETUNREACH`; `xfrm_stat` unchanged (bundle errors 0).
4. **Transform created while tun up** (`d9ce23d`): new `A_TUNBOUND` action
   (`TUNBOUND: establish tun FIRST …`), durable report
   `P1: v6 transport transform applied spi=1420056342`; 2000 cycles, **4,353
   sends all errno 0**; zero `ENODEV`.

Also attempted: a **netd-side cycler** using a `libbase` splice would arm a
dummy0 create/delete payload; after fixing a real bug in the payload
(callee-saved x20/x21 clobbering that crashed racers and panicked the device),
the splice verified byte-for-byte (889 B at file offset 50020) — but the netd
`~LogMessage` hook proved **inert**: the gate file `.cycF` was never created
despite active netd logging. The netd cycler route is closed.

**Raw XFRM evidence.** From `xfrm-cycle-oracle-20261119T041904Z/`:

```text
# routing-proof.txt
fe80::1 from :: dev tun0 table 1013 proto kernel src fe80::f6d0:e4ba:a09d:fa5d metric 256 pref medium
---
13: tun0: <POINTOPOINT,UP,LOWER_UP> mtu 1500 state UNKNOWN qlen 500
    inet6 fd00:1234::1/64 scope global
    inet6 fe80::f6d0:e4ba:a09d:fa5d/64 scope link stable-privacy

# cycle-during-spray.txt (first/last lines)
CYCLE i=0 fd=73 ok=1 fail=0
CYCLE i=25 fd=73 ok=26 fail=0
CYCLE i=50 fd=73 ok=51 fail=0
CYCLE i=75 fd=73 ok=76 fail=0
CYCLE i=100 fd=73 ok=101 fail=0

# errno-dist-cycling.txt — errno value, count
  22684 0        # bundle created
 298536 17       # EEXIST baseline (no tun0 route; fallback path)
   1207 101      # ENETUNREACH during tun down
```

`CYCLE END ok=726 fail=0` (726 successful establishes/tears); no errno 19, and
`xfrm-stat-before.txt` equals `xfrm-stat-after.txt`:

```text
XfrmOutBundleGenError   0
XfrmOutBundleCheckError 0
XfrmOutNoStates         0
```

From the single-teardown safe oracle (`xfrm-safe-oracle-20261119T041426Z/REPORT.md`):

```text
04:15:20.625 errno flip #1 -> 0 (null)                 <-- BASELINE: send succeeds
04:15:50.397 errno flip #410052 -> 101 (ENETUNREACH)   <-- ~0.18 s after
                                                        RTM_DELLINK teardown
"After teardown: only flip to 101 (ENETUNREACH), no 19/ENODEV, no other value."
```

From the two 2026-11-20 runs (`xfrm-persistent-route-20261120/REPORT.md`,
`xfrm-tunbound-transform-20261120/REPORT.md`):

```text
[persistent dummy0 route + separate tun cycle]
CYCLE START n=2000 -> CYCLE END ok=2000 fail=0
oracle.log: TOTAL=8379, 8379 x errno 0
-ENODEV (19): 0     ENETUNREACH (101): 0
XfrmOutBundleGenError=0  XfrmOutBundleCheckError=0  XfrmOutNoStates=0

[tun-bound transform (TUNBOUND_SPRAY)]
send socket bound to src=fe80::8cac:cbff:feb9:9520%dummy0
TUNBOUND: creating transform while tun0 is UP
P1: v6 transport transform applied spi=1420056342
CYCLE END ok=2000 fail=0
oracle.log: TOTAL=4353, 4353 x errno 0     -ENODEV (19): 0
```

The five commands (`CYCLE_ON`, `TUN_STATUS`, etc.) and the `oracle.log` format
`<seq> <errno> <ns>` are defined in `XfrmOracleActivity.java`; the errno 19
count was checked with `sort | uniq -c`.

### 10.3 Why every arrangement missed the window

The CVE needs the **freed** net_device to be the one inside `xfrm_dst->u.dst.dev`:

- Route via the tun: the tun _is_ in `dst.dev`, but `rt6_ifdown`/route removal
  runs at teardown, so the send returns `ENETUNREACH` before reaching
  `xfrm6_fill_dst`.
- Route via long-lived dummy0: `dst.dev` is dummy0, which is never freed;
  tearing down an unrelated tun cannot reach the stale dev.
- Transform created while tun up: API 33's `IpSecTransform.Builder` has no
  `buildTransportModeTransform(Network, …)` overload (`javap` confirmed), and the
  SA is global-netns, not bound to the tun; `dst.dev` still comes from the packet
  route (dummy0).

So the three bracket arrangements show the missing condition: an XFRM state/SA
bound to the tun **while the packet route resolves through dummy0** (a third
arrangement that needs a modified harness and still faces the race window). The
VpnService teardown lever itself works and is proven; the vulnerability is
**REACHABLE-BUT-UNOBSERVED**, not disproven. As with all XFRM work here,
failure mode is a panic/reboot (`panic_on_oops=1`) — so no risky payload was
attempted.

---

## 11. KASLR, the printk leak, the read oracles, and the init→bpfloader twist

### 11.1 The KASLR slide from the printk ring

The 1 MiB kernel printk ring captured on this device contains **raw `%p`
symbol addresses** (4.14 predates `%p` hashing) in WARNING/oops call traces.
22 core-kernel symbols matched a single slide **`0xe3e600000`** against the
vmlinux symbol table (`research/evidence/lmkwp-20261116/marker23-kmsg-1MiB-ring.bin`).
Privileged contexts (`init`, `system_server`, `netd`, `logserver`) have
`syslog`/logbuf read permission; the shell domain was denied (`rc=-13`). The
slide was observed **per-boot** (e.g. `0xb46600000`, `0x9e8a00000`,
`0x50ce00000`, `0x12dee00000`, `0xc6f200000`, `0x1580000000`, `0x1e69400000`).
A later live-ring capture (the `shshim27` splice in a logserver-adjacent
context) recovered the current boot's slide without a panic, from 6–8 consistent
symbols and the kernel's own `Kernel Offset:` line.

But a slide is not a write. The GhostLock write chain would still need `W`.

### 11.2 The `lmkwp`/`iowp` read oracles

`lmkwp` (zrhung id 5) offers a one-sided **read** window over `.bss` above
`lmk_wp`: one configuration latches a fixed 64-index / 8 KiB window per boot
(`is_ready` one-shot; a retarget requires a reboot; the ring head drifts from
background LMK activity). It was demonstrated well enough to recover a
self-pointer (e.g. an `inetsw6` self-pointer) for slide recovery. `iowp` (id 6)
is a similar reporter, with the same shape, restricted to a different config
latch. Neither yields a write; both are gated by logserver context.

### 11.3 The init→bpfloader transition (new positive, then a dead end)

Policy allows `init` to transition to `bpfloader` on exec
(`(allow init bpfloader (process (transition)))`,
`(allow init bpfloader_exec (file (read getattr map execute open)))`,
`plat_sepolicy.cil:18606-18607`). `bpfloader` is the **only** domain holding
`bpf {map_create map_read map_write prog_load prog_run}` (`:17460`).

An init-domain payload (`initbpfexec.S`, 482 B) that `execve`s
`/system/bin/bpfloader` was fired. Logcat confirmed:

```
I/bpfloader( 7309): Property bpf.progs_loaded is set, progs already loaded.
```

— i.e. the exec _did_ run in `u:r:bpfloader:s0`. That opens the BPF-program-load
permission the ledger had closed only by _permission_ (the verifier itself was
never disproven). But the follow-up tests failed:

- A two-stage `initbpfstage.S` payload (stage 2 checks `"bpfl"` in
  `/proc/self/attr/current`, does `bpf(BPF_MAP_CREATE)` and sets
  `bpf.progs_loaded`) caused repeated kernel panics/reboots start in
  `kworker/0:2H` (`worker_thread`/`worker_hook`).
- After adding full callee-save handling, the same panic recurred; even a
  marker-only variant that only wrote `bpf.progs_loaded=STG2OK` triggered the
  vendor RDR watchdog reset (`blackbox: reboot now! coreid mask[0x1]`).

The vendor watchdog reset signature (verbatim from
`research/evidence/last_kmsg_rawsock_window.txt:15297-15299`, and repeated in
every watchdog capture):

```text
[  680.773773s][pid:1,cpu2,init,3][blackbox]:reboot priority[Now], need reboot flag[false] syserr list[empty], coreid mask[0x1]
[  680.773803s][pid:1,cpu2,init,4][blackbox]:reboot now!
[  680.773803s][pid:1,cpu2,init,5][blackbox]:rdr_hisiap_reset start
```

The reason is structural: the shared `libbase` splice executes the stage-2 code
in **every** process that calls `~LogMessage`, and the property-change
feedback path re-enters init's patched destructor. Stopping was the right call;
the init→bpfloader _transition_ is proven, but there is no safe way to run a
BPF payload in that domain (no exec of attacker code except `/system/bin/bpfloader`,
`/system` read-only, and init cannot relabel to an exec type).

### 11.4 A probe of the global syscall surface

A custom init-domain payload (`initprobe.S`, 333 B, 0 relocations) called six
classic enablers and wrote raw results. **Every one returned `-38` = `ENOSYS`**
— and this was the same in the `init` domain, not just the shell. The payload
(`research/evidence/init-syscall-probe-20261120/FINDINGS.md`) decoded the
48-byte output file:

```text
userfaultfd        = -38  (ENOSYS)
msgget             = -38
shmget             = -38
semget             = -38
bpf                = -38
perf_event_open    = -38
```

The probe's output was written in `init` to `/data/misc/initprobe.out` (init's
`relabelto` to `shell_data_file` let the shell read it), then read from the
host. The raw six signed 64-bit words were `2v/////////a/////////9r/////////…`
(base64). So the absence is a global seccomp wall, not a shell-domain policy. (Later,
`bpf` from `init` was still reachable via the `bpfloader` transition, which is
the twist above.) `CONFIG_SYSVIPC` absence and `# CONFIG_DEVMEM is not set`
also explain the `/dev/mem` absence.

---

## 12. The bootloader trust architecture: why kernel R/W would not unlock

This was the campaign's most strategically important clarification.

### 12.1 The boot image parse

`research/kernel/boot.img` is exactly 25 MiB. Parsed read-only:

| Region                    | Value                                                                                                                                        |
| ------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `ANDROID!` v0 header      | `kernel_size=17,834,099`, `ramdisk_size=62`, `second_size=0`, `page_size=2048`                                                               |
| Kernel (`0x800`)          | gzip → 52,631,564-byte arm64 Image                                                                                                           |
| Ramdisk (`+62 B`)         | gzip of a 256-byte cpio containing only `TRAILER!!!` — **empty** (EMUI split-boot; not corruption)                                           |
| Trailing vendor container | Huawei header `d7b7ab1e` + segments; full **520,160-byte DTB** (`d00dfeed`, compat `hilicion,orlando`) at `+0x80`                            |
| Appended AVB              | **`AVB0`** vbmeta block at absolute offset `0x125e000` (avbtool 1.1.0) + `AVBf` footer (`original_size=0x0125e000`, `metadata_size=0x125e0`) |

No `HASH`/`KCMD`/`CHAIN` magic; this is Huawei's custom vbmeta layout: an
RSA-signed block over boot. **The boot partition verifies pre-kernel with
Huawei's key.** Writing a modified boot or vbmeta yields an invalid signature
and a no-boot (`invalidate_on_error=yes`), not an unlock.

### 12.2 The trust verdict

| Component / state                               | Classification                                                                            | Evidence                                          |
| ----------------------------------------------- | ----------------------------------------------------------------------------------------- | ------------------------------------------------- |
| BootROM (mask ROM, LPMCU)                       | hardware root of trust                                                                    | TASZK Hexacon 2022 / BlackHat 2021                |
| xloader (Kirin 810)                             | signed **and encrypted**; key only via crypto engine                                      | TASZK Hexacon deck                                |
| `fastboot` partition                            | signed boot-chain component                                                               | BAH3-W09 fastboot version string                  |
| `boot` / `vbmeta` (appended AVB0)               | RSA-signed by Huawei, verified pre-kernel                                                 | §12.1                                             |
| **RDLOCK** (the unlock decision on Android 10+) | **RSA-signed record** verified against Huawei public key in OEMINFO; not a plaintext flag | Wall-of-shame, paid tools needing the private key |
| `oeminfo` plaintext `fblock`/`userlock`         | plaintext look-alikes; writes persisted, no unlock                                        | our 2026-11-01 experiments                        |
| `secure_storage`                                | ext4 store of TEE-sealed blobs (`ef d1 48 fd 7b 9a 7d 82…`)                               | partition read                                    |
| `misc`                                          | `bootonce-bootloader` BCB only, not an unlock token                                       | partition map                                     |
| `hhee` / `teeos`                                | encrypted hypervisor / TEE OS                                                             | entropy analysis                                  |

**Conclusion (confidence ≈0.85):** the unlock boundary requires either a Huawei-signed
RDLOCK credential or a BootROM/TEE/bootloader exploit. **Arbitrary kernel R/W
would not enable unlock**: it cannot forge the RSA signature, cannot alter the
pre-kernel AVB verification, and cannot write fuses/BootROM. TASZK themselves,
with EL3 + kernel R/W, needed a separate bootloader exploit for unlock. The
entire kernel-R/W campaign, even if successful, was not on this critical path to
bootloader unlock.

### 12.3 The hardware route, and its software-unanswerable gate

From the bootloader-routes research (`research/bootloader/bootloader-routes-20261110.md`):

1. Short the **test point** at boot → BootROM exposes USB Download Mode,
   enumerating as `Huawei USB COM 1.0` (VID `12D1`, PID `3609`).
2. The xmodem implementation has the TASZK **head-resend** bug
   (CVE-2021-22434): an initial valid head chunk arms the state machine, a
   second head chunk with a new address updates `file_download_addr` without
   reset. The next-stage base address is not verified on Kirin 810-class
   devices; the xloader is exploited "blindly" (no feedback).
3. **Kirin-Tool** (v2.4.2) ships the `hisi810` chain (`null → pwn XLOADER
@0x22000 → UCE @0x60000000 → FASTBOOT @0x1C000000`); the factory fastboot in
   RAM does not enforce the consumer lock; the tool's `Security Tools → Unlock`
   then writes the persistent state; reboot → data wiped, unlocked.
4. On HarmonyOS-era builds the BootROM USB PHY is often killed by a
   "vregbypass" efuse; a **Harmony TP cable** (150 Ω + 270 Ω + 1.5 kΩ resistor
   network in a USB cable) restores enumeration, **combined with** the test
   point. Order matters: cable to tablet first, then PC; disconnect on the PC
   side first. Remember: the chain runs in RAM, so the 2024 encrypted on-flash
   xloader is never executed; the only firmware-era gate is whether COM 1.0
   enumerates.

**What we could not resolve from software:** whether the efuse/vregbypass gate is
already burned on this unit. `efuse_status=0` in the bootloader cmdline is
suggestive but not a decoded fuse word; the shell cannot read `/proc/cmdline`
(SELinux), `/sys/class/efuse/efuse/dev` is read-denied, `/dev/mem` is absent,
and `efuse_blkdev` is allowed only to `atcmdserver` and `recovery`, neither
running/controllable. So the decisive test is physical: open the tablet, find
the BAH3-W09 test point, short it, use the resistive cable and a Windows PC with
Kirin-Tool, and observe whether `USB SER`/COM 1.0 appears. Community success
(710/970/980, ~81% in a March 2026 XDA poll) does not confirm this exact model;
no BAH3-W09 success report was found in the sources.

Other hardware-path notes: unlock wipes user data; a first-timer must dump
`oeminfo`, `nvme`, `modem_secure` before any flash; the tool is Windows-only
(a Linux release was announced); bad firmware/loader choice bricks; multiple
test-point attempts can produce black screens on some boards.

---

## 13. After the wall: native Debian, chroot attempts, and runtime alternatives

Even without kernel R/W, a competent Linux userspace on the device enabled a
second arc of work: a native **Debian 12 (bookworm)** arm64 rootfs executing
directly on the device kernel, with **no `proot` and no `chroot`**, plus SSH,
package management, and tailnet access.

### 13.1 Why a real chroot is impossible from the running OS

The proof was completed in three independent forms:

- **Domain intersection:** only `init`, `vold`, `otapreopt_chroot` hold
  `sys_chroot`; only `shell` may execute `shell_data_file`. No domain has both.
- **The exec-context trick does not survive a data-labelled `/bin/bash`.**
  In `initpayload.S`, `init` writes `u:r:shell:s0` to `/proc/self/attr/exec`
  and execs `/system/bin/sh` (`shell_exec`), for which `shell` holds the
  `entrypoint` permission — the transition lands in `u:r:shell:s0`. But an
  892-byte init payload (`initpayload_debian.S`) that forks a server on
  `@dfdeb` and does `setexeccon → chroot → exec /bin/bash` produced the AVC
  below even though `@dfdeb` did appear in `/proc/net/unix`:

  ```
  avc: denied { execute } for pid=7128 comm="init" name="bash"
    dev="mmcblk0p78" ino=452010 scontext=u:r:init:s0
    tcontext=u:object_r:shell_data_file:s0 tclass=file permissive=0
  ```

  `shell` holds no `entrypoint` permission on `shell_data_file`, so the
  transition does not take effect; the exec stays in the requesting `init`
  context, which has no `execute` permission on `shell_data_file`.

- **init relabel / memfd / setcon closed:** init may relabel only to eight
  targets (`base_typeattr_475`, `debugfs_type`, …), none an executable type;
  `shell_data_file` is explicitly excluded from its `relabelfrom` set; the
  `memfd_create` + `execveat(AT_EMPTY_PATH)` route returned `EACCES (13)` (no
  `execute` allow on tmpfs/unlabeled types); no `setcon`/`dyntransition` allows
  for `shell`.

The libroot-native approach (explicit loader + interceptors) is therefore the
maximum-permission native environment achievable without a true chroot.

### 13.2 The native Debian build

| Component       | Result                                                                                                                                                                                                                                                                                                                                                                                                                        |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Rootfs          | Debian 12 bookworm arm64 at `/data/local/tmp/debian`, 209 → 221 packages installed                                                                                                                                                                                                                                                                                                                                            |
| Launcher        | `/data/local/tmp/deb.sh` (sets `LD_PRELOAD`, `APT_CONFIG`, `TMPDIR`, `PATH`, `HOME`)                                                                                                                                                                                                                                                                                                                                          |
| Loader wrappers | `debbin` (535 wrappers originally) invoke ELFs via `ld-linux-aarch64.so.1 --library-path …`                                                                                                                                                                                                                                                                                                                                   |
| Unified shim    | `debian-shim.so` (LD_PRELOAD), symbol versions `GLIBC_2.17/2.28/2.33`; covers path redirection for `/etc /usr /var /run /lib /bin /sbin`, `stat`/`statx`/`fstatat`, `link`/`linkat` emulated as copy (SELinux denies `link` on `shell_data_file`, which breaks `dpkg`'s `status-old` backup), synthetic passwd/group, `set*id`/`get*id`, `execve` re-routing, `chroot` no-op, and `chmod`/`chown` on `/dev/pts/*` for the PTY |
| dpkg            | `dpkg-wrap` sets `DPKG_ADMINDIR`, `DPKG_ROOT`, `PATH`, invokes with `--root=$D --force-not-root --force-script-chrootless --no-debsig`                                                                                                                                                                                                                                                                                        |
| apt             | config pins `Dir::dpkg::{cputable,tupletable,triplettable}`, all `Dir::Etc/State/Cache/Bin`, a `Dir::Etc::parts` placeholder to avoid the `dpkg-preconfigure` hook, and injects the host proxy; `apt-get update` and install of `sl`, `htop`, `tree`, `wget`, `jq`, `nodejs` verified                                                                                                                                         |
| Networking      | host `proxy.py` (HTTP + HTTPS CONNECT) bound to the host tailnet address `<host-tailnet-ip>:3129`; apt wrappers inject `Acquire::http::Proxy`; Tailscale Android app (v1.104.4) gives the device `tun0` at `<device-tailnet-ip>` and includes the shell in the VPN route                                                                                                                                                      |
| SSH             | Dropbear 2022.83 on port 40442 (port 22 unavailable: `shell` lacks `net_bind_service`; port 40328 earlier) with pubkey-only auth and a `debssh-shell` login wrapper; host `~/.ssh/config` alias `bah3-w09`; interactive PTY fixed by neutralizing `chmod`/`chown` on `/dev/pts/*`                                                                                                                                             |
| Developer tools | Node.js 18.20.4, Claude Code 2.1.328, OpenAI Codex 0.170.0, opencode 1.19.6, Tailscale CLI 1.104.7 installed as standalone arm64 binaries; `HTTP(S)_PROXY` env exported in the login shell (otherwise `EAI_AGAIN` in Claude Code)                                                                                                                                                                                             |
| Limits (honest) | Not a chroot: absolute paths are redirected by the shim; session `/tmp` is Android's root; `/usr/bin/...` may show odd errors for `statx`-bypassing tools; the shim has no `link`/socket-file support; a real Dropbear daemon also needs socket/PTY workarounds                                                                                                                                                               |

**Verification transcript (selected lines from the 2026-11-19 sessions).**
All commands ran through the Debian login shell (`deb.sh` or
`ssh bah3-w09`), i.e. inside the shim environment above:

```text
# identity and kernel as seen by the Debian userland
uid=0(root) gid=0(root) groups=0(root),3001,3002,3003,3004,3006
Linux localhost 4.14.116 #1 SMP PREEMPT Tue May 28 19:17:51 CST 2024 aarch64 GNU/Linux
Debian GNU/Linux 12 (bookworm)   /   debian_version 12.15

# launcher environment
SHIM=debian-shim.so
LD_PRELOAD=/data/local/tmp/debian-shim.so
APT_CONFIG=/data/local/tmp/deb-apt.conf
TMPDIR=/data/local/tmp/debtmp
PATH=/data/local/tmp/debbin:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/system/bin

# package state
$ dpkg -l | grep -c '^ii'
209      # this snapshot; 210 after wget, 221 at final cleanup
$ dpkg -s htop | grep -E '^(Status|Version):'
Status: install ok installed
Version: 3.2.2-2
$ htop --version
htop 3.2.2
$ dpkg -s sl | grep -E '^(Status|Version):'
Status: install ok installed
Version: 5.02-1
$ dpkg -s tree | grep -E '^(Status|Version):'
Status: install ok installed
Version: 2.1.0-1
$ tree --version
tree v2.1.0 (c) 1996 - 2022 by Steve Baker, Thomas Moore, Francesc Rocher, Florian Sesser, Kyosuke Tokoro

# a live apt install over SSH (through the auto-proxy wrapper)
Get:1 http://deb.debian.org/debian bookworm/main arm64 wget arm64 1.21.3-1+deb12u1 [922 kB]
Fetched 922 kB in 0s (8908 kB/s)
Selecting previously unselected package wget.
Unpacking wget (1.21.3-1+deb12u1) ...
Setting up wget (1.21.3-1+deb12u1) ...
$ dpkg -s wget | grep -E '^(Status|Version):'
Status: install ok installed
Version: 1.21.3-1+deb12u1
$ wget --version | head -1
GNU Wget 1.21.3 built on linux-gnu.

# apt + DNS via the tailnet proxy (host <host-tailnet-ip>:3129)
$ TMPDIR=/data/local/tmp/debtmp apt-get update 2>&1 | tail -3
Hit:1 http://deb.debian.org/debian bookworm InRelease
Reading package lists...
W: Unable to read /data/local/tmp/debian/etc/apt/no-parts/ - DirectoryExists (2: No such file or directory)
```

The interactive SSH login itself is delivered by Dropbear (public-key only;
`-p 40442`, host alias `bah3-w09`), using the `debssh-shell` wrapper to set
`LD_PRELOAD`, `PATH`, `APT_CONFIG`, `TMPDIR`, `TERM`, `HOME` before exec'ing
Debian bash. The final installed-software line was:

```text
claude:    2.1.328 (Claude Code)
codex:     codex-cli 0.170.0
opencode:  1.19.6
tailscale: 1.104.7
node:      v18.20.4
```

and the earlier network-path test over the tailnet:

```text
# from the device shell, across the Tailscale app's tun0:
$ ping -c 2 -W 2 <host-tailnet-ip>
2 packets transmitted, 2 received, 0% packet loss
rtt min/avg/max/mdev = 3.614/7.218/10.822/3.604 ms
```

### 13.3 Other runtimes evaluated and why they did not fit

- **Shroot** (ARM64 Linux runtime with own ELF loader + lazy SVC rewriting):
  static Android build runs (`shroot --version` 1.0.0), but its bundled
  `runtime.json` declares `"minimumKernel": "5.15"`, and operations return
  **`Function not implemented` (ENOSYS)** on our 4.14 kernel. It is also a
  userspace compatibility layer, not a privilege boundary: its README states
  guest root does not grant host root.
- **LSPrivilege** (LSPosed app implementing CVE-2026-43499 for temporary root on
  supported kernels): its extractor independently confirmed our kernel has the
  unpatched primitive:
  `info: (CVE-2026-43499 primitive present (remove_waiter@0x1a6874 still uses current)`
  — but it refuses a profile on 4.14:
  `error: --format conf needs a 5.x/6.x release, got 4.14.116`, missing
  `off_selinux_blob_sizes`, `off_selinux_enforcing`, no BTF, no `pselect_waiter_shift`;
  its profile schema requires `kernel_major ∈ {5,6}`. Another independent
  confirmation of the bug — and another hard 4.14 wall.
- **Droidspaces / SideSystem** (namespace-container runtimes; NixOS + Hyprland
  side-by-side with Android): require a namespace-enabled GKI or at least a
  kernel built with `CONFIG_NAMESPACES` (our config has `# CONFIG_NAMESPACES is
not set`, `# CONFIG_USER_NS is not set`). A custom kernel would require
  flashing; bootloader is locked. Not usable on 4.14 without a hardware unlock.
- **A 5.x kernel**: no official OTA exists for this device; a custom kernel
  cannot be flashed while the bootloader is locked; thus any Shroot/5.10/GKI
  path is gated behind the same physical BootROM route. A community kernel
  would also have to be ported to Kirin 810 "orlando" (boot/DTB/AVB/vendor
  modules); none is known from the community device lists checked.

---

## 14. Final disposition and open fronts

### 14.1 Disposition ledger (summary)

| Category                      | Verdict                                                                                                                                                                                                                                               |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Kernel R/W                    | **Not achieved.** All reachable code paths closed: x_tables, nftables, Mali (9), Dirty Pipe, binder, keys, ALSA, RFCOMM, kTLS, BPF verifier (permission wall), HWLog, vendor ioctl, plus modern GhostLock/TCP/XFRM.                                   |
| Bootloader unlock             | **Not achieved**; cryptographically enforced (RDLOCK/AVB/TEE); hardware BootROM route documented, not attempted.                                                                                                                                      |
| Highest-value runtime results | GhostLock read-side UAF proven at runtime (forged waiter consumed, panic at `rt_mutex_adjust_prio_chain+0x160`); TCP UAF reachability (D1+D2) proven; XFRM teardown lever built; KASLR slide leak from printk ring; init→bpfloader transition proven. |
| Highest-value static results  | 36-ledger closures with binary ground truth; 3 major retractions; F8 cross-process ASLR oracle, F7/F1/F3/F5/F6 latent bugs, weak-quoting builders, `0xae05`; SELinux policy extraction and "no domain has both" proofs.                               |
| Post-exploitation environment | Native Debian 12 userspace (no proot/chroot) with apt, SSH over Tailnet, developer CLIs; verified end to end.                                                                                                                                         |

### 14.2 What stays open / where a future ROM or exploit would land

- **A logserver-context code-execution primitive** (e.g. a future ROM where
  one of the weak-quoting builders receives attacker input, a new bug in
  0xae05, or the `hcfgk_set_cfg` ordering regresses) would unlock the decoded
  oracle set (F8 user-ASLR oracle, F7 latent OOB, 12+ exception-device
  commands) — and the 2026-11-16 summary's HKIP endgame design is already
  gadget-verified for when a kernel R/W later exists.
- **A new kernel write primitive** remains the missing ingredient; existing
  candidates are exhausted. The precise blocking checks are documented
  (`W` for GhostLock; no post-`kfree` allocator for TCP; route/teardown order
  for XFRM).
- **Hardware BootROM route**: test point + Harmony TP cable + Kirin-Tool
  `hisi810` chain. Requires physical access, opens the device, wipes data, and
  is the only route with a documented path to actual unlock.
- **Firmware regression sentinel**: the `hcfgk_set_cfg` ordering signature
  (`ldr x19,[…#0xad8]` before the `cmp`/`b.ne`, with the failure branch freeing
  that value) is recorded for triaging future firmware.

### 14.3 Reproducibility

The private workspace contains everything required for the static half and the
device probes:

```bash
# host-side offline analysis (no device required once vmlinux.elf exists)
./scripts/pull-kernel.sh            # boot.img, config, cmdline, kallsyms
./scripts/pull-kernel.sh --full     # + oeminfo/secure_storage/vbmeta/hhee/teeos
python3 research/toolchain/disasm.py hcfgk_set_cfg
python3 research/toolchain/gadgetscan.py > /tmp/gadgets.txt

# build the freestanding AArch64 payloads
./exploit/build.sh

# device chain (requires a device and authorization)
./scripts/get-root.sh
./scripts/root-exec.sh 'id; getenforce; cat /proc/self/attr/current'
```

Safety ground rules from 2026-11-10 onward: never write `boot`, `vbmeta*`,
`oeminfo`, `secure_storage`, `misc`, `hhee`, or `teeos` through the
locked/production path; treat a kernel panic as recoverable (reboot +
`get-root.sh`) but avoid it; do not confuse a uid-0 shell with a bootloader
unlock or kernel R/W. The two historical exceptions are the 2026-11-01
plaintext NV/oeminfo experiments (backed up; the bootloader stayed locked) and
the 2026-11-02 TEE-probe status words written to `misc` scratch offsets
`0x1000`/`0x1010` (documented in `evidence/unlock-report-20261101.md`).

---

## 15. Lessons

1. **Version numbers lie; the exact binary doesn't.** The single highest-leverage
   practice was disassembling the exact vendor function before writing any
   probe. It disproved an early x_tables hypothesis, revealed the fixed
   CVE-2022-22252 ordering, and explained every device-specific quirk (empty
   ramdisk, `tcp_v4_init_req` calling `__ip_options_echo`, nft sets absent).
2. **Permission walls are not memory bugs.** BPF was closed by domain
   permissions (then reopened by a domain transition, then closed by the shared
   library constraint); the whole logserver surface is real, decoded, and
   unreachable. Policy text and the domain-transition graph must be part of any
   vulnerability triage.
3. **Retractions are evidence.** Three headline claims were reversed by later
   audit (the fdleak OOB, 22252, the toybox persistence assumption) and the
   write-up preserves them. Reproducibility depends on the corrections being
   visible.
4. **A page-cache write is not kernel R/W — and kernel R/W is not an unlock.**
   DirtyFrag gave code execution in four privileged contexts but couldn't touch
   the bootloader's pre-kernel RSA verification. Unlock is a separate hardware
   trust root.
5. **The environment is part of the result.** The native Debian userspace,
   Dropbear-over-Tailnet, apt, and the developer CLIs are real, reproducible
   deliverables on top of a device whose kernel is otherwise a locked vault.
   The `chroot` impossibility is itself a clean policy theorem.

---

## Appendix A — Evidence map

| Area                             | Primary artifacts                                                                                                                                                                                                                                                                                                                        |
| -------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Main candidate ledger & closures | `research/engagement-final-summary.md`; `research/kernel-rw-candidates-20261110.md` (§1–§6.68)                                                                                                                                                                                                                                           |
| Retractions & corrections        | `research/engagement-final-summary.md` §4; `research/ab04-get-cfg-deep-audit.md`; `research/fdleak-collect-report-audit.md`; `research/cve-2022-22252-set-reaudit.md`                                                                                                                                                                    |
| Anti-audit campaign (15 docs)    | `research/hilogd-binary-audit.md`, `hilogd-powerlogd-audit.md`, `hcfgk-full-family-audit.md`, `logserver-adjacent-audit.md`, `faultlogger-ontransact-dataflow.md`, `hiview-parser-audit.md`, `logtask-filter-trace.md`, `dubaid-memfd-audit.md`, `system-app-delivery-audit.md`, `xcollie-get-stack-audit.md`, `selinux-bypass-audit.md` |
| DirtyFrag / root chain           | `research/hiview-splice-playbook.md`; `research/findings.md`; `research/exploit/README.md`; `evidence/unlock-report-20261101.md`; `scripts/get-root.sh`; `exploit/racer.c`, `exploit/dflibbase.c`, `exploit/initpayload*.S`                                                                                                              |
| Bootloader/TEE architecture      | `research/analysis/bootloader-trust-20261119/REPORT.md`; `research/bootloader/bootloader-routes-20261110.md`; `research/bootloader/taszk-hexacon2022-kirin.pdf`; `research/artifacts/device-facts.txt`                                                                                                                                   |
| TCP UAF                          | `research/cve-reachability-20261118.md`; `research/analysis/tcp-g4-review-20261118/REPORT.md` + `ALLOC-GRAPH.md`; `research/evidence/d2-rr11-20261118T194050Z/`                                                                                                                                                                          |
| GhostLock                        | `research/analysis/ghostlock-20261118/` (FINDINGS, GEOMETRY, RUNTIME-CONDITIONS, WRITE-FEASIBILITY, WRITE-TARGET, LEAK routes); `research/evidence/ghostlock-*`, `mapped-lock-run-*`, `waiter-readback-*`, `x24-fault-*`                                                                                                                 |
| XFRM                             | `research/cve-2026-xfrm-applicability.md`; `research/analysis/xfrm-reconcile-20261118/`; `research/evidence/xfrm-*-20261119/` and `...-20261120/`; `exploit/xfrmoracle/`                                                                                                                                                                 |
| KASLR / read oracles             | `research/analysis/kaslr-leak-20261119/LEAK-SURFACE.md`; `research/evidence/lmkwp-20261116/`; `research/iowp-oob-decode.md`; `research/write-hunt-campaign-20261116.md`                                                                                                                                                                  |
| Init/BTF/BPF probes              | `research/evidence/init-syscall-probe-20261120/FINDINGS.md`; `research/evidence/bpfloader-transition-20261120/FINDINGS.md`; `research/evidence/chroot-init-20261122/FINDINGS.md`                                                                                                                                                         |
| Native Debian                    | `research/evidence/debian-native-20261119/README.md`; `research/evidence/debian-native-20261119/apt-config/*`, `.../ssh/*`; `scripts/debian-net.sh`, `scripts/debian-ssh.sh`                                                                                                                                                             |
| Runtime evaluations              | `research/evidence/shroot-20261121/FINDINGS.md`; `research/evidence/lsprivilege-20261129/FINDINGS.md`                                                                                                                                                                                                                                    |
| Device facts/policy              | `research/artifacts/device-facts.txt`; `research/policy/plat_sepolicy.cil`, `vendor_sepolicy.cil`, `plat_pub_versioned.cil`; `research/kernel/config.gz`, `cmdline.txt`                                                                                                                                                                  |

---

## Appendix B — Additional verbatim evidence

### B.1 Boot image parse (`research/analysis/bootloader-trust-20261119/REPORT.md` §1)

```text
boot.img               26,214,400 B (25 MiB), magic "ANDROID!", boot image header v0
kernel_size            17834099 (0x1102073)
ramdisk_size           62
second_size            0
page_size              2048
kernel region          [0x800, 0x1102873)  gzip (1f 8b 08 00 ...), sha256 69fba524...
decompressed Image     52,631,564 B arm64
ramdisk                gzip -> 256 B cpio "newc" containing only "TRAILER!!!" (empty)
trailing vendor block  [0x1103800, 0x1900000) = 8,374,272 B
  vendor header        d7b7ab1e
  DTB                  d00dfeed at +0x80, 520,160 B, compat "hilicion,orlando"
  appended AVB0        absolute offset 0x125e000, avbtool 1.1.0, strings "sha256"
  AVBf footer          original_size=0x0125e000, metadata_size=0x125e0
```

### B.2 SELinux policy lines (verbatim from `research/policy/plat_sepolicy.cil`)

```text
14163:(allow shell shell_data_file (file (ioctl read write create getattr setattr lock append map unlink rename open)))
14164:(allow shell shell_data_file (file (ioctl read getattr lock map execute execute_no_trans open)))
15418:(allow shell shell_exec (file (read getattr map execute entrypoint open)))
12248:(allow init self (capability (sys_chroot)))
12440:(allow init self (process (setexec setfscreate setsockcreate)))
18607:(allow init bpfloader (process (transition)))
17460:(allow bpfloader self (bpf (map_create map_read map_write prog_load prog_run)))
17457:(allow bpfloader fs_bpf (dir (ioctl read write create getattr setattr lock rename add_name remove_name reparent search rmdir open)))
17458:(allow bpfloader fs_bpf (file (ioctl read write create getattr setattr lock append map unlink rename open)))
23359:(allowx logserver exception_device (ioctl chr_file ((range 0x0 0xffff))))
```

Note line 14163 is the entire file-permission set for `shell` on
`shell_data_file`: it contains `create`, `unlink`, `rename` and `write`, but
**not `link`** — the single missing permission that made `dpkg`'s
`link("status", "status-old")` fail and required `linkshim`/`debian-shim`.
Line 14164 is the _only_ `execute` grant on that label (to `shell` alone).

### B.3 Logserver-child probe markers (`research/evidence/lmkwp-20261116/NOTES.md` §3a)

A 70-byte marker written by the logserver `popen` child (`shshim24`, dyn=Y):

```text
open-hwlog 3 | proc-open -2 | proc-write 0 | ac01-self 0
collect1 -1 | exfil1 31248 | collect2 -1 | exfil2 31248
ac01-937 0 | collect3 0 | ae05 0 | ad01 -1 | af01 -1
ab08 -14 | ab06 0 | ab03-install 0
```

The notes read this as: `ab08 = -14` (the logserver fall-through), `ab03-install = 0`
(config id 5 `"1,4294967295,4294967070,0,0"` accepted in this very child),
`exfil1/2 = 31248` (the capture-stream write size) — every middle stage works;
the pressure step was the only stop. This is how the `lmkwp` read primitive was
shown to be reachable _only_ from that domain, and why it cannot supply
GhostLock's missing `W`.

The systemic-log read from a shell domain is denied:

```text
$ /data/local/tmp/kmg        # syslog(SYSLOG_ACTION_READ_ALL) from u:r:shell:s0
rc -13                       # SELinux denies syslog_read to shell
```

and the ring is exactly 1 MiB (`SYSLOG_ACTION_SIZE_BUFFER` = 1048576; a
`READ_ALL` of 1,048,558 B produced 9,426 lines from 207 `lmkwp: report:
lmkwp disabled ,exit` messages — the full capture is
`research/evidence/lmkwp-20261116/marker23-kmsg-1MiB-ring.bin`).

### B.4 Shroot runtime metadata (from the evaluated `.deb`)

```json
{
  "architecture": "aarch64",
  "format": 1,
  "helpers": {
    "bootstrap": "libshroot_guest_bootstrap.so",
    "image": "libshroot_guest_image.so",
    "run": "libshroot_guest_run.so",
    "service": "libshroot_guest_service.so",
    "supervisor": "libshroot_guest_supervisor.so"
  },
  "minimumKernel": "5.15",
  "system": "Android",
  "testHooks": false,
  "version": "1.0.0"
}
```

Observed commands:

```text
$ shroot --version
1.0.0
$ shroot --runtime /data/local/tmp/shroot-test/usr/libexec/shroot/shroot \
         --library /data/local/tmp/shroot-lib list
shroot: Function not implemented          # ENOSYS, rc 125
```

### B.5 LSPrivilege extractor analysis (from the Rust `lsprivilege-extract`)

```text
info: iomem source /proc/iomem
info: iomem; kernel_phys_load=0xfffff000 kernel_phys_offset=0x0
info: (CVE-2026-43499 primitive present (remove_waiter@0x1a6874 still uses current)
warning: embedded BTF not found; symbols come from kallsyms and struct offsets fall back to target.h defaults
warning: 4.14.116 is unverified; no family-derived geometry will be emitted
warning: no BTF; loggers_0_1 falls back to the loggers+0x10 heuristic
warning: pselect_waiter_shift unavailable; no family fallback is defined for this release
warning: kernel missing required offsets: missing required values: off_selinux_blob_sizes, off_selinux_enforcing
error: --format conf needs a 5.x/6.x release, got 4.14.116
```

`--analysis` mode adds:

```text
release                 4.14.116
kernel_major            4.14
kernel_family           unverified (no family layout will be emitted)
primitive               remove_waiter@0x1a6874 unpatched
pselect chain           not attempted (no embedded BTF)
path multicast_waiter   available (ip_mc_msfadd=absent ip_mc_source@0xffffff8009be1e28)
path select_stack       available (core_sys_select@0xffffff8009bc25e0 futex_wait@0xffffff800828f450)
path tcp_zerocopy       missing (tcp_zerocopy_receive=absent)
suggested route         none (low)
```

The same run produced the missing-offset error when asked for JSON, because the
extractor demands `off_selinux_blob_sizes` and `off_selinux_enforcing` for a
profile (both absent on this kernel/compiled with
`CONFIG_SECURITY_SELINUX_DEVELOP` off), and `kernel_major ∈ {5,6}` is enforced
by the app's `ProfileMerger.kt`.

### B.6 Device recovery state after the probe campaigns

Every device-side panic or watchdog reset was followed by a normal reboot of
the same locked bootloader state. Representative live checks at the end of the
last working session:

```text
$ adb shell 'getprop sys.boot_completed; pidof system_server; cat /proc/uptime | cut -d" " -f1'
1
1619
<uptime in seconds>
```

and, after a reboot that reset the one-shot init channel, the standard re-arm
is always the same (408-byte `initpayload.bin`, `payload_len=408`, `PATCHED`
in the patcher report).

---

## Appendix C — Abbreviations and symbols

| Term              | Meaning in this report                                                                   |
| ----------------- | ---------------------------------------------------------------------------------------- |
| AVB               | Android Verified Boot (here 1.1; bootloader verifies boot/vbmeta pre-kernel)             |
| BTF               | BPF Type Format (absent from this kernel image)                                          |
| CFI               | Control-Flow Integrity (LLVM CFI, non-permissive on this build)                          |
| D1 / D2           | TCP UAF reachability gates: raw-capable fire / `ireq_opt` populated (RR echo)            |
| DirtyFrag         | The xfrm-ESP page-cache write class, **CVE-2026-43284**                                  |
| EDEADLK / EAGAIN  | `-35` / `-11`; `CMP_REQUEUE_PI` returns `-EDEADLK` on every run here                     |
| ENODEV            | `-19`, the XFRM stale-device oracle errno                                                |
| F1/F3/F5/F6/F7/F8 | HWLog/zrhung latent findings or oracle cells (§7.4, §14)                                 |
| G3 / G4           | TCP CVE evidence gates (reachability demonstrated / exploitability verdict)              |
| HHEE              | Huawei hypervisor (EL2 execution environment)                                            |
| HKIP              | Huawei Kernel Integrity Protection (hypervisor-backed memory/CFI policy)                 |
| KASLR             | Kernel address-space layout randomisation                                                |
| OOB               | Out-of-bounds                                                                            |
| PAN               | ARM64 Privileged Access Never (kernel cannot access user mappings without uaccess)       |
| PRMEM             | HKIP-protected read-only / write-many memory (e.g. `hkip_uid_root_bits`, `selinux_pool`) |
| RDLOCK            | Huawei RSA-signed unlock credential verified pre-kernel                                  |
| TEE               | Trusted Execution Environment (`teeos`; iTrustee client stack `tc_ns_client`)            |
| UAF               | Use-after-free                                                                           |
| VpnService        | Android's VPN API; its tun `RTM_NEWLINK`/`RTM_DELLINK` is the XFRM teardown lever        |
| XFRM              | Linux IPsec transform framework                                                          |

---

_Report date: 2026-11-29 (latest artifact `research/evidence/lsprivilege-20261129/FINDINGS.md`). Research workspace: 338 commits, 2026-11-11 → 2026-11-29. No kernel R/W and no bootloader unlock were obtained; the device remained locked and recovered from every probe. Personal identifiers redacted as noted at the top._
