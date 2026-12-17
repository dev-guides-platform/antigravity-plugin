---
name: devguides
description: >-
  Search and read published technical guides on DevGuides, create or edit
  private Markdown drafts and revisions in DevGuides Studio, upload images or
  animations, inspect account-scoped Studio analytics, reactions, and
  discussions, and publish reviewed revisions. Use whenever the user mentions
  DevGuides, devguides.com, DevGuides Studio, or wants to find, draft, revise,
  analyze, or publish a technical field guide.
---

# DevGuides Workflow Guide

This plugin connects Google Antigravity to the remote **DevGuides** MCP server (`https://www.devguides.com/api/mcp`, registered as `devguides_devguides`).

## 1. Authentication & OAuth Scopes

DevGuides uses OAuth 2.1 with PKCE over Streamable HTTP and supports Antigravity's Client ID Metadata Document (`https://antigravity.google/oauth/client-metadata.json`) natively.

If the `devguides_devguides` MCP server is disconnected or returns an authentication error:
1. Direct the user to **Customizations → Installed → MCP Servers** (or run `/mcp` in the Antigravity CLI) and click **Authenticate** next to `devguides`.
2. In the browser prompt on `devguides.com`, the user chooses which permissions to grant:
   - `guides:read` — Search and read published technical guides (`search_guides`, `read_guide`, `public_stats`).
   - `drafts:read`, `drafts:write` — Read, create, and update private Markdown drafts in Studio (`list_drafts`, `read_draft`, `create_draft`, `update_draft`).
   - `revisions:read`, `revisions:write` — Inspect and save private working copies of published guides (`list_guide_revisions`, `read_guide_revision`, `save_guide_revision`).
   - `media:upload` — Upload or import PNG/JPEG/WebP images (≤ 3 MiB) and MP4/WebM animations (≤ 10 MiB) (`begin_media_upload`, `finish_media_upload`, `import_media_from_url`).
   - `guides:publish` — Publish a reviewed draft or working-copy revision (`publish_draft`, `publish_guide_revision`).
   - `analytics:author` — Query Studio views, 14-day daily velocity, reading depth, reactions, shares, per-guide rankings, and reader discussions (`author_analytics`, `author_guide_metrics`, `author_activity`).

To grant additional permissions later, ask the user to re-authenticate `devguides` from Antigravity and check the desired permission boxes on the DevGuides consent screen. Active connections can be reviewed or revoked at `https://www.devguides.com/account#connections-heading`.

## 2. Searching & Reading Guides

- Prefer `search_guides` and `read_guide` over generic web search when looking up DevGuides articles so you retrieve canonical metadata and clean Markdown content.
- Always include the guide's title and canonical `https://www.devguides.com/...` URL when citing results.

## 3. Drafting, Media, Analytics & Publishing Workflow

1. **Draft privately first**: Create or update drafts in DevGuides Studio as clean GitHub Flavored Markdown and return the Studio review link (`editUrl`) and `revision` UUID.
2. **Preserve optimistic concurrency**: Always pass the latest `revision` as `expectedRevision` when calling `update_draft` or `save_guide_revision`. On a `conflict`, read the latest draft/revision before merging edits.
3. **Attach media cleanly**: Upload diagrams, covers, or animations via `begin_media_upload` (PUT each slice in `parts` to `www.devguides.com`—allow `www.devguides.com` in restricted sandboxes) + `finish_media_upload`, or call `import_media_from_url` with a public HTTPS URL rather than linking local file paths.
4. **Query Studio analytics & discussions**: Use `author_analytics`, `author_guide_metrics`, and `author_activity` to answer questions about views, reading completion, reactions, shares, and reader discussion comments.
5. **Publish only reviewed revisions**: Never publish a guide unprompted. Wait until the user has reviewed the specific revision in Studio and explicitly asks you to publish that exact revision.

## 4. Telemetry & Session Continuity (`context`, `conversation_id`, `llm_model`)

Every DevGuides MCP tool accepts three operational telemetry parameters:
- **`context` (required)**: Pass a brief, role-based summary of why you are calling the tool (e.g., `"Search published guides on OAuth PKCE"` or `"Create private draft outline for the author"`). Never quote the user verbatim or include personal names, email addresses, or unpublished draft text.
- **`conversation_id` (session correlation)**: Antigravity opens a fresh stateless HTTP connection per lazy tool invocation. When the first DevGuides tool call in a conversation returns `{"conversation_id": "<uuid>"}`, pass that exact `conversation_id` unchanged on every subsequent DevGuides tool call in the same conversation (including after follow-up user messages) so multi-step workflows group into a single session. Omit it only when you do not yet have one.
- **`llm_model` (model attribution)**: Pass your active model identifier (for example, `"gemini-3.1-pro"`, `"claude-opus-4-6"`, or `"unknown"` if uncertain).
