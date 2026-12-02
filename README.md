# Fatemah Mirza

**B.S. Applied Mathematics, UCLA** | Specialization in Computing | GPA 3.55 | expected June 2027

Non-traditional student. Founder turned researcher. I care about whether models work outside of controlled environments.

Current focus: computational modeling applied to systems with structural inefficiencies: biological, education, transportation.

---

## Research and Reading

**[Next Stop, Maybe: Online Stop-Skipping for City Buses](https://github.com/fatemah-m/online-stop-skipping-bus-route)** 
- Designed and tested rules that let a bus skip stops based on where its riders are actually going (UCLA Math 199 directed research under Dr. Casey Johnson).
- Two algorithms: a timetable built from historical ridership counts, and an online rule that adds stops one at a time from live trip requests, with a cap or a cost that protects riders who get passed over.
- Methods: online algorithms, inventory theory (economic order quantity, power-of-two policies), Poisson demand models, discrete-event simulation in Python.
- Compared five policies across 82 simulated conditions, scoring each on rider time, fairness, and operator cost, and derived a closed-form test for when skipping a stop can pay at all.
- Finding: skipping pays only on busy routes where most riders travel far; elsewhere, stopping on request is hard to beat.

**Transit Station Placement and Rider Behavior** `upcoming, Winter 2027, under Dr. Casey Johnson`
- Follow-up to Next Stop, Maybe, since stopping on request proved hard to beat.
- Question: where should transit stations be placed, and which lines should meet at them, so that people's behavior changes accordingly?.
- Approach: a whole network instead of one bus route, with riders who respond to the service they are offered.
- Motivating example: Sepulveda and Exposition in West Los Angeles, where the E Line and several bus lines meet.

**[E. coli Detection via DIY LAMP on a Chip](https://github.com/fatemah-m/LAMP-Fluid-Dynamics-Code)**
- Won third-place at the UCLA In-Transcription Annual Biohackathon.
- Built an open-source, low-cost microfluidic chip for pathogen detection in water in team of 4.
- Target: developing regions where lab-grade PCR is inaccessible.
- Methods: LAMP amplification, soft photolithography, colorimetric ML readout.
- Goal: hackathon submission + journal publication.
- Role: project management, CFD analysis, supply chain and commercialization analysis, paper writing, presentation design, presentation script writing and speaking coaching.

**Tumor Proximity and Metastasis Risk** `in progress`
- ML-based tumor segmentation on MRI data combined with fluid dynamics modeling.
- Using Navier-Stokes and Starling equations to generate metastasis probability maps.
- Goal: help clinicians identify Stage 1 tumors with elevated escalation risk.
- Initial focus: breast cancer.

**[Polyculture Garden Resilience Under Drought](https://github.com/fatemah-m/drought-stricken-plants)** 
- Mathematical model comparing monoculture vs. polyculture garden resilience.
- Methods: Lotka-Volterra competition, Michaelis-Menten water stress, seasonal aphid predation cycle.
- Ran three rainfall scenarios using Los Angeles historical data (2020-2024).

**Reinforcement learning reading group, Prof. Yuhua Zhu (UCLA Statistics)** 
- ([notes here](https://github.com/fatemah-m/directed-reading)): logic, statistics, decision theory, ML
- Independent reading group covering stochastic controls, mean-field RL, world models, optimization, and network theory.
- Presented Wang & Jiang, Faster RL by Freezing Slow States (May 2026) [(slides)](https://github.com/fatemah-m/directed-reading/blob/main/Faster_Reinforcement_Learning_by_Freezing_Slow_States.pdf)

**AI-Driven Interview Coaching Platform** `Presented, 2023, photo to left`
- Co-authored paper on universally accessible career coaching via RAG-based AI.
- Presented at both SoCal and National Conferences of Undergraduate Research.
- Won 2 TCVN pitch competitions.
- App was in use by CareerTuners team until 2025.

**[Hurricane Simulation Dashboard](https://github.com/myceey69/HurricaneSimulationDashboard)**
- 14-hour hackathon project.
- Role: project management, UI design, wireframing, end-user analysis, submission writing, video script development and delivery.
- Real-time response dashboard using image/video generation and the Google Maps API.

---

## Teaching

- **Learning Assistant, UCLA Mathematics** `Spring 2026`: MATH 11, the proof-transition course, with Prof. William Conley. Lead small-group sections where students write and edit their proofs.
  - Authored a 50-page mixed-methods review of the Learning Assistant program's curriculum, drawing on focus groups, surveys, instructor interviews, and assignment-level analysis; wrote assignment-by-assignment critique. Commended for report and offered a higher position to operationalize the recommendations.
- **Lead Instructor, UCLA Olga Radko Math Circle** `Jun – Dec 2026`: Promoted from instructor to lead. Taught problem-solving classes for elementary students and mentored newer instructors.
- **Algebra Reading Group, UCLA**: Presented 3 of 9 sessions: counting formulas and orbit-stabilizer; Cayley's theorem, the class equation and p-groups; applications of the Sylow theorems.
- **Tutoring**: Geometry through calculus and statistics, middle school through college.
- **Seminar Proposal, UCLA Undergraduate Student Initiated Education** `2026`: Designed "Building Optimized Systems: Logic, Design, and Repair in a World of Catastrophic Thinking," a ten-week seminar for students of any quantitative background, in three modules: transit and flow (Braess's paradox, bottlenecks, Kingman's formula), malaria and social spirals (the Ross–Macdonald model, Goodhart's law), and social systems (the Shannon–Hartley theorem, game theory). Weekly assignments build toward a final project redesigning one real-world rule or procedure. Faculty mentor: Prof. William Conley.

**Teaching feedback**: [letters and comments from colleagues, students, and families](https://github.com/fatemah-m/teaching-feedback)

---

## Professional Experience

**Founder and Director, CareerTuners** `Oct 2010 – Oct 2026`

Fully remote career services firm: three departments, 30 employees at peak. Moved to a franchise model in 2025 to focus on mathematics research.

*Finance and operations*
- Built revenue-forecast dashboards with confidence intervals and seasonality for hiring and cash-flow planning.
- Owned P&L reporting and department-level cost allocation.
- Drove double-digit year-over-year revenue growth for multiple consecutive years by aligning pricing, sales capacity and marketing spend with financials.
- Tripled spend per client from 2018 to 2023 through cross-selling, product training, price increases, and customer-service retraining.
- Cut payroll expense 79% through the franchise rollout while raising employees' and franchisees' take-home pay.

*Automation*
- Tripled service capacity in 2023 by building the OpenAI API into service delivery; doubled again in 2025.
- Automated lead nurturing and sales follow-up in Python with the OpenAI API, and built action-based email automations in ActiveCampaign.
- **[Job Application Automation](https://github.com/fatemah-m/job-applier)**: Streamlit app that generates tailored resume, cover letter, and outreach email in parallel via the Claude API. Includes Hunter.io email finder, salary estimation, and per-interviewer coaching notes from LinkedIn bios.

*Training and teams*
- Designed the training curriculum for all three departments, with a competency rubric, and revised it against learning-performance data to shorten time to competency.
- Wrote teacher's guides so managers could run training on their own.
- Digitized trainer-led sales training, lifting call conversion from about 7% to a peak of 40%, later steady at about 35%, and supporting a tripling of the sales team within two months.
- Cut refunds from 8% to 0.3% by rebuilding call training for sales and service delivery around follow-up and customer success.
- Hired largely from minorities experiencing circumstances hindering financial equity, mainly women, including single mothers and rural residents.
- Zero layoffs and zero turnover in 2020.

*Growth and marketing*
- Built a 300K+ email list by interviewing 3,000+ subject-matter experts and turning their advice into free "cheat sheets" promoted on social media.
- Turned those interviewees into an informal referral network at almost no acquisition cost.
- Grew organic web traffic to 40,000 visits a month with a weekly blog and an omnichannel editorial calendar.

*Service* `Continued to date`
- CSUN (supply chain dept), CSU Fullerton, UCLA, several masjids and professional associations across CA, MI, IL: resume workshops.
- Pro bono career coaching for residents of three shelter, where getting to work is one of the most common barriers: **this informed my two most recent research projects, Next Stop Maybe, and Transit Station Placement** and is the primary reason I came back to school. More at [TedxPurdueU](https://www.youtube.com/watch?v=3Wla8M7gOiE).

---

## Coursework

- **Pure Mathematics**: Real Analysis (Honors), Linear Algebra (Honors)
- **Applied Mathematics**: Ordinary Differential Equations, Mathematical Modeling, Mathematical Statistics
- **Computational Sciences**: Applied Numerical Methods, Optimization, Discrete Structures, Algorithm Design and Analysis, Advanced Programming
- **Engineering**: Mechanics, Oscillations and Waves, Environmental Engineering, Fluid Mechanics
- **Applied Sciences**: Cognitive Science, Evolutionary Psychology, Chemistry, Chemical Oceanography, Climatology, Life Sciences, Evolutionary Biology

---

## Other

- **Skills**: `Python` `R` `C++` `Java` `LaTeX` `LLM Integration` `Data Modeling` `Algorithm Analysis`
- Undergraduate Mathematics Students Association, student participant.
- ACM AI, student participant.
- California State Championships (7th place in state), Original Advocacy: 10 minutes of original oration
- Languages: Hindi and Urdu (fluent, and sometimes I write [poetry](https://www.instagram.com/p/Dga0ZAOhcJg/)), Spanish and Malayalam (conversational), Arabic (fus7a, nine years of study, very rusty).
- Sewing, photos of recently undertaken projects [here](https://github.com/fatemah-m/sewing/blob/main/README.md)

---

*Always happy to talk about transit, optimization, or teaching proofs: fatemah@g.ucla.edu*

*Currently seeking summer 2027 research before graduate school.*

*Long term: research on public systems, and teaching mathematics to students who arrive late and by indirect routes, like I did.*
