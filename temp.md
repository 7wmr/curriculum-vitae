Evidence Snapshot (2026)
------------------------

Goal 1: Be bold on technology trends
------------------------------------

### Delivery — what I delivered

I supported the design of a Copilot-assisted migration dashboard hosted on Azure 2.0, using Kubernetes and platform PaaS services. The purpose was to give better visibility of decommissioning and redeployment progress and prove the strategic platform can host practical customer-facing tools. I provided the requirements for the solution and then advised the engineer on required features and further refinement. Using AI and integrations with Azure APIs and Azure billing, along with CMDB data extracted from ServiceNow, I built and continue to maintain a Cosmos DB dataset that shows the status of platforms and workloads being migrated or decommissioned. This has allowed us to report progress on simplification clearly to senior leadership.
I led discovery work to understand identity sprawl and shape the strategic IAM direction. This produced a detailed report on the status of GCP and Azure identities, along with custom roles and role assignments. This then fed into a detailed design proposal for restructuring and segregating the IAM solution by cloud and core platform teams, to mitigate current issues with failed Terraform workspaces and unclear resource ownership. The engineering work has now been split across the Azure and Google labs, with the service-principals solution engineered by me using Copilot support. This is now ready for migration of identities from the legacy solution by the end of the year.
I have also been directly involved in many of the new initiatives in Public Cloud, including deployment of an AI Foundry landing zone, deployment of Azure Container Apps, and deployment of additional Azure regions.

### Behaviour — how I delivered it

I have taken a very proactive position on the delivery of new technology into the bank. I am constantly looking for new use cases and technology solutions that we can use to improve the Azure platform for our customers. I remain a very technically hands-on engineering lead, and most of the solutions engineered by my team started from an initial design or PoC that I completed.
Luke Simmonds and I have set up a weekly Azure Forum call with other engineering leads and product owners to discuss new work that we are progressing, as well as new technologies that we think should be implemented. This has been a great asset in ensuring that we, as a platform, remain coordinated on what is required by our customers.
I am in constant contact with the Engineering platform teams, raising suggestions for features that we require and improvements to the platform that would better serve our customers. This includes simplification to archetype structures, changes to change-control requirements, and general adjustments to reduce the platform learning curve as much as possible.

Goal 2: Consolidate, merge and simplify
---------------------------------------

### Delivery — what I delivered

#### Landing zone simplification - tenant deletion (BBH, PDEV, DEV, DQIdentity)

I led simplification activity across legacy Azure tenants, including completed BBH decommissioning, and planned year-end retirement sequencing for PDEV and Dev subscriptions/resources. This has helped reduce the tenant estate towards the 2027 target of two tenants.

#### Environment simplification (in strategic platform)

I drove environment simplification in Azure 2.0, reducing environments from eight to six. This removed unnecessary platform complexity and made governance easier to manage. It resulted in deletion of legacy environments that were not aligned to consumer RTL environments, and in provisioning of new platform-development environments aligned to consumer environments in the same tenant to ensure feature parity.

#### Platform deletion (PCE done, DCX EOY, CNE in progress)

PCE platform decommissioning was completed (I was first told this would be decommissioned when I started at the bank as a consultant in 2019), with 81 subscriptions deleted and 44 workloads decommissioned, and the remainder migrated to the strategic Azure platform. In parallel, I progressed DCX year-end retirement planning by identifying workloads, agreeing migration paths with customers (SIMRA, AVD, FinOps, Private Cloud, Markets), and initiating migration across the full workload set. Only two workloads now remain, with the remaining platform resources scheduled for removal by year-end. CNE workloads have also started migration to strategic platforms, with Commercial and Homes (our primary customers) engaged and feeding requirements. I fed those requirements into other teams, including AKS, and we are now embedding into the AKS team to ensure delivery of required features. I have also joined their daily calls to drive simplification and automation of their Kubernetes solution to accelerate delivery.

