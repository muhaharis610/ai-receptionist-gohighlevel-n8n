# Setup Guide

This guide rebuilds the BrightSmile demo in your own Retell, n8n and GoHighLevel accounts. Use fictional contacts only until every step is tested.

## 1. GoHighLevel calendar and token

1. Create the calendar described in `gohighlevel-setup.md`.
2. Note your location ID and calendar ID. They replace `YOUR_LOCATION_ID` and `YOUR_CALENDAR_ID` in the workflow JSON.
3. Create a Private Integration token with only these scopes:
   - `contacts.readonly`
   - `contacts.write`
   - `calendars.readonly`
   - `calendars/events.readonly`
   - `calendars/events.write`
4. Do not add payments, conversations, workflows or other scopes for this system.

## 2. n8n credential and workflow

1. In n8n, create a Header Auth credential. Header name: `Authorization`. Header value: `Bearer` followed by one space and your GoHighLevel token.
2. Import `workflows/brightsmile-maya-tools.json`.
3. Replace every `YOUR_LOCATION_ID` and `YOUR_CALENDAR_ID` placeholder.
4. Attach your Header Auth credential to every HTTP Request node. The imported file contains only a credential name placeholder, never a token.
5. Publish the workflow so the production webhook URLs are live:
   - `https://YOUR_N8N_HOST/webhook/maya-availability`
   - `https://YOUR_N8N_HOST/webhook/maya-booking`
   - `https://YOUR_N8N_HOST/webhook/maya-call-outcome`

## 3. Retell agent

Create Maya using `retell-agent.md`, then add the two custom functions pointing at the availability and booking webhook URLs. Add the six post-call extraction fields and set the agent-level webhook URL to the call outcome URL with only the Call analyzed event selected. Publish the agent.

## 4. GoHighLevel CRM layer

Create the tag definitions, pipeline, smart lists and workflows in `gohighlevel-setup.md`. Create tag definitions before smart lists, because the smart list filter may reject tags that do not exist yet. Publish only the Booking to Pipeline workflow at first. Keep confirmation, no-show and review workflows as drafts until a messaging channel is connected and approved.

## 5. Test in a safe order

1. Send incomplete booking details to the booking webhook. Expect a spoken-format error result and nothing created in GoHighLevel.
2. Send a fictional valid booking. Expect success only after GoHighLevel confirms, then verify the appointment inside GoHighLevel itself.
3. Run one short voice test: check availability, book, confirm reminder consent.
4. Verify tags, pipeline stage and smart list membership on the contact.
5. Check the n8n executions for all three branches.
6. Send an incomplete phone number. Expect the valid-mobile-number message and no booking. The workflow requires a plus sign followed by 11 to 15 digits in total.

## 6. Before real patient use

- Connect a real phone number or forwarding from the clinic number.
- Connect WhatsApp or another approved messaging channel, confirm template rules and per-message cost, and only then publish message workflows.
- Add webhook signature or shared-secret verification, rate limits, error alerts and a data retention policy.
- Use calendar settings that match real service durations.
- Review consent, privacy and medical safety wording for the clinic and country.
