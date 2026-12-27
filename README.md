# AI email classifier and department router

**Platform:** n8n

Classifies incoming Gmail messages, logs them in Airtable and notifies the relevant department.

![Workflow](screenshot.png)

## How it works

1. A Gmail trigger picks up a new email.
2. An AI agent (OpenAI chat model, memory and structured output parser) classifies it.
3. A record is created in Airtable.
4. A switch routes it to Sales, Customer Service, HR, Finance, Operations or Other.
5. The record is updated as sent or failed, based on the notification result.

**Tools:** Gmail, OpenAI, Airtable

**Note:** Test version.
