# Agent integration
The starter skills use the open Agent Skills directory format documented at https://agentskills.io/specification . Each skill has a SKILL.md with name and description frontmatter. Import the selected directory using the host's documented skill mechanism if supported, or read its instructions as ordinary Markdown. For scheduled use, configure the host's supported scheduler separately. No scheduler or connector is installed by these files.
Test with synthetic non-sensitive context first. For discovery, check evidence, novelty and no external writes. For social drafts, check that private details and unsupported claims are rejected and that no publication occurs by default. Verify each host separately. Format review and Git readback do not establish runtime compatibility. Life2Asset documentation and skills are licensed under MIT; linked third-party assets retain their own licenses.

## Discover skills before installing
If you already use Node.js and want to check what a compatible external skill manager can discover, the [Vercel skills CLI](https://github.com/vercel-labs/skills/blob/main/docs/commands.md) has a list-only mode:

```sh
npx skills@1.13.1 add crepzenstudio/life2asset --list
````

Verified 2026-12-30 using CLI 1.13.1 against public repository revision `9af0fd3a527c45f99cadd0faf84aa54ff9ce10c5`: it discovered all four skill directories and did not create a project agent-skill installation. This is a discovery check, not proof of installation or end-to-end execution; review the selected skill and your host's capabilities before installing anything. The CLI is optional, and reading the Markdown directly remains supported.
