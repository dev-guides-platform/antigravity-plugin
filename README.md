# DevGuides for Google Antigravity

Connect **Google Antigravity** (App, CLI, and IDE) directly to **[DevGuides](https://www.devguides.com)** (`https://www.devguides.com/api/mcp`) over Streamable HTTP MCP with OAuth 2.1 + PKCE.

Search published engineering field guides in clean GitHub Flavored Markdown, create and revise private Studio drafts with optimistic concurrency, upload diagrams and animations, query readership analytics and discussions, and publish reviewed revisions.

---

## Install in Google Antigravity

### Antigravity CLI (`agy`)

```bash
# Install from GitHub
agy plugin install https://github.com/dev-guides-platform/antigravity-plugin
```

*(Once listed in the Antigravity Partner Marketplace, you can also install via `agy plugin install devguides@antigravity-plugins-partners` or from **Customizations → Marketplace** in the Antigravity App.)*

### Authenticate (Native OAuth 2.1 + CIMD)

Antigravity authenticates seamlessly with DevGuides using its native OAuth **Client ID Metadata Document** (`https://antigravity.google/oauth/client-metadata.json`)—no API keys or manual client IDs required:

1. In the **Antigravity App**, open **Customizations → Installed → MCP Servers** and click **Authenticate** next to `devguides` *(or in the **Antigravity CLI**, run `/mcp`, select `devguides_devguides`, and choose **Authenticate**)*.
2. On the DevGuides browser consent screen, select **Enable all** (or pick individual scopes) and click **Allow access**.
3. Copy the returned authorization code into Antigravity if prompted—your connection activates immediately across sessions. *(Tip: After server schema updates, run `/mcp` and refresh `devguides_devguides`—or restart `agy`—so the latest tool parameters load cleanly.)*

Active connections can be inspected or revoked anytime at [Account → Connected clients](https://www.devguides.com/account#connections-heading).

---

## Included Components

- **Remote MCP Server (`mcp_config.json`)**: Preconfigured Streamable HTTP endpoint (`https://www.devguides.com/api/mcp`, namespaced as `devguides_devguides`).
- **Agent Skill (`skills/devguides/SKILL.md` — `/devguides`)**: Procedural workflow for canonical Markdown search, private Studio drafting, multi-part or URL media imports, analytics queries, and revision-safe updates.
- **Safety Rules (`rules/AGENTS.md`)**: Always-on guardrails ensuring drafts and working-copy edits stay private in Studio until you explicitly approve publishing a specific revision UUID.

---

## OAuth Scopes & MCP Tools (18 Author Tools)

| Scope | Tools | Capabilities |
| --- | --- | --- |
| `guides:read` | `search_guides`, `read_guide`, `public_stats` | Search published guides by keyword or topic, read exact stored GitHub Flavored Markdown, and view catalog counts. |
| `drafts:read` | `list_drafts`, `read_draft` | List and read your private unpublished Studio drafts and edit links. |
| `drafts:write` | `create_draft`, `update_draft` | Create and update private Studio drafts with UUID `idempotencyKey` and `expectedRevision` protection. |
| `media:upload` | `begin_media_upload`, `finish_media_upload`, `import_media_from_url` | Upload PNG/JPEG/WebP covers & diagrams (≤ 3 MiB) and MP4/WebM animations (≤ 10 MiB), or import directly from a public HTTPS URL. |
| `guides:publish` | `publish_draft` | Publish an explicitly approved draft revision to a live canonical URL. |
| `revisions:read` | `list_guide_revisions`, `read_guide_revision` | Inspect pending private working copies of already-published guides. |
| `revisions:write` | `save_guide_revision` | Save edits to a published guide’s private working copy without changing the live page. |
| `revisions:read` + `guides:publish` | `publish_guide_revision` | Release an approved working-copy revision to the live guide URL. |
| `analytics:author` | `author_analytics`, `author_guide_metrics`, `author_activity` | Query 7-day and 14-day views, signed-in & guest reading depth, reaction breakdowns, shares, per-guide rankings, and reader discussion comments. |

---

## Documentation, Support & Governance

- **Setup & Documentation:** [Connect Google Antigravity to DevGuides](https://www.devguides.com/docs/connect#google-antigravity) · [MCP Tool Reference](https://www.devguides.com/docs/tools)
- **Support & Security:** [devguides.com/support](https://www.devguides.com/support) (`support@devguides.com`)
- **Policies:** [Privacy Policy](https://www.devguides.com/privacy) · [Terms of Service](https://www.devguides.com/terms)
- **License:** Distributed under the [MIT License](LICENSE) (`Copyright (c) 2026 WellSpun LLC`).
