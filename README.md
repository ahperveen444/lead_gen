# lead_gen
An automated lead generation system built using Apify and Apollo.io. It extracts targeted leads, organizes them efficiently, and triggers cold outreach campaigns — helping streamline client acquisition and sales processes.

How It Works:
The automation runs in three main steps:

1. Lead Collection (Apify Apollo Actor)
The workflow triggers the Apify Apollo actor, which searches for leads based on filters.
The actor returns clean, structured lead data.

2. Storing Leads in Google Sheets
Each new lead is automatically added to a Google Sheet.
If the lead already exists, the workflow skips duplicates to keep the list clean.

3. Automated Outreach Emails
After new leads are added, the workflow sends a personalized outreach email to each one.
The email includes the lead’s name, company, and relevant details to make the message feel natural, not generic.
You can adjust the email style easily by editing one node in the workflow.

Tech Stack:
n8n – workflow automation
Apify Apollo Actor – lead scraping and enrichment
Google Sheets API – storing and managing lead records
Email (SMTP / Gmail) – sending outreach emails

Future Improvements:
Add open/click tracking
Connect to a proper CRM (HubSpot, Pipedrive, Airtable)
Schedule follow-up sequences
Auto-tagging leads by industry or role

<img width="1820" height="731" alt="Screenshot 2025-11-14 154235" src="https://github.com/user-attachments/assets/6c4a7b11-e0c4-4c80-a479-906fc037ed85" />
