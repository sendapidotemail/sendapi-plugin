---
name: send-email
description: Send an email through SendAPI.email from the user's verified domain and check that it was delivered. Use when the user asks to send an email or notify someone by email.
---

# Send an email with SendAPI.email

1. Call `sendapi_list_domains`. The `from` address must be on a domain it lists as verified. If the user has not named the sender, ask which address to use.
2. Before sending, show the user the sender, the recipients, the subject and the body, and wait for their go-ahead. Every email goes out for real and costs one credit per recipient. Agents can send to at most 100 recipients an hour from one account. For a list of more than 100 recipients, such as a newsletter, don't send it in batches or spread it over hours; tell the user to send it through the API (https://sendapi.email/docs).
3. Call `sendapi_send_email`. Pass an `idempotency_key` unique to this email, so a retried call does not send it twice. Set `track` to false for sign-in codes, password resets and other private messages.
4. Report the email's id. To check delivery, call `sendapi_get_email` with that id and report its status and events as the tool returned them.
5. If the tool refuses, tell the user its message. The codes: `domain_not_verified`, `out_of_credits` (buy more at https://sendapi.email/billing), `attachments_too_large` (1 MB in total from an agent), `agent_hourly_limit` (100 recipients an hour from agents), `agent_sending_paused` (after 10 hard bounces or a complaint in the last 24 hours).
