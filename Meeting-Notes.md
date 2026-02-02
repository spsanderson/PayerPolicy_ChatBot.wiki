# Meeting 1
## Link - [Meeting 1 2026-01-27](https://app.twinmind.com/m/6a7db218-2f61-4538-a682-0aaf143a8b87)

# Revenue Cycle AI Chatbot Project - API Access Discussion

## Project Overview and API Access Request

* Steve (Manager of Applications, RevCycle) meeting with IT team about AI chatbot project

* Working with colleague Mayur on proof-of-concept AI applications for business office

* Primary goal: secure API access to Microsoft's language models instead of running local models

* Dennis (IT) scheduled meeting, invited John to discuss API implementation details

* Steve is co-owner of ClickUp account (reached out on behalf of Scott Mathesie and Tom Insinna)

## Payer Policy Chatbot Use Case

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

## Text-to-SQL Application

* Secondary project: natural language to SQL query translation

* Goal: democratize data access for business office staff without SQL knowledge

* Created mock dataset and local laptop app

  * Users ask questions in plain English

  * App translates to SQL and returns data

* More complex to implement than policy chatbot

  * Involves data on server behind firewall

  * Requires more robust security/governance framework

  * Needs thorough vetting before production deployment

## Organizational Context

* Stony Brook developing org-level roadmap/framework for AI implementations

* Steve and Mayur excited about potential applications

* Standing weekly meetings: Scott Brown and Scott Gedney, Frank (Thursdays 2:30)

* Tom Insinna may have filed related ticket requiring rerouting

## Technical Considerations Discussed

* API access is metered (usage-based billing)

* Need query caching strategy to minimize API calls and costs

* Understanding "fire hose isn't free" - cost management critical

* Local models too resource-intensive for production use

## Next Steps

* Steve to complete form/documentation this week

* Screenshot and ticket creation needed

* Team Dynamix ticket number 339686 - John will move along

---

# Meeting 2
## Link - [Meeting 2 2026-02-02](https://app.twinmind.com/m/883BDAB7-2436-4F21-B92B-F6810214BA35)


