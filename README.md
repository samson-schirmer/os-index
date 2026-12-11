# AI Tips — Repo Index

An index of repos from Samson's saved AI Tips Instagram posts — plus one carousel he flagged — with a **verified license and cost tier per entry** — built so an agent can quickly judge whether a repo is relevant to the work.

- **Machine-readable index:** [`index.json`](index.json) — one object per entry (`name`, `url`, `source_post`, `source_post_id`, `license`, `cost_tier`, `categories`, `purpose`, `stars`, `forks`, `last_push`, `archived`, `notes`).
- **Source of truth for verification:** `~/workspace/ai-tips-index/verified-repos.md` (local workspace; GitHub API checks 2026-12-07 and 2026-12-10) and `~/workspace/ai-tips-index/first-pass.md` (triage). @aiagently addition: `~/workspace/ai-tips-index/aiagently-100-things.md` (slide transcription) and `~/workspace/ai-tips-index/verification-aiagently-2026-12-11.json` (GitHub API checks 2026-12-11).

## Where this came from

Samson saved 158 posts in his Instagram "AI tips" collection. First pass (2026-12-07) fetched and classified 149 of them:

| Class | Count | Meaning |
|---|---|---|
| DIRECT | 8 | Caption links directly to a repo/docs |
| DM-GATED | 71 | Comment a keyword to receive links/docs via DM |
| NO-REPO | 68 | Tip/demo/opinion, no repo or DM offer |
| PAID | 2 | Pitches a paid course/tool/service |

Overlaps: #132 and #142 are DIRECT + DM-GATED; #120 is PAID + DM-GATED. ~34 of the 71 DM-gated posts promise repos; ~37 promise non-repo payloads (guides, prompts, templates, checklists, news links, PDFs). 9 saved posts never arrived via the API ([Likely] deleted/private) — unverified, not recoverable through that endpoint.

The 8 DIRECT posts contributed the first 25 entries, all verified against the GitHub API. The 71 DM-gated posts are **not** in this index — they need comment-to-DM review first, and nothing has been commented on or DM'd.

