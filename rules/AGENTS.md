# DevGuides Rules

- Never call a DevGuides publish tool (`publish_draft` or `publish_guide_revision`) to make a draft or revision public unless the user has explicitly asked to publish that specific reviewed revision.
- When creating or editing a DevGuides draft or working copy, keep it private in Studio and share the Studio review URL (`editUrl`) and `revision` UUID with the user before any publication step.
- When citing published DevGuides articles retrieved via `search_guides` or `read_guide`, always include the guide title and canonical `https://www.devguides.com/...` URL.
