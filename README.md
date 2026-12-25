# BrightSmile AI Receptionist

An AI voice receptionist for a fictional London dental clinic, built with Retell AI, n8n and GoHighLevel. The agent, Maya, answers service and price questions, checks real calendar availability, books appointments, applies automatic CRM tags, creates a pipeline card and records a call outcome tag after the call.

BrightSmile Dental Studio is a fictional demo business. No real clinic, patient or client result is claimed anywhere in this project.

![Architecture](docs/architecture.png)

## Problem

Small clinics lose bookings when calls arrive while staff are busy, during lunch or after hours. A useful AI receptionist must do more than chat. It must check the real calendar before offering a time, book only after the caller confirms, avoid false confirmations when a system fails, and leave the CRM in a state the team can act on.

## Solution

- Retell AI hosts Maya, a single-prompt English (UK) voice agent.
- Two Retell custom functions call n8n webhooks: `check_availability` and `book_appointment`.
- One n8n workflow, BrightSmile Maya Tools, holds three separate branches: availability, booking and call outcome.
- GoHighLevel holds the calendar, contacts, tags, patient journey pipeline, smart lists and follow-up workflow drafts.
- After each analysed call, Retell post-call extraction sends structured outcome fields to n8n, which applies a lead quality tag only when a valid phone number exists.

## How a call flows

1. In a real deployment, the patient dials the clinic phone number connected to Maya. In this demo, calls were made with the Retell Manual Test panel because no phone number was connected.
2. Maya asks for the service and preferred date, then calls `check_availability`. She only offers times returned by the tool.
3. After the caller chooses a time, Maya collects full name, mobile number with country code, service and reminder consent, then reads the details back.
4. Only after caller confirmation does Maya call `book_appointment`.
5. n8n validates the details, re-checks that the slot is still free for the full service duration, upserts the contact, creates the appointment and claims success only if GoHighLevel returns an appointment ID.
6. On verified success, n8n adds automatic tags. Tag errors never block the booking confirmation.
7. The `appointment-booked` tag triggers a published GoHighLevel workflow that creates or updates the pipeline card at the Appointment Booked stage.
8. When Retell finishes post-call analysis, the `call_analyzed` webhook sends outcome fields to n8n, which adds `maya-ai-call` plus one of `hot-lead`, `warm-lead` or `enquiry-only`.

## Verified test results

These results were verified in the live demo systems on 24 and 25 December 2026.

| Test | Result |
| --- | --- |
| Voice availability call | Passed. Maya called `check_availability` and offered real returned slots at 9, 9:30 and 10 for Monday 28 December 2026. |
| Booking webhook with incomplete details | Passed. Booking stopped safely, returned a spoken-format request for the missing detail and created nothing. |
| Booking webhook with fictional details | Passed. A dental cleaning for a fictional test patient on 2026-12-28 at 10:00 Europe/London was confirmed in GoHighLevel. |
| Combined voice booking call | Passed. Ahmed Harris booked a general dental checkup on 2026-12-28 at 11:00 Europe/London. Both tool calls appeared in the transcript and Maya confirmed only after tool success. |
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

## Limitations

- No real phone number is connected. Demo calls used the Retell Manual Test panel. A real deployment needs a Retell number, an imported number or call forwarding from the clinic number.
- WhatsApp is not connected. GoHighLevel WhatsApp sync was behind a $10 per month per sub-account gate plus Meta per-message charges, and connecting a live business number for a fictional demo was deferred. No WhatsApp confirmation, reminder, no-show or review message has been sent by this demo.
- Confirmation and reminder, no-show recovery and review request workflows exist as GoHighLevel drafts with internal notifications and stage or tag actions only. They are not published and contain no patient message actions yet.
- Missed-call follow-up is design only. Without a phone number there is no real missed-call event to trigger it.
- The GoHighLevel calendar accepts 30-minute appointment blocks. A 45-minute cleaning is re-checked across the full 45 minutes before booking, the real service duration is written in the appointment description, and the calendar block remains 30 minutes. A production clinic should use per-service calendars or calendar settings that match service durations.
- Phone validation was tightened after the combined test accepted an incomplete number. Both booking validation and call outcome parsing now require a plus sign followed by 11 to 15 digits in total, and an invalid-number webhook retest returned the valid-mobile-number message and booked nothing.
- Email confirmation is optional by design. Maya does not force every caller to spell an email address on the phone. WhatsApp is the planned main confirmation channel once connected, with email used when an address already exists on the contact.
- The public webhook URLs in a demo are reachable by URL. A production deployment should add shared-secret or signature verification, rate limits and monitoring before handling real patient data.

## Safety rules built in

- Maya never invents availability and never confirms before the booking tool returns success.
- Booking details are validated and the slot is re-checked immediately before writing, because another caller may take the slot while the first caller decides.
- Tags describe verified outcomes only. The booking branch never guesses lead quality, and the outcome branch never adds `appointment-booked`.
- No contact or tag is created from a call outcome without a valid phone number.
- Maya gives no diagnosis, treatment recommendation or medical advice, and directs severe symptoms to urgent professional or emergency care.
