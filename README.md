# Tools I Found Along the Way

A running list of repositories, tools, and design references I came across while building my own systems. These are **links, not code** — nothing here is vendored, forked, or redistributed. Each project belongs to its creator; links go to the original source.

Curated by [Jon Jason](https://jonjason.com/?utm_source=awesome-repos&utm_medium=readme&utm_campaign=attribution) · [jonjason.com/skills](https://jonjason.com/skills?utm_source=awesome-repos&utm_medium=readme&utm_campaign=attribution)

> **On licenses:** the license column is a starting point, not legal advice. Check the repo before you use anything commercially — licenses change, and "no license file" means all rights reserved, not public domain.

---

## Agent safety and control

| Repo | What it does | License |
|---|---|---|
| [Dicklesworthstone/destructive_command_guard](https://github.com/Dicklesworthstone/destructive_command_guard) | Rust pre-execution hook that blocks destructive shell commands before an AI agent runs them. Has saved me more than once. | MIT |
| [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) | Makes an agent build the lazy, simple version instead of over-engineering. | check repo |
| [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) | Terse-prose mode for agents. Pairs well with the above. | check repo |

## Agent workflow and quality

| Repo | What it does | License |
|---|---|---|
| [robonuggets/gauntlet-loop](https://github.com/robonuggets/gauntlet-loop) | Turns a goal into one paste-ready prompt that runs a builder and a separate harsh critic against a real, named quality bar and loops until the work wins the blind comparison. The bar is the trick — a vague one gets you approval, not quality. Technique originally [Matt Shumer's](https://github.com/mshumer/Claude-of-Duty). | CC BY 4.0 |
| [robonuggets/doctor-plus](https://github.com/robonuggets/doctor-plus) | Runs `/doctor`, then audits your workspace against the six context-engineering shifts Anthropic published for the Claude 5 models. Reports first, fixes only on approval. | CC BY 4.0 |
| [mattpocock/skills](https://github.com/mattpocock/skills) | About twenty small, composable engineering skills — TDD, code review, diagnosing bugs, spec to tickets — that deliberately refuse to own your process the way BMAD or Spec-Kit do. `/wait-what`, in `skills/productivity`, makes the agent re-pitch a message that didn't land, in plain Simplified Technical English. | MIT |
| [dmmulroy/skills](https://github.com/dmmulroy/skills) | Home of `/bro` — six lines that make the agent drop the jargon and restate its last message like one human talking to another. Also carries Effect service design and Cloudflare composition-root skills. | MIT |
| [affaan-m/ECC](https://github.com/affaan-m/ECC) | Everything Claude Code: a ready-made harness of agents, skills, rules and memory for Claude Code, Codex, Cursor and more. `/learn-eval` saves what worked in a session so the next one starts with those lessons. | MIT |
| [obra/superpowers](https://github.com/obra/superpowers) | Agentic skills framework and development methodology that makes the agent clarify, plan and test before it writes code. | MIT |
| [rtk-ai/rtk](https://github.com/rtk-ai/rtk) | Trims noisy command output before it reaches the model, so tests, logs and git use far fewer tokens. The project claims 60 to 90% less on common commands. | Apache-2.0 |
| [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) | Remembers what the agent did in past sessions and loads the relevant parts into the next one. | Apache-2.0 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | Code review tool from Alibaba that runs fixed checks first and uses an AI agent for the rest. Leaves line-level comments. | Apache-2.0 |
| [HarnessRouter/harnessrouter](https://github.com/HarnessRouter/harnessrouter) | Self-hosted API that runs Claude Code, Codex, Hermes and other coding agents through one interface. | Apache-2.0 |
| [XMihura/Kanvas](https://github.com/XMihura/Kanvas) | Visual board for managing projects with both people and AI agents. | MIT |
| [walkinglabs/learn-harness-engineering](https://github.com/walkinglabs/learn-harness-engineering) | Beginner course on building the setup around an AI agent, starting from zero. | MIT |
| [anthropics/claude-code](https://github.com/anthropics/claude-code) | Official Claude Code repo. The [changelog](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md) is the quickest way to see what changed in each version. | check repo |
| [anthropics/prompt-eng-interactive-tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial) | Anthropic's hands-on prompt engineering course. | check repo |
| [vercel-labs/agent-skills](https://github.com/vercel-labs/agent-skills) | Vercel's official collection of agent skills. | check repo |
| [franzenzenhofer/big-arrow-on-the-screen](https://github.com/franzenzenhofer/big-arrow-on-the-screen) | Lets an agent draw arrows, boxes and text on your Mac screen to show you where to look. | MIT |

## Security

| Repo | What it does | License |
|---|---|---|
| [usestrix/strix](https://github.com/usestrix/strix) | Autonomous AI pentesting agents. Runs your app in a Docker sandbox, finds vulnerabilities and proves them with a working exploit instead of a static-analysis guess. | Apache-2.0 |
| [morluto/rea](https://github.com/morluto/rea) | Reverse Engineer Anything — one MCP that drives Ghidra, JADX, Frida and friends so an agent can explain how an app or binary works, down to the native code. Bring your own engines; for software you own or are authorized to examine. | MIT |
| [KeygraphHQ/shannon](https://github.com/KeygraphHQ/shannon) | AI pentester for web apps and APIs. Reads the source, then runs real exploits to prove a vulnerability. Only use it on systems you own or have permission to test. | AGPL-3.0 |

## Privacy

| Repo | What it does | License |
|---|---|---|
| [onionshare/onionshare](https://github.com/onionshare/onionshare) | Share files straight from your own computer over Tor. No upload to Drive or WeTransfer — just a random onion link the other person opens in Tor Browser. Your machine has to stay on until they finish. | GPL-3.0 |
| [veracrypt/VeraCrypt](https://github.com/veracrypt/VeraCrypt) | Encrypts a folder, USB drive or whole disk with a password and no spare recovery key. Built from TrueCrypt. If you forget the password, nobody can recover it. | Apache-2.0 / TrueCrypt-3.0 |
| [signalapp/Signal-Android](https://github.com/signalapp/Signal-Android) | End-to-end encrypted messenger that keeps almost no data about you. Also [iOS](https://github.com/signalapp/Signal-iOS). | AGPL-3.0 |
| [mvt-project/mvt](https://github.com/mvt-project/mvt) | Amnesty International Security Lab toolkit that checks an iPhone or Android backup against known spyware indicators. Only catches documented spyware. | MVT License 1.1 |
| [mullvad/mullvadvpn-app](https://github.com/mullvad/mullvadvpn-app) | Open-source VPN client with no email, username or password. You get a random 16-digit account number and can pay with cash. | GPL-3.0 |
| [tpo/applications/tor-browser](https://gitlab.torproject.org/tpo/applications/tor-browser) | Routes traffic through three volunteer relays so the sites you visit cannot trace it back to you. Set the security level to Safest. Slow, so save it for sensitive browsing. | MPL-2.0 |
| [GrapheneOS/platform_manifest](https://github.com/GrapheneOS/platform_manifest) | Hardened Android replacement for Google Pixel phones. Auto-reboots after a timer you choose, and a panic PIN wipes the phone. | check repo |

## Writing and anti-slop

| Repo | What it does | License |
|---|---|---|
| [blader/humanizer](https://github.com/blader/humanizer) | Strips the AI tells out of generated writing. | check repo |
| [petergyang/no-ai-slop](https://github.com/petergyang/no-ai-slop) | Another angle on the same problem. | check repo |
| [jcarterjohnson/vibecoded-design-tells](https://github.com/jcarterjohnson/vibecoded-design-tells) | The visual equivalent — how to spot a vibe-coded UI. | check repo |
| [NulightJens/humanizer-stack](https://github.com/NulightJens/humanizer-stack) | Humanizing as a pipeline rather than one pass. | check repo |
| [jenna-russell/storyscope](https://github.com/jenna-russell/storyscope) | Story structure analysis. | check repo |
| [guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) | Strips the invisible layer — zero-width Unicode, C2PA provenance metadata, statistical fingerprints — out of PNG, JPEG, SVG, PDF, DOCX, HTML and Markdown. The tells you can't catch by reading. Runs as a local HTTP service, so it needs Docker — the skill hard-stops if the service isn't up. | MIT |

## Design and front-end

| Repo | What it does | License |
|---|---|---|
| [DavidHDev/canvas-ui](https://github.com/DavidHDev/canvas-ui) | 25 WebGL effects that run over live, still-interactive HTML. | MIT |
| [Jakubantalik/thinking-orbs](https://github.com/Jakubantalik/thinking-orbs) | Six animated "agent is thinking" states. Better than any spinner. | MIT |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | Front-end design taste, encoded. | check repo |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) | Design judgment as a repeatable process. | check repo |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | Broad UI/UX reference. | check repo |
| [emilkowalski/skills](https://github.com/emilkowalski/skills) | Animation and interaction craft from someone who genuinely has it. | check repo |
| [nhn/tui.image-editor](https://github.com/nhn/tui.image-editor) | Full browser image editor. | MIT |
| [scaleflex/filerobot-image-editor](https://github.com/scaleflex/filerobot-image-editor) | Same category, different trade-offs. | MIT |
| [elayadesign/ai-design-skills](https://github.com/elayadesign/ai-design-skills) | Design skills for coding agents: landing pages from scratch and structured Figma files. | MIT |
| [kelvinkn17/skills](https://github.com/kelvinkn17/skills) | Two animation skills: glowing 3D particle graphics and animated isometric icons. | MIT |
| [penpot/penpot](https://github.com/penpot/penpot) | Open-source design platform for product teams. | MPL-2.0 |

## Research and knowledge

| Repo | What it does | License |
|---|---|---|
| [tobi/qmd](https://github.com/tobi/qmd) | Local search over a markdown corpus. Powers my second brain. | check repo |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | What people actually said about a topic in the last 30 days. | check repo |
| [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) | One CLI that gives an agent read access to Twitter, Reddit, YouTube, GitHub, LinkedIn, RSS and more - installs and routes the backends for you. | MIT |
| [microsoft/markitdown](https://github.com/microsoft/markitdown) | Converts anything (docx, pdf, xlsx, pptx) to markdown. | MIT |
| [robonuggets/markitdown-guide](https://github.com/robonuggets/markitdown-guide) | Practical guide to the above. | check repo |
| [garrytan/gbrain](https://github.com/garrytan/gbrain) | Personal knowledge system. | check repo |
| [garrytan/gstack](https://github.com/garrytan/gstack) | The stack around it. | check repo |
| [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) | Turns a folder into a force-directed graph. | check repo |
| [AgriciDaniel/claude-obsidian](https://github.com/AgriciDaniel/claude-obsidian) | Second brain for Obsidian and Claude Code. Give it a source and it reads, links and files it as plain Markdown. | MIT |
| [eugeniughelbur/obsidian-second-brain](https://github.com/eugeniughelbur/obsidian-second-brain) | Shared memory for Claude Code, Codex and other agents, kept as Markdown in an Obsidian vault. | MIT |
| [jordan-gibbs/hyperresearch](https://github.com/jordan-gibbs/hyperresearch) | Deep research for Claude Code or Codex that saves what it finds to a searchable wiki. | MIT |
| [baidu/Unlimited-OCR](https://github.com/baidu/Unlimited-OCR) | Open OCR model for reading long documents in one pass. | MIT |

## Infrastructure and integrations

| Repo | What it does | License |
|---|---|---|
| [knadh/listmonk](https://github.com/knadh/listmonk) | Self-hosted newsletter and mailing list manager. Runs my email. | AGPL-3.0 |
| [mastanley13/GoHighLevel-MCP](https://github.com/mastanley13/GoHighLevel-MCP) | MCP server for GoHighLevel. | check repo |
| [leadgenjay/hyros-mcp](https://github.com/leadgenjay/hyros-mcp) | MCP server for Hyros attribution. | check repo |
| [fastapi/full-stack-fastapi-template](https://github.com/fastapi/full-stack-fastapi-template) | The FastAPI starter worth actually starting from. | MIT |
| [anthropics/anthropic-sdk-python](https://github.com/anthropics/anthropic-sdk-python) | Claude SDK. Also [TypeScript](https://github.com/anthropics/anthropic-sdk-typescript), [Go](https://github.com/anthropics/anthropic-sdk-go), [Ruby](https://github.com/anthropics/anthropic-sdk-ruby), [Java](https://github.com/anthropics/anthropic-sdk-java), [PHP](https://github.com/anthropics/anthropic-sdk-php), [C#](https://github.com/anthropics/anthropic-sdk-csharp). | MIT |
| [higgsfield-ai/higgsfield-client](https://github.com/higgsfield-ai/higgsfield-client) | Higgsfield API client. Also [JS](https://github.com/higgsfield-ai/higgsfield-js). | check repo |

## Media and video

| Repo | What it does | License |
|---|---|---|
| [browser-use/video-use](https://github.com/browser-use/video-use) | Drive a browser from video. | check repo |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | HTML/CSS/GSAP in, deterministic MP4 out. Agent-native motion graphics — the model writes a webpage and gets a video, no Remotion bundler dance. Runs fully local, no HeyGen account or key. | Apache-2.0 |
| [lemomo-ai/lemo-opuscar](https://github.com/lemomo-ai/lemo-opuscar) | 99 ready-made film styles for Claude Code motion graphics, each a style prompt plus a demo film Claude made entirely in code. Pick one so your videos stop looking like everyone else's, or mix them into your own style. | MIT (code) / CC BY-NC 4.0 (docs) |
| [argmaxinc/WhisperKit](https://github.com/argmaxinc/WhisperKit) | On-device Whisper for Apple silicon. Fast. | MIT |
| [FluidInference/FluidAudio](https://github.com/FluidInference/FluidAudio) | Swift audio inference. | check repo |
| [YouMind-OpenLab/awesome-seedance-2-prompts](https://github.com/YouMind-OpenLab/awesome-seedance-2-prompts) | Prompt patterns for Seedance video. | check repo |
| [robonuggets/higgsfield-skill](https://github.com/robonuggets/higgsfield-skill) | One MCP, 30+ image and video models behind a single key. This is the lane most of my generation work actually runs on. | check repo |
| [robonuggets/gpt-image-2-skill](https://github.com/robonuggets/gpt-image-2-skill) | GPT Image 2 with both endpoints wired, text-to-image and edit. What I reach for when the picture *is* the typography — signs, packaging, UI mockups. | check repo |
| [robonuggets/seedance-skill](https://github.com/robonuggets/seedance-skill) | Seedance 2.0 for liquid-glass motion graphics. Screenshot an app, get a promo clip. | check repo |
| [robonuggets/fantastic-posters](https://github.com/robonuggets/fantastic-posters) | 31 poster styles on GPT Image 2 — it picks the right style from your brief instead of making you name one. | MIT |
| [bradautomates/claude-video](https://github.com/bradautomates/claude-video) | Give Claude eyes on any video — yt-dlp pulls it down, ffmpeg cuts the frames, Whisper fills in the audio when there are no captions. This is how I read TikToks and Reels, which Gemini won't touch from a URL. | MIT |
| [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | Launch films and motion design made in code by your coding agent. You get the film and the code behind it, so you can change anything. | MIT |
| [Leonxlnx/earshot](https://github.com/Leonxlnx/earshot) | Sound effects for coding agents. Ask in plain words and it makes the sound on your own computer, yours to use commercially with no credit needed. | MIT |
| [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) | Tell your agent what to change in a video and it edits the file on your own computer with FFmpeg, then checks it. | MIT |
| [tmoroney/auto-subs](https://github.com/tmoroney/auto-subs) | Makes subtitles on your own computer and connects to DaVinci Resolve, Premiere and After Effects. | MIT |
| [higgsfield-ai/skills](https://github.com/higgsfield-ai/skills) | Official Higgsfield skills for making images, videos and brand visuals from a coding agent. | MIT |
| [Wan-Video/Wan2.2](https://github.com/Wan-Video/Wan2.2) | Open video generation models. | Apache-2.0 |
| [TMElyralab/MuseTalk](https://github.com/TMElyralab/MuseTalk) | Real-time lip sync that matches a face to new audio. | MIT |
| [ahujasid/mcp-for-blender](https://github.com/ahujasid/mcp-for-blender) | Community plugin that lets an AI model control Blender. | GPL-3.0 |
| [patch-gg/anymove](https://github.com/patch-gg/anymove) | Motion capture for any creature from one AI video, exported as a 3D file. | Apache-2.0 |
| [nanocle/Charakuru](https://github.com/nanocle/Charakuru) | Kit for turning one full-body character image into a 3D avatar (VRM 1.0). | check repo |

## Running and learning AI models

| Repo | What it does | License |
|---|---|---|
| [unslothai/unsloth](https://github.com/unslothai/unsloth) | Run and train AI models on your own computer. | Apache-2.0 |
| [ekzhang/resin](https://github.com/ekzhang/resin) | Experimental library for building the engines that run AI models. | Apache-2.0 |
| [FareedKhan-dev/train-llm-from-scratch](https://github.com/FareedKhan-dev/train-llm-from-scratch) | Train your own small language model step by step, from downloading data to generating text. | MIT |
| [karpathy/nn-zero-to-hero](https://github.com/karpathy/nn-zero-to-hero) | Andrej Karpathy's neural networks course, from the basics up. | MIT |
| [karpathy/micrograd](https://github.com/karpathy/micrograd) | A tiny neural network library, small enough to read in one sitting. | MIT |
| [karpathy/minbpe](https://github.com/karpathy/minbpe) | Short, clean code that shows how text becomes tokens. | MIT |
| [karpathy/nanoGPT](https://github.com/karpathy/nanoGPT) | Simple code for training medium-sized GPT models. | MIT |
| [karpathy/nanochat](https://github.com/karpathy/nanochat) | A full ChatGPT-style model you can train on a small budget. | MIT |
| [karpathy/llm.c](https://github.com/karpathy/llm.c) | Language model training in plain C and CUDA. | MIT |
| [karpathy/autoresearch](https://github.com/karpathy/autoresearch) | AI agents that run their own training experiments on one GPU. Need GPUs? [SF Compute's Autoresearch](https://autoresearch.sfcompute.com) rents H100/B300 GPUs to your agent by the minute (MCP server, paid). | check repo |

## Odds and ends

| Repo | What it does | License |
|---|---|---|
| [teamchong/pxpipe](https://github.com/teamchong/pxpipe) | Renders long prompts as images to arbitrage token pricing. Genuinely clever. | check repo |
| [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) | Focus tooling that doesn't nag. | check repo |
| [diegosouzapw/OmniRoute](https://github.com/diegosouzapw/OmniRoute) | Model routing. | check repo |
| [per-simmons/clone-app-pat-pro-public](https://github.com/per-simmons/clone-app-pat-pro-public) | App cloning workflow. | check repo |
| [TauricResearch/TradingAgents](https://github.com/TauricResearch/TradingAgents) | Multi-agent research framework for financial trading. A research project, not financial advice. | Apache-2.0 |
| [Fincept-Corporation/FinceptTerminal](https://github.com/Fincept-Corporation/FinceptTerminal) | Desktop finance terminal with market analytics, investment research and economic data. | AGPL-3.0 |
| [Jakeschincariol/day-trader-skill](https://github.com/Jakeschincariol/day-trader-skill) | Eleven Claude skills for scanning charts, tracking news and replaying trades. Not financial advice. | MIT |
| [offpolicyinc/deep-sports-analysis](https://github.com/offpolicyinc/deep-sports-analysis) | Turns tennis video into player skeletons, ball tracking and shot data. | MIT |
| [molence/Mol-1](https://github.com/molence/Mol-1) | Open models for biology and molecules. | Apache-2.0 |
| [cranebeaker/coop-anything](https://github.com/cranebeaker/coop-anything) | MCP server and playbook for adding co-op play to single-player games with an agent. | MIT |

---

## More tools and references

Additional projects and services to explore. A listing does not imply an endorsement or verified cost savings.

### Design reference sites and services

| Link | What it is |
|---|---|
| [Spline](https://spline.design/) | Interactive 3D design tool. |
| [Spline MCP endpoint](https://mcp.spline.design/mcp) | Connector endpoint; see Spline's setup guide. |
| [Refero Styles](https://styles.refero.design/) | Website design systems and DESIGN.md references. |
| [Mobbin](https://mobbin.com/) | Shipped app and website screen references. |
| [ArtCraft](https://getartcraft.com/) | Open-source creative apps and ArtCraft Studio. |
| [Open Higgsfield AI](https://www.openhiggsfield.ai/) | Project website. |
| [Zapier MCP](https://mcp.zapier.com/) | Official hosted MCP integration service. |

### Link to identify

| Link | Note |
|---|---|
| [Reverse Engineer Prompt](https://bit.ly/4i0wNCh) | Supplied short link; destination could not be verified. |

### Agent skills and workflows

| Repo | What it does | License |
|---|---|---|
| [vercel-labs/skills](https://github.com/vercel-labs/skills) | The open agent skills tool - npx skills | MIT |
| [Jakeschincariol/arena-skill](https://github.com/Jakeschincariol/arena-skill) | When Claude keeps giving you bad answers, make 100 versions of it fight to the death. Same task, 100 different strategies, a bracket, one answer left. Free Claude Code skill. | MIT |
| [chaseai-yt/claudex-loop](https://github.com/chaseai-yt/claudex-loop) | Claude Code skill: four-phase plan hardening (recon, interrogate, Codex adversarial review, cross-model build & inspection) — two AI models harden your plan before a line of code exists, then swap ... | check repo |
| [deepseek-ai/deepseek-harness](https://github.com/deepseek-ai/deepseek-harness) | DeepSeek Harness: Everything is a Plugin. | MIT |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | Open-source skills for designing and reviewing software with AI agents | Apache-2.0 |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | Production-grade engineering skills for AI coding agents. | MIT |
| [expo/skills](https://github.com/expo/skills) | A collection of AI agent skills for working with Expo projects and Expo Application Services | MIT |
| [supabase/agent-skills](https://github.com/supabase/agent-skills) | Agent Skills to help developers using AI agents with Supabase | MIT |
| [stripe/ai](https://github.com/stripe/ai) | One-stop shop for building AI-powered products and businesses with Stripe. | MIT |
| [Stripe Best Practices](https://github.com/stripe/ai/tree/main/skills/stripe-best-practices) | Stripe implementation guidance from the Stripe AI skills repository. | check repo |
| [daveebbelaar/bama](https://github.com/daveebbelaar/bama) | BAMA: Build Any Mac App. Agent skills to research, clone, design, build, optimize, and test native macOS apps with Swift and SwiftUI. | MIT |
| [stablyai/orca](https://github.com/stablyai/orca) | Orca is the place for working with a fleet of agents (e.g. Grok Bot, Claude Code). Run any coding agent with your own subscription. Available on desktop, mobile and remote runtime. | MIT |
| [Alishahryar1/free-claude-code](https://github.com/Alishahryar1/free-claude-code) | Tools for using Claude Code with free model options. | check repo |
| [anomalyco/opencode](https://github.com/anomalyco/opencode) | Open-source coding agent for the terminal. | check repo |
| [openai/codex](https://github.com/openai/codex) | OpenAI's coding agent and command-line tooling. | check repo |
| [ShawnPana/phone-harness](https://github.com/ShawnPana/phone-harness) | Agent harness for phone-based workflows. | check repo |
| [heygen-com/skills](https://github.com/heygen-com/skills) | Agent skills from HeyGen. | check repo |
| [ComposioHQ/awesome-claude-skills/tree/master/content-research-writer](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/content-research-writer) | Skill for researching and writing content. | check repo |
| [ComposioHQ/awesome-claude-skills/tree/master/twitter-algorithm-optimizer](https://github.com/ComposioHQ/awesome-claude-skills/tree/master/twitter-algorithm-optimizer) | Skill for optimizing posts for X/Twitter. | check repo |
| [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) | Collection of marketing skills for AI agents. | check repo |
| [michalparkola/tapestry-skills](https://github.com/michalparkola/tapestry-skills) | Skills for working with YouTube transcripts. | check repo |

### Design, UI, and creative software

| Repo | What it does | License |
|---|---|---|
| [shader-effects-inc/shaders](https://github.com/shader-effects-inc/shaders) | WebGPU components for React, Vue, Svelte, Solid, JS & Framer | MIT |
| [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | Editorial diagram design for Claude Code, Codex, GitHub Copilot, Cursor, Factory Droid, Qoder, and Pi. 45 diagram types. Self-contained HTML + SVG. No shadows. No Mermaid slop. | MIT |
| [nateherkai/scroll-craft](https://github.com/nateherkai/scroll-craft) | An agent skill for building premium, immersive, scroll-driven websites. Works with Codex, Claude Code, and other coding agents. Also available as a Claude Code plugin. | MIT |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | Turn any idea, plan, or codebase into a beautiful interactive diagram. An agent skill for Claude Code, Codex, and more. | Apache-2.0 |
| [thesysdev/openui](https://github.com/thesysdev/openui) | The Open Standard for Generative UI | MIT |
| [Nutlope/hallmark](https://github.com/Nutlope/hallmark) | Anti-AI-slop design skill for Claude Code, Cursor, and Codex. | MIT |
| [Motionsites-AI/claude-skill](https://github.com/Motionsites-AI/claude-skill) | Free Claude skill: make Claude build award-level, cinematic landing pages. By MotionSites. | check repo |
| [robbietilton/Compositor](https://github.com/robbietilton/Compositor) | The Photoshop alternative for Mac | MIT |
| [storytold/photocraft](https://github.com/storytold/photocraft) | PhotoCraft: An open-source, photo editor written by scratch in pure Rust | Apache-2.0 |
| [smixs/visual-skills](https://github.com/smixs/visual-skills) | Visual design skills for AI agents. | check repo |
| [anthropics/skills/tree/main/skills/canvas-design](https://github.com/anthropics/skills/tree/main/skills/canvas-design) | Anthropic skill for canvas-based visual design. | check repo |
| [anthropics/skills/tree/main/skills/theme-factory](https://github.com/anthropics/skills/tree/main/skills/theme-factory) | Anthropic skill for creating reusable themes. | check repo |
| [anthropics/skills/tree/main/skills/skill-creator](https://github.com/anthropics/skills/tree/main/skills/skill-creator) | Anthropic skill that interviews you about a job you keep repeating, then writes, tests and refines it into a reusable skill. | Apache-2.0 |
| [nexu-io/open-design](https://github.com/nexu-io/open-design) | Open design tooling and workflows. | check repo |
| [danilo-znamerovszkij/draw-your-font](https://github.com/danilo-znamerovszkij/draw-your-font) | Tool for drawing a custom font. | check repo |
| [hoainho/img2threejs](https://github.com/hoainho/img2threejs) | Converts images into Three.js scenes. | check repo |
| [hugohe3/ppt-master](https://github.com/hugohe3/ppt-master) | Tools for creating presentations. | check repo |

### Media and audio

| Repo | What it does | License |
|---|---|---|
| [debpalash/VoiceStudio](https://github.com/debpalash/VoiceStudio) | VoiceStudio is the open-source, fully-local ElevenLabs alternative — voice cloning, voice design, video dubbing, dictation, transcription & audiobook creation in 646 languages. | AGPL-3.0 |
| [Autom8AI/Open-Higgsfield-AI](https://github.com/Autom8AI/Open-Higgsfield-AI) | Open-source alternative to Higgsfield AI — Free AI image generation & cinema studio with 20+ models (Flux, SDXL, Midjourney, Ideogram). Self-hosted, customizable, MIT licensed. | check repo |
| [OpenWhispr/openwhispr](https://github.com/OpenWhispr/openwhispr) | Voice-to-text dictation app with local (Nvidia Parakeet/Whisper) and cloud models (BYOK). Privacy-first and available cross-platform. | MIT |
| [yt-dlp/yt-dlp](https://github.com/yt-dlp/yt-dlp) | Downloads video and audio from supported sites. | check repo |
| [calesthio/OpenMontage](https://github.com/calesthio/OpenMontage) | Agentic video production system. | check repo |
| [samuelgursky/davinci-resolve-mcp](https://github.com/samuelgursky/davinci-resolve-mcp) | MCP control for DaVinci Resolve. | check repo |
| [OpenCut-app/OpenCut](https://github.com/OpenCut-app/OpenCut) | Open-source video editor. | check repo |
| [souzatharsis/podcastfy](https://github.com/souzatharsis/podcastfy) | Turns content into podcast-style audio. | check repo |
| [m-bain/whisperX](https://github.com/m-bain/whisperX) | Speech transcription with word timestamps and speaker diarization. | check repo |
| [comfyanonymous/ComfyUI](https://github.com/comfyanonymous/ComfyUI) | Node-based image and video generation workflows. | check repo |
| [danielgatis/rembg](https://github.com/danielgatis/rembg) | Removes image backgrounds. | check repo |
| [ggml-org/whisper.cpp](https://github.com/ggml-org/whisper.cpp) | Runs Whisper speech recognition locally. | check repo |
| [resemble-ai/chatterbox](https://github.com/resemble-ai/chatterbox) | Text-to-speech and voice generation. | check repo |
| [KlingAIResearch/LivePortrait](https://github.com/KlingAIResearch/LivePortrait) | Animates a still portrait from a driving video. | check repo |
| [WyattBlue/auto-editor](https://github.com/WyattBlue/auto-editor) | Automatically cuts silent or uneventful video segments. | check repo |
| [mifi/lossless-cut](https://github.com/mifi/lossless-cut) | Trims audio and video without re-encoding. | check repo |
| [duixcom/Duix-Avatar](https://github.com/duixcom/Duix-Avatar) | Digital-avatar creation tools. | check repo |
| [linyqh/NarratoAI](https://github.com/linyqh/NarratoAI) | AI-assisted video creation and editing. | check repo |
| [remotion-dev/remotion](https://github.com/remotion-dev/remotion) | Creates videos programmatically with React. | check repo |
| [upscayl/upscayl](https://github.com/upscayl/upscayl) | Upscales images locally. | check repo |
| [Lightricks/LTX-2](https://github.com/Lightricks/LTX-2) | Video generation model and tooling. | check repo |
| [jamiepine/voicebox](https://github.com/jamiepine/voicebox) | Voice creation and management app. | check repo |
| [CristianOlivera1/openvid](https://github.com/CristianOlivera1/openvid) | Open-source video editing and recording tools. | check repo |
| [SegFault42/HeliosGen](https://github.com/SegFault42/HeliosGen) | Generative media tooling. | check repo |
| [SECHAK-AG/capptivo](https://github.com/SECHAK-AG/capptivo) | Video captioning tools. | check repo |
| [jd-opensource/JoyAI-Video-Edit](https://github.com/jd-opensource/JoyAI-Video-Edit) | AI-assisted video editing. | check repo |
| [freestylefly/awesome-gpt-image-2](https://github.com/freestylefly/awesome-gpt-image-2) | Examples and resources for GPT Image 2. | check repo |
| [hetpatel-11/Adobe_Premiere_Pro_MCP](https://github.com/hetpatel-11/Adobe_Premiere_Pro_MCP) | MCP server that lets Claude, Codex, and other MCP clients edit in Adobe Premiere Pro. | MIT |
| [elliotttate/SpliceKit](https://github.com/elliotttate/SpliceKit) | Connects Claude to Final Cut Pro — command palette, MCP server, and an open plugin framework. | MIT |
| [modelscope/ClearerVoice-Studio](https://github.com/modelscope/ClearerVoice-Studio) | Cleans up speech: noise and mic-hiss removal, speaker separation, and target-speaker extraction. | Apache-2.0 |

### Video apps and connectors

| Link | What it is |
|---|---|
| [Claude Code desktop](https://code.claude.com/docs/en/desktop) | Setup guide for the Claude Code desktop app. |
| [DaVinci Resolve Studio](https://www.blackmagicdesign.com/products/davinciresolve) | Pro video editor; version 21.1+ ships a built-in MCP server. |
| [Instagram Edits for Mac](https://edits.instagram.com/desktop/) | Desktop video editor; agent automation lives under Settings → Automation. |
| [Epidemic Sound developer portal](https://developers.epidemicsound.com/) | Home of the Epidemic Sound MCP — optional, paid music library. |

### Setup prerequisites

| Link | What it is |
|---|---|
| [Homebrew](https://brew.sh/) | Package manager for macOS. |
| [WinGet](https://learn.microsoft.com/en-us/windows/package-manager/winget/) | Package manager for Windows. |
| [FFmpeg + ffprobe](https://ffmpeg.org/download.html) | Command-line video and audio processing. |
| [Node.js](https://nodejs.org/en/download) | JavaScript runtime; needed for `npx`-based tools. |
| [uv](https://docs.astral.sh/uv/) | Fast Python package and project manager. |
| [Git](https://git-scm.com/install/) | Version control. |
| [Python](https://www.python.org/downloads/) | Python runtime. |

### Research, security, and quality

| Repo | What it does | License |
|---|---|---|
| [NandhaKishorM/laya](https://github.com/NandhaKishorM/laya) | Non-autoregressive System 1 decision engine. Typed choice, score and yes/no decisions over any text in a single forward pass, in 100+ languages, with a router that picks the right checkpoint per re... | Apache-2.0 |
| [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) | A coding-agent skill for multi-phase security audits with independently verified, machine-readable findings | MIT |
| [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) | Security scanner for AI agent skills. Detect vulnerabilities, malicious patterns, security risks, prompt injection, data exfiltration, and supply-chain risks in Claude Code, Codex, and MCP skills b... | Apache-2.0 |
| [anthropics/claude-plugins-official](https://github.com/anthropics/claude-plugins-official) | Official, Anthropic-managed directory of high quality Claude Code Plugins. | Apache-2.0 |
| [Claude Security](https://github.com/anthropics/claude-plugins-official/tree/main/plugins/claude-security) | Security plugin within Anthropic’s official Claude Code plugins repository. | check repo |
| [bilawalsidhu/gods-eye-view](https://github.com/bilawalsidhu/gods-eye-view) | A spy satellite simulator in your browser, except the data is real. Live open source spatial intelligence on a photorealistic 3D globe. | check repo |
| [ItsssssJack/SlopMonster](https://github.com/ItsssssJack/SlopMonster) | Turn AI-written copy into copy a human would ship. Lint for AI tells, cleanse with a rival model, lint again. | MIT |
| [HKUDS/DeepTutor](https://github.com/HKUDS/DeepTutor) | DeepTutor: Lifelong Personalized Tutoring. https://deeptutor.info/. | Apache-2.0 |
| [firecrawl/firecrawl](https://github.com/firecrawl/firecrawl) | Turns any website into clean text an agent can read: search, scrape, crawl, map a whole site, parse PDFs, and pull a site's branding. Saves tokens versus feeding raw HTML. | AGPL-3.0 |
| [firecrawl/firecrawl-mcp-server](https://github.com/firecrawl/firecrawl-mcp-server) | MCP server for web crawling and extraction. | check repo |
| [dgtlmoon/changedetection.io](https://github.com/dgtlmoon/changedetection.io) | Monitors websites for changes and sends alerts. | check repo |
| [kevinwatt/yt-dlp-mcp](https://github.com/kevinwatt/yt-dlp-mcp) | MCP tools for YouTube metadata and transcripts. | check repo |
| [apify/actors-mcp-server](https://github.com/apify/actors-mcp-server) | Exposes Apify Actors as MCP tools for web extraction. | check repo |
| [stanford-oval/storm](https://github.com/stanford-oval/storm) | Researches topics and drafts article-style reports. | check repo |
| [egbertbouman/youtube-comment-downloader](https://github.com/egbertbouman/youtube-comment-downloader) | Downloads YouTube comments for analysis. | check repo |
| [Anil-matcha/Open-Generative-AI](https://github.com/Anil-matcha/Open-Generative-AI) | Collection of generative AI projects and examples. | check repo |

### Integrations and developer tools

| Repo | What it does | License |
|---|---|---|
| [googleworkspace/cli](https://github.com/googleworkspace/cli) | Google Workspace CLI — one command-line tool for Drive, Gmail, Calendar, Sheets, Docs, Chat, Admin, and more. Dynamically built from Google Discovery Service. Includes AI agent skills. | Apache-2.0 |
| [apify/apify-mcp-server](https://github.com/apify/apify-mcp-server) | The Apify MCP server enables your AI agents to extract data from social media, search engines, maps, e-commerce sites, or any other website using thousands of ready-made scrapers, crawlers, and aut... | MIT |
| [microsoft/playwright-cli](https://github.com/microsoft/playwright-cli) | CLI for common Playwright actions. Record and generate Playwright code, inspect selectors and take screenshots. | Apache-2.0 |
| [rehan-remade/universal-modder](https://github.com/rehan-remade/universal-modder) | Point Claude at any game. Skills, tools and the fal MCP that let Claude Code mod almost any PC game you own: recon, reverse engineering, fal-generated art/3D/audio, in-game testing, showcase videos. | MIT |
| [sebastienrousseau/bankstatementparser](https://github.com/sebastienrousseau/bankstatementparser) | Parse bank statements (CAMT, PAIN.001, MT940, MT942, OFX/QFX, BAI2, CSV, and PDF) into unified Transactions. Treasury analytics, 2-way reconciliation, PDF forensics, Parquet & Ledger exports (hledg... | check repo |
| [makenotion/notion-mcp-server](https://github.com/makenotion/notion-mcp-server) | MCP server for Notion. | check repo |
| [domdomegg/airtable-mcp-server](https://github.com/domdomegg/airtable-mcp-server) | MCP server for Airtable. | check repo |
| [nocodb/nocodb](https://github.com/nocodb/nocodb) | Open-source database interface with spreadsheet views. | check repo |
| [n8n-io/n8n](https://github.com/n8n-io/n8n) | Workflow automation platform. | check repo |
| [czlonkowski/n8n-mcp](https://github.com/czlonkowski/n8n-mcp) | MCP integration for n8n workflows. | check repo |
| [hostinger/api-mcp-server](https://github.com/hostinger/api-mcp-server) | MCP server for the Hostinger API. | check repo |
| [dani-garcia/vaultwarden](https://github.com/dani-garcia/vaultwarden) | Self-hosted password manager compatible with Bitwarden clients. | check repo |
| [nextcloud/server](https://github.com/nextcloud/server) | Self-hosted file sync and collaboration server. | check repo |

### Business and publishing

| Repo | What it does | License |
|---|---|---|
| [every-app/open-seo](https://github.com/every-app/open-seo) | Open source alternative to Semrush and Ahrefs | MIT |
| [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) | Universal SEO skill for Claude Code. 26 sub-skills + 19 sub-agents covering technical SEO, E-E-A-T, schema, GEO/AEO, agent readiness (Lighthouse Agentic Browsing, WebMCP, llms.txt), backlinks, loca... | MIT |
| [Tencent/WeKnora](https://github.com/Tencent/WeKnora) | Open-source LLM knowledge platform: turn raw documents into a queryable RAG, an autonomous reasoning agent, and a self-maintaining Wiki. | check repo |
| [opf/openproject](https://github.com/opf/openproject) | OpenProject is the leading open source project management software for product, project and portfolio management. A powerful Jira alternative with agile planning, issue tracking, roadmaps, Gantt ch... | GPL-3.0 |
| [calcom/cal.diy](https://github.com/calcom/cal.diy) | Scheduling infrastructure for absolutely everyone. | MIT |
| [calcom/cal.com](https://github.com/calcom/cal.com) | Open-source scheduling platform and Calendly alternative. | check repo |
| [chatwoot/chatwoot](https://github.com/chatwoot/chatwoot) | Open-source live-chat, email support, omni-channel desk. An alternative to Intercom, Zendesk, Salesforce Service Cloud etc. 🔥💬 | check repo |
| [CapSoftware/Cap](https://github.com/CapSoftware/Cap) | Open source Loom alternative. Beautiful, shareable screen recordings. | check repo |
| [gitroomhq/postiz-app](https://github.com/gitroomhq/postiz-app) | 📨 The ultimate agentic social media scheduling tool 🤖 | AGPL-3.0 |
| [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) | The job search that runs on your machine. AI job application framework built on Claude Code: evaluate postings, tailor CVs, write cover letters, prep interviews. Fork it and own it. | MIT |
| [twentyhq/twenty](https://github.com/twentyhq/twenty) | Open-source CRM. | check repo |
| [plausible/analytics](https://github.com/plausible/analytics) | Privacy-focused web analytics. | check repo |
| [invoiceninja/invoiceninja](https://github.com/invoiceninja/invoiceninja) | Invoicing and payment management. | check repo |
| [makeplane/plane](https://github.com/makeplane/plane) | Project and issue management. | check repo |
| [formbricks/formbricks](https://github.com/formbricks/formbricks) | Forms and surveys platform. | check repo |
| [AppFlowy-IO/AppFlowy](https://github.com/AppFlowy-IO/AppFlowy) | Collaborative workspace and notes app. | check repo |
| [documenso/documenso](https://github.com/documenso/documenso) | Electronic signatures and document workflows. | check repo |
| [umami-software/umami](https://github.com/umami-software/umami) | Web analytics platform. | check repo |

---

## Why this list exists

I build a lot of internal tooling, and almost none of it is invented from nothing — it stands on work other people published for free. This is the paper trail. If a repository here is useful to you, go star the original project.

If you maintain a project listed here and want the entry changed or removed, open an issue and I'll handle it same day.
