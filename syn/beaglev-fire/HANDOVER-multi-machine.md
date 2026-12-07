# Handover: several machines in one BeagleV-Fire bitstream

Written 2026-10-30. Start here for the multi-machine work on the BeagleV-Fire. The current state of the port is in
[HANDOVER.md](HANDOVER.md), the build procedure in [BUILDING.md](BUILDING.md), the design in
[../../docs/beaglev-fire-technical-paper.md](../../docs/beaglev-fire-technical-paper.md).

## Goal

One bitstream with three machines, selected by a register the Linux daemon writes. Switching is instant: no reflash, no
reboot.

| Machine | Notes |
|---|---|
| CP-300 | exists (TRS-80 Model III compatible) |
| TRS-80 Color Computer 2 / CP-400 | 6809, MC6847 video, SAM, two PIAs |
| MSX2 | **MSX2 only**, no separate MSX1 core (MSX2 runs MSX1 software) |

Ruled out: the X68000. It is several times bigger than the whole MPFS025T.

## Where the area goes today

From `D:\bvf\gw943\work\libero\designer\CP300_943F37F\CP300_943F37F_compile_netlist_hier_resources.csv` (package
0.3.0 build, pre-layout; add up the rows by instance prefix). The MPFS025T has about 23K 4-input LUTs and 84 large block
RAMs (LSRAM, 20 Kbit each).

| Block | 4LUT | LSRAM |
|---|---|---|
| Board base design (PCIe on M.2, processor subsystem wrappers, clocks) | ~2.9K | 2 |
| CP-300 machine (`cp300/core/cp300`: Z80, video, WD1793, keyboard) | ~3.9K | 13 |
| **IO controller** (`cp300/core/io_ctrl`) | **~9.5K** | 4 |
| Host interface: bridge, registers, frame capture, disk mailbox and track RAM, audio, 64 KB Z80 RAM | ~3.0K | 57 |
| **Total** | **~19K** | **76** |

Of the IO controller's ~9.5K, the T80 is ~2.3K. The other ~7.2K is its 16 KB firmware ROM: the `FW_ROM` constant in
`syn/analogue/src/fpga/core/io_ctrl_pocket.vhd` is synthesised as logic, not as block RAM.

On the BeagleV-Fire the IO controller has no menu or OSD job (the browser is the menu, Linux is the storage). It only
serves DMK disk images to the WD1793, which the daemon can do.

## Plan

Do the steps in order. Measure after each one before going on: the estimates below are not builds.

### 1. Remove the IO controller (BeagleV-Fire build only)

Frees about 9.5K LUTs and 12 LSRAM (its 8 KB RAM, 4 blocks, and the 16 KB track RAM, 8 blocks).

- **Gateware** (`rtl/`). In `bvf_core_bus.v`, replace `io_ctrl_pocket` and `bvf_dataslot` with a small glue block that
  puts the WD1793 service interface of `ht1080z_ext` into the register map of `bvf_regs.v`:
  - requests: `fdc_svc_rd/wr/ra`, `fdc_svc_track/trkreg/sector/dam`, `fdc_drive`, `fdc_side`;
  - answer: `fdc_svc_ack`, `fdc_res_found/crc/dam`;
  - the 512-byte sector buffer: `fdc_buff_addr/dout/din/wr`;
  - drive state: `drv_ready`, `drv_wp`.

  A pending request raises the existing `irq` (cape `INT[0]` = `MSS_INT_F2M[8]` = PLIC 126, already verified on the
  board). Drop the track RAM window if nothing uses it any more. Keep the frame capture, audio FIFO, keys and ROM loader.
  If the register map changes incompatibly, change the ID register value (`0x43503001`), and say so.
- **Unchanged:** the CP-300 core (`ht1080z_ext`, `rtl/`). The other ports (DE0, Pocket, MiSTer) keep their IO controller.
- **Daemon** (`host/cp300d.py`). Port the sector logic of `firmware/dmk.c` (465 lines) to Python: read sector, write
  sector, read address, deleted-data marks, CRC status, write protect. Reuse `tools/dsk2dmk.py` where it helps. The
  daemon also takes over the firmware's other jobs: drive ready / write protect, and holding the machine until drive 0 is
  mounted.
- **Tests.** Extend `SimRegs` and `host/test_cp300d.py` so the new path runs without hardware: a JV1 image converted to
  DMK, sector reads and writes, read address. Keep `sim/run.sh` and `sim/run_apb.sh` passing, and add a testbench for the
  new FDC registers.
