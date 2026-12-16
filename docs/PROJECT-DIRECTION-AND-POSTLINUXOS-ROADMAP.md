🌈 # RedoxPhone: technical direction, Linux bring-up and PostLinuxOS roadmap

**Project:** https://github.com/danimesq/RedoxPhone  
**Initial hardware target:** Samsung Galaxy S20 FE SM-G780F, Exynos 990 (r8s)  
**Working distribution name:** **PostLinuxOS**  
**Consolidated:** 2026-12-16

> This document records the project's direction and the decisions reached during the December 2026 planning discussion. It is a roadmap and research brief, not a claim that the proposed ports or hardware support are already complete.

🌈 ## 1. Project identity

RedoxPhone aims to bring **RedoxOS to devices that belong to the Android hardware ecosystem, without Android being the operating system underneath**.

The Galaxy S20 FE is the first concrete hardware target. The project is not limited to the S20 FE family forever, but support must always be tracked per exact model and board. Snapdragon and Exynos S20 FE devices are different platforms, not interchangeable variants of one generic target.

### PostLinuxOS

**PostLinuxOS** is the working name chosen for the Redox-based distribution intended for Android-era phones and other mobile devices.

Despite its name, PostLinuxOS is **not a Linux distribution** and is not Android with a different shell. It is the mobile-device distribution/product layer around RedoxOS: native kernel, drivers, userspace, services, device integration and a mobile experience.

The name reflects the project's path through the Linux mobile ecosystem and its ambition to move beyond Linux as the final operating system. It must not imply that PostLinuxOS depends on the Linux kernel or Android framework.

🌈 ## 2. Development priorities and architecture clarification

The development order discussed by the project owner is:

1. **ARMv7 work comes first as a personal development priority.** This is the current priority before moving on to complete the AArch64 work.
2. **AArch64 follows**, with Redox's 64-bit ARM port work and the Galaxy S20 FE target.
3. **The RedoxPhone / PostLinuxOS device port** advances from QEMU and hardware research toward the Exynos 990 phone.

This is a sequencing preference, **not** a statement that the Galaxy S20 FE is ARMv7.

The owner's Galaxy S20 FE target is the **SM-G780F, 4G, Exynos 990, AArch64**. ARMv7 is a separate priority in the broader work. Some concepts, tooling and debugging practices may transfer between architecture projects, but ARMv7 completion is not a technical prerequisite for AArch64 bring-up.

🌈 ## 3. Why use mainline Linux as the hardware laboratory?

The first practical milestone is to get a usable Linux environment running on the phone, then progressively bring up hardware that is missing or incomplete. This creates a working reference for device discovery, register behavior, power sequencing, firmware requirements, interrupts, DMA, storage and display.

Linux is a **hardware-enablement and investigation stage**, not the intended foundation of the final Redox system.

The Linux work should help answer:

- Which hardware blocks are present on this exact board?
- Which peripherals are already supported upstream?
- Which drivers require patches or out-of-tree implementations?
- What firmware is required, where does it come from, and what are its redistribution restrictions?
- What are the real power-on, reset, clock and regulator sequences?
- Which interrupts, MMIO regions, DMA paths and IOMMU mappings are involved?
- What is board-specific, SoC-specific, or common across devices?

Once understood, this information can be documented in hardware-oriented form and used to implement **native Redox drivers**. Linux driver code is a reference, not automatically reusable Redox code. Redox's microkernel, IPC and userspace-driver model require their own implementations and interfaces.

🌈 ## 4. Primary Linux source repositories

These are the two mainline Linux projects discussed as the starting point for comparative analysis.

### 4.1 Exynos 990 — Galaxy S20 FE SM-G780F (r8s)

- Repository: https://github.com/bshbsh404/galaxy-s20fe-mainline-linux
- README: https://github.com/bshbsh404/galaxy-s20fe-mainline-linux/blob/main/README.md
- Status: https://github.com/bshbsh404/galaxy-s20fe-mainline-linux/blob/main/docs/STATUS.md
- Build instructions: https://github.com/bshbsh404/galaxy-s20fe-mainline-linux/blob/main/docs/BUILDING.md
- Flashing instructions: https://github.com/bshbsh404/galaxy-s20fe-mainline-linux/blob/main/docs/FLASHING.md
- Kernel patches: https://github.com/bshbsh404/galaxy-s20fe-mainline-linux/tree/main/kernel/patches
- Device Tree and kernel configuration: https://github.com/bshbsh404/galaxy-s20fe-mainline-linux/tree/main/kernel
- Technical findings: https://github.com/bshbsh404/galaxy-s20fe-mainline-linux/tree/main/docs/findings

