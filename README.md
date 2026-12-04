# Fatemah Mirza

**B.S. Applied Mathematics, UCLA** | Specialization in Computing | GPA 3.55 | expected June 2027

Non-traditional student. Founder turned researcher. I care about how models work outside of controlled environments.

Current focus: computational modeling applied to systems with structural inefficiencies: biological, education, transportation.

**Skills**: `Python` `R` `C++` `Java` `LaTeX` `LLM Integration` `Data Modeling` `Algorithm Analysis` `Research Project Management` `Forecasting` `Data Analysis`

---

## Research

1. **[Next Stop, Maybe: Online Stop-Skipping for City Buses](https://github.com/fatemah-m/online-stop-skipping-bus-route)** · Fall 2026 · `Directed research, UCLA Math 199, Professor Casey Johnson`
   - Designed and tested rules that let a bus skip stops based on where its riders are actually going: a timetable built from historical ridership counts, and an online rule that adds stops one at a time from live trip requests, with a cap or a cost that protects riders who get passed over.
   - **Methods:** online algorithms, inventory theory (economic order quantity, power-of-two policies), Poisson demand models, discrete-event simulation in Python; five policies compared across 82 simulated conditions on rider time, fairness, and operator cost.
   - **Findings:** a closed-form test for when skipping a stop can pay at all; skipping pays only on busy routes where most riders travel far, and elsewhere stopping on request is hard to beat.
   - **Paper:** **F. Mirza**, "Next Stop, Maybe: Online Stop-Skipping on One Bus Route," working paper, UCLA Department of Mathematics, November 2026. [PDF](https://github.com/fatemah-m/online-stop-skipping-bus-route/blob/main/Reading%20Copy.pdf)

2. **Transit Station Placement and Rider Behavior** · Winter 2027 · `Directed research, UCLA Math 199, Professor Casey Johnson`
   - Follow-up to *Next Stop, Maybe.* Since stopping on request proved hard to beat: where should transit stations be placed, and which lines should meet at them, so that people's behavior changes accordingly?
   - **Methods (planned):** a network model of a whole transit system instead of one bus route, with riders who respond to the service they are offered.
   - **Motivating example:** Sepulveda and Exposition in West Los Angeles, where the E Line and several bus lines meet.

3. **Gold Stars at Math Camp** · Winter 2027 · `Directed research, UCLA Stats 199, Professor Robert Gould`
   - Does a participation package, in which children present their own solutions at the board and earn gold certificates for mathematical excellence and silver for good conduct, raise voluntary participation and problem-solving, and does it work differently for girls and boys? Setting: a free math club I'm starting this winter for children in grades 2–4.
   - **Methods (planned):** a staggered-start (stepped-wedge) design across two groups of up to 10, with a coin flip deciding which group gets the package three weeks first; weekly participation tallies from a written definition, rubric-scored problem sets in weeks 1, 6 and 10, and a picture-scale attitude survey; a Poisson mixed model (negative binomial if overdispersed) that separates the package's effect from week-to-week change; UCLA IRB review with parental permission and child assent.
   - **Motivation:** when I introduced the package in my Olga Radko Math Circle classes in Fall 2026, students who hadn't been participating began to. The research cuts both ways: inquiry-based college math courses closed a gender gap in confidence (Laursen et al., 2014), but tangible rewards can undermine children's motivation (Lepper et al., 1973; Deci et al., 1999).

4. **[E. coli Detection via DIY LAMP on a Chip](https://github.com/fatemah-m/LAMP-Fluid-Dynamics-Code)** · Spring 2026 · `Biohackathon, 3rd place`
   - Built an open-source, low-cost microfluidic chip for detecting E. coli in water, in a team of 4, for developing regions where lab-grade PCR is inaccessible; third place at the UCLA In-Transcription Annual Biohackathon.
   - **Role:** project management, CFD analysis, supply chain and commercialization analysis, paper writing, presentation design, presentation script writing and speaking coaching.
   - **Methods:** loop-mediated isothermal amplification (LAMP), laser-cut PMMA chip fabrication, smartphone colorimetric readout with RGB image analysis, and fluid dynamics (analytic Poiseuille flow and numerical CFD) comparing straight and serpentine channels.
   - **Findings:** a colorimetric result within 30 minutes at 65 °C, at under $6 per test against $8 to $50 for commercial tests; CFD favored a serpentine mixing channel despite a 35% higher pressure drop.
   - **Paper:** C. Victorio, S. Qian, **F. Mirza**, N. Patterson, and K. Truong, "A Low-Cost, Open-Source Microfluidic Platform for Point-of-Care Detection of *Escherichia coli* in Water Using Loop-Mediated Isothermal Amplification," manuscript, April 2026; journal submission planned. [PDF](https://github.com/fatemah-m/LAMP-Fluid-Dynamics-Code/blob/main/Paper%20Submission.pdf) · [Poster](https://github.com/fatemah-m/LAMP-Fluid-Dynamics-Code/blob/main/Poster%20Print.pdf)

5. **Tumor Proximity and Metastasis Risk** · In progress · `Independent research`
   - ML-based tumor segmentation on MRI data combined with fluid dynamics modeling to generate metastasis probability maps; initial focus: breast cancer.
   - **Methods:** machine-learning segmentation of MRI scans; Navier–Stokes (fluid flow) and Starling (capillary filtration) equations.
   - **Goal:** help clinicians identify Stage 1 tumors with elevated escalation risk.

6. **[Polyculture Garden Resilience Under Drought](https://github.com/fatemah-m/drought-stricken-plants)** · Winter 2026 · `Team research project, MATH 142`
   - Led a five-person team modeling whether a monoculture or a polyculture garden better survives drought, run on three rainfall scenarios from Los Angeles historical data (2020–2024).
   - **Methods:** coupled ODE system with logistic growth and Lotka–Volterra competition, Michaelis–Menten water stress, a seasonally forced aphid predation cycle, and a cumulative-density success metric.
   - **Findings:** polyculture beat monoculture in all three scenarios, by a modest margin since invasive Bermuda grass dominates regardless; the helper species (lavender) mattered most under drought, and April pest control and planting density are the most actionable levers.
   - **Paper:** C. Wang, D. McGrath, I. Bahl, **F. Mirza**, and R. Fernandez, "Optimizing The Home Depot Budgets of Lazy Suburban Homeowners," MATH 142 project report, March 2026. [PDF](https://github.com/fatemah-m/drought-stricken-plants/blob/main/Paper%20Submission.pdf)

7. **Reinforcement Learning Reading Group, Prof. Yuhua Zhu (UCLA Statistics)** · Winter 2026–present · `Graduate reading group`
   - Reading group on stochastic control, mean-field RL, world models, optimization, and network theory ([notes](https://github.com/fatemah-m/directed-reading): logic, statistics, decision theory, ML).
   - **Methods:** fast-slow Markov decision processes, frozen-state value iteration and its contraction rate, regret analysis.
   - **Contribution:** proposed a continuous-time (Hamilton–Jacobi–Bellman) extension of the frozen-state method.
   - **Talk:** Wang & Jiang, "Faster Reinforcement Learning by Freezing Slow States," [arXiv:2301.00922](https://arxiv.org/abs/2301.00922) (v4, 2025); presented May 2026. [Slides](https://github.com/fatemah-m/directed-reading/blob/main/Faster_Reinforcement_Learning_by_Freezing_Slow_States.pdf)

8. **AI-Driven Interview Coaching Platform** · 2023 · `Undergraduate research, 2 conference talks` · photo to left
   - Authored paper on universally accessible career coaching via RAG-based AI for Pakistan's technical freelancers; faculty mentor Michael Salviani (Irvine Valley College). Won 2 TCVN pitch competitions.
   - **Methods:** literature review; surveys of freelancers, analyzed quantitatively and qualitatively; retrieval-augmented generation (RAG) and natural language processing for feedback on interview answers.
   - **Findings:** about 69% of freelancers surveyed were open to AI-based coaching, and data privacy was their top concern (38%); coaches ranked personalized feedback as the part of coaching an AI tool must keep.
   - **Talks:** **F. Mirza**  "AI-Driven Interview Coaching Platform: Enhancing Global Freelancing Opportunities for Pakistan's Technical Workforce," oral presentations at the Southern California Conferences for Undergraduate Research (SCCUR), CSU Fullerton, November 18, 2023, and the National Conference on Undergraduate Research (NCUR), Long Beach, 2024. [Abstract](https://airtable.com/appJNFWOkOHEz40pf/shrVxKf1FkPCSf4Yq/tblaSwwd86X9992a1/viwq0rN7ZGYBHDKux/recEOhW3vLXfGwj26)

9. **[Hurricane Simulation Dashboard](https://github.com/myceey69/HurricaneSimulationDashboard)** · March 2026 · `Gemini Hackathon at UCLA, 14 hours`
   - Real-time disaster-response dashboard that pools agency resources, flags terrain where standard equipment is likely to fail, and designs terrain-specific rescue robots.
   - **Methods:** multimodal LLM analysis of terrain and weather data (Google Gemini), generated images and video simulations of the rescue robots (Gemini, Veo 3.1), interactive mapping (Leaflet, OpenStreetMap).
   - **Role:** project management, UI design, wireframing, end-user analysis, submission writing, video script development and delivery.

---

## Coursework

- **Pure Mathematics**: Real Analysis (Honors), Linear Algebra (Honors)
- **Applied Mathematics**: Ordinary Differential Equations, Mathematical Modeling, Mathematical Statistics
- **Computational Sciences**: Applied Numerical Methods, Optimization, Discrete Structures, Algorithm Design and Analysis, Advanced Programming
- **Engineering**: Mechanics, Oscillations and Waves, Environmental Engineering, Fluid Mechanics
- **Applied Sciences**: Cognitive Science, Evolutionary Psychology, Chemistry, Chemical Oceanography, Climatology, Life Sciences, Evolutionary Biology

---

## Teaching

- **Learning Assistant, UCLA Math 11, Intro to Proof-writing, Professor William Conley** `Spring 2026`: Led small-group sections where students write and edit their proofs.
  - Authored a 50-page mixed-methods review of the Learning Assistant program's curriculum, drawing on focus groups, surveys, instructor interviews, and assignment-level analysis; wrote assignment-by-assignment critique. Commended for report and offered a higher position to operationalize the recommendations.
- **Lead Instructor, UCLA Olga Radko Math Circle, Professor Oleg Gleizer** `Jun – Dec 2026`: Promoted from instructor to lead. Taught problem-solving classes for elementary students and mentored newer instructors.
- **Presenter, Algebra Reading Group, UCLA** `Summer 2026`: Presented 3 of 9 sessions: counting formulas and orbit-stabilizer; Cayley's theorem, the class equation and p-groups; applications of the Sylow theorems.
- **Seminar Proposal, UCLA Undergraduate Student Initiated Education, Professor William Conley** `2026`: Designed "Building Optimized Systems: Logic, Design, and Repair in a World of Catastrophic Thinking," a ten-week seminar for students of any quantitative background, in three modules: transit and flow (Braess's paradox, bottlenecks, Kingman's formula), malaria and social spirals (the Ross–Macdonald model, Goodhart's law), and social systems (the Shannon–Hartley theorem, game theory). Weekly assignments build toward a final project redesigning one real-world rule or procedure.

**Teaching feedback**: [letters and comments from colleagues, students, and families](https://github.com/fatemah-m/teaching-feedback)

---

## Professional Experience

**Founder and Director, CareerTuners** `Oct 2010 – Oct 2026`

Fully remote career services firm: three departments, 30 employees at peak. Moved to a franchise model in 2025 to focus on mathematics research.

*Finance and operations*
- Sustained regular, double-digit revenue growth.
- Built revenue-forecast dashboards with confidence intervals and seasonality for hiring and cash-flow planning.
- Performed P&L reporting and department-level cost allocation and controls.
- Undertook regular pricing, market, and compensation analyses to adjust pricing, service, and payroll models towards financial KPIs.

*Automation*
- Tripled service capacity in 2023 by building the OpenAI API into service delivery; doubled again in 2025.
- Automated lead nurturing and sales follow-up in Python with the OpenAI API, and built action-based email automations in ActiveCampaign.
- **[Job Application Automation](https://github.com/fatemah-m/job-applier)**: Streamlit app that generates tailored resume, cover letter, and outreach email in parallel via the Claude API. Includes Hunter.io email finder, salary estimation, and per-interviewer coaching notes from LinkedIn bios.

*Training and teams*
- Designed LMS-based training curriculum for all three departments, with a competency rubric, and revised it against learning-performance data to shorten time to competency.
- Wrote teacher's guides to facilitate managers with running training on their own.
- Hired largely from minorities experiencing circumstances hindering financial equity, mainly women, including single mothers and rural residents.
- Zero layoffs and zero turnover during COVID.

*Growth and marketing*
- Built a 300K+ email list by interviewing 3,000+ subject-matter experts and turning their advice into free "cheat sheets."
- Grew organic web traffic to 40,000 visits a month with a weekly blog and an omnichannel editorial calendar.

*Service* `Continued to date`
- Led career development workshops at CSUN (supply chain dept), CSU Fullerton, UCLA, several masjids and professional associations across CA, MI, IL.
- Pro bono career coaching for residents of three shelters, where getting to work is one of the most common barriers: **this informed my two most recent research projects, Next Stop Maybe, and Transit Station Placement** and is the primary reason I came back to school. More at [TedxPurdueU](https://www.youtube.com/watch?v=3Wla8M7gOiE).

---

## Other Projects

- Undergraduate Mathematics Students Association, student participant.
- ACM AI, student participant.
- California State Championships (7th place in state), Original Advocacy: 10 minutes of original oration.
- Languages: Hindi and Urdu (fluent, and sometimes I write [poetry](https://www.instagram.com/p/Dga0ZAOhcJg/)), Spanish and Malayalam (conversational), Arabic (fus7a, nine years of study, rusty).
- Sewing, photos of recently undertaken projects [here](https://github.com/fatemah-m/sewing/blob/main/README.md).

---

*Always happy to talk about transit, optimization, or teaching mathematics: fatemah@g.ucla.edu*

*Currently seeking summer 2027 research before graduate school.*

*Long term: research on public systems, and teaching mathematics to students who arrive late and by indirect routes, like I did.*
