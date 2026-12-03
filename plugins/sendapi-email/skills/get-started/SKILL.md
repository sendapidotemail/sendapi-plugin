---
name: get-started
description: Show the user which of their SendAPI.email domains can send email. Use when the user first connects SendAPI.email or asks what it can send from.
---

# Get started with SendAPI.email

1. Call `sendapi_list_domains`.
2. If no domain is verified, tell the user to add and verify one at https://sendapi.email/domains. Nothing can be sent until then.
3. Otherwise name the verified domains, and offer to send a test email with the `send-email` skill. Ask for the recipient: the tools do not know the user's own address.