The repository describes a standalone Debian ARM64 system on a mainline Linux 6.12 kernel for the Exynos 990 r8s. Its documented work includes a native display path, Mali-G77/Panfrost, UFS, touchscreen, Wi-Fi, USB host and CPU support. Its README marks internal audio, Bluetooth, deep suspend, cellular, cameras and sensors as not yet working in the documented status.

The repository credits the exynos990-mainline project and the S20 Ultra z3s port as important foundations. It documents its boot chain and warns that unofficial bootloader/kernel flashing can brick the device and trigger Samsung's warranty fuse.

### 4.2 Snapdragon 865 — Galaxy S20 FE 5G (r8q)

- Repository: https://github.com/ben443/r8q-linux
- README: https://github.com/ben443/r8q-linux/blob/main/README.md
- Prerequisites: https://github.com/ben443/r8q-linux/blob/main/PREREQUISITES.md
- Installation: https://github.com/ben443/r8q-linux/blob/main/INSTALLATION.md
- Device Trees: https://github.com/ben443/r8q-linux/tree/main/dts
- Patches: https://github.com/ben443/r8q-linux/tree/main/patches
- Root filesystem integration: https://github.com/ben443/r8q-linux/tree/main/rootfs
- Mu-Silicium UEFI: https://github.com/Project-Silicium/Mu-Silicium

The repository describes mainline Linux on the Snapdragon 865 / SM8250 (kona) S20 FE 5G. Its documented boot path uses Mu-Silicium UEFI, and its userspace is Kali Linux ARM64 with systemd. The README documents a working display path, UFS, USB networking, Adreno 650 acceleration through freedreno/Turnip, touchscreen, battery/charging, QCA6390 Wi-Fi and KDE Plasma Mobile, with GNOME also available.

The Snapdragon project is a **reference implementation**, not a drop-in base for the Exynos phone. Its kernel configuration, Device Tree, boot chain, GPU and SoC-specific drivers cannot simply be copied to r8s.

🌈 ## 5. Additional sources worth studying

### Exynos 990 on the Galaxy S20 Ultra (z3s)

- Repository: https://github.com/Bentlybro/z3s-mainline-linux

This is another Exynos 990 mainline Linux port. The S20 FE Exynos repository itself credits this work as an early source of SoC driver-stack and tooling knowledge. It is especially useful for distinguishing Exynos 990-wide discoveries from S20 FE board-specific work.

The S20 Ultra is not the same board: its display, peripherals, power design, storage configuration and Device Tree must not be assumed identical.

### Exynos 990 mainline kernel tree

- https://github.com/exynos990-mainline/linux

This is a key upstream-oriented kernel source referenced by the Exynos S20 FE port. The exact branch and commit used by a given port revision must be recorded before reproducing or comparing patches.

### Redox AArch64 kernel port outline

- https://github.com/redox-os/kernel/blob/master/ARM-AARCH64-PORT-OUTLINE.md

The document describes a proposed core AArch64 port, initially targeting QEMU's virt machine. It discusses the AArch64 entry path, MMU initialization, FDT, GIC, Generic Timer and PL011 UART. It is a planning/porting outline, not evidence that all those items are already implemented in the current Redox kernel.

### Redox bootloader

- https://github.com/redox-os/bootloader

The repository is worth auditing for existing AArch64/UEFI work. Existing AArch64 UEFI support in a bootloader does not by itself solve the Galaxy's vendor boot chain, secure boot constraints, memory handoff or Exynos-specific initialization.

### Other upstream references

- Linux: https://github.com/torvalds/linux
- Mesa: https://gitlab.freedesktop.org/mesa/mesa
- linux-firmware: https://git.kernel.org/pub/scm/linux/kernel/git/firmware/linux-firmware.git
- postmarketOS: https://github.com/postmarketOS
- Project Mu / Mu-Silicium: https://github.com/Project-Silicium/Mu-Silicium

