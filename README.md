<div align="center">

# Project Chloris — Autonomous Precision Reforestation UAV System

**High-velocity bio-composite micro-dart aerial seeding platform engineered for steep and inaccessible mountain terrain.**

<p>
  <img src="https://img.shields.io/badge/Status-Active_R%26D_%C2%B7_Architecture_%26_48--Item_BOM_Complete-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
</p>

</div>

---

> **Repository Notice:** This public repository is the official **documentation, release-notes, roadmap, and issue-tracking hub** for `Project-Chloris`. To protect intellectual property, credentials, and production security, the underlying source code is maintained privately in `Project-Chloris-core`.

## Overview

Project Chloris: autonomous precision reforestation UAV system with 10–15 kg payload, bio-composite micro-dart seeding, ROS 2 + PX4/ArduPilot stack. Public docs & R&D milestones.

## Key Capabilities

- **Terrain-Targeted Seeding**: Engineered for steep mountain slopes unreachable by manual planting crews.
- **Heavy-Lift Autonomous Stack**: 10–15 kg target payload airframe integrated with ROS 2 + PX4/ArduPilot and LiDAR terrain awareness.
- **15-Month R&D Roadmap**: Complete 48-item procurement BOM and 8-page system architecture blueprint.

## High-Level Architecture

```mermaid
flowchart LR
  Survey["LiDAR & Slope Terrain Mapping"] --> Plan["Seed-Drop Site Targeting"]
  Plan --> UAV["Heavy-Lift UAV (ROS 2 + PX4/ArduPilot)"]
  UAV --> Dart["Bio-Composite Micro-Dart Deployment"]
```

## Technology Stack

| Component / Technology |
|---|
| `ROS 2` |
| `PX4 / ArduPilot` |
| `LiDAR Terrain Mapping` |
| `10–15 kg Payload Airframe` |
| `Bio-Composite Micro-Darts` |

## Latest Updates

### 48-Item BOM & Architecture Blueprint (2026-09-13)
- Completed 48-item procurement BOM, 8-page architecture blueprint, and 15-month risk-retirement roadmap.

See [CHANGELOG.md](./CHANGELOG.md) for the full milestone history and [Releases](../../releases) for tagged announcements.

## Documentation & Governance

- [Changelog & Release History](./CHANGELOG.md)
- [Security & Vulnerability Disclosure](./SECURITY.md)
- [Contributing & Issue Guidelines](./CONTRIBUTING.md)
- [Open an Issue or Feature Request](../../issues/new/choose)

## Contact

- **Author:** Harsh Pandhe
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)
- **LinkedIn:** [linkedin.com/in/harshpandhe](https://www.linkedin.com/in/harshpandhe/)
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
