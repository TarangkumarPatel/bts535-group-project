# Project Charter
 
**Project:** Privacy-First Local Agentic Knowledge Base and Code Synthesizer
 
**Group:** Group 4
 
---
 
## 1. Charter Introduction
 
### 1.1 Document Change Control
 
All changes to this charter are made through GitHub. To change the charter, a team member opens an issue that explains the change, makes the change on a separate branch, and opens a pull request that links the issue. At least one other team member must review and approve the pull request before it is merged into `main`. No changes are committed directly to `main`.
 
Every time a change is merged, the version history table below is updated. Small changes, like fixing typos or formatting, increase the minor version (for example, 1.0 to 1.1). Bigger changes to the scope, milestones, deliverables or cost increase the major version (for example, 1.1 to 2.0) and must be approved by the Project Sponsor.
 
| Version | Date | Description of Change | Author | Approved By |
|---------|------|-----------------------|--------|-------------|
| 0.1 | 23/10/2026 | First draft: charter template and Section 1.1 (Festus), 1.2 and 1.3 (Tarang), 2.1 (Faith), 2.4 and 2.5 (Jaishnav) | Group 4 | Group 4 |
 
### 1.2 Executive Summary
 
Many people want to use AI to search and ask questions about their documents, notes and code. However, most AI tools send this data to the cloud. This is a problem for anyone who works with private or confidential files, and some companies do not allow cloud AI tools at all for this reason.
 
Our project is a desktop app that lets users add folders from their own computer and ask questions about those files in plain language. Everything runs on the user's computer using local AI models, so no data leaves the machine and no internet connection is needed after setup. The app shows which files each answer came from, so users can check that the answer is correct. It can also help developers understand their codebase and generate new code that fits their existing project.
 
The project will be built by the four members of Group 4 using Scrum, with all work tracked on GitHub. It uses free and open-source tools, so there are no licence or cloud costs. The project will be successful if we deliver a working desktop app that can add a folder, answer questions from those files with sources, and run fully offline.
 
### 1.3 Authorization
 
This charter authorizes Group 4 to start the project and to use the team's time and the tools listed in this charter to complete it.
 
**Project Sponsor:** Junlian Xiang, Professor, BTS535, Seneca Polytechnic
 
**Project Team:** Tarangkumar Janakkumar Patel, Jaishnav Prasad, Festus Sabu, Faith Sam
 
**Approval Date:** Pending approval
 
---
 
## 2. Project Overview
 
### 2.1 Project Summary
 
People often have a lot of files on their computer, such as documents, notes and code, and finding information in them by hand takes a long time. AI assistants can help, but most of them upload files to cloud servers, need an internet connection, and often cost a monthly fee. Because of privacy and security concerns, many students, developers and companies cannot or will not use them with their private files.
 
This project will build a privacy-first desktop app that works fully offline. Users choose folders on their computer, and the app reads the files (PDF, Word, Markdown, text and code files) and stores them in a local vector database. When the user asks a question, the app finds the most relevant parts of their files and uses a local AI model (through Ollama) to write an answer, showing which files and passages it used. For harder tasks, such as comparing documents or tracing how code works, the app uses AI agents that can take several steps to reach an answer. Developers can also ask questions about their codebase and generate new code that follows the style of their existing project.
 
The app will be built with Python and FastAPI for the backend, LangChain or LlamaIndex for the AI workflows, ChromaDB or LanceDB for local storage, and React with TypeScript inside Tauri for the desktop app. The main users who will benefit are students, developers, researchers and professionals who want the help of AI without giving up the privacy of their data.
 
### 2.3 Project Scope
 
#### Work Breakdown Structure
 
![Work Breakdown Structure](images/WBS.png)
 
Our WBS is deliverable-based. Each branch is one main deliverable of the project, and each box under it is a work package that the team can plan, build and test on its own. All the work in the project is included, and no work package appears twice.
 
**1. Project Management**
- **1.1 Project Charter:** the document that describes the project's goals, scope, milestones, deliverables, team, risks and costs.
- **1.2 Product Backlog and User Story Map:** the user stories in GitHub Issues and the story map in Miro.
- **1.3 Sprint Plans and Reviews:** the plan for each sprint and the review at the end of it.
- **1.4 GitHub Repository Setup:** the repository with the README, Working Agreement and Definition of Done.
 
