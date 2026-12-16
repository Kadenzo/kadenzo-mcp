# Kadenzo plugin for Claude Code

Schedule, review and analyze social media posts on 11 networks from Claude Code, through Kadenzo's
hosted MCP server (`https://studio.kadenzo.app/api/mcp`). Includes a scheduling skill that has Claude
check your accounts and time zone, validate first and confirm before anything is scheduled.

```
/plugin install kadenzo --marketplace Kadenzo/kadenzo-mcp
```

Then run `/mcp`, pick `plugin:kadenzo:kadenzo` and sign in with your Kadenzo account. Needs a
Professional or Enterprise plan. Docs: https://studio.kadenzo.app/developers

## Which tools use an AI model

`generate_content` sends your topic, platform and goal to Kadenzo's servers, where **Anthropic's
Claude** writes the post copy. Kadenzo runs that call with its own Anthropic account. The
social-listening tools (`list_mentions`, `get_listening_analytics`, `get_share_of_voice`) return
mentions that Kadenzo has already scored for sentiment and relevance with Anthropic's Claude. Every
other tool reads or changes your Kadenzo data directly, with no model involved.

The skill here is a copy of `skills/kadenzo-social-scheduling` at the repo root (used by the Cursor
plugin). Edit both together.
