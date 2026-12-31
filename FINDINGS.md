# Shared findings: Moto Book 60 (225H) and peer 7D51/7D55 builds

Consolidated from the research issues in this repo — [#1](https://github.com/sortedcord/MotoBook60Pro-Hackintosh-EFI/issues/1),
[#2](https://github.com/sortedcord/MotoBook60Pro-Hackintosh-EFI/issues/2) / [#4](https://github.com/sortedcord/MotoBook60Pro-Hackintosh-EFI/issues/4)
(identical duplicates; an earlier third copy, #3, was closed), [#5](https://github.com/sortedcord/MotoBook60Pro-Hackintosh-EFI/issues/5)
and [#6](https://github.com/sortedcord/MotoBook60Pro-Hackintosh-EFI/issues/6), mostly measured by
[Oppraty](https://github.com/Oppraty/MotoBook60-Hackintosh-EFI) (240H) and cross-checked against peer builds.
These are the contributors' reported results, recorded so they don't have to be rediscovered boot by boot.
Where two posts disagree, both are recorded below rather than resolved.

Scope: this repo is the **225H / Arc 130T (`8086:7D51`)** port. The 240H is the Raptor Lake-P original it was
ported from. Figures in the performance section are Geekbench 7, clean AC, on the 240H.

## Graphics peer comparison (225H / 7D51)

From #6: this build is reported as the healthiest of five known 7D51/7D55 peers
(40–45 fps, 7,474 flipped / 0 copied on Sequoia 15.8.3, transparency/blur/video wallpapers working).
An identical 225H/7D51 ThinkBook 16 G7+ on Tahoe 26.6 is reported unstable (crashes, glitches,
transparency broken); a 7D51 HONOR MagicBook on Tahoe gets ~39.6 fps flip p50; a 7D55 Redmi Book
never produces a frame. Treat cross-version (Sequoia vs Tahoe) comparisons cautiously.

## Performance: verified NOT to help (240H, do not spend a boot on these)

From #2/#4 (best stack there: **1517 single / 8026 multi**, vs 2451/12065 in Windows on the same chassis):

| What | Result |
|---|---|
| PL2 40 → 80 W | Worse (1129/6101 vs 1153/6493 at same PL1), despite live MCHBAR write + readback. All samples still `ICCMAX/PL4/OTHER`. |
| CPUFriend with `16,4` vectors | Worse (1105/5643). Disabled. |
| SMBIOS `16,4` → `MacPro7,1` alone | No gain (1146/6388). Also breaks the internal mic (below). |
| Windows warm-reboot into EC perf mode | No gain (1234/6501). Same HWP state. |
| Raising PL4/ICCMAX | Unsafe and not the limiter — PL4 reads 61–83 W unlocked, which is the trap; it is not what binds. |
| WhateverXe wake fixes `3a1e665` / `34019ac` | Failed on this SKU (wake still froze UI), rolled back. |
| WRMSR `0x64F` | Freezes the CPU. Avoid. |

## Performance: what did help (the 1517/8026 stack, 240H)

- **PL1 64 W** via HybridPM `hpmpl1=64` (clamps 5–64 W; 65 rejected).
- **Fan mode 4 + DYTC performance** via vendor ACPI (`VPCW(0x22, mode)` / `VPCR(0x2B)` / `DYTC()`),
  read-back verified. Removes thermal as a confound; does not itself unlock power.
- **IntelSpeedShiftEPP, two fixes not upstream:** (1) treat `Power::Unknown` as AC — under a desktop
  SMBIOS there is no battery service, so the driver took the Restore path and left EPP at `0x43`;
  (2) force HWP **Desired=0** (EPP 0 alone: 1223/7401; with Desired=0: 1517/8026).
- `tccoffset=2`, `hcpower=4,2`; CpuTscSync added and scores rose anyway, so bus-frequency/timer-skew
  theories are probably not the sole cause.

Cautions from #2/#4:

- Run-to-run variance is large (identical config gave both 1517/8026 and 1234/6501): A/B results
  under roughly ±10% need several runs. The PL2/PL4 negatives were consistent across samples.
- **`MacPro7,1` breaks the mic** (`0xe00002d5`, "Initial PM idle acknowledgement missing").
  `MacBookPro16,2` (used here) is the safer SMBIOS for audio.
- **Never `kmutil unload`** on this machine — it panicked in Lilu `setupKextListening`.
  Boot the old EFI instead of live-unloading.
- Register map established: PL1 = MSR `0x610` + MCHBAR `0x59A0` (lower enabled limit wins),
  PL4 = MSR `0x601` field `[12:0]`. All read unlocked, but firmware/EC/DPTF can own MCHBAR and
  rewrite it underneath you — every sample still reads the grouped reason `CPU LIMIT ICCMAX/PL4/OTHER`.

## Audio (SN6140): two findings that must be read together

The working 240H and this 225H have **byte-identical audio config** (#5, #6 §5): layout-id 15
(`0f000000`), `PciRoot(0x0)/Pci(0x1f,0x3)`, AppleALC 1.9.8, codec Conexant SN6140 `14F1:1F87`
sub `17AA:3841`. On the 240H that config produces sound; here the codec is not detected.
The difference is therefore upstream of the layout number — most likely ACPI enumeration
(this machine's self-generated DSDT/MADT, PCH devices behind module-level `PCHS` guards with
dynamic `_CRS`, the ACPI Delete of the native MADT).

At the same time, #6 §4 verified that **AppleALC 1.9.8 contains zero SN6140 entries**
(20 Conexant codecs, no `sn61`/`1f87`): no layout-id, PCI path or ACPI change adds codec support
that isn't there. The only SN6140 work is AppleALC [PR #977](https://github.com/acidanthera/AppleALC/pull/977)
(open, layout **11**, different laptop), and there is no macOS SOF driver for this DSP
(`8086:7728`; AppleALC's controller table tops out at `0x51CA`). A peer on #6 likewise reports
not spending more time on SN6140 layout swaps.

Agreed first check for the 225H (#5, #6): does the codec appear in
`ioreg -l -w0 -p IODeviceTree` at all? Absent ⇒ enumeration (`PCHS` guard / `_CRS` resolving
differently for Apple, or the MADT Delete taking something the audio path needs).
Present but silent ⇒ a different bug. Don't swap layouts first.

Mic path (#5, separate from the speaker codec): on the 240H the internal digital mic works via a
ported RazerSSTMicrophone kext driving the Intel SOF DSP at `8086:51CA` (16 kHz PDM capture,
verified non-silent), plus a `publish` userspace helper without which no input device appears.
This machine's DSP is the Meteor Lake variant `8086:7728` at the same `00:1f.3` and binds under
Linux (`sof-audio-pci-intel-mtl`), so a port would need `0x77288086` added to the kext's
`IOPCIMatch`, the publish helper, and an ad-hoc re-sign. That kext is **not** in this EFI;
Oppraty offered the source/binary, helper and verification tool in #5 in exchange for the
`accel/hardware/` i915 dumps, and that exchange is still open.

Note the tension to resolve on hardware: #5's working-240H speaker output vs #6's
"no AppleALC SN6140 support at all" — they may describe different paths (codec speaker vs
SOF mic DSP). The ioreg enumeration check above decides which layer applies here.

## Brightness: PWM, not AUX (cheapest real win, #6 §3)

This panel is PWM (`intel_backlight max=400 type=raw`, VBT BDB 43 type PWM, controller 0):
brightness is one MMIO duty write (`0xC8258`, period `0xC8254`, control `0xC8250`), no AUX
transaction — so AUX-based brightness fixes (e.g. from the 240H, which is DPCD AUX) don't apply.
Confirmed precedent on the same XeGfx stack (samwu07's ThinkBook 14+): minimal `SSDT-PNLF`
(`_HID=APP0002`, `_CID="backlight"`, `_UID=0x13`, `_STA=0x0B` under `_OSI("Darwin")`) plus
XeGfxIntelFB ≥0.9.7 publishing a `backlight` IODisplayParameterHandler. This EFI already ships
`SSDT-PNLF.aml`. Brightness *persistence* across reboot/wake needs an additional NVRAM-store
patch pattern (linked from the #6 comment by Fromnowon, whose 285H ThinkBook also has working
S0ix — panel registers/timing there differ, so that part needs adaptation).

## Video decode: closed upstream, not a config bug (#6 §6)

No public project provides hardware video decode for Xe-LPG+ on macOS (checked across
WTLIntelGfx, ArrowWhatever, MeowXE3 and peer builds). The named blocker is the missing
MEI/GSC port: XeGfx's `intel_gsc.c` keeps only the skeleton (`#ifdef __FreeBSD_not_yet` blocks,
no aux device), so HuC cannot authenticate the way Linux does via `mei_aux_device` — even though
this hardware's HuC reports RUNNING/authenticated under Linux. Stay on software decode.

## Native resolution/refresh: bounded retarget, at a downgrade cost (#6 §2)

ArrowWhatever's display code has no device-ID/platform gates; the 7D67 lock-ins are four
mechanical strings in the macOS plumbing (IOPCIMatch `0x7d678086`, two NVRMAGDC guards, one build
literal). But it is built on XeGfx 0.0.44 while this stack is 0.0.48: a retarget means
add-ID **plus downgrade 0.0.48 → 0.0.44** and re-verify everything the newer version fixed.
One peer 7D51 user chose upstream XeGfx instead — weigh the fork path accordingly.

## Cheap robustness wins from an identical peer (#6 §7)

From ChariskRichy's identical 225H/7D51 machine:

1. `debug.legioncpu.hwp=0` (or `-legioncpunohwp`) stops rendezvous panics (`-legioncpunofan`
   was disproved).
2. XeGfxIntelFB 0.9.4's hardcoded GGTT check (`rd(XIFB_P1_SURF) != 0xff000000`) silently disables
   the cursor; this build's stage-2 framebuffer is `0xFF600000`, which also fails that equality
   check. If the cursor is software-rendered, this is the cause: replace equality with a range test.

## Status summary (from #6)

| Problem | Status | Action |
|---|---|---|
| Native resolution/refresh | Bounded retarget + downgrade | Decide if the 0.0.48→0.0.44 trade is worth it |
| Brightness | Bounded reimplementation | `SSDT-PNLF` + XeGfxBacklight (confirmed on same stack) |
| Audio (SN6140) | Dead at source (AppleALC) / enumeration TBD on 225H | ioreg check first; mic needs the SOF port from #5 |
| Video decode | Closed by missing MEI/GSC | Not a config issue; stay on software |
| GPU performance | Already ahead of the peer set | — |
