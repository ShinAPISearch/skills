# ShinAPI skill

Japanese web search for AI agents. Returns relevant pages with excerpts and sources.

The `shinapi` Agent Skill tells an agent when to search ShinAPI, how to ask and what an answer means. It
calls https://api.shinapi.com/v1/search with a key from https://console.shinapi.com, set as `SHINAPI_KEY`.

## Install

```
npx skills add ShinAPISearch/skills
```

Or copy `skills/shinapi/SKILL.md` into your agent's skills folder. An agent that speaks MCP can use the
`japanese_web_search` tool of https://api.shinapi.com/mcp instead, or as well.

## What it sends

Each search sends its query and options, with the key, to https://api.shinapi.com/v1/search, and is charged to the key's workspace. The
privacy policy is at https://shinapi.com/en/privacy/.

Read the docs at https://docs.shinapi.com.