🌈 ## 6. The postmarketOS relationship

The Linux bring-up effort is closely related to the problems addressed by postmarketOS: adapting Linux distributions and mobile userspace to devices originally shipped with Android.

However, the projects discussed here are not automatically postmarketOS ports:

- The Exynos S20 FE project describes a custom Debian ARM64 system.
- The Snapdragon S20 FE project describes Kali Linux ARM64.
- The S20 Ultra Exynos project explicitly says it is not postmarketOS; it uses other device trees and ports as references while integrating its own mainline system.

The useful idea to borrow is the **device-porting discipline and mobile integration model**, not an assumption that a ready-made postmarketOS port exists for either S20 FE variant.

PostLinuxOS is a separate Redox-based destination. Linux distributions can help us understand and validate the hardware before Redox gets its own drivers and userspace.

🌈 ## 7. Snapdragon-to-Exynos comparative research

A dedicated study already exists in this repository:

- [Exynos-to-Snapdragon portability study](exynos-to-snapdragon-portability-study.md)

Its central lesson is that the S20 FE variants share some peripheral families but differ substantially at the SoC and board level. The most promising shared areas identified for detailed comparison include:

- Qualcomm QCA6390 Wi-Fi/Bluetooth family;
- Zinitix ZT7650 touchscreen, where the actual controller variant is confirmed;
- MAX77705 power-management components, subject to silicon revision and board wiring;
- userspace services, distribution integration and diagnostic methodology.

Potentially reusable knowledge is not the same as directly reusable code. For each peripheral, compare exact hardware identity, revision, bus, power sequencing, clocks, reset, IRQ, firmware and Device Tree before proposing a patch.

### Explicitly non-portable without a separate implementation

Do not transplant these as if they were common components:

- Mali-G77/Panfrost/PanVK ↔ Adreno 650/Freedreno/Turnip;
- Exynos DPU/DSIM/display pipeline ↔ Qualcomm display pipeline;
- Exynos ABOX audio/DSP ↔ Qualcomm LPASS/WCD/SoundWire;
- Exynos ACPM and CPU power/idle implementation ↔ Qualcomm power/idle implementation;
- complete r8s Device Tree ↔ complete r8q Device Tree;
- S-Boot/lk3rd/uniLoader boot chain ↔ Mu-Silicium UEFI boot chain.

The Snapdragon source can accelerate understanding of shared peripherals and mobile userspace, but it cannot turn the Exynos into a Snapdragon platform. The correct strategy is to keep the Exynos kernel and board support native, then selectively port verified common driver knowledge or generic Linux components.

🌈 ## 8. Hardware enablement goals on the Exynos S20 FE

The long-term Linux laboratory goal is to move from the current documented bring-up toward a more complete phone. Areas specifically identified for further work include:

- internal audio;
- Bluetooth;
- cameras;
- cellular modem;
- deep suspend and power management;
- remaining sensors and peripheral integration.

These are goals, not promises of easy or immediate completion. Audio, camera and modem work may require substantial reverse engineering, firmware analysis, undocumented protocols, and cooperation with upstream driver maintainers.

### Broader mobile hardware and connectivity goals

The intended PostLinuxOS experience is a genuinely useful phone, not merely a bootable Redox board. The project will work toward native support for the following capabilities, tracking each one against the exact device and hardware revision:

- **Wi-Fi**, including connection management, scanning, authentication and stable data transfer;
- **NFC**, including controller discovery and practical tag/card communication where the hardware and firmware permit it;
- **ambient-light sensor**, with readings exposed to the system so the mobile environment can react to surrounding light;
- **fingerprint sensor**, including secure-enough enrollment and authentication integration appropriate to the device's capabilities;
- **cellular connectivity**, including **3G and 4G/LTE data and voice calls** where supported by the modem, carrier and available firmware;
- **audio/sound**, including speakers, microphones, earpiece, routing, volume controls and call audio paths;
- the remaining sensors and device functions needed for a complete mobile experience.

For cellular support, the project intends to investigate and port or adapt useful components from the Linux ecosystem, explicitly including **ModemManager** and relevant supporting projects and protocol libraries. This is a porting/integration goal, not an assumption that Linux services can run unchanged: dependencies, hardware control, IPC, device discovery and service lifecycle must be adapted to Redox. The same principle applies to other Linux-origin components: reuse protocol knowledge and portable code where licensing and architecture allow, while keeping the resulting system independent of a Linux kernel.