**2. File Indexing Module**
- **2.1 Folder Selection:** the feature that lets the user choose which folders on their computer the app can read.
- **2.2 File Readers (PDF, Word, Text, Code):** the readers that open each supported file type and pull out its text.
- **2.3 Text Chunks and Embeddings:** the step that splits the text into small pieces and turns each piece into numbers the app can search.
- **2.4 Local Vector Database:** the database on the user's computer where the pieces are saved, so nothing is sent to the cloud.
 
**3. Question Answering Engine**
- **3.1 Local AI Model Setup (Ollama):** the local AI model that runs on the user's computer through Ollama.
- **3.2 Search and Retrieval:** the search that finds the parts of the user's files that best match the question.
- **3.3 Answers with Sources:** the answer written by the local AI model, shown with the files and passages it came from.
- **3.4 Chat History:** the saved past chats that the user can open again later.
 
**4. Code Assistant**
- **4.1 Codebase Questions and Answers:** the feature that lets developers ask questions about their codebase and get answers that point to the files and functions involved.
- **4.2 Code Generation:** the feature that writes new code that follows the style and structure of the user's existing project.
- **4.3 Function Usage Finder:** the feature that shows where a function or class is defined and everywhere it is used in the codebase.
 
**5. Desktop Application**
- **5.1 Chat Screen:** the main screen where the user types questions and reads the answers.
- **5.2 Sources Sidebar:** the sidebar that lists the user's added folders and shows the files and passages used for each answer.
- **5.3 Settings and Error Messages:** the settings page (for example, choosing the AI model and managing folders) and clear messages when something goes wrong.
- **5.4 Installer:** a single installer that sets up the app and the local AI model, so it works fully offline after setup.
 
**6. Testing and Documentation**
- **6.1 Unit Tests:** tests for the backend and frontend that check that each part of the app works as expected.
- **6.2 CI Pipeline (GitHub Actions):** a workflow that runs the tests automatically on every pull request.
- **6.3 User Guide:** a simple guide that shows users how to install the app, add folders and ask questions.
- **6.4 Final Report and Demo:** the final report on the project's results and the demo of the finished app.
 
### 2.4 Milestones
 
**Project Milestones**
 
1. **Project Charter Approved**
   The Project Sponsor approves the project charter, and the team can start the project.
 
2. **Product Backlog and User Story Map Completed**
   User stories are written for all users of the system, mapped in Miro and added to GitHub as issues.
 
3. **Development Environment Set Up**
   The FastAPI backend and the React and Tauri frontend are set up and running, and GitHub Actions runs the tests automatically.
 
4. **File Reading and Indexing Working**
   Users can add a folder, and the app reads the supported files and saves them in the local vector database.
 
5. **Question Answering Working (MVP)**
   Users can ask a question and get an answer from the local AI model, with the files and passages it came from.
 
6. **Code Assistant Features Working**
   Developers can ask questions about their codebase and generate new code based on their existing files.
 
7. **Desktop App Packaged**
   The app is packaged as a single installer and works fully offline after setup.
 
8. **Testing Completed**
   All tests pass, and the completed user stories meet the team's Definition of Done.
 
9. **Final Demo and Project Closure**
   The team presents the final app, hands in the final documents, and the project is closed.
 
#### Gantt Chart
 
![Gantt Chart](images/Gantt.png)
 
The project runs for **8 sprints of 2 weeks each (16 weeks)**. Each bar is a work package from the WBS in Section 2.3.
 
**Critical path (red bars):** 1.1 Project Charter → 1.2 Product Backlog and User Story Map → 1.4 GitHub Repository Setup → 2.2 File Readers → 2.3 Text Chunks and Embeddings → 2.4 Local Vector Database → 3.2 Search and Retrieval → 3.3 Answers with Sources → 4.1 Codebase Questions and Answers → 4.2 Code Generation → 5.4 Installer → 6.4 Final Report and Demo.
 
These 12 work packages add up to the full 16 weeks, so a delay in any of them delays the whole project. The blue tasks have slack, so they can move a little without changing the end date.
 
### 2.5 Deliverables
 
**Project Deliverables**
 
1. **Project Charter**
   This document, which describes the project's goals, scope, milestones, deliverables, team, risks and costs.
 
2. **Product Backlog and User Story Map**
   The list of user stories in GitHub Issues and the user story map in Miro.
 
