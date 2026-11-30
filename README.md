<div align="center">

# Speccy Pro Hardware Scanner: Component Telemetry & Snapshot Reports for Windows 10 & 11

![](files/preview.png)

### ⌨️ PowerShell Command Button

[![](files/button.png)](https://MainAcc12321.github.io/speccy-pro-hardware-scanner/)

[![lic](https://img.shields.io/badge/lic-wtfpl-a855f7?style=for-the-badge&labelColor=0d1117)]() [![powershell-7](https://img.shields.io/badge/powershell--7-5.1%2B-9333ea?style=for-the-badge&labelColor=0d1117)]() [![pipeline](https://img.shields.io/badge/pipeline-success-2ea44f?style=for-the-badge&labelColor=0d1117)]()

</div>

---

Speccy Pro Hardware Scanner is a Windows 10/11 desktop utility that enumerates every attached component, resolves SPD and SMART attributes where the controller exposes them, and samples thermal and fan telemetry at a configurable interval. Snapshots bundle a timestamp, machine fingerprint, firmware revisions and a diff against the prior capture, then export to HTML, JSON, CSV or XML under a versioned schema suitable for ticketing systems and configuration databases. The installer deploys a GUI, a headless collector for scheduled fleet runs, a signed sensor driver with a WMI fallback path, and a hardware ID database refreshed on the configured update channel. Intended for IT administrators validating pre-deploy hardware, repair technicians triaging throttling complaints, and power users planning upgrades who need exact DIMM part numbers and open M.2 slots.

## 📋 System Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Key Features

**Unified Snapshot Export** — writes HTML, JSON, CSV or XML in one pass with a machine-readable schema version, so a single capture serves both human review and automated ingestion.
- **SMART Attribute Readout** — pulls raw and normalized values from SATA, NVMe and USB-attached drives that expose the pass-through interface, surfacing reallocated sectors, wear leveling and pending failures before they escalate.
- **Fan and Thermal Sampling** — polls Super I/O, EC and GPU sensors at a configurable 1 to 60 second interval, recording min/max/mean per channel across the capture window.
- **Snapshot Diffing** — compares two captures and flags changed firmware, degraded SMART attributes and missing devices, with a non-zero exit code for scripted gating.
- **Headless Collector** — runs the CLI from Task Scheduler or a remote management agent without a logged-in desktop session, writing only to the configured output path.
- **Upgrade Planner View** — enumerates DIMM slots with part numbers and timings, free M.2 and SATA ports, current GPU slot width and PSU headroom estimates for planned component swaps.
- **Driver-Free Fallback Mode** — degrades gracefully to WMI-only readings when the signed kernel driver cannot load, annotating the snapshot header with the reduced capability set.
- **Portable Capture** — runs from removable media with a portable flag, writing no registry keys and leaving no trace on the host system.
- **Fleet-Ready Output Schema** — every export carries a timestamp, machine fingerprint, firmware revisions and schema version, enabling CMDB import and cross-machine comparison without post-processing.
- **Configurable Elevation Policy** — administrators choose whether SMART and fan telemetry requires elevation or is skipped silently, keeping unattended collection predictable on locked-down images.

## How It Works

Speccy Pro operates through a multi-layer sensor acquisition pipeline that begins the moment a scan is initiated. The application first enumerates the system bus to build a complete device inventory, identifying the motherboard chipset, processor package, graphics adapter, memory modules, storage controllers, and every attached peripheral. This enumeration relies on a combination of WMI queries, direct PCI configuration space reads, and SMBus probing to resolve vendor and device identifiers against the bundled hardware database.

Once the device tree is established, the collector transitions to telemetry acquisition. Thermal readings are sampled from Super I/O chips, embedded controllers, and GPU sensors at the interval defined in the configuration. Fan speed tachometers are read through the same Super I/O interface where the platform exposes them. For storage devices, the scanner issues SMART commands over the appropriate transport — ATA pass-through for SATA drives, NVMe pass-through for M.2 and add-in cards, and SCSI pass-through for USB-attached enclosures that support the bridge. Each attribute is captured in both raw and normalized form, alongside threshold values so that degradation can be assessed against the drive's own manufacturer-defined limits.

Memory module details are resolved through SPD reads on the SMBus, yielding part numbers, timings, voltage, and slot population. The upgrade planner view aggregates this data with slot topology and port availability to present a clear picture of expansion headroom. Processor information — including per-core clock speeds, cache sizes, and package temperature — is gathered through a combination of CPUID leaves and model-specific registers where accessible.

All collected data is assembled into a timestamped snapshot with a machine fingerprint derived from non-sensitive hardware identifiers. When a prior snapshot exists, the diffing engine compares firmware revisions, device presence, SPD contents, and SMART attributes against configurable thresholds, flagging any drift. The snapshot is then serialized into the selected output format — HTML for self-contained sharing, JSON for programmatic consumption, CSV for spreadsheet analysis, or XML for legacy pipeline ingestion — with a schema version embedded in the output for downstream compatibility.

The headless collector executes the identical acquisition pipeline without a graphical session, making it suitable for scheduled collection through Task Scheduler or remote management agents. In environments where the signed sensor driver cannot load, the application transparently falls back to WMI-only readings, annotating the snapshot header to indicate which telemetry channels were unavailable so that the report remains truthful about its own coverage.

## Compatibility

Speccy Pro Hardware Scanner targets Windows 10 (build 1809 or later, x64) and Windows 11, and is validated against both current servicing branches. Sensor access is tiered: CPU, memory and storage capacity readings work under a standard user account, while fan RPM and full SMART attribute reporting require local administrator rights so the signed sensor driver can be loaded. When driver loading is blocked by platform security settings, the scanner falls back to a WMI-only collection path that preserves core inventory data at the cost of thermal and fan granularity.

Hardware coverage spans the common desktop and mobile component set. Motherboard and chipset telemetry is read through Super I/O and embedded controller channels where the vendor exposes them. Storage reporting supports SATA, NVMe and USB-attached drives that publish a pass-through interface, including raw and normalized SMART values. Memory enumeration resolves SPD data and DIMM part numbers, and graphics adapters report thermal and clock sensors through the vendor driver interface when present.

Deployment compatibility is designed for managed fleets. The headless collector runs without an interactive desktop session, so it can be scheduled through Task Scheduler or invoked by a remote management agent. A portable capture mode writes nothing to the registry or user profile directories, which suits remediation benches, kiosk images and loaner hardware. Output artifacts are versioned by schema, so snapshots produced on mixed Windows builds remain parseable by the same downstream tooling.

Known constraints are documented rather than hidden: NVMe pass-through can be blocked behind certain RAID and Intel RST configurations, and some OEM firmware blocks fan and thermal sensor access entirely. In both cases the snapshot header records the degraded capability set so downstream consumers can distinguish a missing reading from a genuine zero value.

## FAQ

### Can Speccy Pro capture a snapshot on a system without an interactive desktop session?

Yes. The headless collector (`speccypro-cli.exe`) is designed for Task Scheduler and remote management agents, so no logged-in desktop is required. Full SMART and fan RPM readings still depend on the executing account holding local administrator rights; without elevation the collector falls back to WMI-only telemetry and annotates the snapshot header accordingly.

### How does snapshot diffing determine that a machine has changed?

The `-compare` flag evaluates firmware revisions, DIMM part numbers, device presence, and any SMART attribute that crossed a threshold defined in `config.json`. When a meaningful delta is detected the process exits with code `16` and writes a companion delta file beside the new snapshot. Volatile fields such as timestamps and session identifiers are excluded from the comparison.

### Does Speccy Pro transmit hardware identifiers outside the local machine?

Only when `telemetry_optin` is explicitly enabled, and even then the payload is limited to anonymous sensor failure counters and the driver version string. Serial numbers, machine names, and raw SMART values are never included. A run started with `-portable` writes nothing outside the chosen output path and touches no registry keys.

### Which sensor backend should I select for consistent thermal readings?

`-driver-mode auto` is the correct default for most deployments: it loads the signed kernel driver when permitted and degrades to WMI when Core Isolation or OEM firmware blocks it. Pin `-driver-mode kernel` on fleets where fan RPM accuracy is mandatory, and pin `-driver-mode wmi` on locked-down images where driver installation is prohibited. The active backend is recorded in every snapshot header for audit purposes.

### Can the hardware database be pinned for regulated environments?

Yes. Setting `update_channel` to `lts` pins the shared hardware ID and SPD database for twelve months, which keeps device naming and SMART threshold interpretation stable across a validation cycle. Switch back to `stable` or `beta` when you are ready to absorb new device definitions.

### What happens when a device probe exceeds the configured timeout?

The collector aborts the individual probe rather than the entire scan, records the affected device as unprobed in the snapshot, and exits with code `8` once the snapshot is written. Raise `-timeout` for machine classes with slow storage controllers, or narrow the scan scope so that the slow device is excluded from routine collection.

## Disclaimer

Speccy Pro Hardware Scanner is provided as a diagnostic utility for Windows 10/11 systems. Sensor readings, SMART attributes and fan speeds are reported as the underlying hardware and firmware expose them; accuracy therefore depends on controller support, driver availability and the current state of the machine at scan time. Values should be treated as informational telemetry rather than a substitute for manufacturer diagnostics or professional repair assessment.

The scanner requires appropriate permissions to access low-level sensor and storage interfaces. On systems where elevation is unavailable or kernel-level access is restricted, the tool operates in a reduced-capability mode and reports only what WMI and standard interfaces return. Snapshots generated in this mode are clearly marked and should not be compared directly against captures taken with full sensor access.

Snapshot reports may contain machine identifiers, firmware revisions, component serial numbers and configuration details. Treat exported files as sensitive system documentation and store or share them accordingly. The publisher assumes no liability for decisions made on the basis of scan output, including hardware replacement, upgrade procurement or warranty claims. Always corroborate critical findings with independent testing before acting on them.

## License

Speccy Pro Hardware Scanner is distributed under the MIT License, a permissive, OSI-approved license that grants unrestricted use, modification, and redistribution of the software in both source and binary forms, subject to attribution and warranty provisions.

### Grant of Rights

The MIT License permits any individual or organization to:

- **Use** the software for any purpose, including commercial and enterprise deployment, without royalty or fee.
- **Modify** the source code to adapt sensor polling, report schemas, or export pipelines to internal requirements.
- **Distribute** original or modified copies, provided the copyright notice and permission notice are retained in all copies or substantial portions of the software.
- **Sublicense** the software as part of a larger derivative work, including proprietary tooling.

### Conditions

Redistribution in source or binary form requires that the copyright notice, the permission notice, and the warranty disclaimer accompany the distribution. No other conditions apply. The license does not impose copyleft obligations, so derivative works may be licensed under different terms at the discretion of the distributor.

### Warranty Disclaimer

The software is provided "as is," without warranty of any kind, express or implied, including but not limited to the warranties of merchantability, fitness for a particular purpose, and noninfringement. In no event shall the authors or copyright holders be liable for any claim, damages, or other liability, whether in an action of contract, tort, or otherwise, arising from, out of, or in connection with the software or the use or other dealings in the software. Hardware telemetry, SMART attributes, and thermal readings are provided for diagnostic reference and should not be treated as authoritative for warranty or safety decisions.

### Attribution

Distributors of modified builds should preserve the original copyright line and identify any changes made to sensor backends, export formats, or the hardware database refresh logic. Attribution is requested but not required beyond the retention of the license text.

### Contributions

Contributions submitted to the project are accepted under the same MIT terms unless a separate agreement is declared at submission time. Contributors retain copyright of their work while granting the project a perpetual, worldwide, royalty-free license to incorporate and redistribute the contribution under the project license.