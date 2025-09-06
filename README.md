# Intelligent Email Automation (n8n + Gmail + OpenAI)

Automates inbox triage: detects **Important** emails by rules, classifies the rest with **AI**, and auto-labels them in Gmail.

## Features
- Gmail trigger polls new emails.
- Rule-based **Important** detection (sender/subject/keywords).
- AI classification (LangChain + OpenAI) into **Sponsorship / Hiring / Newsletter / Social**.
- Auto-labeling in Gmail via label IDs.

## Architecture
Gmail Trigger → IF (Important?)  
→ True → Gmail: Add "Important"  
→ False → Text Classifier → Switch (by category) → Gmail: Add category label

## Tech Stack
- n8n, Gmail API, LangChain Text Classifier, OpenAI.

## How to Run
1. Import `workflow.json` in n8n.
2. Re-connect credentials in each Gmail/OpenAI node (placeholders are redacted).
3. Create Gmail labels (Sponsorship, Hiring, Newsletter, Social, Important).
4. (Optional) Add a Gmail node **List Labels** to fetch label IDs; paste IDs into each **Add Labels** node.
5. Activate workflow and send test emails.

## Proof
See `screenshots/` for the canvas, node configs, and labeled emails in Gmail.

## Notes
- Secrets removed from `workflow.json`. Re-add your own credentials in n8n.