#### Management group simplification design

I proposed and secured agreement from key stakeholders (security, architecture, and platform engineering) on a simplified management-group structure aligned across all tenants. The proposal was cloud-agnostic so it could be reused for the Google folder structure as well. I then documented the design before implementation by my team, ensuring a clear and consistent structure across all environments, with clear boundaries for IAM, security, and change-management controls.

### Behaviour — how I delivered it

I have been driving simplification and deletion across all Azure platforms, constantly pushing other engineering teams to clear down and take ownership of their resources. I have also worked through all subscriptions and resources currently deployed in Azure to ensure clear ownership of older deployments that were previously abandoned.
This has required me to build relationships with all of the other engineering leads and product owners to ensure that they are aligned to what we require and the overall objective.

Goal 3: Engineering excellence, AI and self-service
---------------------------------------------------

### Delivery — what I delivered

#### Azure DevOps provisioning

Working with the Solutions Lab, we identified a gap in the Harness use case that meant there was no strategic solution for running operational (runbook) pipelines. We therefore proposed the tactical use of Azure DevOps to mitigate this issue and support existing Azure customers who are using Azure DevOps in the legacy Azure platforms. I drafted an initial design with support from other engineering leads, and the core engineering was then completed by a team of two (me and another solutions engineer). This required extensive discussions with the GitHub team to secure approval for the applications that we required to integrate with GitHub repositories. This was finally agreed and signed off, allowing us to implement a self-serve solution via Backstage. The solution is tightly controlled, restricting the use of Azure DevOps Repos and Boards, and ensuring that customer management is performed through Terraform code. The solution has now been released, and new features are being added continually based on customer demand. We also built the capability for customers to deploy their service principals linked to their Azure DevOps project instance, so they can manage access within their own teams. There are therefore no external dependencies for delivery of their automations.

#### TenantDev design and delivery

I created the TenantDev design and delivery patterns hosted in the dt.lloydsbanking.com tenant after it was identified that legacy PCE customers could not deploy in a single tenant without introducing risk to production environments. This required coordinating with cloud architecture and seeking agreement from senior management. I proposed a simplified design that allowed reuse of the tooling clusters in the RTL tenant (one of the major delays to any environment delivery) and ensured that the environment pattern remained as consistent with RTL as possible. In addition, this new environment enabled import of the private cloud AVS solution into the strategic Azure platform (as it could not be migrated from its Azure tenant). The creation of this environment has been critical to the deletion of the PCE tenant and the planned deletion of the DCX tenant by the end of the year.

#### PolicyDev design and delivery

A major blocker to deletion of the PDEV tenant was the policy-testing solution, which needed to be migrated out of the legacy disconnected tenant, and new controls needed to be agreed and implemented. I worked with Security Architecture to fine-tune my initial design to ensure it met expectations. I then tasked one of my engineers (Olga) to build a self-serve solution that allowed customers to deploy non-compliant yet isolated resources into a subscription. They could then deploy policy changes to that subscription to perform negative testing (to confirm that policy correctly flags non-compliant resources). This solution was built and deployed via Backstage archetypes, massively reducing overhead for engineering teams, where they previously had to raise pull requests with security teams and wait for lengthy approvals. It should be noted that, as this is now managed by the platform engineering teams (i.e., they can deploy their own subscriptions via Backstage) and not centrally, we are no longer accountable for the cost of abandoned resources (this will save thousands per year for Public Cloud).

#### Migration dashboard design

I supported the design of a Copilot-assisted migration dashboard hosted on Azure 2.0, using Kubernetes and platform PaaS services. The purpose was to give better visibility of decommissioning and redeployment progress and prove the strategic platform can host practical customer-facing tools. I provided the requirements for the solution and then advised the engineer on required features and further refinement. Using AI and integrations with Azure APIs and Azure billing, along with CMDB data extracted from ServiceNow, I built and continue to maintain a Cosmos DB dataset that shows the status of platforms and workloads being migrated or decommissioned. This has allowed us to report progress on simplification clearly to senior leadership.

