# AI & Context

23 plugins in this category. [All categories](README.md) · [Marketplace root](../../README.md)

```bash
/plugin marketplace add https://github.com/danielrosehill/Claude-Code-Plugins
```

---

#### AI Engineering

Prompt engineering — craft, eval, catalog, version, search prompts, with library/factory variants.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/Claude-AI-Engineering-Plugin)

```
/plugin install ai-engineering@danielrosehill
```

---

#### AI Interaction Preferences

Pick the better of two AI replies, get your own system prompt. Blind form tests length, tone, structure, pushback and more, writes a preference document and system prompt, then tests it against the default.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/AI-Interaction-Preference-Elicitation)

```
/plugin install ai-interaction-preferences@danielrosehill
```

---

#### AI Model Research

Research AI models: discover, filter, compare and evaluate, across OpenRouter and the Hugging Face Hub. Built on small unofficial read-only CLIs: orexplorer for OpenRouter (capabilities, batch support, prices, providers, new and trending models, benchmarks) and hubexplorer for the Hugging Face Hub (task-first discovery filtered by format, language, local app, inference provider, model type, size and licence, with every sort order). Skills cover lookup, capability filtering, recommendation, comparison, deep evaluation, cost projection, alternatives, task-first HF model research, transcription models, base models and datasets, gated access, collections and a model notebook.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/AI-Model-Research-Plugin)

```
/plugin install ai-model-research@danielrosehill
```

---

#### AI Studio Builder

Google AI Studio Build apps: write the spec prompt, create and iterate the app in a signed-in browser, verify the preview, export the code (ZIP or GitHub sync) and publish to Cloud Run. Includes a Gemini Live camera + voice prompt block. Browser automation (no Build API); the mechanics doc is dated so drift is easy to fix.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/Google-AI-Studio-Builder-Claude-Plugin)

```
/plugin install ai-studio-builder@danielrosehill
```

---

#### Batch Inference

Batch inference for bulk LLM jobs across cloud and local backends: read OpenRouter's model lists, compare batch vs sync cost, evaluate models, and run Anthropic and OpenRouter batches, parallel sync calls or local models (Ollama, vLLM, llama.cpp) by your own routing guide.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/Batch-Inference)

```
/plugin install batch-inference@danielrosehill
```

---

#### ChatGPT Agent Builder

ChatGPT Workspace Agents: build, update, inspect, list and share them by driving chatgpt.com/agents/studio in a browser (there is no API for editing agents). Sets instructions, files, skills (one zip per skill; re-upload duplicates, so remove first) and apps. Browser automation: expect breakage when the UI changes; the mechanics doc is dated so drift is easy to fix.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/ChatGPT-Workspace-Agents-Claude-Plugin)

```
/plugin install chatgpt-agent-builder@danielrosehill
```

---

#### ChatGPT Importer

Import a ChatGPT conversation into local files via the browser. Captures the full thread from a chatgpt.com URL, a shared link, or an official export archive, then normalizes it to JSON and renders Markdown or a styled Typst PDF with user and assistant turns marked, artifacts (canvas docs, images, code) extracted, cited sources collected, and conversation metadata recorded. Includes a two-pass redaction skill a conversation-to-context workflow that writes transcripts into a repo's context/ folder, and start-repo-from-thread, which creates a new public or private repo seeded with one or more threads.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/Claude-ChatGPT-Importer-Plugin)

```
/plugin install chatgpt-importer@danielrosehill
```

---

#### Context Mgmt

Context management for Claude Code: trim what a fresh session loads, chunk repo and user-level CLAUDE.md, keep CONTEXT.md in sync, and build, recall and maintain the user's own background context and memory.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/Context-Mgmt)

```
/plugin install context-mgmt@danielrosehill
```

---

#### Custom Model Planning

The AI model development plugin: plan small custom models and fine-tunes (Hub check, research, spec), design schemas and run data annotation (Label Studio, private Hugging Face Spaces, in-session, batch or voice), then save training recipes in a private repo and run them on Modal, RunPod or local Unsloth, customised from user overlays that survive updates.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/AI-Model-Development-Plugin)

```
/plugin install ai-model-development@danielrosehill
```

---

#### Feedback

Voice-first feedback on a PDF, list or diagram: talk, get anchored, structured feedback. Click a spot on a document and speak (or type); comments are pinned to page, line and paragraph, transcribed through any OpenAI-compatible ASR endpoint (self-hosted Whisper/Parakeet or hosted) and returned to the agent in reading order, with per-comment outcomes and rounds. Also list forms (one answer per item, notes, autosave) and clickable Graphviz diagram review, and visual proofing of fonts, logos and images (Pick / Maybe / No, spots and areas). Formerly feedback-panel.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/Feedback)