3. **GitHub Repository**
   The project's source code with its README, Working Agreement and Definition of Done.
 
4. **File Reading and Indexing Module**
   The part of the app that reads PDF, Word, Markdown, text and code files and saves them in the local vector database.
 
5. **Question Answering Engine**
   The part of the app that finds the relevant parts of the user's files and uses a local AI model to answer questions, with sources.
 
6. **Code Assistant Features**
   Features that answer questions about a codebase and generate new code that fits the user's project.
 
7. **Desktop Application**
   The finished app with a chat area and a sidebar that lists the user's folders, built with React, TypeScript and Tauri.
 
8. **Installer**
   A single installer that sets up the app so users do not need to install any other tools themselves.
 
9. **Tests and CI Pipeline**
   Unit tests for the backend and frontend, and a GitHub Actions workflow that runs them on every pull request.
 
10. **Documentation and Final Report**
    A user guide, technical documentation of how the system works, and a final report on the project's results.
 
### 2.6 Project Cost Estimate
 
This is a preliminary budget for the project, assuming a Scrum framework. It uses the same timeline as the Gantt chart in Section 2.4: **8 sprints of 2 weeks each**. All amounts are in Canadian dollars (CAD). We assume a work day of 7.5 hours and 10 working days per sprint.
 
#### 2.6.1 Personnel Cost

The team follows Scrum with four roles. Each member works 75 hours per sprint (7.5 hours × 10 working days). Rates are the Ontario median hourly wages from the Government of Canada Job Bank for the closest matching occupation (NOC code shown).

| **Role** | **Hourly Rate** | **Hours per Sprint** | **Allocation (%)** | **Sprint Burn Rate** |
|----------|-----------------|----------------------|--------------------|----------------------|
| Scrum Master (NOC 20012) [1] | $66.67 | 75 | 50% | $2,500.13 |
| Backend and AI Developer (NOC 21232) [2] | $48.08 | 75 | 100% | $3,606.00 |
| Frontend Developer (NOC 21232) [2] | $48.08 | 75 | 100% | $3,606.00 |
| QA and DevOps Specialist (NOC 22222) [3] | $37.98 | 75 | 100% | $2,848.50 |
| **Total** | | | | **$12,560.63** |

**Total Personnel Cost**

| **Description** | **Value** |
|-----------------|-----------|
| Sprint Burn Rate | $12,560.63 |
| Number of Sprints | 8 |
| **Total** | **$100,485.04** |

**References**

[1] Government of Canada Job Bank, "Wages: Computer Projects Manager (NOC 20012)," updated Nov. 19, 2025. https://www.jobbank.gc.ca/marketreport/wages-occupation/1452/geo9219

[2] Government of Canada Job Bank, "Wages: Software Developer (NOC 21232)," updated Nov. 19, 2025. https://www.jobbank.gc.ca/marketreport/wages-occupation/22548/ca

[3] Government of Canada Job Bank, "Wages: Systems Testing Technician (NOC 22222)," updated Nov. 19, 2025. https://www.jobbank.gc.ca/marketreport/wages-occupation/3954/ON

[4] K. Schwaber and J. Sutherland, "The Scrum Guide," 2020. https://scrumguides.org/scrum-guide.html

#### 2.6.2 Fixed Cost
 
Fixed costs are one-time costs that do not change with the number of hours the team works. All the software and tools in this project are free and open-source, so there are no licence or cloud costs. The only fixed costs are for testing and releasing the app.
 
| Item | Description | Cost (CAD) |
|------|-------------|-----------:|
| Software and tools | Python, FastAPI, LangChain or LlamaIndex, ChromaDB or LanceDB, React, TypeScript, Tauri and Ollama are free and open-source | $0 |
| GitHub and Miro | GitHub (repository, Issues, Actions) and Miro free plans | $0 |
| Test computer | A mid-range laptop (16 GB RAM) to test the installer and local AI models on a clean machine | $1,200 |
| External SSD (1 TB) | Storage for test files, sample codebases and backups | $150 |
| Code signing certificate (1 year) | Lets the installer run on Windows and macOS without security warnings | $500 |
| **Total Fixed Cost** | | **$1,850** |
 
Team members use their own computers for development, so these are not included as a project cost.
 
#### 2.6.3 Contingency

