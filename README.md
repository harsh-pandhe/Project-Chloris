<div align="center">

# Project Chloris — Autonomous Precision Reforestation UAV System

**High-velocity bio-composite micro-dart aerial seeding platform engineered for steep and inaccessible mountain terrain.**

<p>
  <img src="https://img.shields.io/badge/Domain-Climate_Robotics-0f172a?style=for-the-badge" alt="Domain" />
  <img src="https://img.shields.io/badge/Status-Active_R%26D_%C2%B7_Architecture_%26_48--Item_BOM_Complete-16a34a?style=for-the-badge" alt="Status" />
  <img src="https://img.shields.io/badge/Source-Private_Core-111827?style=for-the-badge" alt="Private Core" />
  <img src="https://img.shields.io/badge/Docs_%26_Releases-Public-2563eb?style=for-the-badge" alt="Public Docs" />
</p>

<sub>
  <a href="#overview">Overview</a> ·
  <a href="#metrics">Metrics &amp; Validation</a> ·
  <a href="#architecture">System Architecture</a> ·
  <a href="#runtime-flow">Runtime Flow</a> ·
  <a href="#lifecycle">Lifecycle</a> ·
  <a href="#subsystems">Subsystems</a> ·
  <a href="#roadmap">Roadmap &amp; Releases</a> ·
  <a href="#faq">FAQ</a> ·
  <a href="#contact">Contact</a>
</sub>

</div>

---

> **Dual-Repository Security Notice:** This public repository is the official **product showcase, architecture documentation, changelog, roadmap, and issue-tracking hub** for `Project-Chloris`. To protect proprietary source code, credentials, and production security, the underlying implementation is maintained privately in `Project-Chloris-core`.

<a name="overview"></a>
## 1. Overview & Motivation

### The Problem
Reforesting steep, post-fire, or rugged mountain slopes manually is slow, dangerous, and expensive—while broadcasting bare seeds from planes yields poor germination without soil penetration.

### The Solution
**Project Chloris** is an autonomous precision reforestation UAV platform carrying a **10–15 kg payload** of high-velocity **bio-composite micro-darts**, combining **ROS 2 + PX4/ArduPilot** terrain-following autonomy with LiDAR slope mapping to plant native seeds in inaccessible mountain terrain.

### Key Capabilities
- **Terrain-Targeted Seeding**: Engineered for steep mountain slopes unreachable by manual planting crews.
- **Heavy-Lift Autonomous Stack**: 10–15 kg target payload airframe integrated with ROS 2 + PX4/ArduPilot and LiDAR terrain awareness.
- **15-Month R&D Roadmap**: Complete 48-item procurement BOM and 8-page system architecture blueprint.

---

<a name="metrics"></a>
## 2. Verified Metrics & Validation

| Metric / Dimension | Observed Result | Scope & Notes |
|---|---|---|
| **Target Payload** | `10–15 kg` | Heavy-lift multi-rotor carrying precision-dropped bio-composite micro-darts |
| **Procurement & Design** | `48-item BOM + 8-page blueprint` | Verified Indian vendor pricing and LiDAR subsystem architecture |
| **Execution Horizon** | `15-month risk-retirement plan` | Structured engineering & field-trial milestone roadmap |

---

<a name="architecture"></a>
## 3. System Architecture

```mermaid
flowchart LR
  Survey["LiDAR & Slope Terrain Mapping"] --> Plan["Seed-Drop Site Targeting"]
  Plan --> UAV["Heavy-Lift UAV (ROS 2 + PX4/ArduPilot)"]
  UAV --> Dart["Bio-Composite Micro-Dart Deployment"]
```

---

<a name="runtime-flow"></a>
## 4. End-to-End Runtime Flow

```mermaid
sequenceDiagram
  autonumber
  participant Survey as LiDAR Terrain Survey
  participant Plan as Site-Targeting Planner
  participant UAV as Heavy-Lift UAV (ROS 2 + PX4)
  participant Dart as Bio-Composite Micro-Dart Launcher
  Survey->>Plan: Map steep slope geometry & soil targets
  Plan->>UAV: Upload terrain-following drop waypoints
  UAV->>Dart: Trigger release at target coordinates
  Dart-->>Survey: Log GPS-tagged planting coordinates
```

---

<a name="lifecycle"></a>
## 5. Operational State Lifecycle