#### Azure Docs Self-service documentation and runbook journeys

I designed and built a central Backstage documentation framework so that we can host runbooks for our customers. This gave them a single place to access relevant documentation, with runbooks pulled together into customer journeys that are directly applicable to their use cases. In addition, I engaged with all other platform engineering teams to encourage them to contribute new documentation to the framework and migrate their existing documentation. This has proven to be a highly valuable resource for our customers and a major time-saver for platform engineers, who can now share runbook links instead of repeatedly walking customers through the same steps.
It should be noted that this pattern has now been copied by the Google Cloud engineering teams, and they are contributing to the same structure (with my support).

### Behaviour — how I delivered it

I focused on reusable enablement patterns rather than one-off documents. I encouraged contribution and peer review so teams could maintain and improve guidance themselves.
I have pushed heavily for better collaboration across teams, ensuring that other teams can raise pull requests in our repos so that we are not causing delays. At the same time, I have pushed for my engineers to have the access they need to other teams' codebases so that we can better support them, especially during our landing-zone simplification work.

Goal 4: Optimise costs within run investment
--------------------------------------------

### Delivery — what I delivered

#### Platform deletion (PCE done, DCX EOY, CNE in progress)

PCE platform decommissioning was completed (I was first told this would be decommissioned when I started at the bank as a consultant in 2019), with 81 subscriptions deleted and 44 workloads decommissioned, and the remainder migrated to the strategic Azure platform. In parallel, I progressed DCX year-end retirement planning by identifying workloads, agreeing migration paths with customers (SIMRA, AVD, FinOps, Private Cloud, Markets), and initiating migration across the full workload set. Only two workloads now remain, with the remaining platform resources scheduled for removal by year-end. CNE workloads have also started migration to strategic platforms, with Commercial and Homes (our primary customers) engaged and feeding requirements. I fed those requirements into other teams, including AKS, and we are now embedding into the AKS team to ensure delivery of required features. I have also joined their daily calls to drive simplification and automation of their Kubernetes solution to accelerate delivery.
The team has delivered more than £2.5m annualised recurring savings so far this year, with PCE decommissioning as the strongest completed contributor and further retirement activity in flight.

#### Landing zone simplification - tenant deletion (BBH, PDEV, DEV)

I led simplification activity across legacy Azure tenants, including completed BBH decommissioning, and planned year-end retirement sequencing for PDEV and Dev subscriptions/resources. This has helped reduce the tenant estate towards the 2027 target of two tenants.

#### Environment deletion (in strategic platform)

I managed deletion of several strategic-platform environments that did not have a clear use case or were not optimised. This included PlatformDev, IntegrationRTL, InfraDev, Development, and TestDev. Many of these environments were costing the bank over £100K per year while offering little tangible benefit. They have been replaced with a reduced number of strategic environments in the strategic tenant. This has significantly reduced annual costs for the Public Cloud platform teams.

#### AVS migration to strategic platform

I supported AVS migration planning and delivery as part of cost reduction and simplification. This also included challenging private-cloud teams to justify their resources and delete what was no longer required. As part of this migration, we ensured that billing for their resources was passed to the correct cost centre and not absorbed by Public Cloud.

#### Cost visibility and decision support (from Goal 1 and Goal 3)

I used the migration dashboard (Azure APIs, billing data and CMDB-backed Cosmos DB data) to improve visibility of decommissioning and migration progress, so retirement and migration decisions could be made with clearer cost impact in mind. I also drove self-service enablement through documentation/runbooks and reusable platform patterns (including Azure DevOps and PolicyDev routes), which reduced avoidable engineering overhead and helped teams complete work without repeated manual support.

### Behaviour — how I delivered it

