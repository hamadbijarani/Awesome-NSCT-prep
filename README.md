# Awesome NSCT Prep

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PRs welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](CONTRIBUTING.md)
[![Verified: Nov 2026](https://img.shields.io/badge/last%20verified-Nov%202026-blue.svg)](#disclaimer)

> A curated list of **everything useful for the HEC National Skill Competency Test (NSCT)** — official sources, MCQ banks, mock tests, study plans, YouTube playlists, subject-wise courses, open-source repos and student communities — in one place.

Built for Pakistani CS/IT students sitting NSCT 2027 (tentatively **23–24 January 2027**). Every link was checked in **November 2026**.

> [!IMPORTANT]
> This is an **unofficial, community-maintained** list. It is not affiliated with HEC, PSEB, P@SHA, MoITT, NCEAC, Virtual University or the Education Testing Council. There are **no official NSCT past papers** — April 2026 was the first sitting. Treat every third-party MCQ as practice, and verify answers against your own course notes. Registration runs through your university's NSCT focal person.
>
> **Dec 2026 update:** HEC published the official [NSCT-2027 Framework & Important Updates](https://www.hec.gov.pk/english/HECAnnouncements/Pages/NSCT-2027.aspx) and the [NSCT 2027 Framework, Design & Specification (PDF)](https://www.hec.gov.pk/english/HECAnnouncements/Documents/NSCT/NSCT%202027%20-%20%20Framework%2C%20Design%20and%20Specification.pdf). The test structure is now clarified (see below). The [nsct.hec.gov.pk](https://nsct.hec.gov.pk) portal still shows the 2026 schedule as of 8 Dec 2026 — always follow your university focal person and the HEC announcements page for registration.

## Contents

- [Exam basics](#exam-basics)
- [1. Official sources (start here)](#1-official-sources-start-here)
- [2. All-in-one NSCT platforms](#2-all-in-one-nsct-platforms)
- [3. Open-source repos](#3-open-source-repos)
- [4. MCQ banks, PDFs & topic practice](#4-mcq-banks-pdfs--topic-practice)
- [5. Study plans, guides & exam analysis](#5-study-plans-guides--exam-analysis)
- [6. NSCT-specific videos & channels](#6-nsct-specific-videos--channels)
- [7. Subject-by-subject learning resources](#7-subject-by-subject-learning-resources)
- [8. Communities](#8-communities)
- [9. Study plan & strategy](#9-study-plan--strategy)
- [Duplicates & low-value resources](#duplicates--low-value-resources)
- [Contributing](#contributing)
- [Disclaimer & license](#disclaimer--license)

## Exam basics

| Item | What is known (verified 8 Dec 2026) |
|---|---|
| Full form | National Skill Competency Test (NSCT) |
| Owner / testing body | HEC with MoITT, PSEB, P@SHA and NCEAC. Virtual University is the testing body for the CBT; the Education Testing Council is also named in the 2027 announcement. |
| Who sits it | **Mandatory** for every 7th or 8th-semester student of an accredited BS computing programme (10 programmes: CS, SE, AI, DS, IT, Cyber Security, CE, Information Systems, Bioinformatics, Multimedia & Gaming), across all campuses and affiliated colleges. |
| 2027 dates | **23–24 January 2027** (main sitting, announced by HEC). A **second sitting later in the year** is for score improvement (different paper, same blueprint, equated scores). As of 8 Dec 2026 the [portal](https://nsct.hec.gov.pk) still shows the 2026 schedule — watch HEC/your focal person for registration opening. |
| Format (2027 framework) | **2 hrs 30 min, one sitting.** **Part A (2 hrs):** CBT MCQs, single best answer (A–D), ~50–70 questions, equal marks, **no negative marking**, no calculator. **Section I (75% of Part A):** 10 Computing Core courses (10% each), same for everyone. **Section II (25% of Part A):** 3 Domain Core courses of *your own* BS programme (8.33% each); programme fixed at registration. **Part B (30 min):** one prompt-writing task (300–600 words) graded by rubric (C1–C5), 100 marks, plain text, no internet/AI. Code in C/C++, Java, Python, SQL only. |
| 2026 format (reference) | April 2026: 100 MCQs / 100 marks / 120 minutes (reported). 2026 had no Part B prompt-writing task. |
| Negative marking | None (official framework: "Equal marks per question; no negative marking"). |
| Past papers | **None official.** April 2026 was the first sitting; anyone selling an "official past paper" is not selling an HEC document. |
| Syllabus | 10 Computing Core areas (Section I) + programme-specific Domain Core (Section II). Public competency/topic list (149 topics) is on the HEC portal (table below). The 2027 framework also maps questions to Seoul Accord graduate attributes and industry-readiness competencies. |
| Registration / fee | Through your university's **NSCT focal person**, then the [official portal](https://nsct.hec.gov.pk). 2026 was free; 2027 fee not announced. 2026 process required photo upload + preferred test city — follow the 2027 student guide when published. |

**Official published weightages (Section I / Computing Core)** — from HEC's [Areas of Competencies](https://nsct.hec.gov.pk/AreasOfCompetencies) page (verified 8 Dec 2026; unchanged in the Dec 2026 framework). Topic counts are HEC's own, summing to 149. In the 2027 framework these 10 core courses make up **75% of Part A** (10% each); the remaining 25% is your programme's 3 Domain Core courses (Section II).

| Area                                | Weight  | Official topics |
| ----------------------------------- | ------- | --------------- |
| Problem Solving & Analytical Skills | **20%** | 16              |
| Programming (C++ / Java / Python)   | 10%     | 16              |
| Data Structures & Algorithms        | 10%     | 12              |
| Databases                           | 10%     | 17              |
| Software Engineering                | 10%     | 16              |
| Web Development                     | 10%     | 17              |
| Computer Networks & Cloud Computing | 10%     | 10              |
| AI / ML & Data Analytics            | 10%     | 17              |
| Operating Systems                   | **5%**  | 12              |
| Cyber Security                      | **5%**  | 16              |

> Some third-party guides claim HEC never published weightages. The official Areas of Competencies page does publish them; always verify there, and treat any cycle change as unannounced until it appears on `nsct.hec.gov.pk` or in your student guide.

**2026 national average by area** (from the [HEC Overview Report](https://www.hec.gov.pk/english/scholarshipsgrants/Documents/Complete%20NSCT%20Report%20and%20Analytics.pdf)): Web Development 54.1, AI/ML 50.8, Software Engineering 50.1, Problem Solving 49.1, Programming 47.8, Cyber Security 47.2, Databases 42.3, DSA 40.2, Networks & Cloud 39.6, **Operating Systems 33.8** (weakest nationwide). National average overall: 46.28/100. Use this to prioritise besides the weightages.

## 1. Official sources (start here)

**Syllabus, registration and notices**

- [Official NSCT portal](https://nsct.hec.gov.pk) — registration, notices, results; the only authoritative source. *As of 8 Dec 2026 it still shows the 2026 schedule.*
- [HEC: NSCT-2027 Framework & Important Updates](https://www.hec.gov.pk/english/HECAnnouncements/Pages/NSCT-2027.aspx) — **new (Dec 2026)**: official announcement that the 2027 framework is approved; confirms 23–24 Jan 2027 and mandatory participation.
- [NSCT 2027 Framework, Design & Specification (PDF)](https://www.hec.gov.pk/english/HECAnnouncements/Documents/NSCT/NSCT%202027%20-%20%20Framework%2C%20Design%20and%20Specification.pdf) — **new official document**: full test design (Part A/B, Section I/II, cognitive levels, GA mapping, sample questions, prompt-writing rubric, course contents).
- [Areas of Competencies](https://nsct.hec.gov.pk/AreasOfCompetencies) — the **official topic list (149 topics) and weightages** for all 10 core areas. Use this as your syllabus.
- [Areas of Competencies — official PDF](https://nsct.hec.gov.pk/Area%20of%20Competencies%20-%20National%20Skill%20Competency%20Test.pdf) — same list as a PDF (linked from VU notices); handy offline.
- [Student Guide (PDF)](https://nsct.hec.gov.pk/Student%20Guide.pdf) — registration steps and rules (2026 cycle).
- [Focal Person User Guide (PDF)](https://nsct.hec.gov.pk/Focal%20Person%20User%20Guide.pdf) — how your university registers you.
- [HEC NSCT 2027 announcement post (Facebook)](https://www.facebook.com/HECPakistan2002/posts/1577454784421504/) — mandatory-participation notice and tentative dates (HEC verified page).
- [VU NSCT notice](https://www.vu.edu.pk/NewsDetails?NewsId=9417&type=) and [mandatory registration notice](https://www.vu.edu.pk/NewsDetails?NewsId=9419) — VU 2026-cycle notices with competency-PDF link and registration steps.
- [VU: HEC delegation finalizes preparations for NSCT-II](https://vu.edu.pk/NewsDetails.aspx?NewsId=9578&type=) — **new (Nov 2026)**: HEC/VU coordination for NSCT-II (registration, centre allocation, test administration).
- VU NSCT help desk (from official VU notices): `focalperson-nsct@vu.edu.pk` · 042-99204760 / 042-99203899 · WhatsApp 03000656905/06/07/08.

**Results, report and advisories (all 2026 cycle, all live as of 24 Nov 2026)**

- [HEC NSCT 2026 result announcement](https://www.hec.gov.pk/english/HECAnnouncements/Pages/NSCT-Result.aspx) — the hub linking every official result document below.
- [University-wise performance](https://www.hec.gov.pk/english/scholarshipsgrants/Pages/Sites/NSCT-University.aspx) · [top-performing students](https://www.hec.gov.pk/english/scholarshipsgrants/Pages/Sites/NSCT-Students.aspx) · [bottom 20% institutions](https://www.hec.gov.pk/english/scholarshipsgrants/Pages/Sites/NSCT-Bottom-HEIs.aspx).
- [Individual subject-wise result](https://www.hec.gov.pk/english/scholarshipsgrants/Pages/Sites/Result-NSCT.aspx) — check with CNIC (without dashes).
- [Congratulations! Top Achievers of NSCT 2026](https://www.hec.gov.pk/english/HECAnnouncements/Pages/NSCT-Achievers.aspx) and [Student Advisory — Suspended Computing Programs](https://www.hec.gov.pk/english/HECAnnouncements/Pages/Student-Advisory.aspx).
- [HEC NSCT Overview Report & Analytics (PDF)](https://www.hec.gov.pk/english/scholarshipsgrants/Documents/Complete%20NSCT%20Report%20and%20Analytics.pdf) — the best factual source on the 2026 paper; includes all area averages.
- [NSCT at a glance (official HEC graphic)](https://www.hec.gov.pk/english/HECAnnouncements/PublishingImages/NSCT/Announcement%201.jpeg) and [Parents / Students Alert](https://www.hec.gov.pk/english/HECAnnouncements/PublishingImages/NSCT/Announcement%202.jpeg.jpg.jpeg).
- [HEC news: first-ever NSCT in 112 cities](https://www.hec.gov.pk/english/news/news/Pages/HEC-Conducts-First-ever-National-Skill-Competency-Test-in-112-Cities.aspx).

## 2. All-in-one NSCT platforms

| Resource                                                     | Highlights                                                                                                                                                                                                                                  | Cost                       |
| ------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------- |
| [NSCT Prep — nsctprep.dev](https://nsctprep.dev)             | Largest independent bank: 149 topics across 10 subjects, 25k–34k+ explained MCQs advertised across site pages, 3 difficulty levels, quiz builder, per-subject PDFs, 2,518 KFUEIT university MCQs. Built by a 96.7th-percentile NSCT scorer. | Free, no signup            |
| [NSCTTest — nscttest.com](https://nscttest.com)              | Full-length **100 questions / 120 minutes** timed simulator, custom test builder, instant weak-area diagnostics, strategy articles                                                                                                          | Free                       |
| [NSCTPrep — nsctprep.com](https://nsctprep.com)              | 2,200+ curated MCQs, cheat sheets, flashcards, SQL playground, code tracer, tree visualizer, subnetting tool, Big-O graph, 6-week roadmap                                                                                                   | Free                       |
| [NSCT Test Preparation](https://nscttestpreparation.online/) | Full syllabus, 5-question diagnostic, subject MCQs, 100-Q/120-min mock, sourced FAQ with 2026 statistics                                                                                                                                    | Free, no signup            |
| [Prep With Umar](https://prepwithumar.com/)                  | 1,000 explained MCQs, mocks weighted like the real paper, 3 difficulty levels, dashboard across 149 topics                                                                                                                                  | Free                       |
| [Prepzy](https://prepzy.tech/nsct)                           | 60-minute timed quiz: 70 fixed MCQs + 30 AI-generated MCQs; per-email attempt record. **Verify AI answers.**                                                                                                                                | Free trial, email required |
| [DevDiary NSCT mock](https://www.devdiary.live/nsct-mock/)   | 60 checked questions / 72 minutes, per-area score — good for a quick baseline                                                                                                                                                               | Free                       |
| [NSCT Pakistan — nsctpakistan.com](https://nsctpakistan.com) | New site aligned to the 2027 framework: paper-pattern explainer, 10 core-subject + programme-wise syllabus, prompt-writing (Part B) guide, demo test, notes, video lectures and progress tracking | Freemium |
| [T4Tutorials NSCT hub](https://t4tutorials.pk/nsct/)         | Topic-wise MCQ pages for all 10 areas (Network Layer, Query Optimization, Concurrency Control, DSA, etc.); online free, optional ~PKR 500 PDF                                                                                               | Free online                |

## 3. Open-source repos

- [C0de-N1nja/NSCT-Preparation](https://github.com/C0de-N1nja/NSCT-Preparation) — 2,170+ MCQs with notes, traps and cheat sheets in 11 downloadable PDFs; **the upstream source of the local `NSCT-Preparation-master` folder**. ⭐ 108
- [m-abdullah-awais/NSCT-Resource-Library](https://github.com/m-abdullah-awais/NSCT-Resource-Library) — 13,410 MCQs with answers across 10 subjects, plus **3 full mock papers** and sourced guides (same author as nsctprep.dev).
- [vishalsahilai/NSCT-Preparation](https://github.com/vishalsahilai/NSCT-Preparation) — beginner-friendly: 8-week roadmap, per-subject topic checklists, notes, mock tests and a progress tracker.
- [muhammadakhtar-ai/nsct-hec-preparation-2027](https://github.com/muhammadakhtar-ai/nsct-hec-preparation-2027) — detailed 149-topic outline, weightages and free AI study prompts.
- [dirsaqib/NSCT-Ready (TayariHub)](https://github.com/dirsaqib/NSCT-Ready) — full Next.js platform: question bank with peer review, student/faculty/focal panels, AI tutor, certificate and talent-pool flows.
- [usman-ltd/nsct-preparation-portal](https://github.com/usman-ltd/nsct-preparation-portal) — self-hostable practice portal with verification, timed papers and admin analytics.
- [muhammad-awais-web-dev/nsct-2026-prepration](https://github.com/muhammad-awais-web-dev/nsct-2026-prepration) — single-page practice app.
- Mirrors/forks of the main 2,170 bank: [abduIwahid](https://github.com/abduIwahid/NSCT-Preparation), [iAneesAhmad](https://github.com/iAneesAhmad/NSCT-Preparation), [mianameer314](https://github.com/mianameer314/NSCT-Preparation), [ZainMurtaza3532](https://github.com/ZainMurtaza3532/HEC-NSCT-Preparation-Complete-Master-Study).

## 4. MCQ banks, PDFs & topic practice

**Topic pages (10 subjects)** on [nsctprep.dev](https://nsctprep.dev/subjects):
[Problem Solving](https://nsctprep.dev/subjects/problem-solving) ·
[Programming](https://nsctprep.dev/subjects/programming) ·
[DSA](https://nsctprep.dev/subjects/dsa) ·
[Databases](https://nsctprep.dev/subjects/db) ·
[Software Engineering](https://nsctprep.dev/subjects/se) ·
[Web Development](https://nsctprep.dev/subjects/webdev) ·
[Networks & Cloud](https://nsctprep.dev/subjects/cn-cloud) ·
[AI/ML & Data Analytics](https://nsctprep.dev/subjects/ai-ml) ·
[Operating Systems](https://nsctprep.dev/subjects/os) ·
[Cyber Security](https://nsctprep.dev/subjects/cyber)

**Downloadable banks:**

- [All 13,410 system MCQs in one PDF](https://nsctprep.dev/custom-pdfs/all-subjects-nsct-prep.pdf) (10.4 MB) and [per-subject PDFs](https://nsctprep.dev/subjects) (~1,080–1,530 questions each).
- [2,518 university MCQs from KFUEIT](https://nsctprep.dev/university-mcqs) — class-test questions from a Pakistani university, republished with permission; [all-university PDF](https://nsctprep.dev/pdfs/all-subjects.pdf).
- [C0de-N1nja 2,170-MCQ bank](https://github.com/C0de-N1nja/NSCT-Preparation) — one PDF per subject, with explanations and cheat sheets.
- [m-abdullah-awais NSCT Resource Library](https://github.com/m-abdullah-awais/NSCT-Resource-Library) — 13,410 MCQs + 3 mock papers.
- T4Tutorials topic MCQs: [Network Layer](https://t4tutorials.pk/nsct-network-layer-mcqs), [DBMS Architecture](https://t4tutorials.pk/nsct-database-system-architecture-mcqs), [Query Optimization](https://t4tutorials.pk/nsct-query-processing-optimization-mcqs), [Concurrency Control](https://t4tutorials.pk/nsct-concurrency-control-mcqs), [Distributed Databases](https://t4tutorials.pk/nsct-distributed-databases-mcqs), [Data Warehousing & Mining](https://t4tutorials.pk/nsct-data-warehousing-data-mining-introductory-mcqs).
- [NSC-Test-26 on Google Sites](https://sites.google.com/view/visiontracker/nsc-test-26) — free community notes hub.

> **Low priority / reuploads:** [Studocu comprehensive guide](https://www.studocu.com/row/document/virtual-university-of-pakistan/psdf-test/nsct-it-graduates-comprehensive-prep-guide-for-all-competency-areas/158646527) and the [Scribd "HEC NSCT 2026 ... MCQs Answers Notes" series](https://www.scribd.com/document/1020869699/HEC-NSCT-2026-Problem-Solving-MCQs-Answers-Notes) appear to be reuploads of the community bank. Use only if you want a different reading interface; never pay for them.

## 5. Study plans, guides & exam analysis

- [HEC NSCT 2027 Framework, Design & Specification (PDF)](https://www.hec.gov.pk/english/HECAnnouncements/Documents/NSCT/NSCT%202027%20-%20%20Framework%2C%20Design%20and%20Specification.pdf) — **official source of truth** for the 2027 paper structure, Part B rubric, and programme domain cores.
- [NSCT Pakistan: eligibility, registration, fee & dates](https://nsctpakistan.com/nsct-eligibility-registration) — clear summary of the 2027 framework (sittings, programmes, what's still unannounced).
- [NSCT Prep: 2027 registration guide](https://www.nsctprep.dev/nsct-registration) — step-by-step registration checklist based on official notices.
- [HEC NSCT 2027: the full guide — DevDiary](https://www.devdiary.live/guides/hec-nsct-2027-mandatory-test-what-to-revise/) — honest, sourced answers on eligibility, format, degree fears and registration (the guide in your local folder).
- [NSCT Test Preparation: Pattern, Syllabus and a 6-Week Study Plan — Ezitech](https://ezitech.org/nsct-test-preparation/) — well-sourced plan; 2026 area averages and score bands included.
- [NSCT Prep blog](https://nsctprep.dev/blog) — [30-day weightage plan](https://nsctprep.dev/blog/nsct-last-30-days-plan), [10 study tips](https://nsctprep.dev/blog/top-10-study-tips-nsct), [self-assessment](https://nsctprep.dev/blog/self-assessment-exam-preparation), [time management](https://nsctprep.dev/blog/time-management-tips-nsct), [MCQ strategy](https://nsctprep.dev/blog/mcq-strategies-guide), plus a revision guide for each of the 10 subjects.
- [NSCTPrep.com blogs](https://nsctprep.com/blogs) — 4-week intensive schedule for final-year students.
- [NSCTTest blogs](https://nscttest.com/blogs) — [complete exam blueprint](https://nscttest.com/blogs/complete-nsct-exam-blueprint-strategy), [30-day roadmap](https://nscttest.com/blogs/30-day-nsct-preparation-study-plan), [retrieval practice](https://nscttest.com/blogs/retrieval-practice-for-nsct-how-to-learn-from-mcqs).
- [DEV Community guide by Muhammad Rehan](https://dev.to/muhammad_rehan_2412/nsct-2026-complete-preparation-guide-free-mcq-bank-study-resources-all-10-subjects-2763) — the write-up that announced the 2,170-MCQ repo.
- [r/PakistaniDevs discussion on the mandatory skill test](https://www.reddit.com/r/PakistaniDevs/comments/1xui9pb/thoughts_on_mandatory_skill_test_for_cs_and_it/) — useful reality check from students who sat it.

## 6. NSCT-specific videos & channels

- [2027 National Skills Competency Test (NSCT) – HEC — T4Tutorials](https://www.youtube.com/watch?v=c2bUaG_l7s4) — full NSCT MCQ playlist (also the written MCQ hub above).
- [NSCT PAST PAPERS – Held 4 April 2026](https://www.youtube.com/watch?v=doS4uJymtyE) — student-recall questions; unofficial, cross-check.
- [NSCT HEC Test Lecture #1: Introduction to Databases MCQs](https://www.youtube.com/watch?v=aDjCA9ycSFA) — subject-wise MCQ lecture.
- [National Skills Competency Test by HEC](https://www.youtube.com/watch?v=tSLyMn54Br0) — exam overview for 7th/8th semester students.
- [NSCT 2027 Complete Details](https://www.youtube.com/watch?v=McEBqlBTOmE) — dates, syllabus, 100 MCQs, duration.
- [NSCT 2027 | Semester 7 & 8 | Ten Courses](https://www.youtube.com/watch?v=rw9uJ56oNbw) — syllabus walkthrough.
- [HEC IT Graduates Skill Test 2026 — eligibility & preparation (Urdu)](https://www.youtube.com/watch?v=4aysAZN7Y60).
- Channels worth following: [DevDiary](https://www.youtube.com/@thedevdiary23), [Al Saif Academy](https://youtube.com/@al_saifacademy), [Muhammad Abdullah Awais](https://www.youtube.com/@m_abdullah_awais).

## 7. Subject-by-subject learning resources

These are the long-form courses and practice sites to use **when a topic is weak** — the MCQ banks above are for testing, these are for learning. (Playlists and links preserved from `NSCT_File_00_Master-Resources.pdf`.)

**1. Problem Solving & Analytical Skills (20%)**

- English: [CS50x](https://www.youtube.com/playlist?list=PLhQjrBD2T380hlTqAU8HfvVepCcjCqTg6) · [NeetCode patterns](https://www.youtube.com/playlist?list=PLot-Xpze53leF0FeHz2X0aG3zd0mr1AW_)
- Urdu/Hindi: [Striver A2Z](https://www.youtube.com/playlist?list=PLgUwDviBIf0oF6QL8m22w1hIDC1vJ_BHz) · [Apna College logic building](https://www.youtube.com/watch?v=3xC0F9bj9FU)
- Practice: [HackerRank Algorithms](https://www.hackerrank.com/domains/algorithms) · [LeetCode Easy](https://leetcode.com/problemset/?difficulty=EASY)

**2. Programming (10%)**

- English: [freeCodeCamp Python](https://www.youtube.com/watch?v=rfscVS0vtbw) · [freeCodeCamp C++](https://www.youtube.com/watch?v=vLnPwxZdW4Y)
- Hindi: [Code With Harry Python](https://www.youtube.com/playlist?list=PLu0W_9lII9agwh1XjRt242xIpHhPT2llg) · [Code With Harry C++](https://www.youtube.com/playlist?list=PLu0W_9lII9agpFUAlPFe_VNSlXW5uE0YL)
- Practice: [HackerRank Python](https://www.hackerrank.com/domains/python) · [Java](https://www.hackerrank.com/domains/java) · [Replit Python](https://replit.com/languages/python3) · [Replit C++](https://replit.com/languages/cpp)

**3. Data Structures & Algorithms (10%)**

- English: [Abdul Bari algorithms](https://www.youtube.com/playlist?list=PLDN4rrl48XKpZkf03iYFl-O29szjTrs_O) · [NeetCode DSA](https://www.youtube.com/playlist?list=PLot-Xpze53leF0FeHz2X0aG3zd0mr1AW_)
- Hindi: [Striver A2Z DSA](https://www.youtube.com/playlist?list=PLgUwDviBIf0oF6QL8m22w1hIDC1vJ_BHz) · [Code With Harry DSA](https://www.youtube.com/playlist?list=PLu0W_9lII9ahIappRPN0MCAgtOu3lQjQi)
- Practice: [LeetCode problemset](https://leetcode.com/problemset/) · [VisuAlgo](https://visualgo.net/en)

**4. Databases (10%)**

- English: [freeCodeCamp SQL](https://www.youtube.com/watch?v=HXV3zeQKqGY) · [Database design & normalization](https://www.youtube.com/watch?v=ztHopE5Wnpc)
- Hindi: [Gate Smashers DBMS](https://www.youtube.com/playlist?list=PLxCzCOWd7aiFAN6I8CuViBuCdJgiOkT2Y) · [Code With Harry SQL](https://youtu.be/yE6tIle64tU)
- Practice: [SQLZoo](https://sqlzoo.net/wiki/SQL_Tutorial) · [LeetCode SQL](https://leetcode.com/problemset/?topicSlugs=database&difficulty=EASY)

**5. Software Engineering (10%)**

- English: [Fireship design patterns](https://www.youtube.com/watch?v=tv-_1er1mWI) · [CrashCourse SE](https://www.youtube.com/watch?v=O753uuutqH8)
- Hindi: [Gate Smashers SE](https://www.youtube.com/playlist?list=PLxCzCOWd7aiEed7SKZBnC6ypFDWYLRvB2) · [5 Minutes Engineering](https://youtu.be/Wnk_pArBylM)
- Practice: [Sanfoundry SE MCQs](https://www.sanfoundry.com/software-engineering-questions-answers/) · [GeeksForGeeks SE](https://www.geeksforgeeks.org/software-engineering/)

**6. Web Development (10%)**

- English: [Traversy HTML/CSS](https://www.youtube.com/watch?v=UB1O30fR-EE) · [Traversy JavaScript](https://www.youtube.com/watch?v=hdI2bqOjy3c)
- Hindi: [Code With Harry web dev](https://www.youtube.com/playlist?list=PLu0W_9lII9agiCUZYRsvtGTXdxkzPyItg) · [Apna College JavaScript](https://www.youtube.com/playlist?list=PLGjplNEQ1it_oTvuLRNqXfz_v_0pq6unW)
- Practice: [freeCodeCamp Responsive Web Design](https://www.freecodecamp.org/learn/responsive-web-design-v9) · [The Odin Project](https://www.theodinproject.com/paths/foundations/courses/foundations)

**7. Computer Networks & Cloud Computing (10%)**

- English: [NetworkChuck CCNA](https://www.youtube.com/playlist?list=PLIhvC56v63IJVXv0GJcl9vO5Z6znCVb1P) · [PowerCert](https://www.youtube.com/playlist?list=PL7zRJGi6nMRzHkyXpGZJg3KfRSCrF15Jg)
- Hindi: [Gate Smashers CN](https://www.youtube.com/playlist?list=PLxCzCOWd7aiGFBD2-2joCpWOLUrDLvVV_) · [Geeky Hub CN](https://www.youtube.com/playlist?list=PLKWMn2eUhI2Bf5bp3hrK02hBdEGqTQRBB)
- Practice: [Cisco Packet Tracer](https://www.netacad.com/courses/packet-tracer) · [GeeksForGeeks CN](https://www.geeksforgeeks.org/computer-network-tutorials/)

**8. AI / ML & Data Analytics (10%)**

- English: [StatQuest ML](https://www.youtube.com/playlist?list=PLblh5JKOoLUICTaGLRoHQDuF_7q2GfuJF) · [freeCodeCamp ML](https://www.youtube.com/watch?v=i_LwzRVP7bg)
- Hindi: [Krish Naik ML](https://www.youtube.com/playlist?list=PLZoTAELRMXVPBTrWtJkn3wWQxZkmTXGwe) · [CampusX Data Science](https://www.youtube.com/playlist?list=PLKnIA16_RmvbAlyx4_rdtR66B7EHX5k3z)
- Practice: [Kaggle Learn](https://www.kaggle.com/learn) · [Google Colab](https://colab.research.google.com)

**9. Operating Systems (5%)**

- English: [Neso Academy OS](https://www.youtube.com/playlist?list=PLBlnK6fEyqRiVhbXDGLXDk_OQAeuVcp2O) · [freeCodeCamp OS](https://youtu.be/yK1uBHPdp30)
- Urdu/Hindi: [Gate Smashers OS](https://www.youtube.com/playlist?list=PLxCzCOWd7aiGz9donHRrE9I3Mwn6XdP8p) · [Recluze OS](https://www.youtube.com/playlist?list=PLnd7R4Mcw3rLVqVWxTlC99FeDbzjJZO-F)
- Practice: [GeeksForGeeks OS quizzes](https://www.geeksforgeeks.org/quizzes/quiz-on-operating-system-basics/) · [Sanfoundry OS MCQs](https://www.sanfoundry.com/operating-system-questions-answers/)

**10. Cyber Security (5%)**

- English: [John Hammond](https://www.youtube.com/playlist?list=PL1H1sBF1VAKVoU6Q2u7BBGPsnkn-rajlp) · [NetworkChuck ethical hacking](https://www.youtube.com/playlist?list=PLIhvC56v63IIJZRa3lzK6IeBQOH_VFjUQ)
- Hindi: [Bitten Tech](https://www.youtube.com/@BittenTech/playlists) · [Gate Smashers security](https://www.youtube.com/playlist?list=PLxCzCOWd7aiGFBD2-2joCpWOLUrDLvVV_)
- Practice: [TryHackMe Pre-Security](https://tryhackme.com/path/outline/presecurity) · [PortSwigger Web Security Academy](https://portswigger.net/web-security/all-labs)

## 8. Communities

- [Facebook — NSCT HEC: National Skills Competency Test](https://www.facebook.com/groups/nscthec/) — the main student group.
- [Facebook — NSCT 2027 for Computing & IT Programs](https://www.facebook.com/groups/7564913903578158/) — 2027 notices and material sharing.
- [Reddit r/developersPak — open-source NSCT resource thread](https://www.reddit.com/r/developersPak/comments/1s77sud/built_a_free_opensource_nsct_2026_prep_resource/).
- [Reddit r/Students — NSCT study group thread](https://www.reddit.com/r/Students/comments/1s41u9b/anyone_preparing_for_the_hec_national_skill/) (also posted in [r/LahoreSocial](https://reddit.com/r/LahoreSocial/comments/1s41nfj/anyone_preparing_for_the_hec_national_skill)).
- [Reddit r/HEC — resource announcement](https://www.reddit.com/r/HEC/comments/1s7at4r/built_a_free_opensource_nsct_2026_prep_resource).
- [CS Connect Pakistan](https://csconnect.pk/join) — broad CS student community with NSCT discussion and Telegram channels.
- [LinkedIn — Mohsin Ali Solangi's NSCT 2027 post](https://www.linkedin.com/posts/mohsinalisolangi_nsct2027-nsct-sourceaz-activity-7525135060014948352-Yxn-).

## 9. Study plan & strategy

See the full [8-week study plan](docs/STUDY-PLAN.md). Short version:

1. **Day 1** — read the [2027 framework PDF](https://www.hec.gov.pk/english/HECAnnouncements/Documents/NSCT/NSCT%202027%20-%20%20Framework%2C%20Design%20and%20Specification.pdf) and [competency list](https://nsct.hec.gov.pk/AreasOfCompetencies), then take a baseline timed mock. Record per-area scores.
2. **Weeks 1–5** — cover all 10 Section-I core courses + your programme's 3 Section-II Domain Core courses (25% of Part A). For each topic: notes → topic MCQs → log every mistake.
3. **Weeks 6–7** — 2–3 full timed mocks/week; practice one Part B prompt-writing task (30 min, C1–C5 rubric); revise the error log, not whole subjects.
4. **Week 8** — cheat sheets/flashcards, one final mock, light revision. Confirm roll-number slip/centre with your focal person.

**Prioritisation tip:** 2026 averages were weakest in OS (33.8), Networks (39.6), DSA (40.2) and Databases (42.3) — easy marks if revised. Also don't ignore Part B (prompt writing) — it's new in 2027.

## Duplicates & low-value resources

- [C0de-N1nja/NSCT-Preparation](https://github.com/C0de-N1nja/NSCT-Preparation) and the [DEV article](https://dev.to/muhammad_rehan_2412/nsct-2026-complete-preparation-guide-free-mcq-bank-study-resources-all-10-subjects-2763) are the **same 2,170-question bank** — use one, not both.
- [nsctprep.com](https://nsctprep.com) and [nscttest.com](https://nscttest.com) also reuse that 2,170-question core. Their unique value is the **mock engine and interactive tools**, not new questions.
- Scribd/Studocu "NSCT 2026" documents appear to be reuploads of the community bank. Avoid paying.
- T4Tutorials' landing-page dates still refer to 2026 — use its topic MCQs, not its dates.
- Any "official past paper", "confirmed passing mark" or paid registration offer that is not on `nsct.hec.gov.pk` or your university is a red flag.

## Contributing

Found a better resource, a dead link, or a new 2027 notice? See [CONTRIBUTING.md](CONTRIBUTING.md) for the entry format and verification checklist. Keep entries free-first, source-backed and clearly marked unofficial.

## Disclaimer & license

Unofficial and community-maintained. No affiliation with HEC or its partners. Resources are owned by their respective authors; this list only links to them. Licensed under [MIT](LICENSE).