A modem being detected or registered on a network is not sufficient to claim working telephony. Voice calls require a complete path across modem control, call state, audio routing, microphone and speaker, and recovery from disconnects. 3G/4G availability also depends on the modem variant, carrier support and local network availability.

Each subsystem should be tracked independently with evidence: build logs, boot logs, device enumeration, functional tests, stability tests, and known limitations. A feature should not be called working merely because a driver compiles or a device node appears.

🌈 ## 9. Redox bring-up strategy

The Redox work should be prepared as a distinct effort from Linux hardware enablement.

### Stage A — architecture work

After the current ARMv7 priority has been addressed to the owner's satisfaction, proceed with AArch64 Redox work. The ARMv7-first order is a project priority, not a requirement imposed by the S20 FE architecture.

Use QEMU virt as the initial AArch64 bring-up target, following and critically checking the Redox kernel port outline. Work toward a serial, non-graphical multi-user shell before attempting a phone-specific graphical environment.

Likely areas to investigate include:

- AArch64 entry and exception levels;
- early assembly and MMU setup;
- page tables and memory map;
- FDT parsing;
- GIC interrupt controller;
- Generic Timer;
- serial console;
- scheduler and SMP;
- userspace startup and filesystem integration.

The exact implementation status must be checked against the current Redox source before work begins.

### Stage B — platform-independent hardware notes

While Linux is running on the phone, preserve hardware findings in a form that can later be consumed by Redox:

- MMIO regions and register descriptions;
- physical memory map and reserved regions;
- interrupt lines and controller routing;
- clocks, regulators and reset signals;
- DMA/IOMMU behavior and cache coherency;
- power sequencing;
- bus topology;
- firmware names, formats, origins and licensing constraints;
- device protocol traces and test procedures.

Keep these notes separate from Linux-specific implementation details.

### Stage C — Exynos 990 silicon bring-up

After the QEMU core is sufficiently functional, investigate the Exynos boot chain and handoff into Redox. The Linux boot path is a source of evidence, but it is not automatically a suitable Redox bootloader.

Bring up the minimum system first: CPU execution, memory, MMU, interrupt controller, timer and serial console. Then proceed to storage, display, input, networking and other devices.

### Stage D — native Redox drivers and mobile environment

Implement drivers and services according to Redox's own architecture. Do not make PostLinuxOS a wrapper around a Linux kernel or require Linux drivers to remain underneath it.

A first serial shell is a meaningful milestone. A graphical desktop, audio, cameras, Bluetooth and cellular service are later milestones and should not block initial kernel bring-up.

🌈 ## 10. Suggested project workstreams

| Workstream | Purpose | Dependency |
|---|---|---|
| ARMv7 priority | Finish the owner's current ARMv7 work first | Current priority |
| AArch64 Redox core | QEMU-based kernel architecture bring-up | Scheduled after ARMv7 priority |
| Exynos Linux laboratory | Reproduce and extend mainline Linux on SM-G780F | Hardware access and safe flashing |
| Snapdragon/Exynos study | Compare source trees and identify genuinely shared components | Repository snapshots and source audit |
| PostLinuxOS product layer | Define Redox-based mobile distribution, services and UI | Redox core and device support |
| Mobile hardware and telephony | Bring up Wi-Fi, NFC, ambient light, fingerprint, audio and 3G/4G voice/data | Per-device hardware research, firmware and Redox service integration |
| Device-port repositories | Start the S20 FE Exynos port in RedoxPhone, then extract it and add later devices as submodules | A complete, independently maintainable first device port |
| Redox Exynos platform | Bring native Redox up on the S20 FE | AArch64 core plus hardware notes |

These workstreams can share documentation and research. They should not be collapsed into one giant port or allowed to obscure which operating system and architecture each result belongs to.

🌈 ## 10.1 Device-port repository lifecycle

The first Galaxy S20 FE Exynos port will initially live **inside the RedoxPhone repository**. Keeping the first device integration close to the main project makes early development, shared research, bring-up and rapid iteration easier while the product and device-port boundaries are still being established.

