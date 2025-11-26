
# Auto LinkedIn Post via WhatsApp (n8n)

Automated LinkedIn posting through WhatsApp using n8n with approval flow.

This workflow lets you create and publish LinkedIn posts straight from WhatsApp. You send a message, the system generates the post, shows it back to you for approval, and only publishes it when you confirm. No copy-paste. No login needed. It keeps you consistent on LinkedIn with just a WhatsApp message.

No copy-paste. No login. Just message → approve → posted.

## What it does

- Listens to WhatsApp messages
- Generates or extracts LinkedIn post content
- Sends the draft back to WhatsApp for review
- Waits for your reply: Approve or Decline
- Posts to LinkedIn only if approved
- Sends a success or cancel message

## Use cases

- Daily LinkedIn posting
- Agency posting for clients
- Personal branding
- Team workflows
- Content automation

## Tech used

- n8n
- WhatsApp Cloud API / Webhooks
- LinkedIn API
- JavaScript helpers