I have kept a close eye on the billing my teams resources this year ensuring that all of our cloud objects were tagged correctly. In addition, I have utilised the migration dashboard and the underlying data I collated to ensure that we tracked the savings of any resources deleted.
I have tasked one of my engineers with the delivery of a cost savings element to the dasboard that identifies savings that can be made on existing deployments (e.g. storage account tiers) and then reached out to customers to ensure that they have their workloads optimised.
In parallel, I tracked a £4,673,185 FinOps annual run-cost baseline across DCX, PDEV and Dev to quantify the cost base being addressed. This baseline is reported separately from realised savings.


Goal 5: Continuous validation through automated controls
--------------------------------------------------------

### Delivery — what I delivered

#### PolicyDev design and delivery

A major blocker to deletion of the PDEV tenant was the policy-testing solution, which needed to be migrated out of the legacy disconnected tenant, and new controls needed to be agreed and implemented. I worked with Security Architecture to fine-tune my initial design to ensure it met expectations. I then tasked one of my engineers (Olga) to build a self-serve solution that allowed customers to deploy non-compliant yet isolated resources into a subscription. They could then deploy policy changes to that subscription to perform negative testing (to confirm that policy correctly flags non-compliant resources). This solution was built and deployed via Backstage archetypes, massively reducing overhead for engineering teams, where they previously had to raise pull requests with security teams and wait for lengthy approvals. It should be noted that, as this is now managed by the platform engineering teams (i.e., they can deploy their own subscriptions via Backstage) and not centrally, we are no longer accountable for the cost of abandoned resources (this will save thousands per year for Public Cloud).

#### IAM service principals solution engineering

I progressed IAM governance and service-principal engineering patterns to make identity and access changes more repeatable and testable.

#### Azure DevOps provisioning

Working with the Solutions Lab, we identified a gap in the Harness use case that meant there was no strategic solution for running operational (runbook) pipelines. We therefore proposed the tactical use of Azure DevOps to mitigate this issue and support existing Azure customers who are using Azure DevOps in the legacy Azure platforms. I drafted an initial design with support from other engineering leads, and the core engineering was then completed by a team of two (me and another solutions engineer). This required extensive discussions with the GitHub team to secure approval for the applications that we required to integrate with GitHub repositories. This was finally agreed and signed off, allowing us to implement a self-serve solution via Backstage. The solution is tightly controlled, restricting the use of Azure DevOps Repos and Boards, and ensuring that customer management is performed through Terraform code. The solution has now been released, and new features are being added continually based on customer demand. We also built the capability for customers to deploy their service principals linked to their Azure DevOps project instance, so they can manage access within their own teams. There are therefore no external dependencies for delivery of their automations.

#### CSO threat-testing tenant governance

I supported onboarding of CSO threat-testing tenants into Enterprise Agreement governance and billing controls while preserving required security isolation from the wider bank estate. This gave security teams a controlled, repeatable route for policy validation.

#### Self-service documentation and runbook journeys

I designed and built a central Backstage documentation framework so that we can host runbooks for our customers. This gave them a single place to access relevant documentation, with runbooks pulled together into customer journeys that are directly applicable to their use cases. In addition, I engaged with all other platform engineering teams to encourage them to contribute new documentation to the framework and migrate their existing documentation. This has proven to be a highly valuable resource for our customers and a major time-saver for platform engineers, who can now share runbook links instead of repeatedly walking customers through the same steps.
It should be noted that this pattern has now been copied by the Google Cloud engineering teams, and they are contributing to the same structure (with my support).

-   Strengthened automated controls through repeatable policy testing, guardrails, and controlled self-service.
    
-   Improved compliance confidence by embedding governance into delivery workflows.
    
-   ### Behaviour — how I delivered it
    

I used a controls-first approach while keeping delivery practical. I worked across governance and engineering stakeholders to convert policy requirements into repeatable delivery patterns.

-   Balanced governance and engineering needs to deliver controls without slowing delivery.
    