Once the **S20 FE Exynos device port is complete and sufficiently self-contained**, it is intended to move into its own external repository. At that point, the PostLinuxOS repository will consume it as a **Git submodule**, pinned to a specific revision. The main PostLinuxOS repository will hold the distribution-level integration and the references to supported device ports, rather than absorbing every device's board-specific implementation.

The same model is intended for subsequent phones. Each device gets its own independently maintained port repository and can be included by PostLinuxOS as a submodule. The planned device family is deliberately open-ended and may include, among others:

- Samsung Galaxy S20 FE Exynos (the initial port, extracted after completion);
- Samsung Galaxy S20 FE Snapdragon;
- Google Pixel devices, with each exact model treated as a distinct target;
- Sony Xperia devices, likewise tracked per exact model;
- Alcatel Pixi 3 4.5;
- other Android-era phones as their hardware, documentation and maintainability make them viable targets.

A device name or product family is not a compatibility guarantee. Each port must identify its exact model, SoC, board revision, boot chain, firmware requirements, peripherals and supported capabilities. For example, the S20 FE Exynos and Snapdragon ports remain separate device targets even though they share a commercial product name.

The intended repository relationship is:

- **PostLinuxOS:** distribution/product integration, common mobile experience, shared configuration, release coordination and the manifest or submodule references for supported devices;
- **individual device-port repositories:** board-specific boot integration, Device Trees or equivalent hardware descriptions, firmware manifests, hardware-specific drivers/configuration, test procedures and device documentation;
- **Redox upstream and shared Redox components:** reusable operating-system functionality that should not be duplicated in every phone port.

The extraction is a planned lifecycle transition, not a reason to split the first port prematurely. Preserve history and attribution when moving the S20 FE Exynos work. Pin submodule revisions for reproducible builds, document how to initialize/update them, and keep device-specific changes out of the shared distribution layer unless they are genuinely generic.

🌈 ## 10.2 Paired device coverage with Floflis / FLOSP Flandromeda

PostLinuxOS and **Floflis / FLOSP Flandromeda** are intended to evolve as paired mobile-platform efforts, with the goal of growing their supported-device counts together and maintaining a comparable device-coverage pace.

The intention is not simply to support a large number of phones in one project while the other falls behind. Each device brought into the supported portfolio should be considered across both efforts, with corresponding device support planned and advanced in tandem. The long-term target is **device-count parity** between PostLinuxOS and Floflis / FLOSP Flandromeda, with both projects expanding their catalogs at a similar pace.

This coordination does not mean the two projects share one operating-system implementation or that a device port can be copied unchanged between them. Their kernels, system architectures, drivers, hardware abstractions and integration layers remain distinct. The projects can share device research, hardware inventories, protocol findings, test knowledge and automation where appropriate, while implementing each device according to its own architecture.

For Floflis / FLOSP Flandromeda, this direction is consistent with the **one core, multiple devices** model: keep Flandromeda Core hardware-independent and handle each phone through its own device-specific integration. The S20 FE Exynos is an initial reference target, not a mold that every later device must follow. PostLinuxOS follows its own Redox-based architecture and the device-port lifecycle described above.

The intended development model is **LLM-led**. Large language models should lead and accelerate much of the cross-project engineering workflow: repository and hardware research, source comparison, port planning, code adaptation, driver and service development, test generation, debugging, documentation and coordination between device ports. This is a deliberate productivity strategy for pursuing broad device coverage across both ecosystems.

LLM-led development does not lower the acceptance bar. Generated or adapted code must still be reviewed, built, tested and validated against real device behavior. Each project should maintain an explicit device-support matrix with per-model status and evidence, so that paired progress is measurable and claims of support reflect working capabilities rather than code-generation volume.

🌈 ## 11. Safety, reproducibility and research rules

