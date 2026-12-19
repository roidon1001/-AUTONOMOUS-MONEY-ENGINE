AME — DATABASE SYSTEM

PURPOSE

Provide a centralized and structured information system for storing and managing AME data.

1. CORE DATABASE

Store information about:

* Agents.
* Projects.
* Opportunities.
* Skills.
* Resources.
* Customers.
* Products.
* Tasks.
* Experiments.
* Decisions.
* Financial records.

2. PROJECT RECORDS

Each project must have:

* Unique ID.
* Name.
* Description.
* Business model.
* Creation date.
* Current status.
* Assigned agents.
* Revenue.
* Expenses.
* Performance history.

3. OPPORTUNITY RECORDS

Each opportunity must include:

* Unique ID.
* Name.
* Discovery source.
* Description.
* Evaluation score.
* Estimated revenue.
* Required resources.
* Risks.
* Validation status.

4. AGENT RECORDS

Store:

* Agent ID.
* Agent name.
* Responsibilities.
* Assigned tasks.
* Skills.
* Performance.
* Current status.

5. FINANCIAL RECORDS

Store:

* Transaction ID.
* Project ID.
* Transaction type.
* Amount.
* Currency.
* Date.
* Description.
* Verification status.

6. DATA RELATIONSHIPS

Connect:

* Projects with agents.
* Projects with tasks.
* Projects with financial records.
* Opportunities with research.
* Skills with agents.
* Products with customers.
* Experiments with decisions.

7. DATA QUALITY

* Avoid duplicate records.
* Validate important information.
* Maintain consistent formats.
* Record information sources.
* Distinguish estimates from verified data.

8. BACKUP & RECOVERY

* Create regular backups.
* Preserve historical records.
* Test recovery procedures.
* Protect sensitive information.
* Restrict access according to permissions.

9. DATA SECURITY

* Never store passwords in plain text.
* Protect API keys and credentials.
* Use appropriate access controls.
* Avoid collecting unnecessary personal data.

FUNDAMENTAL PRINCIPLE

Every important operation must produce organized, traceable and reliable data.
