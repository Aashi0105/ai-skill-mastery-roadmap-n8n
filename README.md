# AI Skill-Mastery Roadmap Generator

An n8n automation that takes a short form submission, prompts Google Gemini to generate a personalized, structured learning roadmap as styled HTML, and emails it automatically via Gmail.

## What it does

1. A user fills out a form with their name, email, the skill they want to learn, and their available time/experience level.
2. The workflow passes this into a prompt sent to **Gemini**, instructing it to act as a mentor and generate a complete roadmap: current skill estimate, a 4-stage mastery path, a 30-day kickstart plan, learning resources, and realistic earning potential — all as clean, ready-to-send HTML.
3. The generated HTML is emailed directly to the user via the **Gmail API**, with the subject line and recipient pulled dynamically from their form response.

## Workflow

```
Form Submission → Gemini (generates HTML roadmap) → Gmail (sends the email)
```

- **On form submission** — n8n Form Trigger node collects: name, email, target skill, and time availability (dropdown: Beginner/Intermediate/Dedicated).
- **Message a model** — sends a structured prompt to Gemini (`gemini-3.1-flash-lite`) that defines the exact HTML template and rules (no placeholder brackets, realistic numbers, consistent formatting) so the output is directly usable as an email body.
- **Send a message** — uses the Gmail node to email the generated HTML back to the user, using their name and email captured from the form.

## Tech Stack

- **n8n** — workflow orchestration
- **Google Gemini API** — LLM for generating the personalized roadmap
- **Gmail API (OAuth2)** — sending the final email

## Setup

1. Import `My_workflow.json` into your n8n instance.
2. Create your own credentials for:
   - **Google Gemini (PaLM) API** — connect your Gemini API key
   - **Gmail OAuth2** — connect your Gmail account
3. Replace the placeholder credential references in the imported nodes with your own.
4. Activate the workflow and submit the form to test.

## Example

**Input:** Name: Aashi, Skill: "Public speaking", Availability: "Intermediate – 3 to 4 hrs/day"

**Output:** A styled HTML email containing:
- Estimated current skill level (e.g. 20%)
- Realistic weeks-to-competency estimate
- A 4-stage path (Beginner → Intermediate → Advanced → Master)
- A 30-day kickstart plan broken down by week
- Curated resources (channels, books, tools, communities)
- Realistic monthly earning ranges at each stage
- Three concrete first actions to take immediately

## What I learned

- Designing a trigger → AI → action pipeline in n8n
- Writing a structured prompt that reliably produces consistent, well-formatted HTML output from an LLM (no stray markdown, no unfilled placeholders)
- Passing data between nodes using n8n expressions (`{{ $json[...] }}`, `$('Node Name').item.json[...]`)
- Integrating third-party APIs (Gemini, Gmail) into a single automated flow

## Notes

This was a hands-on learning project to understand prompt engineering and workflow automation, not a production system — there's no error handling, retry logic, or output validation beyond what Gemini itself produces. A natural next step would be adding a JSON schema/output validation step before sending the email.
