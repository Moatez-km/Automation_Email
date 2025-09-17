This project is an n8n workflow that automatically sends emails and logs the details into a Google Sheet on a scheduled basis. It’s designed for repetitive tasks, like sending updates, reminders, or notifications, and keeping track of sent emails in a structured way.

Features

Automated Email Sending: Send emails using SMTP or Gmail credentials.

Logging to Google Sheets: Record email details (recipient, subject, timestamp, status) in Google Sheets.

Scheduled Workflow: Triggered automatically every 1 minute.

Easy to Configure: Minimal setup required to connect your email and Google Sheets.

Workflow Overview

Schedule Trigger
Runs the workflow every 1 minute.

Send Email Node
Sends an email using the configured email service.

Google Sheets Node
Stores email details such as:

Recipient

Subject

Timestamp

Status (Success/Failed)

Optional Logging/Notifications
You can extend this workflow to send logs or notifications if an email fails.