-   Translated policy requirements into practical, repeatable implementation patterns.
    
-   Goal 6: Secure, resilient and compliant platforms
    -------------------------------------------------
    

### Delivery — what I delivered

#### IAM solution leadership

I led the IAM discovery and design work across Azure and Google, including what needed to be retired, what should be migrated, and what had to be redesigned for the strategic state. I then split the engineering direction by cloud and team ownership so we had a practical route to implementation instead of one large, fragile solution.

#### IAM service principals solution engineering

I stayed hands-on by engineering core service-principal and role-assignment components in the new IAM solution, so we could move from design into something deployable and supportable.

#### Billing and enrolment account restructure and repair

I took ownership of Enterprise Agreement remediation after third-party billing-account decommissioning broke subscription deployments. I rebuilt enrolment/account mappings, corrected the impacted paths, and stabilised deployment flow so teams could recover safely.

#### CSO threat-testing tenant governance

I supported onboarding of CSO threat-testing tenants into Enterprise Agreement governance and billing controls while preserving the security isolation they required from the wider bank estate. That gave CSO teams a safer and more manageable route for controlled threat-testing activity.

#### Azure Policy framework

As part of the landing zone simplification work I pushed for a clearer deployment structure for the Azure policy framework. This included reducing the restrictions for policies in the platform development environments, ensuring that the engineers have the same (or similar) developer experience as they did in the disconnected tenants.

### Behaviour — how I delivered it

I do not leave risk-heavy security and resilience issues sitting in backlog queues. I take ownership, bring the right stakeholders together, and push them through to stable outcomes. I worked closely with Security, Architecture, IAM, and platform teams to agree controls that were practical to implement at pace, while still meeting governance requirements. I also stayed close to the technical detail where assurance mattered most (identity ownership, tenant isolation, and billing/governance boundaries), and kept completion criteria clear so everyone understood what was delivered and what was still in flight.

-   Took clear accountability for security-critical dependencies and drove them to controlled outcomes.
    
-   Balanced compliance, resilience, and delivery pace through hands-on leadership and cross-team alignment.
    

Goal 7: People leadership and cutting-edge tech
-----------------------------------------------

### Delivery — what I delivered

#### Team leadership across strategic workstreams

I led a team of around ten engineers across different grades and experience levels, including recruitment and onboarding, while keeping delivery moving across multiple platform programmes at the same time. This has included the training of a new apprentice in our team as well as supporting the more senior engineers with their carreer progression.

#### Azure DevOps provisioning leadership

I set the technical and architectural direction for Azure DevOps provisioning so engineers had a clear, repeatable pattern to follow. That reduced rework and made delivery more consistent across teams.

#### IAM solution leadership

I led the IAM workstreams at both strategy and engineering level. I stayed close to detailed technical decisions so we could keep pace without losing quality or control.

#### Landing zone simplification leadership

I coordinated simplification priorities across tenant, environment, and platform deletion work so engineers were working to one clear plan instead of competing priorities.

#### Knowledge transfer and capability growth

I ran a large number of KT sessions this year with other teams, showing how the Azure platform works in practice and what it offers over legacy platforms. This has included many technical demos to customers often with little to no notice.

#### Technical forums and customer enablement

I presented at the Azure Customer Adoption Forum on solutions and capabilities available to Azure customers, helping teams understand their options and apply them in real delivery.

-   Provided consistent technical and people leadership across key strategic workstreams.
    
-   Increased team capability through coaching, knowledge transfer, and direct architectural guidance.
    

### Behaviour — how I delivered it

I do not separate people leadership from delivery leadership. I stayed close to the work, coached engineers directly, and gave design guidance where needed so the team could move faster with confidence. I kept a strong focus on capability growth and autonomy, while making sure engineers understood the wider platform context and cross-team dependencies.

-   Built delivery confidence through close mentoring, design leadership, and active technical support.
    
-   Improved team autonomy and cross-team alignment while sustaining execution quality.
    

