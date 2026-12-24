# apple-silicon-thunderbolt-linux

PCIe over Thunderbolt/USB4 for Apple M1, M1 Pro/Max/Ultra Macs on Linux: the
`pcie-apple-apciec` driver, its device-tree binding and nodes, and the tools
used to test it.

**Unofficial and experimental.** Not affiliated with or endorsed by Apple,
Asahi Linux or Fedora. Don't report problems from this code to Asahi Linux
or Fedora; open an issue here.

Ready-made Fedora Asahi Remix packages that include it are planned in
[aquarat/apple-silicon-kernel-plus](https://github.com/aquarat/apple-silicon-kernel-plus).

A Linux PCIe host driver and device-tree binding for the PCIe root complexes
("APCIEC") behind the USB4/Thunderbolt ports of Apple T600x SoCs (M1 Pro,
M1 Max, M1 Ultra) and the T8103 (M1). With it, PCIe devices in
USB4/Thunderbolt enclosures, such as NVMe drives, work under Linux. Licence:
GPL-2.0-only (driver), GPL-2.0-only OR BSD-2-Clause (binding), GPL-2.0+ OR
MIT (DTS), as usual for these trees.

Each USB4 port has its own root complex with one root port. The root port's
link never leaves the SoC. It runs over a PCIe tunnel that the USB4
connection manager (the Linux `thunderbolt` driver) builds through the USB4
link to the router in the enclosure. The port register block is the one
`pcie-apple.c` drives for the internal PCIe controller, plus a tunnel reset
handshake.

Tested on a Mac Studio (M1 Max, j375c) with a UGREEN ASM2464PD NVMe
enclosure on rear port 3: about 3 GB/s sequential reads, automatic recovery
from unplug/replug. Also tested on an M1 Mac mini (j274) with a Thunderbolt 3
10GbE adapter at 9.4 Gbit/s both ways (fewer tests, see "M1 (T8103)"). See
"Status" below for what has and has not been tested.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/images/tb-net-throughput-dark.svg">
  <img src="docs/images/tb-net-throughput-light.svg" alt="Bar chart of thunderbolt-net single-stream throughput on an M1 Max over a USB4 20 Gb/s x2 link, step by step: unpatched 3.4 Gb/s with frames lost, DMA-coherent NHI 4.2 Gb/s with frames lost, Tx E2E flow control 4.8, RX ring 1024 with threaded NAPI and GRO off 8.2, RX page pool 21.2, Mac Studio to MacBook Pro 21.4, forwarded through a bridge to MTU 1500 19.1 to 19.5 (0.01 before patch 7). A second panel shows CPU at a fixed 5 Gb/s falling from 0.86 to 0.40 cores.">
</picture>

Thunderbolt networking on Apple silicon, from lossy 3.4 Gb/s to about 21 Gb/s at
less than half the CPU; measurements and patches in
[Thunderbolt networking](#thunderbolt-networking-patchestb-net)
(chart: `tools/plot-tbnet.py`).

## Layout

| path | what |
|---|---|
| `drivers/pci/controller/pcie-apple-apciec.c` | the driver |
| `drivers/pci/controller/Kconfig.fragment`, `Makefile` | in-tree Kconfig entry and Makefile line (the Makefile also serves the out-of-tree build) |
| `Kbuild`, `Makefile` | out-of-tree module build |
| `Documentation/devicetree/bindings/pci/apple,t6000-apciec.yaml` | DT binding |
| `arch/arm64/boot/dts/apple/t600x-apciec.dtsi` | SoC nodes: APCIEC + DART for USB4 ports 0-3 of a die |
| `arch/arm64/boot/dts/apple/t600x-j375-apciec.dtsi`, `t600x-j314-j316-apciec.dtsi` | board parts (Mac Studio ports 0-3, 14"/16" MacBook Pro ports 0-2), included from the T600x board `.dts` files |
| `arch/arm64/boot/dts/apple/t8103-apciec.dtsi`, `t8103-j274-apciec.dtsi` | the same for the T8103 (M1): SoC nodes for USB4 ports 0-1 and the M1 Mac mini board part (see "M1 (T8103)" below) |
| `patches/` | the same as a 6-patch series on asahi-wip 7.2.11 (`git am`-able) |
| `patches/tb-net/` | separate 10-patch series for Thunderbolt networking (thunderbolt-net) on the Apple NHI, see below |
| `udev/60-apciec-nvme-apst.rules` | NVMe APST policy for drives behind APCIEC |
| `udev/61-thunderbolt-net-threaded.rules` | threaded NAPI and GRO off for thunderbolt-net interfaces (see Thunderbolt networking) |
| `scripts/make-patches.sh` | regenerates `patches/` from this tree on a kernel git checkout |
| `tools/` | test tools: `tb-soak.sh` (filesystem soak with software replugs), `plot-soak.py` (graphs), `tb-port-cycle` / `tipd-4cc` (software replug through the port's USB-C PD controller; the address table is for the Mac Studio), `plot-tbnet.py` (the throughput chart above) |
| `docs/results/` | graphs from the soak runs quoted below |
| `docs/images/` | the throughput chart (light and dark) |

## Requirements

- **Bootloader: m1n1 1.6.1 or later.** The register tunables
  (`apple,tunable-debug`, `-fabric`, `-rc` on the controller node and
  `apple,tunable` on its first child, the root port) are per-device data that
  m1n1 copies into the DT at boot. It finds the controller through the
  `usb4_N_pcie` alias. The driver refuses to probe without them. Neither the
  driver nor the DTS contains tunable values.
- **Kernel: the Apple USB4/Thunderbolt series** (Sven Peter's NHI, ACIO,
  atcphy USB4 mode and tipd work). Tested on asahi-wip 7.2.11
  (e09c62843a8e). Upstream 7.1/7.2 and the Fedora Asahi 7.1.13 kernel do not
  have it; the APCIEC driver itself builds against any of them, but there
  is no tunnel to drive without the series.
- Older kernels: `of_map_iommu_id()` is the only 7.2-only API used; on 7.1
  it is `of_map_id(np, rid, "iommu-map", "iommu-map-mask", &np, &sid)` (a
  small shim). Not build-tested against 7.1.13 headers.
- Kernel options: `CONFIG_PCIE_APPLE` (provides the MSI doorbell address
  and makes the DART driver reserve it), `CONFIG_APPLE_DART`,
  `CONFIG_APPLE_TUNABLE` (selected), `CONFIG_COMMON_CLK`, `CONFIG_PCI_MSI`,
  `CONFIG_USB4` and `CONFIG_USB4_APPLE_SOC`.
- DT nodes per the binding, with `dma-coherent` (mandatory: without it every
  DART mapping is uncached and throughput falls to about 570 MB/s; the
  driver refuses to probe without it).
- Something must authorize USB4 routers so that the connection manager
  builds the PCIe tunnel (boltd, or a udev rule written for your security
  policy). DMA from the enclosure goes through the port's DART.

## Building

Out of tree, against installed headers (e.g. `kernel-16k-devel`) or a
configured tree:

    make KDIR=/lib/modules/$(uname -r)/build
    sudo make KDIR=/lib/modules/$(uname -r)/build install

In tree: `git am patches/*.patch` on asahi-wip 7.2.11 (or apply
`Kconfig.fragment`/`Makefile` by hand), then `CONFIG_PCIE_APPLE_APCIEC=m`.
`scripts/make-patches.sh KERNEL_TREE OUT_DIR` regenerates the series from this
directory; its hunks are located by context, so porting to another base
means adjusting a few anchors. The patches carry an `Assisted-by:` tag
(Documentation/process/coding-assistants.rst): the code was written with an
AI coding assistant and reviewed and tested by the maintainer, whose
`Signed-off-by:` they carry.

## Device tree

Binding: `apple,t6000-apciec` (shared by T6000/T6001/T6002). Registers
`config` (256 MiB ECAM), `rc`, `port`, `fabric`, `debug`; one management
interrupt; `msi-controller` + `msi-ranges` (32 AIC lines, as `apple,pcie`);
`iommu-map` to the port's DART; `power-domains` (`ps_atcN_pcie`);
`dma-coherent`; `#clock-cells = <0>`; the root port as child `pci@0,0`.

The DART (`apple,t8110-dart`) is a normal top-level node, but it only
responds while the port's application clock runs, which needs the port to
be reset, tuned and enabled first. The controller therefore registers that
clock and the DART node references it (`clocks = <&apciecN>`). The DART then
cannot probe before the controller has started the clock (fw_devlink and the
clock lookup both defer it), and the driver waits for the DART to bind
before it scans anything. No runtime DT changes are involved.

Consequence: the driver cannot be unbound or unloaded at runtime. The bound
DART holds the clock, which keeps the module in use (`rmmod` fails with
"in use"), and manual unbind is suppressed as in `pcie-apple`. Unbinding
would have the driver core unbind the DART first; apple-dart's device links
then unbind the PCI functions parents first, and a bridge whose pcieport
driver goes away clears its bus-master bit, so nvme's own teardown stalls
(measured: 60 s of admin timeouts). Updating the module therefore needs a
reboot. The earlier lab driver created the DART with an `of_changeset`
after enabling the port and could be unloaded; that mechanism is not
acceptable upstream.

`t600x-apciec.dtsi` uses the `DIE_NODE()`/`DIE_NO` macros of
`t600x-dieX.dtsi` and is included for die 0 from `t6001.dtsi` (and hence
`t6000.dtsi`) and `t6002.dtsi`. All nodes are disabled there. The board
parts (`t600x-j314-j316-apciec.dtsi`, `t600x-j375-apciec.dtsi`) enable the
ports each board wires up and add the `usb4_N_pcie` aliases; they are
included from the T600x board `.dts` files (t6000-j314s/j316s,
t6001-j314c/j316c/j375c, t6002-j375d), not from the shared
`t600x-j314-j316.dtsi`/`t600x-j375.dtsi`, which T602x boards include too. The
second die of the M1 Ultra is not described (its ports are untested).

Note for kernels without the driver: an enabled DART whose controller has no
driver stays in the deferred-probe list (harmless, visible in
`/sys/kernel/debug/devices_deferred`).

Porting to the Fedora Asahi 7.1.13 tree: the dtsi only needs the
`ps_atcN_pcie` labels, `&aic`, and the `DIE_NODE` macros, all present there;
the board parts are included the same way.

### M1 (T8103)

The M1 has the same two-register-block controller behind each of its two
USB4 ports, at the same offsets from the port's ATC base (`0x3_8000_0000`,
`0x5_0000_0000`), and the unmodified driver runs it through the fallback
compatible (`"apple,t8103-apciec", "apple,t6000-apciec"`). The values in
`t8103-apciec.dtsi` are those of the Apple device tree of an M1 Mac mini
(`/arm-io/apciec0`, `apciec1`, `dart-apciec0`, `dart-apciec1`). What differs
from the T600x nodes:

- **DART.** It is a T8020-type DART with 64 stream IDs:
  `apple,t8103-usb4-dart`, which apple-dart already knows but no shipped
  device tree used.
- **Windows.** Each port only has 6 GiB of address space, so the windows are
  smaller (2 GiB 64-bit prefetchable, 1 GiB 32-bit, 1 GiB 32-bit
  prefetchable) and differ between the ports. Port 0's 32-bit windows are at
  bus `0x80000000` and `0xc0000000`, which puts the MSI doorbell
  (`0xfffff000`) inside the prefetchable one; the dtsi leaves the last 1 MiB
  of that window out.
- **Interrupts.** AIC specifiers have three cells (no die number). Port 0:
  management 770, DART 771, MSIs 738-769; port 1: 850, 851, 818-849.
- **Power.** `ps_atc0_pcie`/`ps_atc1_pcie` exist in `t8103-pmgr.dtsi`. The
  Apple device tree lists a second gate per port (`AUSBn_AONPCIE-V`, a child
  of `ATCn_USB_AON`); it is not described and was not needed.
- **Tunables.** m1n1 1.9.9 copies them without changes: the four property
  names and the entry format are the same as on the T600x.

`t8103-apciec.dtsi` is included from `t8103.dtsi` (the `soc` node has no
label there, so it extends `/soc` by path) and `t8103-j274-apciec.dtsi` from
`t8103-j274.dts` (patches 5 and 6). Built that way against the asahi-7.3.4-2
sources the result is, apart from phandle numbers and `status = "okay"`,
the device tree the test below ran on. On asahi-wip 7.2.11 the binding
passes `dt_binding_check` and the j274 DTB passes `CHECK_DTBS` against it
(dtschema 2026.9). The other T8103 boards are untested (their Apple device
trees were not checked) and have no board part.

Without rebuilding the kernel, the nodes can be added to the installed
`t8103-j274.dtb` (decompile with `dtc`, append the nodes with path
references, recompile) and that DTB put into m1n1's `boot.bin` in place of
the stock one. On Fedora Asahi `update-m1n1` builds `boot.bin` from
`$DTBS`, and `/etc/sysconfig/update-m1n1` is sourced as shell, so `DTBS` can
point at a directory with the patched copy.

## Runtime behaviour

- Probe resets the port, applies the tunables, deasserts local PERST, starts
  the application clock (which lets the DART probe), sets up MSI, applies
  the root-complex tunables to the root port and then waits for a tunnel.
- `TUNSTAT` bit 0 is polled (every 200 ms for 60 s after probe or a loss,
  then every second). Once it clears, the link is trained (immediately
  retried on LINK_DOWN; the first attempt on a fresh tunnel usually ends
  that way) and the bus is scanned. The host bridge is registered on the
  first link-up; scanning with the link down would fix the root port's
  bus numbers and strand switches behind it.
- Unplug or tunnel teardown raises TUNNEL_ERR/LINK_DOWN. The driver removes
  everything below the root port and waits for the next tunnel. The NVMe
  namespace is back about 3.9 s after the port is powered again.
- ASPM is disabled on every link below the root port: L1 across the tunnel
  drops the USB4 link within seconds (macOS never enables ASPM there either).
- `/sys/kernel/debug/<node>.apciec/regs`: read-only port register snapshot.
  `dyndbg="module pcie_apple_apciec +p"` adds link event and RID/SID
  messages. There are no module parameters.

## NVMe APST

Install `udev/60-apciec-nvme-apst.rules` (to `/etc/udev/rules.d/` or
`/usr/lib/udev/rules.d/`). It disables APST only for NVMe controllers behind
an APCIEC root port, by writing 0 to the controller's
`power/pm_qos_latency_tolerance_us`. With APST on, the ASM2464PD enclosure
dropped the USB4 link about 15 s after the drive went idle. The rule
matches the parent driver (`DRIVERS=="pcie-apple-apciec"`), so it does not
depend on node names, and it keys on the namespace's add event because the
controller's attribute appears only after the controller's own uevent.

In-kernel alternatives, evaluated (none needed now):

- The controller driver cannot set nvme quirks: `NVME_QUIRK_NO_APST` comes
  from nvme-pci's own ID/DMI tables, PCI fixups do not run from modules, and
  the nvme controller device (which carries the PM QoS knob) does not exist
  until nvme-pci has probed.
- A small nvme-pci change that skips APST for controllers below an
  external-facing/tunnelled port would work for every platform (macOS does
  the same for external drives), but it changes behaviour for all
  Thunderbolt NVMe and needs an upstream discussion first. Marking the
  APCIEC root port external-facing would also make the devices "untrusted",
  which switches them to strict IOMMU mode with bounce buffering, so that
  is a separate decision.
- `nvme_core.default_ps_max_latency_us=0` works but turns APST off for the
  internal drive too.

## Thunderbolt networking (patches/tb-net)

`thunderbolt-net` (IP over a USB4/Thunderbolt host-to-host cable) runs on the
Apple NHI, but loses frames whenever the receiver falls behind. The driver
enables end-to-end (E2E) flow control on its receive ring only, and the Apple
NHI's transmit ring ignores the returned credits unless E2E is enabled on it
as well (the register read-back shows the receive ring set up correctly and the
transmit ring without its E2E bit). macOS enables E2E on both. The series on
asahi-wip 7.2.11 (independent of the APCIEC series):

1. `thunderbolt: apple: Enable E2E flow control on Tx rings too` adds a
   `tx_e2e` flag to `struct tb_nhi` and sets it for the Apple NHI. No change
   for other host interfaces. The Falcon Ridge E2E workaround, for one, sends
   its credits nowhere, so a credit-gated transmit ring would stall against it.
2. `net: thunderbolt: Enable E2E flow control on the Tx ring if required`.
3. `arm64: dts: apple: t600x: Mark the USB4 NHIs as DMA coherent`.
4. `net: thunderbolt: Fix a lost Tx queue wakeup`: a race between stopping
   the Tx queue and the Tx completions could leave the queue stopped with
   every buffer free, after which the interface never sent again (seen
   after 19 minutes at 15 Gb/s per direction). Not Apple-specific.
5. `net: thunderbolt: Use a page pool for Rx buffers`: Rx pages stay DMA
   mapped and are recycled. Before, every 4 KiB frame took a new page that
   was cleared (16 KiB with `init_on_alloc=1` on a 16K-page kernel) and
   mapped and unmapped through the strict NHI IOMMU domain; that cost the
   receiving thread a whole core at 7-8 Gb/s. Not Apple-specific.
6. `thunderbolt: apple: Derive a per-machine host router UID`: m1n1 copies
   the host router DROM from the Apple device tree, whose UIDs are
   placeholders shared by every Mac of a family (on some ports just the port
   index). Two Macs cabled between the same port index then announce the same
   XDomain UUID (treated as a loop, no lane bonding) and thunderbolt-net gives
   both ends the same MAC address, which also breaks bridging several Macs.
   The driver replaces placeholder UIDs by a salted SHA-256 of the serial
   number, keeping the port index in the low byte.
7. `net: thunderbolt: Make oversized TSO packets forwardable`: a peer with
   TSO on sends packets of up to 64 KiB, which the receiver reassembles as
   one packet larger than the MTU. Local delivery takes it, but a bridge or
   router drops it towards a normal-MTU interface, so a Mac bridged to a LAN
   through another Mac crawled at about 1 Mbit/s unless TSO was off on the
   sender (which caps it at about 5.4 Gb/s). Such packets are now verified
   and marked as GSO packets on receive, like GRO does, and segmented on the
   way out. Not Apple-specific.
8. `net: thunderbolt: Segment TSO packets the receiver would cut differently`:
   ThunderboltIP does not carry a TSO packet's segment size, so patch 7's
   receiver cuts it at its own MTU. When path MTU discovery or an MSS clamp
   has lowered the sender's MSS (a VPN, tunnel or overlay network behind
   the bridging Mac), the forwarded segments are too large for the smaller
   hop and TCP crawls at under 1 MB/s. The sender now keeps TSO only for
   full-sized segments and segments everything else in software. Needed on
   every sender; not Apple-specific.
9. `net: thunderbolt: Keep CWR on every segment of a received TSO packet`:
   patch 7 marked a packet with CWR set as RFC 3168 ECN, for which
   segmentation clears CWR on every segment but the first. With accurate
   ECN (RFC 9768) CWR is one bit of a counter, and the forwarded segments
   then carry a wrong value. The receiver cannot tell the two apart, so it
   now keeps CWR on every segment, with the type GRO uses. Not
   Apple-specific.
10. `net: thunderbolt: Verify the IPv4 header checksum of a received TSO
    packet`: patch 7 verified the TCP checksum but not the IPv4 header's.
    Segmentation writes new header checksums, so a bridged packet with a
    damaged header left with valid ones (a routed packet is checked by the
    IP stack first). Not Apple-specific.

Patches 9 and 10 fix two faults in patch 7 reported in
[issue #3](https://github.com/aquarat/apple-silicon-thunderbolt-linux/issues/3),
where both were reproduced with a KUnit test on constructed packets.

Measured with a USB4 cable between two ports of one Mac Studio (M1 Max, one end
in a network namespace, 20 Gb/s x2, MTU 65522, iperf3):

| | per direction | bidirectional | lost frames |
|---|---|---|---|
| unpatched (non-coherent NHI) | 3.4 Gb/s | | thousands per run |
| + dma-coherent | 4.2 Gb/s | 2.4 + 2.3 Gb/s | thousands per run |
| + TX E2E (patches 1-2) | 4.8 Gb/s | 2.3 + 2.3 Gb/s | 0 |
| + RX ring 1024, threaded NAPI, GRO off | 8.2 Gb/s | 7.4 + 7.4 Gb/s | 0, no TCP retransmits |
| patches 1-5, ring 256, threaded NAPI, GRO off | 21.2 Gb/s | 15.2 + 14.6 Gb/s | 0, no TCP retransmits |

With patches 1-5 the CPU cost at a fixed 5 Gb/s single stream drops from
0.86 to 0.40 CPUs for the whole loopback (both ends and iperf3), and the
receiving NAPI thread from 59 % to 17 % of a core. MTU 1500 gives the same
rates. A bigger RX ring no longer helps much (512 or 1024 entries: same single
stream, about 10 % more bidirectional), so the series leaves it at 256.
A 30 min bidirectional run with patches 1-5 averaged 15.2 + 14.7 Gb/s
(3.4 + 3.3 TB) with no lost frames, 28 TCP retransmits in total and every
SHA-256 checked 1 GiB transfer intact, while a tunnelled NVMe drive on a
third port ran a crc32c write/verify load (838 GB verified, no errors).
Before patch 4 the same run stopped transmitting after 19 minutes.

A 1 h bidirectional run at the last setting averaged 7.4 + 7.35 Gb/s with no
lost frames, one TCP retransmit, no link drops and 24 SHA-256 checked 1 GiB
transfers intact. Threaded NAPI (`echo 1 > /sys/class/net/<if>/threaded`) matters
because the interrupt controller cannot be pinned and delivers most ring
interrupts to the efficiency cores. GRO reorders segments on this path, which
causes spurious retransmits; at a 64 KiB MTU it has nothing to merge anyway.
A likely reason, pointed out in issue #3 and found by the
riverscn/thunderbolt-net-dkms project: the driver adds the 12-byte
ThunderboltIP frame header to `hard_header_len`, and GRO compares that many
bytes of each packet's link-layer header when it matches flows, so it also
compares the start of the IP header (length and ID), which differs from
packet to packet. Their fix sets `needed_headroom` instead; it has not been
tried here.
The RX ring size is a compile-time constant (`TBNET_RING_SIZE`, 256 upstream).
Without patch 5 the limit was per-frame page clearing and DMA mapping (one
receive thread at ~96 % of a core). `udev/61-thunderbolt-net-threaded.rules`
turns threaded NAPI on and GRO off for every thunderbolt-net interface
(GRO off needs `ethtool`); with patch 5 threaded NAPI still takes a single
stream from 13-14 to 17 Gb/s (measured with background load) and from 9.5 to
21 Gb/s together with GRO off. Mac-to-Mac at MTU 1500, GRO on cost about
20 % (16.9 vs 21.4 Gb/s) with hundreds of retransmits per run.

Patches 1 and 2 were boot-tested together on 7.2.11: the TX ring options
read back with the E2E bit set (0x90000000; 0x80000000 with an unpatched
thunderbolt-net), 0 lost frames, 5.1 / 4.7 Gb/s at the stock 256-entry RX ring
and 7.3 Gb/s per direction (7.0 + 7.0 Gb/s bidirectional, no retransmits) with
threaded NAPI and GRO off. A tunnelled NVMe drive on another port of the same
machine kept working through three replugs (3.1 GB/s reads, fio verify clean).
The dma-coherent property was run on hardware on the two NHIs used for the
cable (ports 1 and 2); the patch sets it on all of them.
Patch 6 was boot-tested on top of 1-5 on the same machine: the three host
routers with a cable got distinct UIDs that share the derived upper bits
(deterministic, recomputed from the serial number in userspace), the
thunderbolt-net MACs changed accordingly, the loopback ran at the same rates
(21.3 / 21.5 Gb/s, 15.3 + 14.8 Gb/s bidirectional, no lost frames, SHA-256
checked transfers intact) and the tunnelled NVMe drive was unaffected.
Mac-to-Mac tested with patches 1-6 on both ends: an M1 Max Mac Studio and
an M1 Max MacBook Pro (whose host routers carry the same placeholder UIDs)
got distinct XDomain UUIDs and MAC addresses and a bonded 20 Gb/s x2 link:
21.4 / 19.9 Gb/s single stream at MTU 1500 with GRO off, 14.7 + 14.2 Gb/s
bidirectional, no lost frames, 4 x 1 GiB SHA-256 checked transfers each way
intact. Not tested here against Intel/AMD hosts or macOS; issue #3 reports
patches 7 and 8 against an x86 laptop (below).
Patch 7 was tested Mac-to-Mac with the receiving Mac bridging the cable
to its Ethernet port and to a veth (MTU 1500), sender TSO on: forwarded
throughput went from 0.01 Gb/s (hundreds of retransmits) to 19.1-19.5 Gb/s
with no retransmits over IPv4 and IPv6 (5.4 Gb/s with the TSO-off
workaround), a client behind the Ethernet uplink from 1.3 Mbit/s to its
Wi-Fi rate, and local delivery stayed at 20.4-20.5 Gb/s. SHA-256 checked
1 GiB transfers, forwarded and local, were intact. It works with GRO on or
off on the receiver.

Limits of patches 7 and 8 (ThunderboltIP has no field for a TSO packet's
segment size, so both ends work from the MTU):

- Both ends of the cable must use the same MTU. The receiver treats only a
  packet larger than its own MTU as a TSO packet, and the sender keeps TSO
  only for the segment size the receiver will assume. With different MTUs
  (1500 on the sender, 65520 on the receiver) a TSO packet arrives as an
  ordinary packet that fits the receiver's MTU, and it still cannot be
  forwarded to a smaller one. This follows from the code; it was not run.
- At a cable MTU near 64 KiB patch 7 does nothing by itself, because no
  packet is larger than the MTU. A receiver that forwards to a smaller MTU
  then depends on patch 8 on the sender: once path MTU discovery has
  lowered the sender's segment size, the sender segments in software.
- Patch 8 costs throughput wherever the segment size is smaller than the
  cable's MTU allows, also when nothing is forwarded: each such packet is
  segmented in software and sent as separate frames. Issue #3 measured a
  direct link at MTU 65520 with a segment size of 1448 at 26.7 Gbit/s
  without patch 8 and 7.3 Gbit/s with it. With MTU 1500 on both ends the
  usual segment size is the full one and nothing changes.
- A sender without patch 8 (an older kernel, another OS) whose segment
  size was lowered by a smaller hop further on still has its TSO packets
  cut at the receiver's MTU, and stays slow.

Results from other hardware, reported in issue #3 (not measured here): an
M5 Max MacBook Pro on a 7.4-based kernel with patch 7 or patch 8, cabled
to an x86 laptop on an unpatched 7.3.9, single TCP stream. With patch 7 on
the Mac, cable MTU 1500, the laptop sending and the Mac forwarding to an
MTU 1500 interface: 3.5 Mbit/s to 38.7 Gbit/s routed over IPv4, 70 Mbit/s
to 37.9 Gbit/s over IPv6, 4.9 Mbit/s to 41.6 Gbit/s bridged; local receive
unchanged. With patch 8 on the Mac, cable MTU 65520, the Mac sending and
the laptop routing to MTU 1500: 41 Mbit/s to 8.8 Gbit/s over IPv4,
35 Mbit/s to 12.2 Gbit/s over IPv6.

Patches 9 and 10 are build-tested on asahi-wip 7.2.11 and, as a module,
against a 7.3.8 kernel that carries patches 1-8. They have not run on
hardware yet.

Since then the whole series runs in a small star network: an M1 Max Mac
Studio bridges its 10 GbE port and all four of its Thunderbolt ports, and
other Macs reach the LAN only through it, over Thunderbolt, with their
Ethernet unplugged. Tested peers: an M1 Mac mini (20 Gb/s x2 link,
~18.5 Gb/s each way to the bridging Mac) and an M1 Ultra Mac Studio
(15.9 / 18.9 Gb/s), whose own bridge carries its virtual machines' traffic
over the Thunderbolt link; the two spokes reach each other through the
bridge at ~13.1 Gb/s. Both survived reboots of either end without manual
steps. On the M1 Mac mini one Type-C port controller occasionally fails to
probe at boot (an i2c timeout); without it the port never links, so a Mac
that depends on the cable should retry the bind. Retransmits measured when
forwarding from a veth into the link turned out to be the veth reordering
locally sent TSO packets (with RPS on the veth: 19.3 Gb/s, none), not the
Thunderbolt path.

## Status and known issues

Tested (Mac Studio M1 Max, port 3, ASM2464PD + Samsung SM961, asahi-wip
7.2.11, 2026-10-20): sequential 1M QD8 reads 3079 MiB/s, 4k random
QD64x4 295k IOPS, crc32c write/verify clean, 10/10 software replugs with the
namespace back in 3.8-3.9 s, 5 min idle without link loss, 1 h filesystem
soak with 4 replugs passed (graphs: [docs/results/soak-20261020](docs/results/soak-20261020)).
The same 1 h soak passed again with the driver built into the packaged
apple-silicon-kernel-plus kernel (7.2.11-900.asahiwip.plus1, graphs:
[docs/results/soak-20261020-kernel-plus](docs/results/soak-20261020-kernel-plus)).
An earlier version of the driver ran a 2 h soak (7 rounds, 3 replugs) and
6.4 h of a 10 h soak before the known issue below ended it.

![Throughput during the 1 h soak](docs/results/soak-20261020/throughput.png)

Drive temperature in these runs (enclosure without its heatsink) sat at the
SM961's 70 °C warning threshold under sustained load, and the drive
throttled; fit the heatsink for sustained transfers. Not tested on the
T600x: ports 0-2 (wired the same way), other enclosures, M1 Pro (t6000),
M1 Ultra (t6002), MacBook Pros.

Also tested on the M1 (2026-11-26): M1 Mac mini (j274), port 1, Fedora
Asahi Remix 44 with its stock kernel 7.3.4-401.asahi (which ships the USB4
series) and m1n1 1.9.9, the driver built out of tree from this repository
without changes, and a Thunderbolt 3 10GbE adapter (Intel JHL7440 with an
Aquantia AQC113 and an xHCI controller behind it). The link trained on the
first attempt ("link up after 0 retrain(s)"), the `atlantic` and `xhci_hcd`
drivers bound, and iperf3 against a 10GbE Mac measured 9.4 Gbit/s in both
directions (one stream and four streams, 10 s each, about 44 GB in total,
one TCP retransmit, no interface errors). It came back by itself after two
reboots. Not tested on the M1: port 0 (its controller and DART probe
cleanly, nothing was plugged in), hot replug, NVMe enclosures, long soaks,
other T8103 boards. The only messages are the bridges' I/O port windows
that cannot be assigned (the controller has no I/O space).

Two things to know when installing the module on Fedora:

- SELinux refuses `insmod` of a module file in a home directory
  (`module_load` denied on `user_home_t`). Install it under
  `/lib/modules`, or label the file `modules_object_t`.
- Packaged with DKMS, the module ends up in the initramfs the next time
  dracut runs, and udev then loads it there by its OF alias. Add it to
  `omit_drivers` in `/etc/dracut.conf.d/` to load it later instead.

Known issues, accepted for release:

- The USB4 link can drop under heavy load within about 20 s of a
  (re)connect: roughly 1 in 6 replug-then-immediate-read cycles. It is the
  USB4 PHY losing the link (ACIO firmware "Gen2/3 link error" bursts), not
  the PCIe side. In-flight I/O fails with EIO and the filesystem must be
  remounted; no corruption has been seen. An established link has run for
  hours under load without a drop.
- After such a drop the PCIe link may not come back before the ASM2464 falls
  back to USB mass storage (about 10 s after the tunnel appears). A port
  power cycle or replug recovers it. Escalating to a port cycle from the
  driver is planned.

Limitations:

- No system suspend: the USB4 series refuses suspend while a device is
  connected.
- All functions behind one port share one DART stream (`iommu-map` with
  mask 0), so they are not isolated from each other.
- No INTx (MSI/MSI-X only); multi-message MSI is not offered.
- Tunnel arrival is polled; a notification from the connection manager
  when it activates the PCIe path would replace that (the ACIO graph port 3
  is the natural place to describe the link).

## Testing

`tools/tb-soak.sh PART HOURS [REPLUG_MIN] [PORT]` makes a scratch btrfs on
PART (**destroying its contents**) and runs rounds of fio (verified random
writes, sequential and random reads) with a verified reference file, a
software replug every REPLUG_MIN minutes followed by a full scrub, and a 5 s
sampler of throughput, temperature and port state. It needs fio, btrfs-progs,
smartmontools, bc, and `tb-port-cycle`/`tipd-4cc` on the PATH for replugs.
`tools/plot-soak.py RUN_DIR` turns a run into SVG/PNG graphs (matplotlib).

## Contributing

Contributions are welcome: bug reports, results from other machines, and pull
requests. Work done with AI coding assistants or agents is welcome too; most
of this repository was written that way. Please review and test what you
submit, say in the pull request what you tested it on, and mention the AI tool
if you used one. Patches in kernel form carry an `Assisted-by:` tag
(`Documentation/process/coding-assistants.rst`) when an AI tool helped.

Asahi Linux does not accept generative-AI material in contributions, because
of its clean-room reverse-engineering requirements
([policy](https://asahilinux.org/llm-policy/)). If you contribute to Asahi,
read that policy before you read the code here.

## Credits

- The Apple USB4/Thunderbolt support this builds on (NHI, ACIO, atcphy USB4
  mode, tipd) is Sven Peter's series in the Asahi Linux kernel tree.
- The port programming follows `pcie-apple.c` (Alyssa Rosenzweig, Marc
  Zyngier and others); see the driver's header.
- m1n1 (Asahi Linux) provides the per-device tunables at boot.
- Jason Yusufov (BL3IP) tested tb-net patches 7 and 8 on an M5 Max against
  an x86 host and found the two faults that patches 9 and 10 fix (issue #3).

## Licence

GPL-2.0-only (`LICENSE`), except the DT binding (GPL-2.0-only OR
BSD-2-Clause) and the DTS files (GPL-2.0+ OR MIT), as marked in each file.
