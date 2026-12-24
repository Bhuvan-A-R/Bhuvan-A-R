<!-- Profile README for github.com/Bhuvan-A-R -->

<div align="center">

<img src="assets/signal-header.svg" width="100%" alt="Bhuvan A R: AI and ML engineering, full-stack development" />

<br />

[![Portfolio](https://img.shields.io/badge/Portfolio-081226?style=for-the-badge&logo=vercel&logoColor=22D3EE)](https://bhuvanar.vercel.app/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-4C1D95?style=for-the-badge)](https://www.linkedin.com/in/bhuvan-a-r/)
[![Email](https://img.shields.io/badge/Email-0E7490?style=for-the-badge&logo=gmail&logoColor=white)](mailto:bhuvan.ar0101@gmail.com)
[![Medium](https://img.shields.io/badge/Medium-1E293B?style=for-the-badge&logo=medium&logoColor=white)](https://medium.com/@bhuvanamaravathi)

<sub><a href="#-shipped-for-real-users">Platforms</a> · <a href="#-research-bench">Research</a> · <a href="#-more-builds">Builds</a> · <a href="#-toolbox">Toolbox</a> · <a href="#-beyond-code">Leadership</a> · <a href="#-github-pulse">Activity</a></sub>

</div>

## 👋 Hello

I study **Artificial Intelligence and Machine Learning** at Global Academy of Technology, Bengaluru, and I graduate in **2027** with a current CGPA of **8.99 / 10**. My work sits where web engineering meets applied ML: portals that thousands of people can sign up through, and models that try to read imagined speech from EEG.

> 🎯 **Open to SDE-1 roles.**

<img src="assets/pulse-divider.svg" width="100%" alt="" />

## 🚀 Shipped for real users

Our team of three built two registration platforms for the Interact 2026 fest.

<table>
<tr>
<td width="50%" valign="top">

### 🏛️ Interact 2026
**National inter-college portal**, built for 5,000+ external participants.

- Verification of participant documents
- Payment tracking

[![Live](https://img.shields.io/badge/Visit-gatinteract.com-22D3EE?style=flat-square&labelColor=081226)](https://gatinteract.com)
[![Code](https://img.shields.io/badge/Source-repository-8B5CF6?style=flat-square&labelColor=081226)](https://github.com/Bhuvan-A-R/inter-college-final-interact-2026)

</td>
<td width="50%" valign="top">

### ⚡ PRAGNYA
**Inter-department portal** serving 1,000+ students.

- 64+ events across 10 domains
- Real-time leaderboards

[![Live](https://img.shields.io/badge/Visit-interdepartment-22D3EE?style=flat-square&labelColor=081226)](https://interdepartment.gatinteract.com)
[![Code](https://img.shields.io/badge/Source-repository-8B5CF6?style=flat-square&labelColor=081226)](https://github.com/Bhuvan-A-R/inter-department-interact-2026)

</td>
</tr>
</table>

**Under the hood:** `Next.js` `TypeScript` `PostgreSQL` `Redis`. Sign-in uses JWT and OTP, automated workflows lighten the coordinators' load, and tuned backend pipelines with Redis caching handled simultaneous registrations across 100+ events without downtime.

<img src="assets/pulse-divider.svg" width="100%" alt="" />

## 🧠 Research bench

### 🔐 Secure EEG speech-imagery BCI · 2026–27

An offline decoder that tells imagined **bilabial** sounds from **non-bilabial** ones, then returns text and synthesised speech. Built by a team of three on 64-channel, 256 Hz recordings from 15 subjects in the open *Thinking Out Loud* dataset.

| Measure | Result |
|:--|:--|
| Balanced accuracy | **61.6%**, up from a 50.2% chance-level starting point |
| Significance | p < 0.0001 (1,000-shuffle permutation test) |
| Individual subjects | 6 of 15 significant; best 70.0% |
| EEG biometric check | 97.6% verification accuracy, 1.85% EER |
| CPU footprint | 9.71 ms per trial, 472 KB |

<img src="assets/eeg-pipeline.svg" width="100%" alt="Artefact rejection, common average reference, 5-band filtering, OAS-regularised CSP, LinearSVC" />

<details>
<summary><b>Ablation, security and interface</b></summary>
<br />

A five-stage ablation study identified which steps improved accuracy. Data is protected with AES-256-GCM.

A Streamlit dashboard replays 8-channel EEG, shows a confidence gauge that rejects predictions below 0.50, and speaks results offline.

`Python` `MNE-Python` `scikit-learn` `Streamlit`
</details>

### 🎧 Neuro-Secure Hearable · IEEE CS Bangalore Chapter

As a **research intern** (IAMPro’26, April–September 2026) in a team of four, I built **NeuroSecureNet**, a CNN + Transformer hybrid designed to decode the imagined words *Yes, No, Help* and *Stop* from six EEG channels near the ear, with transfer learning from the Kara One and IIT Roorkee datasets.

- **Privacy:** under differential privacy (DP-SGD), model-inversion reconstruction error rose by about 95%.
- **Size and speed:** INT8 quantisation shrank the model 65.8% (330.9 KB → 113.3 KB) and cut computation by 75%, in simulated ARM Cortex-M7 and ESP32-S3 deployment within a 50 ms budget.
- **Accuracy:** on an 8-class, 10,799-trial benchmark, the baseline sat near chance (~12%); calibration with 50 samples per class raised it to 30.7%.

<img src="assets/pulse-divider.svg" width="100%" alt="" />

## 🛠 More builds

### 🚗 GPS-enhanced V2V communication · 2025–26

Two Raspberry Pi 5 vehicle nodes with NEO-6M receivers share position directly, with no server. Built by a team of two.

<img src="assets/v2v-link.svg" width="100%" alt="Two vehicle nodes exchange 5-field JSON over UDP with no server; GPS at 1 Hz, NMEA parsing, Haversine distance and bearing, colour-coded alerts" />

A Flask and OpenStreetMap dashboard displays the nodes, validated through a two-way test. In simulation, a PID car-following controller closed a 10 m gap to 5 m (±0.2 m), settling in 68.6 s with 0.0 m steady-state error.

### 📚 [PlaceIQ](https://github.com/Bhuvan-A-R/PlaceIQ): campus placement assistant

**PlaceBot** is a retrieval-augmented Streamlit app that answers placement questions with citations. It pairs BM25 with vector search, checks eligibility using deterministic Python rules, compares companies and includes an evaluation dashboard. *Its sample data is entirely synthetic.*

### 📱 Android helpers

| App | What it does |
|:--|:--|
| [**GAT Auto Login**](https://github.com/Bhuvan-A-R/gat-auto-login) | Signs in to college portals and can alert you to results, marks and attendance |
| [**VTU InternYet Helper**](https://github.com/Bhuvan-A-R/vtu-internyet-helper) | Auto sign-in and Excel export of stipend internship listings |

<img src="assets/pulse-divider.svg" width="100%" alt="" />

## 🧰 Toolbox

| Layer | Technologies |
|:--|:--|
| **Languages** | ![Python](https://img.shields.io/badge/Python-081226?style=flat-square&logo=python&logoColor=22D3EE) ![Java](https://img.shields.io/badge/Java-081226?style=flat-square) ![C](https://img.shields.io/badge/C-081226?style=flat-square&logo=c&logoColor=22D3EE) ![C++](https://img.shields.io/badge/C++-081226?style=flat-square&logo=cplusplus&logoColor=22D3EE) ![TypeScript](https://img.shields.io/badge/TypeScript-081226?style=flat-square&logo=typescript&logoColor=22D3EE) ![JavaScript](https://img.shields.io/badge/JavaScript-081226?style=flat-square&logo=javascript&logoColor=22D3EE) |
| **Web and backend** | `React` `Next.js` `Node.js` `Express` `Flask` `Tailwind CSS` `REST APIs` `JWT` `Socket.IO` |
| **Data** | `PostgreSQL` `MongoDB` `Redis` `Prisma` |
| **ML and signals** | `PyTorch` `scikit-learn` `MNE-Python` `SciPy` `Transformers` `CNNs` `DP-SGD` `INT8 quantisation` |
| **Embedded and security** | `Raspberry Pi` `GPS NEO-6M` `UDP sockets` `AES-256-GCM` |
| **Dashboards** | `Streamlit` `Plotly` |

<img src="assets/pulse-divider.svg" width="100%" alt="" />

## 🌟 Beyond code

- **Chair**, IEEE Computer Society Student Chapter, GAT (2026–present), leading five office bearers
- **Convenor**, GAT Student Council Campus Ambassador Program (October 2025–present), a 30-member council
- **Technical Convenor**, Interact 2026, and **Registration Co-Convenor**, Interact VTU Youth Festival 2025
- **Co-Convenor**, Code Breaker Challenge 2.0, a national 24-hour hackathon with a ₹60,000 prize pool
- **Member**, NTT Data Centre of Excellence in Full Stack Computing, and **volunteer**, TCS TechBytes Finals (May 2026)

### 🎓 Certifications

| NPTEL Elite course | Institute | Score | Term |
|:--|:--|:--|:--|
| Cyber Security and Privacy | IIT Madras | 70% | Jul–Oct 2026 |
| Blockchain and its Applications | IIT Kharagpur | 67% (top 5% nationally) | Jan–Apr 2026 |

<img src="assets/pulse-divider.svg" width="100%" alt="" />

## 📈 GitHub pulse

<div align="center">

<img height="170" src="https://github-readme-stats.vercel.app/api?username=Bhuvan-A-R&show_icons=true&hide_border=true&bg_color=081226&title_color=22D3EE&text_color=CBD5E1&icon_color=8B5CF6" alt="GitHub statistics for Bhuvan-A-R" />
<img height="170" src="https://streak-stats.demolab.com?user=Bhuvan-A-R&hide_border=true&background=081226&ring=8B5CF6&fire=22D3EE&currStreakLabel=22D3EE&sideLabels=CBD5E1&currStreakNum=F8FAFC&sideNums=F8FAFC&dates=94A3B8" alt="GitHub contribution streak for Bhuvan-A-R" />

<br /><br />

<img width="95%" src="https://ghchart.rshah.org/2EA44F/Bhuvan-A-R" alt="GitHub contribution calendar for Bhuvan-A-R" />

<br /><br />

[![GitHub Roast](https://ghfind.com/api/card/bhuvan-a-r?theme=dark&qr=1)](https://ghfind.com/u/bhuvan-a-r?ref=badge)

<br />

**Building something in AI, the web or connected devices?** [Let’s talk.](mailto:bhuvan.ar0101@gmail.com)

</div>