```
/plugin install feedback@danielrosehill
```

---

#### Gemini Skill Builder

Gemini app skills: create, update, list, inspect and delete them by driving gemini.google.com/customize/skills in a browser (Google has no API for them). Uploads a SKILL.md folder or converts a Claude Code skill (flat files; PDF, CSV, PY, TXT, MD, images), and migrates a Gem to a skill. Browser automation: expect breakage when the UI changes; the mechanics doc is dated so drift is easy to fix.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/Gemini-App-Skills-Claude-Plugin)

```
/plugin install gemini-skill-builder@danielrosehill
```

---

#### Get Toony

Convert JSON, CSV, YAML, and other structured data into TOON (Token-Oriented Object Notation) — a compact, lossless re-encoding that uses ~40% fewer tokens than JSON when fed to LLMs. Wraps @toon-format/toon and tracks the wider ecosystem (Python, Java, .NET, PHP, Rust ports).

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/Claude-Get-Toony-Plugin)

```
/plugin install get-toony@danielrosehill
```

---

#### Habits

Habits (rules, always-on or triggered) and SOPs (procedures) as one markdown file each, in a private folder, with one small CLAUDE.md block. Library of example habits to adopt. Replaces sop-library.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/Agent-Habits)

```
/plugin install habits@danielrosehill
```

---

#### Hebrew AI Tools

Hebrew AI builders' kit: Hebrew LLM evaluation, Hebrew dataset discovery, and a router to the Hebrew AI models, datasets, benchmarks and community indexes.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/Hebrew-AI-Tools)

```
/plugin install hebrew-ai-tools@danielrosehill
```

---

#### LLM Council Creator

Scaffold new LLM Council projects from existing templates (Template, Grounded, Decide) or build bespoke council repos for specific purposes.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/Claude-LLM-Council-Creator-Plugin)

```
/plugin install llm-council-creator@danielrosehill
```

---

#### Marketplace Estate

Run several Claude Code plugin marketplaces as one estate: registry, status, alignment audit, version drift, moves, snapshots with activity signals and a Sheet export, and merge proposals reviewed in a form.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/Marketplace-Estate)

```
/plugin install marketplace-estate@danielrosehill
```

---

#### Marketplace Guide — start here

Start here: browse these plugins by theme, find one for a task, see what's new. Reads the live manifest.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/Claude-Marketplace-Guide-Plugin)

```
/plugin install marketplace-guide@danielrosehill
```

---

#### Prompt Engineering Library

71 prompt-engineering system prompts (generate, edit, analyse, format) and 10 snippets, with skills to improve and assemble prompts.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/Prompt-Engineering-Library)

```
/plugin install prompt-engineering-library@danielrosehill
```

---

#### Skill Genie

Proactive skill development inside a live workflow. Ask 'should this become a skill?' before every task: a five-step checklist (repeatable, automatable, already ours, already someone else's, else create and validate it), an order of operations when skill and task are asked for together (task first by default, writing delegated to a subagent), a reindex skill that makes a new skill available at once, a go-out-then-in skill (take private skills public as a generic plugin, then graft your details back as an overlay), plus an installer that puts the heuristic in your user-level CLAUDE.md / AGENTS.md.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/Skill-Genie)

```
/plugin install skill-genie@danielrosehill
```

---

#### Skill Packaging

Skill packaging: gather agent skills from other people's plugins and repos, or your own, into your own public or private plugin, or integrate open source software as a skill, with licence checks, attribution and provenance.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/Skill-Packaging)

```
/plugin install skill-packaging@danielrosehill
```

---

#### Skills Pusher

Brainstorm new agent skills and plugins: complementary skills for your plugins, skills mined from your chat history, persona/place ideas, wild ideas and MCP combos.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/Skills-Pusher)

```
/plugin install skills-pusher@danielrosehill
```

---

#### Style Switcher

Persona-recipe library for swapping Claude into themed personalities (Daredevil, Jaded IT, Reluctant, Chatty, Philosophical, Operational, Dubious, Hyper Creative, Approval Needed, Visionary, Claude FM, Claude Bouncer). Each recipe ships a banner image and sound effect, and applies via either a managed block in ~/.claude/CLAUDE.md or a repo-sandbox mode that holds the user CLAUDE.md aside.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/Claude-Style-Switcher)

```
/plugin install style-switcher@danielrosehill
```

---

#### Taste Elicitation

Teach an agent your taste by reacting to examples in a form: 50 cards, one at a time, then it writes a preference document any agent can load. Films, books, courses, UI design.

[![Repo](https://img.shields.io/badge/View-Repo-blue?logo=github)](https://github.com/danielrosehill/Taste-Elicitation-Pattern)

```
/plugin install taste-elicitation@danielrosehill
```

---
