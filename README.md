# SendAPI.email plugin

Send email from your own verified domains with [SendAPI.email](https://sendapi.email), from Claude Code or Codex.

The plugin connects to `https://agent.sendapi.email/mcp`. You sign in once in your browser and choose Allow; no API key is stored. It has three tools:

- `sendapi_list_domains`: your sending domains and which are verified
- `sendapi_send_email`: send an email from a verified domain
- `sendapi_get_email`: an email's delivery status and events

## Claude Code

```
/plugin marketplace add sendapidotemail/sendapi-plugin
/plugin install sendapi-email@sendapidotemail
```

Then run `/mcp` and sign in.

## Codex

```
codex plugin marketplace add sendapidotemail/sendapi-plugin
codex plugin add sendapi-email@sendapidotemail
codex mcp login sendapi-email
```

Then start a new Codex session.

## Without the plugin

```
claude mcp add --transport http sendapi-email https://agent.sendapi.email/mcp
codex mcp add sendapi-email --url https://agent.sendapi.email/mcp
```

Docs: https://sendapi.email/docs#agents. Support: support@sendapi.email.
