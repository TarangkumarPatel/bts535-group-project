# Privacy-First Local Knowledge Base
### Group 4 | BTS535 Final Presentation

Tarangkumar Janakkumar Patel · Jaishnav Prasad · Festus Sabu · Faith Sam

---

## 1. The Problem

- People want AI to search and answer questions about their documents, notes and code.
- Most AI tools send these files to the cloud.
- That is a privacy risk, and many companies ban cloud AI tools for this reason.
- So the people who need AI help the most often cannot use it safely.

---

## 2. Our Solution

A **desktop app that works fully offline**:

- Add a folder from your computer (PDF, Word, Markdown, text and code files).
- Ask questions in plain language and get answers **with the files and passages they came from**.
- Ask how your code works and generate new code in your project's style.
- **No data ever leaves the computer.** No internet or subscription needed after setup.

**Tech:** Python, FastAPI, Ollama (local AI), ChromaDB, React, TypeScript, Tauri

---

## 3. Why Approve This Project?

- **Privacy:** safe for confidential, personal and company files.
- **Low running cost:** free, open-source tools and no cloud fees.
- **Useful for many people:** students, developers, researchers and professionals.
- **Clear plan:** 8 sprints, a fixed budget, and known risks with a plan for each one.

---

## 4. How We Will Build It: Scrum

- Team of 4: Scrum Master, Backend and AI Developer, Frontend Developer, QA Tester
- **8 sprints of 2 weeks** (16 weeks)
- Work is tracked in GitHub Issues and pull requests, and every change is reviewed by a teammate.
- User stories were mapped in Miro into an MVP release and a backlog.

---

## 5. Work Breakdown Structure

![WBS](images/WBS.png)

6 deliverables: Project Management, File Indexing, Question Answering, Code Assistant, Desktop App, and Testing and Documentation.

---

## 6. Schedule: Gantt Chart

![Gantt Chart](images/Gantt.png)

**Critical path (red):** Charter → Backlog → Repo Setup → File Readers → Embeddings → Vector Database → Search → Answers with Sources → Codebase Q&A → Code Generation → Installer → Final Demo

A delay on any red task delays the whole project.

---

## 7. Stakeholders

![Stakeholder Matrix](images/Stakeholder_Matrix.png)

- **Manage closely:** Project Sponsor and Scrum Master
- **Keep satisfied:** Privacy Advisor and IT Support
- **Keep informed:** the developers and end-user beta testers

---

## 8. Communications Plan

| Who | How often | How |
|-----|-----------|-----|
| Project Sponsor | Weekly status, plus a review every sprint | Email and in person |
| Development team | Daily stand-up | MS Teams and GitHub |
| Privacy Advisor | Every sprint | Email and a short meeting |
| IT Support | Monthly, or when needed | Email and IT ticket |
| End users (beta testers) | Monthly from Sprint 5 | Survey and email |
| Open-source maintainers | When needed | GitHub Issues |

More power and interest means more frequent contact.

---

## 9. Preliminary Budget (CAD)

| Cost | Amount |
|------|--------|
| Personnel (6 Scrum roles × 8 sprints, Job Bank Toronto wages) | $133,139.20 |
| Fixed costs (Mac mini test machine, macOS and Windows installer signing) | $1,446.32 |
| Contingency (15%) | $20,187.83 |
| **Total** | **$154,773.35** |

All the main software is free and open source.

---

## 10. Risks

![Risk Matrix](images/Risk_Matrix.png)

---

## 11. Top Risks and Mitigation

| Risk | Plan |
|------|------|
| R1: The local AI model is too slow on normal laptops | Test small, fast models early, and let users choose a lighter model |
| R2: Wrong or made-up AI answers | Always show sources, and only answer from the user's files |
| R4: The installer fails on some systems | Test on Windows, macOS and Linux every sprint, and sign the installers |
| R5: A team member is unavailable | Share knowledge in code reviews, and keep tasks small |
| R7: Data leaves the computer by mistake | Check network traffic during testing, and turn off tracking in libraries |

---

## 12. Summary

- A **private, offline AI assistant** for your own files and code
- **16 weeks, 4 people, $154,773.35** with a 15% contingency
- Clear schedule, stakeholders and risk plan

### We ask for approval to start the project.

**Questions?**