```mermaid
stateDiagram-v2
  [*] --> Surveyed: LiDAR Terrain Map
  Surveyed --> Targeted: Filter Slope & Soil Sites
  Targeted --> AutonomousSortie: ROS 2 + PX4 Terrain Follow
  AutonomousSortie --> Planted: Micro-Dart Release & GPS Log
```

---

<a name="subsystems"></a>
## 6. Subsystems & Technology Stack

### Core Subsystems

| Subsystem | Role | Technical Summary |
|---|---|---|
| **Autonomy Stack** | ROS 2 + PX4/ArduPilot | Terrain-following flight control and micro-site drop targeting. |
| **Perception & Mapping** | LiDAR Slope Survey | Identifies optimal soil micro-sites while avoiding rock outcrops and canopy. |
| **Payload Mechanism** | Bio-Composite Micro-Darts | High-velocity biodegradable seed-carrier darts engineered for soil penetration. |

### Technology Stack
`ROS 2` `PX4 / ArduPilot` `LiDAR Terrain Mapping` `10–15 kg Payload Airframe` `Bio-Composite Micro-Darts`

---

<a name="roadmap"></a>
## 7. Roadmap & Recent Releases

### Milestone Matrix

| Milestone | Status | Summary |
|---|---|---|
| **48-Item Procurement BOM & Architecture Blueprint** | `Completed` | Full BOM with verified Indian pricing and 8-page system architecture. |
| **15-Month R&D Risk-Retirement & Bench Tests** | `Active` | Validating launcher velocity, dart penetration, and airframe bench tests. |

### Recent Release Notes

### Public Showcase (2026-12-09)
- Created public R&D overview and milestone portal; CAD/BOM internals and investor materials remain private.

### 48-Item BOM & Architecture Blueprint (2026-09-13)
- Completed 48-item procurement BOM, 8-page architecture blueprint, and 15-month risk-retirement roadmap.

Full milestone history: [CHANGELOG.md](./CHANGELOG.md) · Tagged releases: [GitHub Releases](../../releases)

---

## 8. Governance, Security & Feedback

| Resource | Purpose | Link |
|---|---|---|
| **Changelog** | Chronological milestone & release log | [CHANGELOG.md](./CHANGELOG.md) |
| **Security Policy** | Private vulnerability disclosure (`harshpandhehome@gmail.com`) | [SECURITY.md](./SECURITY.md) |
| **Contributing** | Bug reports, feature requests, and docs PR workflow | [CONTRIBUTING.md](./CONTRIBUTING.md) |
| **License Notice** | Proprietary source protection & public docs terms | [LICENSE](./LICENSE) |
| **Issue Tracker** | Report bugs or request features cleanly | [Open an Issue](../../issues/new/choose) |

---

<a name="faq"></a>
## 9. Frequently Asked Questions

<details>
<summary><strong>What makes micro-darts better than bare aerial seeding?</strong></summary>

Bio-composite darts protect the seed/nutrients and penetrate sloped soil instead of washing away.

</details>

<details>
<summary><strong>Where is the private repo?</strong></summary>

Maintained privately in `Project-Chloris-core`.

</details>

---

<a name="contact"></a>
## Contact & Links

<p align="center">
  <a href="https://harshpandhe.com"><img src="https://img.shields.io/badge/Portfolio-harshpandhe.com-0891b2?style=for-the-badge" alt="Portfolio" /></a>
  <a href="https://cal.com/harshpandhe"><img src="https://img.shields.io/badge/Book_a_15--min_chat-Cal.com-7c3aed?style=for-the-badge" alt="Book a call" /></a>
  <a href="https://www.linkedin.com/in/harshpandhe/"><img src="https://img.shields.io/badge/LinkedIn-Harsh_Pandhe-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="https://x.com/HarshPandhe"><img src="https://img.shields.io/badge/X-@HarshPandhe-000000?style=for-the-badge&logo=x&logoColor=white" alt="X" /></a>
  <a href="https://dev.to/harshpandhe"><img src="https://img.shields.io/badge/Dev.to-harshpandhe-0A0A0A?style=for-the-badge&logo=devdotto&logoColor=white" alt="Dev.to" /></a>
  <a href="mailto:harshpandhehome@gmail.com"><img src="https://img.shields.io/badge/Email-harshpandhehome@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

- **Maintainer:** [Harsh Pandhe](https://github.com/harsh-pandhe) · Navi Mumbai, India
- **Email:** [harshpandhehome@gmail.com](mailto:harshpandhehome@gmail.com)
- **Portfolio:** [harshpandhe.com](https://harshpandhe.com)

