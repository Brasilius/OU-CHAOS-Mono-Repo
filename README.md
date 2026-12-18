<p align="center">
  <img src="assets/banner.svg" alt="OU × CHAOS — Collaboration Capstone" width="100%" />
</p>

<p align="center">
  <img src="assets/lockup.svg" alt="CHAOS Industries × University of Oklahoma" width="720" />
</p>

<p align="center">
  <img src="https://img.shields.io/github/last-commit/Brasilius/OU-CHAOS-Mono-Repo?color=841617&label=last%20commit&logo=github" alt="last commit" />
  <img src="https://img.shields.io/github/repo-size/Brasilius/OU-CHAOS-Mono-Repo?color=841617&label=repo%20size" alt="repo size" />
  <img src="https://img.shields.io/github/issues/Brasilius/OU-CHAOS-Mono-Repo?color=841617&label=issues" alt="issues" />
  <img src="https://img.shields.io/github/issues-pr/Brasilius/OU-CHAOS-Mono-Repo?color=841617&label=PRs" alt="PRs" />
  <img src="https://img.shields.io/badge/license-MIT-841617?logo=github" alt="license" />
  <img src="https://img.shields.io/badge/made%20with-%E2%9D%A4-841617?logo=ou" alt="made with love" />
</p>

> _"Creating the time to change the outcome."_
>
> A senior capstone collaboration between the **University of Oklahoma** and
> [**CHAOS Industries**](https://www.chaosinc.com) — turning mission
> engineering into defense-grade systems, built by students.

---

## 📑 Table of Contents

- [About](#-about)
- [Repository Structure](#-repository-structure)
- [Getting Started](#-getting-started)
- [Roadmap](#-roadmap)
- [Contributors](#-contributors)
- [Acknowledgments](#-acknowledgments)

---

## 🎯 About

<img src="assets/divider.svg" width="100%" />

<!-- Describe the project mission, scope, and capstone deliverables here. -->

This monorepo hosts the shared codebase for the **OU × CHAOS Industries
collaboration capstone**: a year-long engineering partnership pairing OU
students with CHAOS Industries mentors to deliver real-world defense
technology.

| | |
|---|---|
| **Institution** | University of Oklahoma — Norman, OK |
| **Industry Partner** | [CHAOS Industries](https://www.chaosinc.com) — defense technology |
| **Duration** | 2026 – 2027 academic year |

## 🗂 Repository Structure

<img src="assets/divider.svg" width="100%" />

```
OU-CHAOS-Mono-Repo/
├── aero-sim/                         # Aerodynamic simulations
│   ├── auto-data-upload-aero-sim/    # Rust tool for ingesting & uploading sim data
│   └── *.ork                         # OpenRocket design files
├── assets/                           # Branding, banners & animations
├── CAD/                              # SolidWorks models (Git LFS)
│   └── RA.V1/                        # RA V1 parts & assembly
├── docs/                             # Design spreadsheets (requirements, motor selection)
├── reports/                          # Formal reports (PDR)
├── .gitattributes                    # Git LFS tracking rules
└── README.md
```

## 🚀 Getting Started

<img src="assets/divider.svg" width="100%" />

<!-- Add real setup instructions as the toolchain lands. -->

```bash
# Install Git LFS once per machine (required for SolidWorks & .zip files & .ork)
# https://git-lfs.com
git lfs install

# Clone the monorepo
git clone https://github.com/Brasilius/OU-CHAOS-Mono-Repo.git
cd OU-CHAOS-Mono-Repo

# If you cloned before installing Git LFS, fetch LFS-tracked files:
git lfs pull
```

## 🗺 Roadmap

<img src="assets/divider.svg" width="100%" />

- [x] Stand up the monorepo
- [x] Define project scope with CHAOS mentors
- [ ] First prototype milestone
- [ ] Mid-year demo
- [ ] Capstone showcase 🎓

## 👥 Contributors

<img src="assets/divider.svg" width="100%" />

<!-- Swap this table for an all-contributors widget once the team is set. -->

| Role | Name |
|---|---|
| Faculty Advisor | Dr. Bashetty |
| Industry Mentor (CHAOS) | Niels Leonardo Larsen|
| Student Engineer | Jayla Williams |
| Student Engineer | Jackson O'Neal |
| Student Engineer | Gavin Oberste |
| Student Engineer | Kaitlyn Fisher |
| Student Engineer | Emiliano Barrera |
| Student Engineer | Ismael Rodriguez |

<a href="https://github.com/Brasilius/OU-CHAOS-Mono-Repo/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=Brasilius/OU-CHAOS-Mono-Repo&max=24&columns=12" alt="contributors" />
</a>

## 🙏 Acknowledgments

<img src="assets/divider.svg" width="100%" />

Sincere thanks to the engineers at [CHAOS Industries](https://www.chaosinc.com)
and the faculty and staff of the [University of Oklahoma](https://www.ou.edu)
for making this capstone possible.

---

<p align="center">
  <img src="assets/divider.svg" width="60%" />
</p>

<p align="center">
  <b>BOOMER</b> · <i>sooner</i> 🚀
</p>

<p align="center">
  <a href="https://www.ou.edu"><img src="https://img.shields.io/badge/University%20of%20Oklahoma-841617?style=for-the-badge&logo=wikiquote&logoColor=white" alt="OU" /></a>
  &nbsp;
  <a href="https://www.chaosinc.com"><img src="https://img.shields.io/badge/CHAOS%20Industries-0b0b0d?style=for-the-badge&logo=codeberg&logoColor=white" alt="CHAOS Industries" /></a>
</p>

<p align="center">
  <sub>Capstone • 2025–2026 • Norman, OK</sub>
</p>
