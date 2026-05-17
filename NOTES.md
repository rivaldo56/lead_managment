# Lead Management Workflow: Design & Architecture Notes

## 1. Structure of the Mock Data
The mock data was structured using **static arrays of JSON objects** inside n8n Code nodes. To make the unified pipeline work smoothly, each mock object wraps its raw payload with a `source` tag (e.g., `source: 'gmail'` or `source: 'whatsapp'`). 

For example, the Gmail mock returns fields like `from`, `subject`, and `body`, while the WhatsApp mock uses `from` (phone number), `name`, and `message`. The mock Webhook form data mimics standard HTTP POST body fields. This encapsulated structure allows the downstream `Normalise to lead schema` node to look at the `source` tag and apply the appropriate parsing and extraction logic (using regex for company size and industry) before outputting a standardized schema.

## 2. An Edge Case Handled
**The "Uncontactable Lead" (No Contact Method)**
It is possible for a lead to send a poorly formatted message (e.g., a WhatsApp message with a hidden number, or a parsing failure on a messy email) where neither a valid email address nor a phone number is successfully extracted. 

If this were to proceed, the workflow would try to book a calendar event or send an email to a null address, causing an execution crash. The workflow handles this edge case by using a strict **"Requires contact method" If node**. Any lead missing both an email and a phone number is diverted to a **Dead Letter Queue** (a designated code node for logging) so a human can manually review the raw payload, ensuring no leads fall through the cracks and the main pipeline remains error-free.

## 3. Production Readiness: What Would Change?
If this were being deployed to a real production environment, several components would be upgraded:

1.  **Replace Stubs with Real Integration Nodes:** The Manual Triggers and stubbed Code nodes would be replaced by actual n8n trigger nodes (e.g., the native `Gmail Trigger` and `WhatsApp Business Cloud` trigger). The "Collect outcomes" actions would be replaced by real `Google Calendar` and `SendGrid`/`Mailchimp` nodes.
2.  **Live CRM Verification:** The `CRM dedup check` node currently uses a hardcoded array. In production, this would be an `HTTP Request` node or a native CRM node (like HubSpot or Salesforce) querying the database in real-time to check for existing records.
3.  **Active Alerting:** The `Pipeline error handler` currently just formats a JSON object. In production, this would be wired directly to a `Slack` or `Microsoft Teams` node to immediately ping the engineering or operations team with the exact node that failed and the error message.
4.  **Database Persistence:** The actions for the "Cold" drip sequence would need to push the lead into a real marketing automation platform or a SQL database to track which day of the drip sequence the user is currently on, rather than just mocking an enrollment payload.
