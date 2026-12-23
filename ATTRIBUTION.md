# Attribution: Open Resources Used

This repository documents a dataset-milking workflow. This file lists the open resources used during dataset
collection (sandbox targets, tooling), with source URLs, licenses, and use. License information is as declared
by the upstream projects/dataset cards (checked December 2026). Where a license is unclear or non-commercial,
it is flagged and the usage scope is noted.

If you reuse or redistribute derived artifacts, preserve this attribution and the original license notices of
the sources below.

---

## 1. Target web applications (self-hosted sandboxes)

All eleven applications are deployed unmodified (config/seeds only) as isolated lab copies with fictional
hostnames. Full source checkouts were kept outside the agent containers and never shown to the engineer or
client agents.

| App | Upstream repository | License | Copyright notice |
|---|---|---|---|
| 4gaBoards | https://github.com/RARgames/4gaBoards | MIT | Copyright (c) 2023-* RARgames |
| Bitcart | https://github.com/bitcart/bitcart | MIT | Copyright (c) 2019 MrNaif2018 |
| Bitcart Docker (deployment helper) | https://github.com/bitcart/bitcart-docker | MIT | Bitcart project |
| Certmate | https://github.com/fabriziosalmi/certmate | MIT | Copyright (c) 2025 Fabrizio Salmi |
| ChurchCRM | https://github.com/ChurchCRM/CRM | MIT | Copyright (c) 2023 ChurchCRM |
| Drive (Suite Numérique) | https://github.com/suitenumerique/drive | MIT | Copyright (c) 2025 Direction Interministérielle du Numérique (Gouvernement Français) |
| Erugo | https://github.com/ErugoOSS/Erugo | MIT | Copyright (c) 2025 Dean Ward |
| NextCRM | https://github.com/pdovhomilja/nextcrm-app | MIT | Copyright (c) 2023 Pavel Dovhomilja |
| NORA | https://github.com/getnora-io/nora | MIT | Copyright (c) 2026 The NORA Authors |
| Password Manager (passmgr) | https://github.com/eusonlito/Password-Manager | MIT | Copyright (c) 2022 Lito |
| Transmute | https://github.com/transmute-app/transmute | MIT | Copyright (c) 2026 Chase Roohms |
| Zealot | https://github.com/tryzealot/zealot | MIT | Copyright (c) 2016-present icyleaf |

Full MIT license texts are retained in each upstream repository and in the lab source checkouts.

---

## 2. Software and infrastructure used for collection

| Software / service | Source | License / terms | Use |
|---|---|---|---|
| OpenCode | https://github.com/anomalyco/opencode (formerly sst/opencode) | MIT | Harness for the client and engineer agents; 7 tool schemas (`edit`, `glob`, `grep`, `read`, `shell`, `webfetch`, `write`) |
| Docker Engine / Compose | https://github.com/moby/moby · https://github.com/docker/compose | Apache-2.0 | Isolated sandbox containers for sites and agents |
| Playwright / Chromium | https://github.com/microsoft/playwright | Apache-2.0 | Optional client-side page checks inside the client sandbox |
| Hosted LLM API | Hosted API under the provider's terms | Non-open service | Client/engineer session generation, builders/reviewers, judges, and rewrite/audit calls |
| Python / standard tooling | https://www.python.org | PSF-2.0 | Collection scripts, file/manifest handling, validation |

---

## 3. Project outputs

| Output | Location | License |
|---|---|---|
| 1214 Security Testing dataset (212 agentic penetration-testing sessions) | https://huggingface.co/misalya/1214-security-testing | Apache-2.0 (with attribution to the 11 MIT target applications) |
| This documentation repository (workflow + methodology + attribution) | https://github.com/misaalya/factory | Documentation; reuse with attribution |

---

## 4. Citation and contact

If you reference this work, cite the repository `misaalya/factory` and the dataset
`misalya/1214-security-testing`. For upstream components, cite the original projects linked above. License
terms of the upstream sources remain in effect for their respective materials.
