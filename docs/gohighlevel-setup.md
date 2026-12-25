# GoHighLevel Setup

GoHighLevel is the CRM layer. n8n handles Maya tools, booking writes and verified tags. GoHighLevel native pipeline, smart lists and workflows handle patient tracking and follow-up, so CRM logic is not rebuilt inside n8n.

## Calendar

- Name: BrightSmile Dental Studio Appointments
- Timezone: Europe/London
- Hours: Monday to Friday 09:00 to 18:00, Saturday 10:00 to 14:00, Sunday unavailable
- Slot duration and interval: 30 minutes
- Post-buffer: 10 minutes
- Minimum notice: 2 hours
- Booking window: 14 days
- Payments: disabled

Known demo limitation: the calendar accepts 30-minute blocks even for a 45-minute cleaning. The n8n booking branch re-checks the full service duration and writes the real duration into the appointment description.

## Tags

Create these tag definitions before building smart lists. Tags are applied automatically by n8n or workflows, never manually.

- `maya-ai-call`: contact came through Maya.
- `appointment-booked`: appointment confirmed in the calendar.
- `hot-lead`, `warm-lead`, `enquiry-only`: call outcome quality from Retell post-call extraction.
- `missed-call`: missed or after-hours call needing follow-up. Design only until a phone number exists.
- `reminder-consent-yes` and `reminder-consent-no`: reminder message consent.
- `no-show`: patient did not attend.
- `review-requested`: only after a review request is actually sent.
- Service tags: `service-checkup`, `service-cleaning`, `service-whitening`, `service-emergency`.

## Pipeline

Pipeline name: BrightSmile Patient Journey

1. New Call
2. Qualified
3. Appointment Booked
4. Reminder Sent
5. Completed
6. No-Show
7. Review Requested
8. Lost / Not Interested

## Smart lists

| Smart list | Filter |
| --- | --- |
| BrightSmile Hot Leads | Tag is `hot-lead` |
| BrightSmile Booked Appointments | Tag is `appointment-booked` |
| BrightSmile Needs Follow-Up | Tag is any of `missed-call`, `warm-lead`, and tag is not `appointment-booked` |
| BrightSmile No-Shows to Recover | Tag is `no-show` |
| BrightSmile Maya AI Calls | Tag is `maya-ai-call` |

## Workflows

### Published: BrightSmile Booking to Pipeline

- Trigger: Contact tag, Tag added includes `appointment-booked`.
- Action: Create or update opportunity in BrightSmile Patient Journey at Appointment Booked.
- Opportunity name: contact full name plus " - Appointment".
- Status: open. Duplicate opportunities off, so a repeat booking updates the existing card.
- No message actions.

### Draft: BrightSmile Confirmation and Reminder

- Trigger: customer booked appointment in the BrightSmile calendar.
- Internal notification that WhatsApp confirmation is pending channel connection.
- Wait until 1 day before appointment start.
- If tag includes `reminder-consent-yes`, move the opportunity to Reminder Sent.
- Not published. No WhatsApp, email or SMS action is saved yet, because the WhatsApp channel and templates are not connected.

### Draft: BrightSmile No-Show Recovery

- Trigger: appointment status is No-show in the BrightSmile calendar.
- Add `no-show` tag, move opportunity to No-Show, send internal notification.
- Not published. Recovery message action is pending WhatsApp connection.

### Draft: BrightSmile Review Request

- Trigger: appointment status is Showed in the BrightSmile calendar. The status list has no completed value, so Showed is the closest verified attendance status.
- Move opportunity to Completed and send internal notification.
- No `review-requested` tag is added, because no request has been sent.
- Not published. Review message action is pending WhatsApp connection.

## WhatsApp decision

WhatsApp is the planned main confirmation channel and email is optional. In the demo account, syncing an existing WhatsApp Business App sat behind a $10 per month per sub-account gate plus Meta per-message charges. Connecting a live business number for a fictional clinic was deferred, so no channel is connected and no patient message has been sent. An n8n route would still need the official Meta WhatsApp API, template approval and per-message charges, and chats would not sit on the GoHighLevel contact record. Unofficial QR routes were rejected because of number ban risk.

## Missed-call design

Design only until a real number is connected: a missed or after-hours call event sends the caller number to an n8n missed-call webhook, the contact is upserted with `maya-ai-call` and `missed-call`, a New Call pipeline card is created, and GoHighLevel sends WhatsApp follow-up once the channel exists. If the caller later books, `appointment-booked` removes them from Needs Follow-Up automatically.
