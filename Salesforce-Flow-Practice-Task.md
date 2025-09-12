Salesforce Flow Practice Task: Automated Customer Onboarding & Follow-up

**Scenario:**
Your company wants to automate the onboarding process for new customers (Accounts) and ensure timely follow-up tasks for the Sales and Support teams.

**Requirements:**

**Trigger:**
The flow should start automatically when a new Account with the type “Customer” is created.

**Initial Actions:**
Create a related Contact (primary) for the Account with default fields (e.g., First Name = “Primary”, Last Name = Account Name + “Contact”, Email = Account Email).
Create an onboarding Case for the Account, assigning it to the “Onboarding” queue.

**Decision Logic:**
If the Account’s industry is “Technology”, assign the Case a priority of “High”; otherwise, set to “Normal”.
If the Account’s annual revenue is over $1,000,000, create an Opportunity (type = “New Business”, Stage = “Prospecting”).

**Subflow:**

Invoke a subflow that sends a welcome email to the primary Contact. (Assume the subflow is already built or create a placeholder subflow.)

**Scheduled Path:**

Schedule a follow-up task for the Account Owner, due 7 days after Account creation, with the subject “Check-in with new customer” and a status of “Not Started”.

**Dynamic Forms:**

Display a screen to the user (if running as a screen flow) to collect additional onboarding information (custom fields), only if the Account has more than 500 employees.

**Error Handling:**

Add fault connectors to all key elements. Store error messages in a custom “Flow Error Log” object.

**Documentation:**

Add descriptions to each Flow element and label them meaningfully.
Bonus Challenge:

Add logic to prevent duplicate Contacts (based on email) from being created.
Log all created records’ IDs in a custom “Onboarding Audit” object.