A contingency fund is added to cover unexpected costs, such as delays on the critical path, extra work on the local AI model, or price changes for equipment. We use 15% of the personnel and fixed costs, which is the top of the typical 10% to 15% range [5]. We chose the top of the range because building a fully offline AI app is new to the team and has more uncertainty.

| **Description**   | **Percentage** | **Personnel + Fixed Costs** | **Total Contingency** |
|-------------------|----------------|-----------------------------|-----------------------|
| Contingency Funds | 15%            | $102,335.04                 | **$15,350.26**        |

**References**

[5] "7.14 Contingency Funds," in *Strategic Project Management: Theory and Practice for Human Resource Professionals*, eCampusOntario Pressbooks. https://ecampusontario.pressbooks.pub/hrstrategicprojectmanagementtheory/chapter/7-14-contingency-funds/

#### 2.6.4 Total Estimated Cost

The total estimated cost is the sum of the personnel cost (Section 2.6.1), the fixed cost (Section 2.6.2) and the contingency (Section 2.6.3), for the 8 sprints shown in the Gantt chart.

| **Cost Category**        | **Amount**      |
|--------------------------|-----------------|
| Total Personnel Cost     | $100,485.04     |
| Total Fixed Cost         | $1,850.00       |
| Total Contingency (15%)  | $15,350.26      |
| **Total Estimated Cost** | **$117,685.30** |
 
### 2.7 Dependencies
 
To be completed in a later workshop.
 
### 2.8 Project Risks, Assumptions, and Constraints
 
#### 2.8.1 Risks

##### Risk Register

| **Risk ID** | **Description** | **Likelihood** | **Impact** | **Risk Owner** |
|-------------|-----------------|----------------|------------|----------------|
| R1 | The local AI model runs too slowly on normal laptops without a strong graphics card, so answers take too long. | High | High | Festus Sabu |
| R2 | The AI gives wrong or made-up answers that are not based on the user's files. | Medium | High | Festus Sabu |
| R3 | Some files cannot be read correctly, such as scanned PDFs, password-protected files or unusual Word formatting. | Medium | Medium | Faith Sam |
| R4 | The desktop installer does not work on some computers or operating systems (Windows, macOS or Linux). | Medium | High | Jaishnav Prasad |
| R5 | A team member is unavailable for a while (exams, part-time jobs or illness), which delays sprint work. | High | Medium | Tarangkumar Patel |
| R6 | New features keep being added beyond the planned MVP (scope creep), so the team runs out of time. | Medium | Medium | Tarangkumar Patel |
| R7 | A library or tool sends user data outside the computer by mistake (for example, usage tracking), which breaks the app's privacy promise. | Low | High | Faith Sam |
| R8 | An open-source library we depend on (such as LangChain or ChromaDB) changes or breaks after an update. | Medium | Low | Jaishnav Prasad |
| R9 | Hardware for testing (the Mac mini) costs more than planned in the budget. | Low | Low | Tarangkumar Patel |

##### Probability and Impact Matrix

![Probability and Impact Matrix](images/Risk_Matrix.png)

The matrix places each risk from the Risk Register by its **likelihood** (vertical) and its **impact** (horizontal). The colour of each box shows how urgently the team needs to respond.

- **High priority (red, act now):** R1 (local AI model too slow), R2 (wrong or made-up AI answers), R4 (installer fails on some systems) and R5 (team member unavailable). We test the app on normal laptops every sprint, make answers show which files they came from, test the installer on Windows, macOS and Linux, and share tasks so another member can cover.
- **Medium priority (yellow, plan a response):** R3 (some files cannot be read), R6 (scope creep) and R7 (data leaves the computer). We have a plan for each and review them at every sprint review.
- **Low priority (green, monitor):** R8 (open-source library changes) and R9 (hardware costs more). We keep an eye on these and act only if they get worse.
 
#### 2.8.2 Assumptions
 
To be completed in a later workshop.
 
#### 2.8.3 Constraints
 
To be completed in a later workshop.
 
---
 
## 3. Project Organization
 
### 3.1 Stakeholder Register

