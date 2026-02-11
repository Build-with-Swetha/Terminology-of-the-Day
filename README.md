# Terminology-of-the-Day
We shall learn interesting vocabulary about our work on regular basis!


“Citizen development” refers to the practice of non-IT professionals (business users) creating applications, automations, or solutions for their work using low-code or no-code platforms. Instead of waiting for professional developers or IT teams, citizen developers can use tools like Microsoft Power Apps, Mendix, OutSystems, or SAP Build Apps to quickly design apps, automate workflows, and solve business problems.

Key points about citizen development:
Who: Employees outside of traditional IT (e.g., finance, HR, operations) who understand the business need.
How: They use drag-and-drop interfaces, templates, and prebuilt connectors (low-code/no-code tools).
Why: To increase agility, reduce dependency on IT backlogs, and empower employees to innovate.
Governance: IT usually provides oversight to ensure security, compliance, and integration with enterprise systems.
Example: A finance analyst builds a simple app to track expense approvals in Power Apps instead of requesting IT to code a full application.


CI/CD
CI/CD stands for Continuous Integration / Continuous Delivery (or Continuous Deployment).
It’s a modern software development and delivery practice that helps teams deliver code changes faster, with fewer errors, and in a more automated way.

🔹 Continuous Integration (CI)
Developers regularly merge (integrate) their code into a shared repository (e.g., GitHub, GitLab, Bitbucket).
Each change automatically triggers a build + automated tests (unit tests, quality checks).
Goal: Catch errors early and ensure code always works with the main system.
Example: A developer changes a report in SAP UI5 or adds a new API — the CI pipeline tests if it builds and runs correctly.

🔹 Continuous Delivery (CD)
Once code passes CI, it is automatically packaged and prepared for deployment into staging or production-like environments.
Deployment can still be a manual button click, but everything else (build, test, package) is automated.
Example: After finance workflow automation is tested, it’s automatically deployed to a staging SAP BTP tenant for business users to test.

🔹 Continuous Deployment (CD – alternate meaning)
Takes Continuous Delivery one step further.
Every change that passes tests is automatically deployed to production without manual approval.
Works best for apps with low risk of failure (not always used in sensitive systems like finance).
Why CI/CD matters?
Faster innovation: New features reach users quickly.
Higher quality: Automated testing reduces bugs.
Reliability: Repeatable, consistent deployments.
DevOps culture: Brings IT + business closer, supporting agile development.
In SAP context: CI/CD pipelines are used in SAP Business Technology Platform (BTP), SAP Build Apps, and SAP Cloud Application Programming (CAP).
Example: You configure a new FICO extension app → CI/CD pipeline tests it → automatically deploys it to the company’s SAP BTP environment.

Standardization: means establishing and following a consistent way of doing things — using the same rules, methods, formats, or processes across an organization.
It ensures uniformity, efficiency, and quality control.
Example
In finance: using the same chart of accounts or invoice format in all company branches.
In procurement: having a standard purchase order process for all departments.
In SAP: using standard SAP configurations and master data naming conventions instead of creating many custom versions.
Purpose of Standardization:
Reduces errors and confusion
Improves efficiency and communication
Makes training and maintenance easier
Supports automation and integration

In SAP, this is supported by keeping a clean core — avoiding unnecessary customizations in the main system.
Instead, companies use SAP Business Technology Platform (BTP) to build extensions or apps outside the core, maintaining standardization without disturbing actual processes
A clean core means your SAP system is:
Up-to-date on the latest version,
Has minimal custom code,
Uses standard SAP best practices,
Is easy to upgrade, faster, and more efficient.

Greenfield vs. Brownfield — and Their Impact on Clean Core
Approach What It Means Impact on Clean Core Green field Starting from scratch with a new SAP S/4HANA systemEasiest way to achieve a clean core because you’re starting fresh — no old code or messy customizations.BrownfieldUpgrading/converting your existing SAP system to S/4HANAHarder to achieve a clean core because you bring over old code and settings — but you can clean and simplify them during conversion.Selective TransformationMix of both — keep some data/systems, clean othersYou can still achieve a clean core, but it’s more customized and takes planning.

Technical debt: means the extra work or problems that build up over time when quick or short-term solutions are used instead of proper, long-term ones.
It’s like taking a shortcut in coding or system design to deliver something faster — but later, you’ll have to “pay it back” by fixing or improving it.

Vector Engine: Hardware: A component that is used to handles complex mathematical calculations (reduces CPU load). Software: Allows for fast, scalable processing of unstructured data (text, images) to provide context-aware results.