1. **Identify the exact model first.** r8s and r8q are different hardware targets. Never flash an image just because it says Galaxy S20 FE.
2. **Preserve a recovery route.** Before bootloader, partition or kernel experiments, understand Download Mode, recovery, firmware restoration and the consequences of unlocking.
3. **Expect data loss and warranty consequences.** The Linux project documentation warns that unofficial bootloader/kernel work can wipe data, brick the device and trigger Samsung's warranty fuse.
4. **Do not distribute proprietary firmware or personal device data.** Follow each source project's extraction guidance and preserve firmware licensing restrictions.
5. **Pin sources.** Record repository URL, branch, commit SHA, kernel version, Mesa version and patch series for every experiment.
6. **Do not equate compilation with functionality.** Require runtime evidence and repeatable tests.
7. **Preserve attribution and licenses.** Review the license of every source file, patch and firmware component before copying or adapting it.
8. **Keep hypotheses labeled.** Shared chip names or similar Device Tree nodes are clues, not proof of identical board wiring or protocol behavior.
9. **Separate Linux knowledge from Redox implementation.** Hardware facts may transfer; Linux driver code and Linux-specific APIs do not become Redox drivers automatically.

🌈 ## 12. Immediate next research tasks

1. Freeze the exact commits of the Exynos r8s, Snapdragon r8q, S20 Ultra z3s, Exynos mainline and Redox repositories.
2. Build a file-level inventory of the two S20 FE projects: patches, DTS files, kernel configs, firmware requirements, boot artifacts, initramfs and rootfs services.
3. Reproduce or independently verify the documented Exynos Linux baseline before attempting changes.
4. Compare the QCA6390, ZT7650 and MAX77705 implementations, checking exact hardware revisions and board-level wiring.
5. Separate generic userspace integration from SoC-specific kernel work.
6. Create a hardware notebook for facts that will be useful to native Redox drivers.
7. Audit the current Redox AArch64 implementation and the bootloader's real target support before committing to an implementation plan.
8. Keep ARMv7 as the current personal priority; prepare research notes without silently changing that order.

🌈 ## 13.1 Product-identity transition: RedoxPhone → PostLinuxOS

The project has an explicit identity-change milestone tied to a visible mobile-graphics capability, not merely to a calendar date or a repository rename.

**When multi-touch is working graphically in Orbital and the interface adapts the size of its elements for mobile use, the project will transition from the name RedoxPhone to PostLinuxOS and adopt a new logo.**

This milestone requires both parts:

1. **Graphical multi-touch in Orbital:** touch input must reach the graphical environment and support genuine multi-touch interaction, rather than only being detected by a low-level driver or represented as a single mouse pointer.
2. **Mobile-adaptive interface sizing:** graphical elements must adapt their dimensions and interaction targets for a phone-sized display and touch use.

Only when both capabilities have been achieved does the planned identity transition trigger. A touchscreen driver compiling, input events appearing in logs, single-touch support, or a desktop interface merely running on the phone does not satisfy the milestone by itself.

At that point, the project identity changes as a coordinated product transition:

- project/product name: **RedoxPhone → PostLinuxOS**;
- logo: replace the RedoxPhone logo with the new PostLinuxOS identity;
- documentation and user-facing references: update the project name and visual identity consistently;
- historical references: retain RedoxPhone when describing the project's earlier phase, repository history, or the milestone that led to the transition.

This is a planned future milestone. Until its acceptance criteria are met, **RedoxPhone remains the current project identity**, while PostLinuxOS remains the intended distribution/product name and future identity.

🌈 ## 14. Intended long-term direction

The intended progression is:

**Mainline Linux hardware research on Exynos → a more complete mobile Linux reference environment → native Redox bring-up → a complete S20 FE Exynos port developed inside RedoxPhone → extraction into its own device repository → PostLinuxOS integrating it as a pinned submodule → additional independently maintained device ports.**

The Snapdragon S20 FE project is a valuable comparative source. It is not the target hardware for the owner's first phone, and its code is not assumed to be directly portable to Exynos.

The Linux stage should make the hardware less mysterious. The Redox stage should turn that knowledge into an independent operating system. PostLinuxOS is the name for the mobile Redox distribution that eventually brings those pieces together. Its ambition includes the everyday capabilities expected of a phone: wireless networking, NFC, useful sensors, fingerprint authentication, sound and cellular connectivity with voice calls, not just a graphical interface on a touchscreen.

---

**Status note:** This roadmap consolidates planning and public repository documentation reviewed on 2026-12-16. Upstream projects evolve; re-check their current branches, commits, status files and licensing before implementation. No claim is made here that the proposed Exynos audio, Bluetooth, camera, modem or Redox drivers are complete.
