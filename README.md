# TUL-Medical-Wallet
This is a repository of information gathered and code developed for the `Medical Wallet` project and `cycle-health-patientinfo` pod in [The Upskilling Labs](https://theupskillinglabs.org/#home) Q1 2026 **AI &amp; Health Systems** cohort.

## AI & Health Systems
The **AI & Health Systems** cohort will build projects, test new skills, and leaning on one another to reimagine what work can look like in the age of AI.

# Medical Wallet Problem Statement

**The Problem**: Healthcare system silos make it difficult for patients to share their ongoing healthcare information with providers as the patients move between providers.

**Context**: Patients are repeatedly asked to provide their health history when seeing a healthcare provider. When new information is available from one provider the patient is often the messenger who has to hand-carry the information to another provider. The need for the patient to transpose and transmit their health data can potentially lead to errors or omissions especially during time-critical periods.  

**Who is closest to this problem**: Individuals / Workers.

**Why it matters now**: Improving the flow of patient information between providers offers the potential to improve healthcare outcomes. Rather than trying to break down the silos between systems, there is an opportunity for individuals to be in control of their own healthcare information in an accurate and timely manner.

# The Upskilling Labs Approach

The Upskilling Labs approach is in three phases.

1. ***Specify*** a problem statement.  
2. ***Research*** the problem as part of a team (aka **pod**) to understand the problem in more detail and also understand what you do not know about the problem space. A goal of this phase is to identify what you do not know.  
3. ***Develop*** and present solutions to the problem.

An underlying thread thru The Upskilling Labs approach is the use of artificial intelligence (AI) to assist in the research of the problem and the development of a solution.  

# HealthPass Prototype

As part of the **Develop** phase, the pod built **HealthPass** — an application prototype that lets patients enter their medical information once and share it with any provider at check-in, eliminating the need to refill the same intake forms at every new visit.

The source code is available at: [hie-prototype](https://github.com/ZeinaShreif/hie-prototype)

## How It Works

**Health record entry**: Patients fill in their record once, covering personal details, emergency contacts, allergies, medications, vaccinations, procedures, and insurance.

**Flexible sharing at check-in**: At any check-in, patients can share their record with a provider via QR code, shareable link, clipboard copy, or printout.

**Patient-controlled access**: Patients decide exactly which sections of their record are shared and can revoke access at any time.

**Audit log**: Every share event is tracked, including the method used, a timestamp, and a label, giving patients full visibility into how their data has been shared.

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | React 19 + Vite + TypeScript |
| Styling | Tailwind CSS 4 |
| State management | Zustand |
| Prototype persistence | localStorage *(swappable for a real backend in production)* |
| Testing | Vitest + Testing Library |