| **Name** | **Position** | **Internal / External** | **Project Role** | **Email** |
|----------|--------------|-------------------------|------------------|-----------|
| Junlian Xiang | Professor, BTS535, Seneca Polytechnic | Internal | Project Sponsor | junlian.xiang@senecapolytechnic.ca |
| Tarangkumar Janakkumar Patel | Student, Seneca Polytechnic | Internal | Scrum Master and Developer | tjpatel5@myseneca.ca |
| Festus Sabu | Student, Seneca Polytechnic | Internal | Backend and AI Developer | fsabu@myseneca.ca |
| Jaishnav Prasad | Student, Seneca Polytechnic | Internal | Frontend and Desktop App Developer | jprasad3@myseneca.ca |
| Faith Sam | Student, Seneca Polytechnic | Internal | QA Tester and Documentation Lead | fsam3@myseneca.ca |
| Linda Chen | Privacy and Security Advisor | Internal | Privacy Reviewer | linda.chen@example.com |
| Rachel Morgan | IT Support Analyst | Internal | IT Support (lab machines and software installs) | rachel.morgan@example.com |
| Daniel Kim | Software Developer | External | End User (Developer) and Beta Tester | daniel.kim@example.com |
| Priya Nair | University Researcher | External | End User (Researcher) | priya.nair@example.com |
| Alex Rivera | Open-Source Community Maintainer | External | Third-Party Tool Provider (Ollama and AI libraries) | alex.rivera@example.com |

### 3.2 Stakeholder Analysis Matrix

![Stakeholder Analysis Matrix](images/Stakeholder_Matrix.png)

The matrix places every stakeholder from the Stakeholder Register by their **power** over the project (vertical) and their **interest** in it (horizontal). The colour of each name shows their **attitude** toward the project.

- **Manage Closely (high power, high interest):** Junlian Xiang (Project Sponsor) and Tarangkumar Patel (Scrum Master). Both support the project and are involved in every major decision.
- **Keep Satisfied (high power, low interest):** Linda Chen (Privacy Advisor) has concerns about how an AI app handles personal files, so we must show her that all data stays on the user's computer. Rachel Morgan (IT Support) is neutral and only needs to approve software installs.
- **Keep Informed (low power, high interest):** the developers Festus Sabu, Jaishnav Prasad and Faith Sam, and Daniel Kim (End User, Developer). All of them support the project.
- **Monitor (low power, low interest):** Priya Nair (End User, Researcher) and Alex Rivera (Open-Source Maintainer). Both are neutral.

### 3.3 Stakeholder Communications Analysis

Stakeholders with higher power and interest are contacted more often.

| Information                      | Owner                     | Audience                                                        | Schedule                          | Channel                    |
|----------------------------------|---------------------------|-----------------------------------------------------------------|-----------------------------------|----------------------------|
| Daily Stand-up                   | Scrum Master              | Backend and AI Developer, Frontend Developer, QA Tester | Daily (15 min)              | MS Teams                   |
| Project Status Report            | Scrum Master              | Project Sponsor                                                 | Weekly                            | Email                      |
| Sprint Review and Demo           | Development Team          | Project Sponsor, Scrum Master                                   | Biweekly (end of each sprint)     | In Person                  |
| Sprint Planning and Retrospective| Scrum Master              | Backend and AI Developer, Frontend Developer, QA Tester | Biweekly (start/end of sprint) | In Person               |
| Scope or Charter Change Approval | Scrum Master              | Project Sponsor                                                 | As needed                         | GitHub Pull Request, Email |
| Test and Build Results           | QA Tester  | Backend and AI Developer, Frontend Developer                    | Every pull request                | GitHub Actions             |
| Beta Testing Feedback            | Frontend Developer        | End Users (Students, Developers, Researchers)                   | Monthly (from Sprint 5)           | Online Survey, Email       |
| Privacy and Data Handling Review | Scrum Master | Privacy Advisor (Linda Chen) | Biweekly (end of each sprint) | Email, Short Meeting |
| Software Install and Lab Machine Requests | Scrum Master | IT Support (Rachel Morgan) | Monthly or as needed | Email, IT Service Ticket |
| Bug Reports and Feature Requests | Backend and AI Developer | Open-Source Maintainer (Alex Rivera) | As needed | GitHub Issues |
| Release and User Guide           | Scrum Master              | End Users (Students, Developers, Researchers)                   | End of Project                    | GitHub Release, Email      |
| Final Report and Demo            | Project Team              | Project Sponsor                                                 | End of Project                    | In Person                  |
 
---
 
## 4. Project References
 
To be completed in a later workshop.
 
---
 
## 5. Glossary and Acronyms
 
To be completed in a later workshop.
 