- **Risk.** A request now goes to Linux once per sector (today once per track). The WD1793 waits for the acknowledge, so
  a slow answer slows the disk but does not corrupt it. Timing-sensitive or copy-protected disks could notice.

### 2. Machine memory in DDR

- **Path.** In the CP-300 build, FIC0's AXI4 target port (fabric to processor, 64 bits) is unused: its inputs are tied to
  constants in the generated top level. FIC1's target carries the M.2/PCIe interface.
- **Reserved memory.** Reserve a physically contiguous DDR region from Linux. The framework's SmartHLS option has an
  example: `udmabuf-overlay.dtso`, 32 MB in the non-cached region `dma_non_cached_low`. Use the non-cached view, or flush
  caches.
- **Latency test.** Build a small AXI master on FIC0 and **measure the latency** under Linux load. Nothing is measured yet.
- **Then** move the CP-300's 64 KB RAM there through the core's existing `ext_ram_wait` input (tied to 0 today), and
  consider the ROMs and the frame buffer (the fabric writing frames to DDR would replace the slow register-bus frame read).

### 3. MSX2 next to the CP-300

- **CPU.** Share the CP-300's Z80.
- **Video RAM.** The V9938's 128 KB stays on-chip because of its timing (about 64 LSRAM). That works only once the
  CP-300 RAM and the frame buffer are in DDR.
- **Shared block RAM.** One machine runs at a time, so block RAM is shared between machines.
- **Clock.** A second output of the existing PLL at 21.477 MHz.
- **Estimate:** ~5–6K LUTs without its own Z80 and without MSX-MUSIC / SCC sound. The V9938 is the biggest unknown.
- **Licences.** Check the licence of any open-source MSX2 or V9938 core before reusing it (the One Chip MSX lineage,
  the MiSTer MSX core).

### 4. CoCo 2 / CP-400

About 4–5K LUTs (estimate).

### Budget for all three (estimate)

About 20–21K of the 23K LUTs, roughly 90%, and about 70 of the 84 LSRAM with sharing and DDR. A design that full may fail
to route or meet timing; only a trial build says. Fallback: two bitstreams (for example CP-300 + CoCo 2, and MSX2),
switched by reflashing.

## Build notes

[BUILDING.md](BUILDING.md) has the full procedure.

- **Framework copy.** `D:\bvf\gw943` already has the two framework edits.
- **Cape.** Run `python syn/beaglev-fire/gateware/make_cape.py D:/bvf/gw943` from your worktree. A new worktree needs
  `git submodule update --init rtl/T80` first.
- **Libero.** Copy the run script `D:\bvf\run_gw943_4302.ps1` and raise `DESIGN_VERSION`: next is **4304** (4302 =
  0.3.0, 4303 = 0.4.0). Also give it a new log file name. A run takes about 10 minutes; start it in the background and
  check every few minutes.
- **Overlay.** Copy `C:\Users\roniv\hssxfer\mkdtbo3.sh` and set the identity to `2025.10-13-g943f37f-4304-CP300`. Run it
  from PowerShell as `wsl bash /mnt/c/Users/roniv/hssxfer/<script>`; it fails from Git Bash.
- **Package.** `package/build_package.py` with the next version after the latest in `releases/`. Build it from a committed
  tree, so `SOURCE.txt` names a clean commit.
- **Board.** `ssh -i ~/.ssh/id_ed25519_bvf -o IdentitiesOnly=yes beagle@beaglev`. There is no sudo over SSH: flashing is
  the user's step (`sudo ./install.sh`, or `sudo cp300-load-gateware`). If the board does not reboot by itself after the
  flash, `sudo reboot` loads the new gateware.
- **Checkout.** Other sessions use the main checkout `C:\Users\roniv\Dev\github\CP-300_FPGA`: work in your own worktree
  and never switch branches there. Commit to your branch; ask the user before merging to master or pushing.

## Done for step 1

- The gateware builds and meets timing.
- The simulations and `host/test_cp300d.py` pass.
- The per-module resource split is reported (4LUT, DFF, LSRAM, timing).
- A package is built.
- `HANDOVER.md`, `README.md`, `BUILDING.md` and the technical paper are updated where the design changed.
- Stop there and report to the user before step 2.