Overall
-------

Across the year, I combined strategic platform direction with hands-on engineering and team leadership. The strongest outcomes are completed PCE decommissioning, more than £2.5m annualised recurring savings delivered so far this year, continued simplification/migration progress, and sustained investment in self-service and team capability.

-   Strategic simplification delivered with clear evidence boundaries between completed and planned activity.
    
-   Financial impact delivered and tracked with explicit baseline vs savings separation.
    
-   Strong engineering ownership across IAM, controls, and operational platform reliability.
    
-   Consistent leadership and capability growth across the team while maintaining direct delivery contribution.
    

Impact Rating
-------------

-   Allowed ratings (guideline set): Excellent Impact, Clear Impact, Impact Needed.
    
-   Proposed rating: Excellent Impact.
    



Sent from Outlook for Mac



Lloyds Banking Group plc. Registered Office: The Mound, Edinburgh EH1 1YZ. Registered in Scotland no. SC95000. Telephone: 0131 225 4555.

Lloyds and Lloyds Bank are trading names of Lloyds Bank plc. Registered Office: 25 Gresham Street, London EC2V 7HN. Registered in England and Wales no. 2065. Telephone 0207626 1500.

Bank of Scotland plc. Registered Office: The Mound, Edinburgh EH1 1YZ. Registered in Scotland no. SC327000. Telephone: 03457 801 801.

Lloyds and Lloyds Bank are trading names of Lloyds Bank Corporate Markets plc. Registered office: 25 Gresham Street, London EC2V 7HN. Registered in England and Wales no. 10399850.

Lloyds Wealth Limited. Registered Office: 25 Gresham Street, London EC2V 7HN. Registered in England and Wales no. 11722983.

Lloyds Bank plc, Bank of Scotland plc and Lloyds Bank Corporate Markets plc are authorised by the Prudential Regulation Authority and regulated by the Financial Conduct Authority and Prudential Regulation Authority.

Lloyds Wealth Limited is authorised and regulated by the Financial Conduct Authority.

Lloyds International, Lloyds Bank International, Lloyds International Private Banking and Lloyds Bank International Private Banking are registered business names of Lloyds Bank Corporate Markets plc in Jersey and the Isle of Man. Lloyds and Lloyds Bank are trading names of Lloyds Bank Corporate Markets Wertpapierhandelsbank GmbH and is a wholly-owned subsidiary of Lloyds Bank Corporate Markets plc. Lloyds Bank Corporate Markets Wertpapierhandelsbank GmbH has its registered office at Thurn-und-Taxis Platz 6, 60313 Frankfurt, Germany. The company is registered with the Amtsgericht Frankfurt am Main, HRB 111650. Lloyds Bank Corporate Markets Wertpapierhandelsbank GmbH is supervised by the Bundesanstalt für Finanzdienstleistungsaufsicht.

Halifax is a division of Bank of Scotland plc.

HBOS plc. Registered Office: The Mound, Edinburgh EH1 1YZ. Registered in Scotland no. SC218813.

Lloyds and Lloyds Living are trading names of Citra Living Limited. Citra Living Limited is part of Lloyds Banking Group but is not regulated by the Financial Conduct Authority or the Prudential Regulation Authority. Registered office: X+Why, 100 Embankment, Cathedral Approach, Salford, M3 7FB.Registered in England and Wales No. 13120129.

This e-mail (including any attachments) is private and confidential and may contain privileged material. If you have received this e-mail in error, please notify the sender and delete it (including any attachments) immediately. You must not copy, distribute, disclose or use any of the information in it or any attachments. Telephone calls may be monitored or recorded.

Your personal information will be held by one of the brands which is part of the Lloyds Banking Group. It is important that you understand how the personal information you give us will be used. Therefore, we strongly advise that you read our Full Privacy Notice for the brand relevant to you, which you can find at Privacy - Lloyds Banking Group plc