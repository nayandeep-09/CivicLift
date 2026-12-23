# CivicLift
A unified UN SDG 1 (No Poverty) web platform connecting underserved communities with real-time food rescue, verified night shelters, plain-language government schemes, and direct SHG livelihoods.
<div align="center">

<!-- Animated Waving Header -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0f766e,50:14b8a6,100:0ea5e9&height=220&section=header&text=CivicLift&fontSize=75&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Relief%20%E2%80%A2%20Stability%20%E2%80%A2%20Self-Reliance&descAlignY=62&descSize=22" width="100%" />

<!-- Animated Typing Subtitle -->
<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&duration=3000&pause=1000&color=0F766E&center=true&vCenter=true&width=720&lines=Aligned+with+UN+SDG+1+%E2%80%94+No+Poverty;Real-Time+Food+Rescue+%26+Verified+Night+Shelters;Plain-Language+Government+Schemes+%26+Checklists;Direct+B2B+Livelihoods+for+Self-Help+Groups+(SHGs)" alt="Typing SVG" />
</a>

<br />

<!-- Badges -->
![UN SDG 1](https://img.shields.io/badge/UN%20SDG%201-No%20Poverty-E5243B?style=for-the-badge&logo=unitednations&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white)

</div>

---

## 🌟 About CivicLift

**CivicLift** is a unified, role-based civic web platform built to advance **UN Sustainable Development Goal 1 (No Poverty)**. Instead of forcing underserved citizens to navigate disconnected portals, CivicLift brings four essential last-mile services into one continuous journey:

```text
  [1. Immediate Relief]  ───▶  [2. Stability]          ───▶  [3. Self-Reliance]
  Food Rescue & Shelters       Government Schemes            SHG Livelihoods
  (Solves tonight)             (Solves this month)           (Solves the long term)
```

---

## 🚀 Core Modules

| Module | What It Solves | Key Highlights |
| :--- | :--- | :--- |
| **📄 1. Government Schemes** | Welfare awareness & paperwork rejections | 5–6 quick questions, auditable **Rule-Based Engine** + **Scikit-Learn** relevance ranking, plain-language cards, and printable **Document Checklists**. |
| **🤝 2. SHG Livelihoods** | Middleman cuts & underpricing | Verified local SHG profiles, direct **Bulk / Event Inquiry Board** (colleges, hostels, offices, caterers), built-in **Margin Calculator**, and order tracker. |
| **🍲 3. Excess Food Rescue** | Food waste vs. immediate hunger | Verified donors post food type, portions, and serving slots on a **Live Public Map**. Walk-ins require **no login**; listings **auto-expire** at zero for food safety. |
| **🏠 4. Verified Shelters** | Outdated night shelter info | Interactive **Leaflet.js + OpenStreetMap** locator with filters (*Open Now*, *Women Only*, *Family*, *Beds Free*, *Under 2 km*), `"Last Updated"` stamps, and one-tap **Call & Directions**. |

---

## 🔐 Role-Based Access Control (RBAC)

Every public listing on CivicLift is gated by Admin verification to ensure safety and trust:

* **👤 Citizen / Beneficiary:** Search schemes, print document checklists, and locate live food drops or shelters (no login needed for urgent food/shelter maps).
* **🍱 Food Donor:** Register, get verified, and post surplus meals with fixed serving windows.
* **🧵 SHG Collective:** Manage verified profile, list products & monthly capacity, and quote bulk inquiries using the margin calculator.
* **🏢 NGO Partner:** Claim surplus food for distribution and update live shelter bed counts.
* **🛡️ Admin:** Verify donors, SHGs, and shelters; enforce food-safety expiry caps; and monitor impact via **Recharts** analytics.

---

## 🏗️ System Architecture

```mermaid
graph TD
    A[Presentation Layer: React + Tailwind CSS + Leaflet.js + Recharts] -->|REST APIs / JWT| B[Application Layer: FastAPI + RBAC Middleware]
    B --> C[Scheme Rule Engine + Scikit-Learn Ranker]
    B --> D[Food Auto-Expiry Background Job]
    B --> E[Pandas & NumPy Impact Analytics]
    C & D & E -->|SQL / ORM| F[(Data Layer: MySQL - 6 Tables)]
```

---

## 🛠️ Tech Stack

<div align="center">

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React.js, Tailwind CSS, Leaflet.js (OpenStreetMap), Recharts |
| **Backend** | Python, FastAPI, RBAC Middleware, Background Job Scheduler |
| **AI / ML & Analytics** | Scikit-Learn, Pandas, NumPy |
| **Database** | MySQL (`users`, `schemes`, `food_listings`, `shelters`, `shg_profiles`, `inquiries`) |

</div>

---

## ⚙️ Quick Start (Local Setup)

### 1. Clone the Repository
```bash
git clone [https://github.com/your-username/civic-lift.git](https://github.com/your-username/civic-lift.git)
cd civic-lift
```

### 2. Backend Setup (FastAPI)
```bash
cd backend
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload
```

### 3. Frontend Setup (React)
```bash
cd frontend
npm install
npm run dev
```

---

## 🔮 Future Scope

* **Live Municipal & Government APIs:** Integrate official shelter directories and real-time government scheme feeds to scale across multiple cities.
* **Multilingual & Voice Support:** Add Hindi/regional language toggles and text-to-speech for low-literacy users.

---

## 👥 Project Team

**Acropolis Institute of Technology & Research, Indore** — *MCA III Semester (2025–2027)*  
**Project Guide:** Dr. Shailesh Gondal

| Member | Enrollment No. | Focus Area |
| :--- | :--- | :--- |
| **Harshit Singh Arya** | `0827CA251018` | Backend Architecture, FastAPI, Rule Engine & MySQL |
| **Nayandeep Chouhan** | `0827CA251029` | Frontend UI/UX, Leaflet Maps, AI/ML Analytics & Docs |

---

<!-- Animated Waving Footer -->
<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0ea5e9,50:14b8a6,100:0f766e&height=120&section=footer" width="100%" />
