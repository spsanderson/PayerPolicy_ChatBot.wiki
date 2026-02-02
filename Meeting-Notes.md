# Meeting 1
## Link - [Meeting 1 2026-01-27](https://app.twinmind.com/m/6a7db218-2f61-4538-a682-0aaf143a8b87)

### Revenue Cycle AI Chatbot Project - API Access Discussion

#### Project Overview and API Access Request

* Steve (Manager of Applications, RevCycle) meeting with IT team about AI chatbot project

* Working with colleague Mayur on proof-of-concept AI applications for business office

* Primary goal: secure API access to Microsoft's language models instead of running local models

* Dennis (IT) scheduled meeting, invited John to discuss API implementation details

#### Payer Policy Chatbot Use Case

* Business office constantly searches Google for payer policies (Anthem reimbursement policies, etc.)

* Current workflow inefficient: find policy PDFs, read through them, follow references to other policies

* Built local chatbot using downloaded small language model to query payer policies

  * Works but extremely slow (80 policy summaries took overnight)

  * Non-scalable due to massive RAM requirements

  * Not viable for deployment to business office staff

* Steve created R scripts to download all public payer policies to shared drive

  * Curating repository by removing non-RevCycle relevant policies

  * Successfully ran proof-of-concept summarization locally

* Vision: knowledge graph of policies allowing business office to interact/query efficiently

  * Speed up denials research and policy lookups

#### Text-to-SQL Application

* Secondary project: natural language to SQL query translation

* Goal: democratize data access for business office staff without SQL knowledge

* Created mock dataset and local laptop app

  * Users ask questions in plain English

  * App translates to SQL and returns data

* More complex to implement than policy chatbot

  * Involves data on server behind firewall

  * Requires more robust security/governance framework

  * Needs thorough vetting before production deployment

#### Organizational Context

* Developing org-level roadmap/framework for AI implementations

* Steve and Mayur excited about potential applications

* Standing weekly meetings: Frank and Scott (Thursdays 2:30)

#### Technical Considerations Discussed

* API access is metered (usage-based billing)

* Need query caching strategy to minimize API calls and costs

* Understanding "fire hose isn't free" - cost management critical

* Local models too resource-intensive for production use

#### Next Steps

* Steve to complete form/documentation this week

* Screenshot and ticket creation needed

---

# Meeting 2
## Link - [Meeting 2 2026-02-02](https://app.twinmind.com/m/883BDAB7-2436-4F21-B92B-F6810214BA35)

### Payer Policy Chatbot Development: GitHub Workflow and Architecture Discussion

#### Project Scope and Architecture Refinement

* Payer policy chatbot project workflow and specification review

* Removed Excel file processing support—all documents strictly PDFs per FR5 functional requirements

* Document upload interface restricted to developers only, not end users

  * Original specification incorrectly suggested users would upload 50 documents before asking questions

  * Use case misalignment noted: end users should use co-pilot for document-based queries

  * Upload functionality removed from user interface

* Vector database architecture decision: standalone database selected

  * PostgreSQL extension option unavailable (requires 2025 version, not currently supported)

  * Microsoft SQL Server vector support only in 2025 version

  * Standalone vector database confirmed as implementation approach

#### User Interface Design Updates

* Chat interface layout modifications

  * Chat box as primary interface component

  * Document panel on side (specific positioning TBD)

  * Chat history placement debated: bottom vs. left panel

  * Left panel determined more intuitive based on Perplexity and You.com patterns

* Inline citation system preferred

  * Perplexity model: numbered inline sources with click-through capability

  * You.com alternative: sources displayed in side panel

  * Final decision: inline citations with source indicators on screen

#### GitHub Workflow and Pull Request Issues

* Pull request not received in main repository

  * Changes pushed to contributor's fork, not issued as PR to main repo

  * No notifications received for supposed pull request

* Established new workflow protocol

  * Make changes locally

  * Commit to local repository

  * Issue pull request to main repository

  * Review and merge process

#### Development Methodology and AI-Assisted Documentation

* SPARC documentation framework utilized

  * Specification → Pseudo Code → Architecture → Refinement → Completion

  * All components created using AI tools (Copilot, Perplexity)

* Perplexity Pro subscription recommended for file-based queries

  * Upload example files as knowledge base

  * Sequential conversation: specification → pseudo code → architecture

  * Instruction files numbered 1-5 for ordered processing

* Awesome Prompts GitHub repository identified for Python development

  * Awesome Co-pilot repository contains task planning prompts

  * Can generate tasks from SPARK documents

  * Python-specific instructions available

  * Task planner can create implementation tasks from finalized specifications

#### Next Steps Assigned

* Review specification document from current section through pseudo code section

* Make necessary changes and commit locally

* Issue pull request for review and merge

#### Action Items
* [ ] Review payer policy chatbot specification from current section through pseudo code section
* [ ] Make specification changes locally and commit to repository
* [ ] Issue pull request to main repository for review
* [ ] Add Awesome Co-pilot prompts and Python instructions to repository
* [ ] Finalize SPARC documents for task generation
* [ ] Create implementation tasks using Python instructions from pseudo code

