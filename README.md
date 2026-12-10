# Sungpil Wang (왕성필)

**Ph.D. Candidate, KAIST Graduate School of Culture Technology** (expected Feb 2027) · Lecturer, Korea University

I measure what is hard to measure in text — narrative, association, and judgment in Korean literature — and use those measurements to evaluate what LLMs write and how they judge.

---

## Research

- **Measuring texts:** sentence-level surprisal and embedding trajectories as measures of how stories and poems unfold; word–color association from web-scale images
- **Evaluating LLMs:** what generative systems erase from human writing, when LLM judges agree with people, and what makes Korean hard for retrieval and dialogue
- **Statistics first:** every measure is checked for robustness — effect sizes, non-parametric tests, controlled regression, bootstrap intervals, reliability audits

---

## Papers and code

<!-- PUBLICATIONS:START — sync.py 가 생성. 직접 고치지 마세요 -->

| Paper | Venue | Status | Code |
|---|---|---|---|
| [Word-color association from large-scale online data: Methodology and applications](https://doi.org/10.1371/journal.pone.0360407) | PLOS ONE (SCIE) | Published | [Word_Color_Association](https://github.com/spWang317/Word_Color_Association) |
| [Information dynamics in compressed narratives: Five surprisal profiles and a fracture-and-leap cycle](https://doi.org/10.1016/j.physa.2026.132224) | Physica A: Statistical Mechanics and its Applications (SCIE) | Published | [Flash_Fiction_Analysis](https://github.com/spWang317/Flash_Fiction_Analysis) |
| [Geometric Differentiation of Korean Prose Poetry against Flash Fiction](https://doi.org/10.21203/rs.3.rs-8722451/v1) | Scientific Reports (SCIE) | Revision submitted · preprint linked | [ProsePoetry_against_FlashFiction](https://github.com/spWang317/ProsePoetry_against_FlashFiction) |
| Motifs of Korean Prose Poetry Seen by a Topic Model: A Reliability Audit and Critical Reading | Digital Scholarship in the Humanities (SSCI, A&HCI) | Submitted | [korean-prosepoem-reliability-audit](https://github.com/spWang317/korean-prosepoem-reliability-audit) |
| What Generative Systems Erase: Directed Narrowing of Subject Matter in Korean Prose Poetry | Digital Scholarship in the Humanities (SSCI, A&HCI) | Under review | [korean-prosepoem-llm-coverage](https://github.com/spWang317/korean-prosepoem-llm-coverage) |
| The Combined Word–Colour Dictionary (CWCD): Colour associations of 36,684 English words from 22 published methods | Behavior Research Methods (SSCI) | In preparation | Released with the paper |

**Under double-blind review or in preparation for ACL Rolling Review.** Titles are given as short topics and code stays private until the review decision.

| Topic | Venue | Status | Code |
|---|---|---|---|
| Evaluation of summarization and retrieval in Korean* | ACL Rolling Review | In preparation | Private — double-blind review; released after decision |
| Evaluation of generation quality in Korean* | ACL Rolling Review | In preparation | Private — double-blind review; released after decision |
| Korean dialogue benchmark* (co-author) | ACL Rolling Review | Under review | Private — double-blind review; released after decision |
| Korean system-message benchmark* (co-author) | ACL Rolling Review | In preparation | Private — double-blind review; released after decision |
| Narrative ending recognition in Korean* | ACL Rolling Review | In preparation | Private — double-blind review; released after decision |

<!-- PUBLICATIONS:END -->

---

## Projects

**[convergent-literature-search](https://github.com/spWang317/convergent-literature-search)** · *literature-review agent for convergent research*  
Takes a question that studies one field's object with another field's method, splits it into five branches (method, object theory, bridge, premises, judgement), searches KCI and OpenAlex, and checks that every answer sentence is backed by retrieved evidence. Comes with a web app for researcher trials and an MCP server that exposes the survey as tools.

**[flash-fiction-habit-engine](https://github.com/spWang317/flash-fiction-habit-engine)** · *core design of 서점초단편 (Bookstore of Short-Short Fiction), a service preparing for launch* · [website](https://chodanpyeon-landing.vercel.app)  
One piece of Korean flash fiction delivered each day, built solo as a full-stack service (Next.js → FastAPI → PostgreSQL pgvector, Redis). The daily pick is computed, not stored: a fixed-order candidate list hashed by user and date, drawn first from an expert-curated pool and later ranked by a taste vector. One event ledger of completions feeds streaks with forgiveness, the reading calendar and a royalty statement the recipient can recompute; a per-work licence flag decides how much text is served. Selected for KAIST OverEdge 2026.

**[typicality-metric-feedback](https://github.com/spWang317/typicality-metric-feedback)** · *retrospective of a stopped study*  
A typicality metric built from 2,542 Korean flash fictions was fed into a LangGraph revision agent (diagnose → feedback → revise → verify) and used to select drafts, with three LLM judges and a pre-registered analysis. The diagnostic changed revisions through its form rather than its content, and the metric separated human from model text by surface features rather than story progression, so the study was stopped. The repository keeps the design, the code and what went wrong.

**Other**
- [Korean_Flash_Fiction_RAG](https://github.com/spWang317/Korean_Flash_Fiction_RAG) — chunk-level retrieval-augmented generation over 2,900+ Korean flash fiction texts
- Broadcast speech separation and transcription · *private — output of a KOCCA-funded project (2023–2025)*. Demucs + Whisper pipeline for detecting literary works in 15 TV/radio channels

---

## Tools

`Python` `PyTorch` `Hugging Face Transformers` `sentence-transformers` `BERTopic` `vLLM` `bitsandbytes / QLoRA` `scikit-learn`  
`FAISS` `ChromaDB` `BM25` `PostgreSQL + pgvector` `FastAPI` `Next.js` `Docker`  
`Whisper` `Demucs` `KSS` `Mecab` `Kiwi` `Git` `Linux GPU servers` `LaTeX`

---

## Teaching

- **Korea University**, College of Liberal Arts — *Applied Digital Humanities* (lecturer, 2025–)
- Digital Humanities Winter School, KAIST (2023) and Korea University (2024) — teaching assistant
- Invited talks: "AI and Literature" (Daejeon Science Festival, 2023), "Korean AI Data Science" (Sungkyunkwan University, 2022)

---

## Awards and selections

- **Grand Prize (KAIST President's Award)**, KAIST AI×Failure Idea Competition, 2026 — "The Cost of Erasing AI from the Definition of Art"
- **Grand Prize**, KAIST Failure Essay Competition, 2026 — "Papers That Could Not Be Rejected"
- **Selected**, KAIST OverEdge 2026 (AI-agent solo founder program, top 100)

---

## Education

- **Ph.D.** Culture Technology, KAIST (2022–2027, expected)
- **M.S.** Culture Technology, KAIST (2020–2022)
- **B.Eng.** Industrial Systems Engineering, with Culture & Arts Software and Creative Writing, Dongguk University (2015–2020)

---

📧 wangsp0317@kaist.ac.kr · 🌐 [spwang317.github.io](https://spwang317.github.io/)  
Full CV: [spwang317.github.io](https://spwang317.github.io/)
