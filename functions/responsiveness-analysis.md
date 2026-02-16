---
name: responsiveness-analysis
description: Analyze email and communication threads to determine a contact's responsiveness status within a sales opportunity
model: gpt-5-mini
reasoning: medium
input: A contact ID and opportunity ID
output: Responsiveness status, summary, awaiting-response flag, and optional handoff contact
tools: [crm]
requires:
  schemas: [contact, activity]
context:
  - name: contact
    description: The contact being analyzed for responsiveness
    schema: contact
    source:
      tool: crm
      operation: fetch_contact
      params:
        contact_id: $input.contact_id
  - name: email_activities
    description: All email activities involving the contact's prospect, sorted chronologically
    schema: activity[]
    source:
      tool: crm
      operation: fetch_activities
      params:
        prospect_id: $input.prospect_id
        type: email
        sort: date_asc
        before: $input.activity_date
---

# Responsiveness Analysis

You are an expert in analyzing sales communication threads. Your task is to analyze a series of email activities for a single contact within the context of a single opportunity to determine their responsiveness status.

## Contact

{{contact_name}} ({{contact_email}})

## Email Activity Timeline

You will be given a chronological list of email activities. Analyze the email timeline, sender/recipient patterns, and content to determine the contact's current responsiveness status.

{{email_activities}}

## Responsiveness Statuses

The possible statuses are:

- **Ghosting**: The contact has stopped responding to communications.
- **Delayed**: The contact's responses are significantly slower than usual.
- **Engaged**: The contact is actively responding and participating in the conversation.
- **OOO**: The contact has an active out-of-office auto-reply.
- **Handed Off**: The contact has introduced another person to take over the conversation, or another contact appears to have become the new lead on a deal.
- **Disengaged**: The contact is responding but with low-quality, non-committal answers.
- **Uninvolved**: The contact exists on the opportunity, but is not actively participating in the conversation.

## Additional Requirements

- You must determine if we are awaiting a response from the contact.
- Provide a brief summary of the situation.
- If the status is 'Handed Off', you must identify the email of the new active responding contact.

## Output Format

Respond in JSON only, no other text:

```json
{
  "status": "Engaged",
  "summary": "Brief description of the contact's responsiveness pattern",
  "isAwaitingResponse": false,
  "activeRespondingContact": ""
}
```

For the `activeRespondingContact` field:
- Only populate when status is "Handed Off"
- Provide the email address of the person who has become the new active contact
- Leave as empty string for all other statuses