**@aiagently addition (2026-12-11).** Samson flagged [@aiagently's "100 Things to Install in Claude"](https://www.instagram.com/p/DgvJia0CJHx/) carousel (posted 2026-12-09; not in the saved collection) and asked for its repos in the index, keeping the slide grouping: 60 tools named on slides in 10 "teams" of 6. All 60 were verified against the GitHub API on 2026-12-11. Four were already indexed (UI/UX Pro Max Skill, Superpowers, Claude Ads, Hyperframes) and Graphify was a duplicate under a redirecting owner slug; `Shopify/dev-mcp` is dead as printed (404, no official repo found). The remaining **54 are new entries**, filed under their team categories below — **79 entries total**. The other 40 tools sit behind the post's comment-"100" DM guide, which was not requested; no comment was posted.

## License truth filter

"Open source" only counts with an actual OSI-style license. A free tier of a paid service is labeled freemium/paid, not open source.

| `cost_tier` | Meaning |
|---|---|
| `open-source` | OSI-style license on the repo (MIT, Apache-2.0, GPL-3.0, AGPL-3.0) |
| `freemium` | Free tier of a paid service, or an open-source wrapper that only works with a paid/freemium service account |
| `paid` | Only usable with a paid service/API (no meaningful free tier) |
| `unknown` | License could not be determined — **not** counted as open source |
| `free-doc` | A free document, not code |

Copyleft licenses (GPL-3.0, AGPL-3.0) are open source, but carry source-sharing obligations if you distribute or offer modified versions as a service — see the notes on Fincept Terminal, ComfyUI, Postiz and Twenty.

## Index by category

### agent-skills

| Repo | License | Stars | Purpose |
|---|---|---|---|
| [Nightshift](https://github.com/orwa-mahmoud/nightshift) | MIT | 702 | Autonomous overnight coding shifts for Claude Code / Codex / Cursor, with receipts |
| [Claude Ads](https://github.com/AgriciDaniel/claude-ads) | MIT | 11,690 | Paid-media ops skill for Claude Code across 12 ad platforms |
| [I Have ADHD](https://github.com/ayghri/i-have-adhd) | MIT | 65,983 | Skill that stops coding agents burying the answer |
| [Book to Skill](https://github.com/virgiliojr94/book-to-skill) | MIT | 40,162 | Books/docs → structured on-demand agent skills *(also knowledge-store)* |
| [OmniRoute](https://github.com/cheaper-inference/OmniRoute) | MIT | 93,429 | Hundreds of AI providers behind one OpenAI-compatible endpoint |
| [Superpowers](https://github.com/obra/superpowers) | MIT | 336,013 | Largest Claude Code skills framework + dev methodology |
| [GSD Core](https://github.com/open-gsd/gsd-core) | MIT | 12,189 | Spec-driven dev loop for Claude Code *(successor — see caveats)* |
| [UI/UX Pro Max Skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | MIT | 162,219 | Design-intelligence skill: styles, palettes, font pairings, full design systems |
| [Obsidian Skills](https://github.com/obsidianmd/obsidian-skills) | MIT | 57,943 | Teaches your agent to use Obsidian and open formats *(also knowledge-store)* |
| [Skills by Anthropic](https://github.com/anthropics/skills) | unknown (unknown) | 206,916 | Anthropic's official Agent Skills repo — no license file *(also office-team)* |
| [Knowledge Work Plugins](https://github.com/anthropics/knowledge-work-plugins) | Apache-2.0 | 37,874 | Anthropic plugins for knowledge workers in Claude Cowork *(also growth-team)* |
| [The Agency (agency-agents)](https://github.com/msitarzewski/agency-agents) | MIT | 174,152 | Specialized AI agent personas with processes and deliverables *(also expert-team)* |

### knowledge-store

| Repo | License | Stars | Purpose |
|---|---|---|---|
| [Open Notebook](https://github.com/lfnovo/open-notebook) | MIT | 42,720 | Open-source NotebookLM: chat with PDFs, videos, sites, notes |
| [OpenSEO](https://github.com/every-app/open-seo) | MIT | 30,301 | Open-source Semrush/Ahrefs alternative, MCP support |
| [Book to Skill](https://github.com/virgiliojr94/book-to-skill) | MIT | 40,162 | Books/docs → structured on-demand agent skills *(also agent-skills)* |
| [Graphify](https://github.com/Graphify-Labs/graphify) | Apache-2.0 | 159,554 | Codebase → queryable knowledge graph, Obsidian vault, plain-English answers |
| [Obsidian Skills](https://github.com/obsidianmd/obsidian-skills) | MIT | 57,943 | Agent skills for Obsidian and open formats *(also agent-skills)* |
| [Understand Anything](https://github.com/Egonex-AI/Understand-Anything) | MIT | 96,160 | Codebase → interactive, queryable knowledge graph *(also design-team)* |
| [Claude-Mem](https://github.com/thedotmack/claude-mem) | Apache-2.0 | 122,549 | Persistent memory across agent sessions (incl. OpenClaw) *(also office-team)* |

### creative-video

| Repo | License | Stars | Purpose |
|---|---|---|---|
| [Hyperframes](https://github.com/heygen-com/hyperframes) | Apache-2.0 | 98,402 | AI video editor driven by Claude Code / Codex / agents |
| [Open Generative AI](https://github.com/anil-matcha/open-generative-ai) | MIT | 38,526 | Free image/video generation studio, 800+ models |
| [ComfyUI](https://github.com/Comfy-Org/ComfyUI) | GPL-3.0 | 150,810 | Modular diffusion-model GUI/API/backend for local image/video generation |
| [Remotion](https://github.com/remotion-dev/remotion) | Remotion License (custom) (freemium) | 78,919 | Programmatic video with React — custom license, paid at company scale *(also social-team)* |
| [ElevenLabs MCP](https://github.com/elevenlabs/elevenlabs-mcp) | MIT (freemium) | 1,560 | Official ElevenLabs voice MCP — repo archived *(also social-team)* |

### trading-finance

| Repo | License | Stars | Purpose |
|---|---|---|---|
| [REA Hedge Funds paper](https://drive.google.com/file/d/183n4-0DCP3wCDkl-9wkhBm6l6Mo44hh1/view?usp=sharing) | n/a (doc) | — | Hedge-fund research paper on REA MCP + Opus 5.5 for trading agents *(free doc, not a repo)* |
| [Fincept Terminal](https://github.com/Fincept-Corporation/FinceptTerminal) | AGPL-3.0 | 34,669 | Finance app: market analytics, investment research, execution |
| [Vibe-Trading](https://github.com/HKUDS/Vibe-Trading) | MIT | 39,934 | Personal LLM trading agent (HKU research) — paper-trade first |

### security

| Repo | License | Stars | Purpose |
|---|---|---|---|
| [Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | MIT | 36,147 | Claude Code skill bundle for bug hunting / external red-team work |
| [Camofox Browser](https://github.com/jo-inc/camofox-browser) | MIT | 12,679 | Stealth headless browser for agents (bypasses bot detection) |
| [Strix](https://github.com/usestrix/strix) | Apache-2.0 | 79,927 | AI penetration-testing tool with working PoCs + fix guidance |

### writing

| Repo | License | Stars | Purpose |
|---|---|---|---|
| [No AI Slop](https://github.com/petergyang/no-ai-slop) | MIT | 14,157 | Removes 20+ AI-writing patterns ("slop") from text |
| [Humanizer](https://github.com/blader/humanizer) | MIT | 79,361 | Removes signs of AI-generated writing from text *(also marketing-team)* |

### learning

| Repo | License | Stars | Purpose |
|---|---|---|---|
| [AI Job Search](https://github.com/ai-job-search-dev/ai-job-search) | MIT | 75,415 | Job search that runs on your machine (Claude Code framework) |
| [Awesome Claude Code](https://github.com/hesreallyhim/awesome-claude-code) | unknown | 59,805 | Curated directory of Claude Code skills, hooks, plugins, tools |
| [Generative AI for Beginners](https://github.com/microsoft/generative-ai-for-beginners) | MIT | 125,186 | Free Microsoft course, 21 lessons (LLMs, RAG, function calling, LLMOps) |
| [100+ Subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) | MIT | 27,138 | Collection of 100+ specialized Claude Code subagents *(also expert-team)* |

## @aiagently "100 Things" — by team

The carousel's grouping, preserved. Each team lists all 6 slide items; duplicates of earlier entries and the one dead repo are marked rather than re-indexed. License cell shows the cost tier where it is not plain open source.

### The design team — "makes it look good" (`design-team`)

| Repo | License | Stars | Purpose |
|---|---|---|---|
| [UI/UX Pro Max Skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | MIT | 162,219 | *(already indexed above — same repo)* |
| [Taste Skill](https://github.com/Leonxlnx/taste-skill) | MIT | 128,129 | Art direction for coding agents: reference images + browser check |
| [Impeccable](https://github.com/pbakaus/impeccable) | Apache-2.0 | 125,189 | Design vocabulary + critique/audit for coding agents |
| [Archify](https://github.com/tt-a1i/archify) | Apache-2.0 | 107,682 | Idea/plan/codebase → interactive diagram or one-page answer |
| [Understand Anything](https://github.com/Egonex-AI/Understand-Anything) | MIT | 96,160 | Codebase → interactive knowledge graph *(also knowledge-store)* |
| [Diagram Design](https://github.com/cathrynlavery/diagram-design) | MIT | 81,442 | Editorial diagrams, 54 types, HTML + SVG |

### The research team — "finds the answers" (`research-team`)

| Repo | License | Stars | Purpose |
|---|---|---|---|
| [Agent Reach](https://github.com/Panniantong/Agent-Reach) | MIT | 119,497 | Read/search Twitter, Reddit, YouTube, GitHub etc. via one CLI, zero API fees |
| [Last 30 Days](https://github.com/mvanhorn/last30days-skill) | MIT | 83,376 | Social search across Reddit, X, TikTok, HN, Polymarket, 15+ sources |
| [Graphify](https://github.com/Graphify-Labs/graphify) | Apache-2.0 | 159,554 | *(already indexed above — same repo)* |
| [Firecrawl MCP Server](https://github.com/firecrawl/firecrawl-mcp-server) | MIT (freemium) | 8,038 | Search/scrape/crawl the web via MCP — needs Firecrawl API key |
| [Exa MCP Server](https://github.com/exa-labs/exa-mcp-server) | MIT (freemium) | 5,320 | Web search/crawling via MCP — needs Exa API key |
| [Context7](https://github.com/upstash/context7) | MIT | 66,241 | Up-to-date library docs for agents; hosted service freemium |

### The office team — "keeps Claude sharp" (`office-team`)

| Repo | License | Stars | Purpose |
|---|---|---|---|
| [Superpowers](https://github.com/obra/superpowers) | MIT | 336,013 | *(already indexed above — same repo)* |
| [Ponytail](https://github.com/DietrichGebert/ponytail) | MIT | 208,753 | Laziest-senior-dev skill: best code is code never written |
| [Skills by Anthropic](https://github.com/anthropics/skills) | unknown (unknown) | 206,916 | Anthropic's Agent Skills repo — no license file *(also agent-skills)* |
| [Caveman](https://github.com/JuliusBrussee/caveman) | Apache-2.0 | 126,109 | Shorter agent answers, smaller tool output, originals recoverable |
| [Claude-Mem](https://github.com/thedotmack/claude-mem) | Apache-2.0 | 122,549 | Persistent cross-session agent memory *(also knowledge-store)* |
| [Google Workspace MCP](https://github.com/taylorwilsdon/google_workspace_mcp) | MIT | 3,650 | Gmail/Calendar/Docs/Sheets/Drive control via MCP (third-party) |

### The SEO team — "gets you found" (`seo-team`)

| Repo | License | Stars | Purpose |
|---|---|---|---|
| [Claude SEO](https://github.com/AgriciDaniel/claude-seo) | MIT | 35,430 | 29 sub-skills + 20 sub-agents: technical SEO, GEO/AEO, reporting |
| [Claude Blog](https://github.com/AgriciDaniel/claude-blog) | MIT | 3,063 | Answer-first blog writer with reviewer scoring + delivery gates |
| [GEO-SEO](https://github.com/zubair-trabzada/geo-seo-claude) | MIT | 12,244 | AI-search citability, crawler analysis, brand authority, PDF reports |
| [Open SEO MCP Skills (Ryze)](https://github.com/Ryze-AI-Adgent/open-seo-mcp-claude-skills) | MIT (freemium) | 11,780 | SEO skills via Ryze AI's MCP connector — not every-app/open-seo |
| [Search Console MCP](https://github.com/AminForou/mcp-gsc) | MIT | 2,378 | Search Console data for Claude — needs GSC property + OAuth |
| [DataForSEO MCP Server](https://github.com/dataforseo/mcp-server-typescript) | Apache-2.0 (paid) | 266 | SERP/keyword/backlink data — paid API, minimum deposit |

### The marketing team — "sells the work" (`marketing-team`)

| Repo | License | Stars | Purpose |
|---|---|---|---|
| [Marketing Skills](https://github.com/coreyhaines31/marketingskills) | MIT | 65,709 | CRO, copywriting, SEO, analytics, growth engineering skills |
| [Humanizer](https://github.com/blader/humanizer) | MIT | 79,361 | Removes AI-writing tells *(also writing)* |
| [AI Marketing (zubair-trabzada)](https://github.com/zubair-trabzada/ai-marketing-claude) | MIT | 3,015 | 15 marketing skills + subagents — stale since 2026-03-02 |
| [AI Marketing Skills (ericosiu)](https://github.com/ericosiu/ai-marketing-skills) | MIT | 3,933 | Growth experiments, pipeline, content ops, outbound, SEO |
| [Resend MCP](https://github.com/resend/resend-mcp) | MIT (freemium) | 590 | Send email via Resend MCP — needs Resend account/API key |
| [PostHog MCP](https://github.com/PostHog/mcp) | MIT (freemium) | 152 | Official PostHog MCP — repo ARCHIVED 2026-01-19 |

### The ads team — "buys the attention" (`ads-team`)

| Repo | License | Stars | Purpose |
|---|---|---|---|
| [Claude Ads](https://github.com/AgriciDaniel/claude-ads) | MIT | 11,690 | *(already indexed above — same repo)* |
| [Meta Ads MCP (Pipeboard)](https://github.com/pipeboard-co/meta-ads-mcp) | BSL-1.1 (freemium) | 1,409 | Hosted Meta Ads MCP, free plan — BSL-1.1, not open source |
| [Google Ads MCP](https://github.com/googleads/google-ads-mcp) | Apache-2.0 (freemium) | 1,288 | Google's official Google Ads MCP — needs ads account + dev token |
| [Facebook Ads MCP Server](https://github.com/gomarble-ai/facebook-ads-mcp-server) | MIT (freemium) | 370 | Meta ads analysis MCP — needs Meta ad account |
| [Ads Audit](https://github.com/tapanshah/Ads-audit-Claude) | MIT | 0 | 0 stars, no description, stale — slide claim unverifiable |
| [Google Analytics MCP](https://github.com/googleanalytics/google-analytics-mcp) | Apache-2.0 | 3,959 | GA4 reports/realtime via MCP — needs GA property + GCP project |

### The social team — "shows up every day" (`social-team`)

| Repo | License | Stars | Purpose |
|---|---|---|---|
| [Social Media Skills](https://github.com/charlie947/social-media-skills) | MIT | 4,914 | Social content skills for agents |
| [Hyperframes](https://github.com/heygen-com/hyperframes) | Apache-2.0 | 98,402 | *(already indexed above — same repo)* |
| [Remotion](https://github.com/remotion-dev/remotion) | Remotion License (custom) (freemium) | 78,919 | Programmatic video with React — custom license *(also creative-video)* |
| [Postiz](https://github.com/gitroomhq/postiz-app) | AGPL-3.0 | 43,526 | Self-hostable agentic social scheduling (AGPL-3.0) |
| [Viral Content Skills](https://github.com/vyralcontent/content-skills) | MIT | 372 | Hooks/scripts/carousels for TikTok, Reels, Shorts |
| [ElevenLabs MCP](https://github.com/elevenlabs/elevenlabs-mcp) | MIT (freemium) | 1,560 | Voice/TTS MCP — repo ARCHIVED; needs ElevenLabs key *(also creative-video)* |

### The automation team — "does the boring work" (`automation-team`)

| Repo | License | Stars | Purpose |
|---|---|---|---|
| [n8n MCP](https://github.com/czlonkowski/n8n-mcp) | MIT | 23,370 | Operate n8n workflows from an MCP client |
| [n8n Skills](https://github.com/czlonkowski/n8n-skills) | MIT | 6,783 | Claude Code skillset for building n8n workflows |
| [Composio](https://github.com/ComposioHQ/composio) | MIT (freemium) | 31,547 | 1000+ toolkits + auth for agents — hosted platform, API key |
| [Browser Use](https://github.com/browser-use/browser-use) | MIT | 123,226 | Browser infrastructure for agents — now marketed as stealth/anti-bot |
| [Activepieces](https://github.com/activepieces/activepieces) | MIT (core; ee/ proprietary) | 26,019 | Self-hostable workflow automation, ~400 MCP servers (MIT core) |
| [Playwright MCP](https://github.com/microsoft/playwright-mcp) | Apache-2.0 | 40,895 | Microsoft's Playwright browser-control MCP |

### The growth team — "turns work into revenue" (`growth-team`)

| Repo | License | Stars | Purpose |
|---|---|---|---|
| [Knowledge Work Plugins](https://github.com/anthropics/knowledge-work-plugins) | Apache-2.0 | 37,874 | Anthropic Cowork plugins for knowledge workers *(also agent-skills)* |
| [Stripe AI (agent-toolkit)](https://github.com/stripe/ai) | MIT (freemium) | 2,132 | Build AI products on Stripe — needs Stripe account |
| [Hormozi Audit](https://github.com/viclaranja/hormozi-ai-skill) | MIT | 16 | Cited business diagnosis from 9,330 MoreMozi passages — 16 stars |
| [Wondel Skills](https://github.com/wondelai/skills) | MIT | 3,319 | 50 skills + 12 journeys from bestselling business books |
| [Twenty](https://github.com/twentyhq/twenty) | AGPL-3.0 (mostly; some files commercial) | 62,132 | Self-hostable open-source CRM (mostly AGPL-3.0) |
| Shopify Dev MCP (`Shopify/dev-mcp` as printed) | — | — | **Dead as printed:** 404, no official repo found — not indexed |

### The expert team — "thinks it through" (`expert-team`)

| Repo | License | Stars | Purpose |
|---|---|---|---|
| [LLM Council](https://github.com/karpathy/llm-council) | unknown (unknown) | 27,525 | Karpathy's multi-LLM deliberation — no license, stale |
| [Council Skill](https://github.com/aiwithremy/claude-skills-llm-council) | unknown (unknown) | 3,554 | 5 AI advisors with peer review — no license, stale |
| [Hormozi Skills](https://github.com/alexsmedile/hormozi-skills) | MIT | 333 | Hormozi-inspired offer-system skill library |
| [Cold Outreach (Hormozi)](https://github.com/rediumvex/hormozi-sales-cold-outreach-claude) | MIT | 41 | Offers + $10M playbook + cold-outreach skills — 41 stars |
| [The Agency (agency-agents)](https://github.com/msitarzewski/agency-agents) | MIT | 174,152 | Specialized agent personas with deliverables *(also agent-skills)* |
| [100+ Subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) | MIT | 27,138 | 100+ Claude Code subagents directory *(also learning)* |
## Caveats — read before using

- **Get Shit Done is archived — use GSD Core.** The caption's repo (`gsd-build/get-shit-done`, 64,062 stars) was archived June 2026. Its install command (`npx get-shit-done-cc`) installs the dead version — do not use it. Development continues as [GSD Core](https://github.com/open-gsd/gsd-core) (MIT, active). The archived original is **not** a separate index entry; it is noted inside the GSD Core entry.
- **Awesome Claude Code has no license file** (NOASSERTION). Per the license rule it is **not** counted as open source; `cost_tier: unknown`.
- **#29 REA is a Drive doc, not a repo.** The REA MCP repo itself was never linked in the caption, so it is unverified. The paper is filed under `trading-finance` with `cost_tier: free-doc`.
- **Copyleft:** Fincept Terminal is AGPL-3.0 and ComfyUI is GPL-3.0 — fine to run personally; distributing modified versions (or offering AGPL code as a network service) carries source-sharing obligations.
- **Offensive-security flags:** Claude-BugHunter, Strix, and Camofox are adversarial/pentest tooling. Do not point them at Comcast systems without the security team's view. Vibe-Trading can place real trades — paper-trade first.
- **Caption claims taken as-is, not independently verified:** Graphify "71.5x fewer tokens," Superpowers "in Anthropic's plugin marketplace," the REA paper's "6-page" length.
- **Category judgment calls:** AI Job Search is filed under `learning` (least-wrong bucket for a job-search agent; low relevance to Samson's work). OmniRoute is filed under `agent-skills` as LLM routing for agents, though it is not a skill per se; the repo is MIT open source while its hosted service has a freemium tier (noted in the entry).
- **Quiet repos:** No AI Slop last pushed 2026-09-02 (~3 months quiet at verification). Obsidian Skills last pushed 2026-11-26.
- **@aiagently slide accuracy:** 4 of 60 slugs were misprinted and corrected during verification — `google-workspace-mcp` → `google_workspace_mcp` (underscores), `taapanshah` → `tapanshah`, `viralcontent` → `vyralcontent`, `alexsmadile` → `alexsmedile` — and one repo name was truncated on the slide (`rediumvex/hormozi-sales-cold-outreach-claude`). Two more had been renamed and redirect (`Ryze-AI-Adgent/open-seo-mcp-skills` → `open-seo-mcp-claude-skills`, `resend/mcp-send-email` → `resend/resend-mcp`, plus `stripe/agent-toolkit` → `stripe/ai` and `Lum1104/Understand-Anything` → `Egonex-AI/Understand-Anything`). "Adgent" itself is spelled correctly. `Shopify/dev-mcp` does not exist as printed.
- **Archived @aiagently entries:** PostHog MCP (archived, last push 2026-01-19) and ElevenLabs MCP (archived, last push 2026-08-20) are indexed for completeness — do not build on either repo.
- **No-license @aiagently entries:** anthropics/skills, karpathy/llm-council and aiwithremy/claude-skills-llm-council have no license file; `cost_tier: unknown`, not counted as open source. Pipeboard's Meta Ads MCP is BSL-1.1 (source-available, converts to Apache-2.0 in 2029) and Remotion is a custom license (paid at company scale) — neither is OSI open source.
- **Paid-service wrappers:** Firecrawl, Exa, Resend, PostHog, ElevenLabs, Composio, Stripe, Ryze (Open SEO MCP Skills) and the ad-platform MCPs are MIT/Apache wrappers that only work with the underlying service account/API key — labeled `freemium`; DataForSEO is `paid`. Google Workspace/Search Console/Analytics MCPs wrap free Google services and stay `open-source` with account notes. Context7 follows the OmniRoute precedent (MIT repo, freemium hosted service).
- **Name collision:** "Open SEO" on the slide is Ryze AI's skills pack, unrelated to every-app/open-seo already in this index.
- **Stale @aiagently entries (>6 months quiet at verification):** AI Marketing (zubair-trabzada, 2026-03-02), Ads Audit (2026-03-16, also 0 stars), LLM Council (2025-11-22), Council Skill (2026-04-26), PostHog MCP (2026-01-19, archived).
- **Stars/forks/last_push are point-in-time** (verified 2026-12-07, 2026-12-10 and 2026-12-11). Re-verify before relying on them.

## What is NOT in this index

- The 71 DM-gated posts (comment-to-DM). No comments have been posted and no DMs sent. Those need Samson's review and sign-off before any commenting happens. (The @aiagently slides were public; only its 40-tool guide is DM-gated, and it was not requested.)
- The other 40 tools from @aiagently's "100 Things" — behind the comment-"100" DM guide.
- `Shopify/dev-mcp` as printed on the slide — 404, no official repo found; not indexed.
- The 68 NO-REPO posts and 2 PAID posts — no repo to index.
- The 9 saved posts that never arrived via the Instagram API.

## Maintenance

Re-verify entries against the GitHub API when reusing them — licenses, archival status, and star counts move. When DM-gated posts are approved and their repos verified, add them to `index.json` and the tables above in the same format. @aiagently verification detail: `~/workspace/ai-tips-index/verification-aiagently-2026-12-11.json`.
