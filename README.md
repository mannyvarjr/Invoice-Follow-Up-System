#  Automated Invoice Follow-up System (n8n + Google Sheets + Gmail)

###  Project Overview
Managing accounts receivable is a critical but time-consuming task for freelancers and small businesses. This project automates the entire follow-up process for overdue invoices. By integrating **Google Sheets** as a database and **Gmail** as the communication layer, the workflow ensures consistent outreach without manual intervention.

*Special thanks to **Kuys RJ** for the original work template and instructional guidance that served as the foundation for this implementation.*

###  How It Works
1.  **Scheduled Monitoring**: A **Cron Trigger** initiates a check every morning at 9:00 AM.
2.  **Data Retrieval**: The workflow pulls live invoice data from a **Google Sheets** "Clients Invoicing Tracker."
3.  **Aging Calculation (JavaScript)**: A **Code Node** runs a custom script to:
    * Filter out "Paid" invoices.
    * Calculate the exact number of days past the "Due Date."
    * Normalize data for downstream processing.
4.  **Tiered Routing Logic**: A **Switch Node** categorizes invoices into three distinct escalation tiers:
    * **Tier 1 (7-13 Days)**: Sends a "Friendly Reminder."
    * **Tier 2 (14-29 Days)**: Sends a firmer "Second Notice."
    * **Tier 3 (30+ Days)**: Triggers an "Urgent Escalation."
5.  **Automated Logging**: After every email sent, the workflow updates the Google Sheet with the **Last Follow-Up Date** and the new **Status**, providing a clear audit trail.
6.  **Administrative Alert**: For high-risk invoices (30+ days), the system sends a specialized HTML summary email to the user, recommending a direct phone call.

###  Key Technical Features
* **Business Logic Automation**: Implements a professional communication strategy based on aging buckets.
* **Conditional Data Processing**: Uses JavaScript within n8n to handle date objects and filter complex datasets.
* **Looping & Batching**: Efficiently processes multiple overdue invoices in a single execution.
* **Two-Way Sync**: Not only reads from a database but writes back to maintain "state" and prevent duplicate emails.

###  Tech Stack
* **Automation Platform**: n8n
* **Database/Tracker**: Google Sheets
* **Communication**: Gmail API
* **Logic**: JavaScript / Node.js
