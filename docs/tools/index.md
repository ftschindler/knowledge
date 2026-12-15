# Tools

Tools and projects worth a page of their own: what each one is, who makes it, and what it is
for.

One page per tool, flat. The subject of a page rides on its tags rather than on a directory, so
everything learned *about* a tool lives under its own nature and links back here: a bug it has
is a [finding](../findings/index.md), a phase spent on it is an
[exploration](../explorations/index.md).

Something I created belongs here too, and is tagged `self-authored` so it shows up on [my page](../people/felix_schindler.md).

**A page about somebody's repository carries their name, in the title and in the filename**, as
`agent-wiki (TacoTakumi)` in `agent_wiki_tacotakumi.md`. Exceptions are products with a vendor
behind them: they keep their plain name, because `uv` is Astral's and will not be anyone else's.

- [agent-wiki (TacoTakumi)](agent_wiki_tacotakumi.md) - `awiki`: a CLI-driven markdown vault agents search before the web, and what this knowledge base ran on before it was an OKF bundle
- [agent-knowledge (stjbrown)](agent_knowledge_stjbrown.md) - the `kb-*` skills rather than an engine for maintaining OKF bundles, and the upstream whose own bundle is cited here
- [federated-knowledge-skills (Felix Schindler)](federated_knowledge_skills_schindler.md) - mine: the `fkb` skill, CLI and hooks that bind privacy-tiered bundles into a federation, and what this bundle is now written through
- [federated-agent-kits (Felix Schindler)](federated_agent_kits_schindler.md) - also mine: one manifest line instead of a skill copied by hand into every harness that wants it
- [project-wiki (giodra96)](project_wiki_giodra96.md) - the LLM wiki pattern aimed at a repository rather than a person, with a closed taxonomy of requirements, decisions and traceability
- [Docker](docker.md) - the container engine, run rootless as a user unit on Arch, and the table of where config, data and logs move to when it is
- [uv](uv.md) - the Python manager under everything here, and the manifest-versus-lockfile split several principles turn on
- [pyMOR](pymor.md) - the model order reduction library I co-author, built on interfaces an external solver can implement
- [Dependabot](dependabot.md) - the update bot, and the three different things that share its name
- [wshm](wshm.md) - the self-hosted repo agent whose free edition triages and scores, and whose review, auto-fix and merge are sold separately or not written yet
- [opencode](opencode.md) - the terminal agent that writes most of these pages, and the one-directory-per-provider config my own setup is built from
- [oh-my-openagent (YeonGyu-Kim)](oh_my_openagent_yeongyu.md) - the plugin that gives opencode its agents and skills, the three editions it grew into, and the opencode 2.x break that stops it loading
- [OpenChamber](openchamber.md) - the desktop, web and mobile workspace that drives an opencode server rather than replacing it, and what adopting it would and would not change here
- [Freehand](freehand.md) - Microsoft Research's harness with one bash tool, a 200-word prompt and model-managed context, and the benchmark claim that reverses on smaller models
- [Inference Manager (Canonical)](inference_canonical.md) - draft, from the docs: one CLI and one local OpenAI endpoint over Canonical's model-per-snap inference snaps
- [markitdown](markitdown.md) - Microsoft's PDF-and-Office-to-Markdown converter, as a command and as the MCP server an agent calls
- [git-ai](git_ai.md) - the git extension that records which lines an agent wrote, where it puts itself, and what that leaves behind
- [linkspector](linkspector.md) - the link checker this bundle commits through, the two passes it resolves every link with, and the schema that refuses to be annotated
- [puppeteer](puppeteer.md) - the browser automation library under linkspector, and the hardcoded Chrome revision that decides what actually launches
- [skills (Vercel Labs)](skills_vercel_labs.md) - `npx skills add`: the installer that discovers a skill by finding its `SKILL.md`, and the leaderboard it reports installs to
- [caveman (Julius Brussee)](caveman_brussee.md) - the terseness skill, the four commercial layers sold under the same name, and what survives once the token-saving argument is dropped
- [ponytail (Dietrich Gebert)](ponytail_gebert.md) - the seven-rung ladder an agent climbs before writing code, the benchmark its author retracted, and why I took the review commands and left the ruleset
- [liseur and liseur-sync (Chmouel Boudjnah)](liseur_chmouel.md) - EPUB reader for Android with self-hosted sync server, reading-position synchronization across devices, KOReader compatibility, and offline PWA web reader
- [WirePlumber](wireplumber.md) - the session manager that decides what reaches a PipeWire graph, and the half of the audio stack that owns the decision when a device never appears
- [peon-ping](peon_ping.md) - Warcraft III voice lines on agent hooks, the twelve lifecycle events and plaintext prompt log that come with them, and the three paths its own uninstaller misses
- [Voxtype (Peter Jackson)](voxtype_jackson.md) - stub: push-to-talk dictation as a single Rust binary, with eight local engines behind one config line
- [Vocalinux (VocaHQ)](vocalinux_vocahq.md) - stub: the AGPL Python alternative, dictating from a tray icon on X11 and Wayland alike
- [Math*DB MCP (MaRDI4NFDI)](mathstardb_mcp_mardi4nfdi.md) - draft: one public MCP server over MaRDI's model and algorithm graphs, and the tools that walk from a model to the software that solves it
