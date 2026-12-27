# Hey, I’m Tommy.

### I like figuring out why things stop working.

I come from enterprise IT support. When a ticket starts with “it worked yesterday,” I want to know what changed. I follow the clues across systems, test what I can reproduce, and write down what I found so the next person doesn’t have to start from scratch.

The projects here are where I try those ideas out. TinyDesk is a fictional help desk I built to see where AI suggestions help a technician and where they get things wrong. OpenStation is an internet radio player that keeps your saved stations handy even when the station directory is down. And sometimes I just want to make a browser sound like it’s dialing up again.

[Portfolio](https://tommychapman.dev/) · [Résumé](https://tommychapman.dev/resume.html) · [Cricket’s Test Bench](https://www.cyb3rcricket.com/) · [Building in public on X](https://x.com/Cyb3rCricket)

## AI in practice: helping coworkers use it

In a small, self-initiated side effort at work, I set up two Microsoft 365 Copilot agents for tasks a few coworkers and I already do:

- **Response templates:** an agent uses existing SharePoint documents to suggest a relevant template or a draft response. The employee reviews and edits the result before sending anything.
- **Ticket categories:** an agent uses an Excel category list in SharePoint to suggest a ServiceNow category. The employee makes the final selection in ServiceNow.

The interesting work wasn't just getting an answer out of a model. It was making the workflow useful and understandable:

- Retesting difficult customer emails after changing instructions, especially mixed-issue requests and cases where the answer could invent details.
- Showing coworkers how to use the agents, walking through examples, and explaining when to check knowledge articles and procedures.
- Directing, reviewing, and editing two AI-assisted instructional guides that were distributed to employees after manager approval.
- Updating the agents' source material when response templates changed.

Some coworkers reported saving time and continued using the agents. **That's qualitative feedback, not a measured accuracy rate, adoption percentage, or productivity gain.** The agents make suggestions; they don't automatically update tickets or send messages.

## Selected builds

### 🎫 [TinyDesk — AI inside a support workflow](https://github.com/cyb3rcricket/TinyDesk)

A fictional help desk with a ticket queue, history, AI summaries, category suggestions, and editable reply drafts. The technician reviews suggestions and controls what gets saved.

I used a small **12-ticket evaluation** to examine usefulness, factual mistakes, repeated questions, unsupported commitments, response time, and cost. It's evidence about this demo, not a general model accuracy claim.

**Shows:** workflow design · human review · evaluation · local/cloud model tradeoffs

### 🦗 [Cricket Mode — repeatable behavior for AI agents](https://github.com/cyb3rcricket/cricket-mode)

A portable set of commands for AI coding agents across Codex, Cursor, Antigravity, and Claude Code. It asks agents to define scope, challenge their work, show verification evidence, and explain what they did.

The project separates written instructions, scripted checks, and observed live sessions instead of treating them as the same proof.

**Shows:** guardrails · scope control · verification · multi-tool consistency

### 🧠 [TinyTalk — when AI memory changes](https://github.com/cyb3rcricket/TinyTalk)

A local assistant experiment that separates current facts, previous values, recent conversation, and historical memory. It explores what happens when old information competes with something a person explicitly corrected.

**Shows:** memory reliability · provenance · retrieval boundaries · failure recovery

### 📚 [LoreMasterBot — answers grounded in structured data](https://github.com/cyb3rcricket/LoreMasterBot)

A game companion that retrieves information through Blizzard's API instead of assuming the model remembers the right facts. Local and cloud models use the same tool-calling workflow, with tests for routing and failure handling.

**Shows:** tool calling · API integration · grounded answers · error handling

## Evidence and research

Three longer projects where the main work was checking claims against primary sources and writing down what the evidence actually supports. Each one has a full case study on my portfolio site.

### 📋 [Tennessee Digital Rights Tracker](https://tommychapman.dev/tennessee-tracker.html)

Source-first explanations of Tennessee policies affecting privacy, surveillance, health data, and online identity, built by reading the actual bills, documents, and court records instead of summaries of them. [Code](https://github.com/cyb3rcricket/tennessee-digital-rights-tracker)

**Shows:** primary-source verification · documentation · Python workflows

### 🗄️ [Deadnames in the Database](https://tommychapman.dev/deadnames-in-the-database.html)

A research project examining how healthcare computer systems can deadname transgender patients, and what technical and workflow changes could help prevent it. [Code](https://github.com/cyb3rcricket/deadnames-in-the-database)

**Shows:** data quality · record matching · workflow analysis

### 🔬 [GAHT TrialScope](https://tommychapman.dev/gaht-trialscope.html)

A reproducible snapshot of registered gender-affirming hormone therapy research, screened from public ClinicalTrials.gov data. The clearly ineligible records are a validated sample, not individually hand-checked — the case study keeps that label honest. [Code](https://github.com/cyb3rcricket/gaht-trialscope)

**Shows:** evidence screening · reproducible data work · honest limits

## How I approach implementation

I start with the work, not the model.

1. **Find a useful problem.** What is taking time, causing confusion, or getting done inconsistently?
2. **Use the right context.** Ground the workflow in the documents, procedures, or structured data people already depend on.
3. **Test the ugly cases.** Ambiguous requests, missing facts, stale information, and confident answers that shouldn't be confident.
4. **Keep the human in the loop.** Make suggestions inspectable, editable, and easy to reject.
5. **Teach the check.** Adoption includes knowing when the tool is wrong or when to consult the source.
6. **Measure what changed.** Where possible, compare outcomes and correction effort instead of calling a good-looking demo a success.

I'm still learning and testing these habits in public. The failures are often the most useful part.

## Background and tools

- **Enterprise IT:** Tier 3 end-user support since 2020, working daily in ServiceNow CSM on incidents, problems, knowledge articles, troubleshooting, and peer coaching. That day-to-day work is where most of my project ideas start.
- **Workplace AI:** Microsoft 365 Copilot · Copilot agents · SharePoint · Excel · ServiceNow
- **AI prototypes:** Python · FastAPI · Ollama · xAI API · structured outputs · retrieval and memory
- **Web and project tools:** JavaScript · TypeScript · React · HTML/CSS · Three.js · SQL · SQLite · Git · GitHub

## Creative technology and the lab

I still love software that has personality. The weird stuff stays on the workbench.

- [Commit City](https://github.com/cyb3rcricket/commit-city) — GitHub contribution history turned into a 3D city.
- [Mutation Microscope](https://github.com/cyb3rcricket/mutation-microscope) — exploring genomic variant-effect predictions and what the visualized data actually supports.
- [Gravity Well](https://github.com/cyb3rcricket/gravity-well), [Dial-Up Fun](https://github.com/cyb3rcricket/dial-up-fun), and [Y2K Aesthetic](https://github.com/cyb3rcricket/Y2k-Aesthetic) — because software is allowed to be strange.

---

**Build useful things. Build weird things. Help people use them.**

[Portfolio](https://tommychapman.dev/) · [Résumé](https://tommychapman.dev/resume.html) · [Cricket’s Test Bench](https://www.cyb3rcricket.com/) · [Contact me](mailto:cyb3rcricket@proton.me) · [@Cyb3rCricket on X](https://x.com/Cyb3rCricket)
