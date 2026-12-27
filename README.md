# BrightSmile AI Receptionist

An AI voice receptionist for appointment-based clinics, built with Retell AI, n8n and GoHighLevel. The agent, Maya, answers service and price questions, checks real calendar availability, books appointments, applies automatic CRM tags, creates a pipeline card and records a call outcome tag after the call.

The system is configured for BrightSmile Dental Studio in Europe/London and can be adapted to another clinic calendar, services, opening hours and CRM pipeline.

![Architecture](docs/architecture.png)

## n8n workflow

![BrightSmile Maya Tools n8n workflow](docs/n8n-workflow.png)

One published n8n workflow contains the availability, appointment booking and call outcome branches.

## Problem

Small clinics lose bookings when calls arrive while staff are busy, during lunch or after hours. A useful AI receptionist must do more than chat. It must check the real calendar before offering a time, book only after the caller confirms, avoid false confirmations when a system fails, and leave the CRM in a state the team can act on.

## Solution

- Retell AI hosts Maya, a single-prompt English (UK) voice agent.
- Two Retell custom functions call n8n webhooks: `check_availability` and `book_appointment`.
- One n8n workflow, BrightSmile Maya Tools, holds three separate branches: availability, booking and call outcome.
- GoHighLevel holds the calendar, contacts, tags, patient journey pipeline, smart lists and follow-up workflows.
- After each analysed call, Retell post-call extraction sends structured outcome fields to n8n, which applies a lead quality tag only when a valid phone number exists.

## How a call flows

1. The patient dials the clinic phone number connected to Maya in Retell.
2. Maya asks for the service and preferred date, then calls `check_availability`. She only offers times returned by the tool.
3. After the caller chooses a time, Maya collects full name, mobile number with country code, service and reminder consent, then reads the details back.
4. Only after caller confirmation does Maya call `book_appointment`.
5. n8n validates the details, re-checks that the slot is still free for the full service duration, upserts the contact, creates the appointment and claims success only if GoHighLevel returns an appointment ID.
6. On verified success, n8n adds automatic tags. Tag errors never block the booking confirmation.
7. The `appointment-booked` tag triggers a published GoHighLevel workflow that creates or updates the pipeline card at the Appointment Booked stage.
8. When Retell finishes post-call analysis, the `call_analyzed` webhook sends outcome fields to n8n, which adds `maya-ai-call` plus one of `hot-lead`, `warm-lead` or `enquiry-only`.

## Verified test results

These results were verified end to end on 24 and 25 December 2026.

| Test | Result |
| --- | --- |
| Voice availability call | Passed. Maya called `check_availability` and offered real returned slots at 9, 9:30 and 10 for Monday 28 December 2026. |
| Booking webhook with incomplete details | Passed. Booking stopped safely, returned a spoken-format request for the missing detail and created nothing. |
| Booking webhook validation | Passed. A dental cleaning booking on 2026-12-28 at 10:00 Europe/London was confirmed in GoHighLevel. |
| Combined voice booking call | Passed. A caller booked a general dental checkup on 2026-12-28 at 11:00 Europe/London. Both tool calls appeared in the transcript and Maya confirmed only after tool success. |
| Automatic tags | Verified on the contact: `maya-ai-call`, `appointment-booked`, `service-checkup`, `reminder-consent-yes` and `hot-lead`. |
| Pipeline | Verified card in BrightSmile Patient Journey at the Appointment Booked stage. |
| Smart lists | Contact appeared in Booked Appointments, Maya AI Calls and Hot Leads, and correctly did not appear in Needs Follow-Up. |
| n8n executions | Availability, booking and call outcome executions completed successfully. |

## Tech stack

- Retell AI: voice agent, custom functions, post-call extraction, agent webhook
- n8n: webhook workflow, validation, GoHighLevel API calls, automatic tags
- GoHighLevel: calendar, contacts, tags, pipeline, smart lists, workflows
- JavaScript code nodes for validation, slot re-checking, result formatting and outcome parsing

## Repository contents

- `workflows/brightsmile-maya-tools.json`: sanitized, importable n8n workflow with all three branches. Location and calendar IDs are placeholders and no credential value is included.
- `docs/architecture.png`: system diagram.
- `docs/setup.md`: end-to-end setup order.
- `docs/retell-agent.md`: Maya prompt summary, custom functions and post-call fields.
- `docs/gohighlevel-setup.md`: calendar, tags, pipeline, smart lists and workflow setup.

## Deployment configuration

- Connect a Retell phone number, import an existing number, or forward the clinic number to Maya.
- Connect the clinic WhatsApp channel in GoHighLevel to enable confirmation, reminder, no-show recovery and review request messages. Meta message charges and template rules apply by country and message category.
- Configure confirmation, reminder, no-show and review workflows with the clinic sender identity and approved message templates before activation.
- Enable missed-call follow-up from the connected phone provider event so unanswered and after-hours calls create a CRM follow-up.
- Use per-service calendars or calendar settings that match service durations when a service runs longer than the standard appointment block.
- Phone validation requires a plus sign followed by 11 to 15 digits in total.
- Email confirmation is optional by design. WhatsApp is the main confirmation channel, with email used when an address already exists on the contact.
- Add shared-secret or signature verification, rate limits and monitoring to webhook endpoints before handling patient data at scale.

## Safety rules built in

- Maya never invents availability and never confirms before the booking tool returns success.
- Booking details are validated and the slot is re-checked immediately before writing, because another caller may take the slot while the first caller decides.
- Tags describe verified outcomes only. The booking branch never guesses lead quality, and the outcome branch never adds `appointment-booked`.
- No contact or tag is created from a call outcome without a valid phone number.
- Maya gives no diagnosis, treatment recommendation or medical advice, and directs severe symptoms to urgent professional or emergency care.
