<p align="center"><a href="https://github.com/jiatongsui10-dev/cgo-releases#readme">简体中文</a>　|　<strong>English (current)</strong></p>

![Cogito for Windows with Codex, Claude Code and Antigravity](showcase/cover-en.png)

<p align="center">
  <strong>Check a result, compare independent reviews and revise the manuscript in one Windows workspace.</strong>
</p>

<p align="center">
  <a href="https://github.com/jiatongsui10-dev/cgo-releases/releases/download/v1.0.0-beta.2/CGO-1.0.0-beta.2-x64-setup.exe"><strong>↓ Download for Windows x64</strong></a> · <a href="https://github.com/jiatongsui10-dev/cgo-releases/releases/tag/v1.0.0-beta.2">v1.0.0-beta.2</a> · <a href="https://github.com/jiatongsui10-dev/cgo-releases/issues">Report an issue</a>
</p>

<p align="center">
  <a href="#quick-start">Quick start</a>　/　<a href="#feature-guide">Feature guide</a>　/　<a href="#revise-a-paper">Revise a paper</a>　/　<a href="#before-you-run-a-task">Permissions and privacy</a>　/　<a href="#updates-and-troubleshooting">Updates and troubleshooting</a>
</p>

## Where did the 18% reduction come from?

A reviewer flags a claim in Table 2. Both routes treat 1 kg of spent batteries. The footprint drops from 5.00 to 4.10 kg CO₂e. The arithmetic works, but the measurement covers **recycling alone**. A claim about the entire battery life cycle would overstate the evidence.

[![Table 2 and the calculation in the chat, with two reviewer comments open alongside](showcase/reviews-en.png)](showcase/reviews-en.png)

*Windows screenshots with a fictional project, sample figures and scripted replies. Click an image to enlarge it.*

**Try the same check.** Add the comments under **Research workspace → Reviews**. Choose **Discuss options** to question an assumption or **Start collaboration** to divide the work. A single signed-in CLI is enough to get started.

## Two ways to work with the same evidence

| Ask for independent reviews | Revise the manuscript in stages |
| :--- | :--- |
| [![Blind manuscript review with three participants](showcase/group-en.png)](showcase/group-en.png) | [![Draft, review and final revision assignments](showcase/rewrite-en.png)](showcase/rewrite-en.png) |
| **Group discussion → Blind manuscript review.** Give each reviewer the same anonymized table and methods section. Ask which claims the data support. Each starts without prior chat or project memory. | **Collaboration → Manuscript rewrite.** Pick a model for each stage. Draft the table note, check the calculation and units, then prepare the revised text. Read the changes before saving a new version. |

<details>
<summary><strong>Return to the project · Research overview in dark mode</strong></summary>

Open the overview to check the deadline and outstanding comments. In this example, neither of the two comments has been resolved. Select the next comment to continue.

[![Dark research overview with two pending comments](showcase/hub-en.png)](showcase/hub-en.png)

</details>

**In this beta.2 build** the logo adapts to light and dark backgrounds. Theme and accent changes fade between colors unless reduced motion is enabled. In Engine connections, the status badge shows connection state and the account appears on its own detail line. Already on beta.2? Back up your work, quit the app and install manually over the existing copy. The download still uses the CGO filename.

## Research tools

| Reading and writing | Data and experiments |
| :--- | :--- |
| **Zotero and PDF reading**<br>Translate selected text, compare methods, values and units in a literature matrix, then jump back to the source page. | **Reproducibility**<br>Record experiment runs and track which results may need another look when input data changes. |
| **Manuscript checks**<br>Check facts, citations and numerical consistency. Preview updates to linked data and citations before applying them. | **Life cycle assessment (LCA)**<br>Connect to a local openLCA database, browse flows and processes, and build inventories in input and output tables. |
| **Project memory**<br>Keep study boundaries, terminology and writing conventions across chats. Preview the project context before sending a task. | **Model collaboration**<br>Assign design, implementation and review to different models. Follow progress on the timeline and comment on individual lines of a code change. |

## Quick start

> **You only need one model CLI.** Bring an account you can sign in to with Codex, Claude Code or Antigravity. Cogito does not include model accounts or free credits. The desktop app works without the Antigravity plugin.

1. **Install Cogito.** Download the Windows `.exe` above, run it and choose an installation folder. The updater uses `.sig`, `.blockmap` and `latest.yml`. This repository distributes desktop releases only. GitHub's source archives do not contain the app.
2. **Connect an engine.** Open **Settings → Engine connections** and select a provider. Cogito detects installed command-line tools. If yours is missing, follow the installation and sign-in prompts. If detection fails, select the CLI executable manually and check your sign-in status.
3. **Start a chat.** General questions work without a project. To work with files, add a project folder and click **+** beside its name. For your first run, use a folder containing only sample files.
4. **Try a read-only request.** Choose a model, reasoning effort and **Ask for review** below the message box. Send the prompt below and compare the response with your sample folder.

> List only the filenames at the top level of this project. Group them into papers, data, code and unknown types. Do not read file contents or create, edit or delete files.

## Revise a paper

Now suppose the reviewer cites another LCA study. Can you compare its emissions directly with your results?

**1. Import the comments.** Remove confidential details from the decision letter, attach it to a chat in your manuscript project and send this prompt.

> Import each reviewer comment into the current project's research workspace. Preserve reviewer numbers, wording and order. Separate editorial requests from reviewer comments. Show me a preview first.

Click **Preview reviews** in the response, check each entry and confirm. If no preview appears, open **Research workspace → Reviews → Import reviews** and paste the comments with a blank line between entries.

**2. Check the evidence.** Import both papers. Compare functional units, system boundaries and emission factors in the literature matrix. Verify page numbers, table references and units in the PDFs. If one study reports emissions per kilogram of product and the other per kilowatt-hour, flag them as incomparable unless you can justify a conversion.

**3. Assign the rewrite.** Above the message box, open **Collaboration → Research presets → Manuscript rewrite**. Choose a model for each stage. Include the original passage, the reviewer comment and the evidence you verified.

> Draft a paragraph explaining the limits of this comparison. During review, check each unit, boundary and citation against the supplied evidence. In the final version, give me the revised paragraph and a separate response to the reviewer. Mark unsupported claims as “needs verification.” Do not invent numbers, page references or citations.

All three stages run in read-only mode. Compare the numbers, units and conclusions with the original, then click **Save final text** to save a separate manuscript version.

## Feature guide

Expand a section for steps, outputs and limits. For a first project, start with sections 01 and 02. For a paper revision, use 06 and 07.

<details>
<summary><strong>01　Projects, chats and desktop layout</strong></summary>

**Set up a project.** Add a folder in the sidebar and click **+** beside it to start a chat there. For general questions, leave the chat unassigned and choose a default folder in Settings. Check the project and working directory above the message box before sending, especially when switching between local and shared folders.

- **Organize work.** Press and hold to reorder projects and pinned chats. Rename, pin, archive or restore chats. Copy a conversation, its title or its project path. Fork the full conversation or branch at the last user question to explore a different answer.
- **Find past work.** Search titles and message text, then jump to the original message. File search works within the project. Local drafts let you switch chats without discarding unfinished text.
- **Arrange windows.** Drag a sidebar edge to resize it or access menus from the collapsed rail. Switch chats in tabs or open another window to follow a running task. Use the command menu for side-by-side or stacked panes, pin the research pane or enter focus mode.
- **Read the dashboard.** The Research tab shows tasks, deadlines, recent papers, analyses, manuscripts and activity over the past week. Filter Overview and Models by project and date to see chat counts, messages, tokens, caching and usage trends. Model quotas depend on what the CLI reports. Missing readings do not mean zero usage.

</details>

<details>
<summary><strong>02　Single-model chat, files, routing and context</strong></summary>

1. **Pick an engine.** Select Antigravity, Codex or Claude, then choose a model and reasoning effort. Available levels depend on the CLI and signed-in account. Check the included materials when switching engines.
2. **Attach context.** Use **+**, drag files in or paste a screenshot. Type `@` to reference context or `/` for skills and research commands. Include papers, evidence, reviews or analysis records. Context preview shows the prompt, rules and memory assembled by Cogito. It cannot show provider-internal instructions.
3. **Use routing.** Inspect the recommendation, history and availability. Accept a suggestion manually or let Cogito choose at send time. Preferences, quota and local feedback inform the choice. Enable quota fallback only if the alternative provider may receive the same material.
4. **Benchmark on your own task.** Choose two models and compare anonymous answers against a checklist of numbers, units or terms. Pick A, B or a tie. This makes two model calls. You can also rate ordinary answers as accepted, partly accepted or needing rework. Treat recommendations based on few samples as provisional.
5. **Manage long chats.** Hover over the context gauge for available usage, time to first text, speed, caching, five-hour and weekly quotas and reset times. Set an automatic restart threshold or reopen with a lighter context. Chat history stays intact, but the next turn carries only short excerpts from the last six messages. Save key decisions to project memory first.

</details>

<details>
<summary><strong>03　Discussion, collaboration and seven research presets</strong></summary>

**Group discussion** gives you multiple perspectives. Add or remove participants and set the engine, model and effort for each. In sequential discussions, add material for the next speaker. Steps already underway do not automatically reread it. Use parallel discussion for separate viewpoints. If a participant runs out of quota, the others can continue. Check the reset notice and retry just that participant later.

**Collaboration** passes work through design, implementation and review. Lock roles you want to keep, assign the rest and save reusable combinations. Implementation requires a file-capable CLI and project write permission. A request for changes can rerun implementation and review. Ask for review pauses automatic rework.

| Research preset | What to supply and check |
| --- | --- |
| Blind manuscript review | Supply an anonymized paper and request independent critiques with passage locations. This mode omits project rules. Remove identifying details yourself. |
| Hypothesis debate | State a falsifiable claim. The two sides test evidence, confounders and alternative explanations. The judge summarizes disagreements. |
| Methods and statistics | Include study design, sample size and methods. Check controls, statistical assumptions, multiple comparisons and uncertainty. |
| Manuscript rewrite | Supply the passage, glossary and protected values. Review the draft, audit and final text before saving separately. |
| LCA inventory audit | Attach inputs, outputs and boundaries. Check units, exchange directions and omissions. |
| Reproduce analysis | Identify scripts, inputs, environment, parameters and expected outputs. Ask for a separate run and compare results. |
| Reviewer revisions | Link comments, manuscript and evidence. Verify that the response letter reflects the actual edits. |

</details>

<details>
<summary><strong>04　Live tasks, timeline and side tools</strong></summary>

- **Follow a task.** Read streaming answers, stage status, public reasoning summaries and tool activity. Expand steps for commands, files and timing when the CLI reports them. The timeline separates parent and child chats, waits, replies and failures. Click a node to jump to its message.
- **Handle interruptions.** Use background tasks to check status, stop a job or return to its chat. Recovery reruns an interrupted step. Check existing files and database writes first. Enable desktop notifications for results while working elsewhere.
- **Review code.** Open the Git diff in a project, add line comments and send them back to the chat. Use the current execution scope in collaboration to separate this run from unrelated uncommitted changes.
- **Keep tools alongside the chat.** Preview files, open a browser or start a terminal in the right pane. Inspect a page element or attach its screenshot after checking for private information. Choose an installed shell from PowerShell, PowerShell 7, Git Bash or WSL. Closing or restarting a terminal interrupts active commands. Use a side question for a separate explanation.

</details>

<details>
<summary><strong>05　Research overview, knowledge, memory and rules</strong></summary>

| Question | Where to go |
| --- | --- |
| What needs attention? | Set a deadline in Research overview and check revision progress, unverified evidence and analyses needing review. Add or complete tasks on the home dashboard. |
| Which file contains this value? | Enable auto-indexing in Knowledge base. Search a term, number or filename and open a matching excerpt. Refresh after changes and check skipped files or scan limits. Disable indexing and clear the index when needed. |
| How can I avoid repeating study assumptions? | Save a message to project memory or edit the research objective, functional unit, boundaries, methods, terminology and decisions. Inspect the source and restore earlier versions. Save pending edits before restoring. |
| How can I set model instructions? | Under Settings → Rules & instructions, write Markdown rules for all tasks, a project, a scenario or an engine. Toggle, import, export or restore versions. Changes apply to the next send. Inspect the combined instructions in context preview. |

For example, save “The functional unit is 1 kWh delivered over the battery lifetime” in project memory. Put “Always report units and boundaries. Do not infer missing values” in the LCA rules.

</details>

<details>
<summary><strong>06　Sources, Zotero, PDF reading and evidence</strong></summary>

1. **Build the source list.** Add project files or search a local Zotero collection by keyword. Check authors, year, journal and PDF links. Preview metadata changes before syncing Zotero into the project. Existing PDF links remain in place. Confirm manuscript citation changes separately.
2. **Read the original.** Navigate by page or search for a phrase. Select up to 6,000 characters and choose an engine and language to translate or explain text. Add a passage to chat or save it as evidence. Scans without a text layer need OCR. Check the wording manually if only the page matches.
3. **Verify evidence.** Ask a model to extract evidence from selected sources and import the proposed records. Check source, PDF page, quote, value, unit and conditions before marking a record verified. Search, filter, compare pairs and export CSV or Markdown.
4. **Compare studies.** Add matrix dimensions or use LCA fields for functional unit, boundaries, allocation, database and uncertainty. Click a value to find its source, filter verified evidence, export CSV or draft a literature review. Empty cells mean missing evidence, not zero.

</details>

<details>
<summary><strong>07　Manuscripts, linked data, audits and response letters</strong></summary>

- **Versions.** Open Papers, start a manuscript or import text, add a version note and save. Compare a baseline and target, inspect insertions and deletions, then export a Word document with revisions or a clean copy. Check equations, figures and formatting after text import.
- **Linked values and citations.** Pick a source table, sheet and cell to insert a value. Insert verified evidence, Zotero citations or bibliography entries. When sources change, compare old and new text and confirm updates individually. Editing linked text manually breaks that link.
- **Full-text audit.** Check a manuscript in the editor or paste the text and references into Audit. Review flagged facts, citations and data, jump to each passage, consult sources, request a model check and export the report. Split documents over 500,000 characters into chapters.
- **Response letters.** Keep the comment, passage, evidence, draft response and status together. Undo unedited entries from a batch if necessary. Export the response letter as Markdown and confirm actual revision locations before submitting.

</details>

<details>
<summary><strong>08　Spreadsheets, figures, experiment runs and reproducibility</strong></summary>

1. **Check the data.** Open an Excel or CSV file from Sources. Switch sheets and filter rows. Inspect headers, missing values, duplicates, mixed types and possible outliers. Export a health report. The first row provides headers. Preview does not recalculate formulas and a partial preview checks only loaded rows.
2. **Plot a figure.** Choose grouped bars, lines or a scatter plot. Set axes, a second series, errors, colors and journal layout. Hover to read a value and click to return to its source cell. Save per-sheet styling or export SVG and PNG.
3. **Track analyses.** Register inputs, commands, arguments, expected outputs and upstream analyses. Filter Experiment runs by status, open related chats, compare runs and export results. Use dependency tracking to identify downstream results affected by input changes.
4. **Save a baseline.** Under Reproducibility, record software versions, dependencies, input and output files and the run command. Check missing, changed and unverified items before rerunning. Export a checklist. Matching metadata alone cannot establish identical content. Use a separate output folder.

</details>

<details>
<summary><strong>09　openLCA modeling, impact calculation and scenario analysis</strong></summary>

**Explore a database.** Open a database and start IPC in openLCA. In Cogito's LCA workspace, enter the local port and connect. Search flows, processes, product systems and impact methods by name, category or ID. Inspect the relationship graph and exchange tables for amounts, units, providers and formulas.

**Build a model.** Back up the database first. Create a flow with its reference property, define a process with a quantitative reference flow and fill the input and output tables. Choose a reference process, linking strategy and process preference to build a product system. Preview and confirm each write.

**Calculate and compare.** Choose a product system, impact method and demand. Calculate and save the scenario, or paste three columns of impact categories, values and units. Record the functional unit, boundaries, allocation and database version. Compare against a baseline on a common basis and export CSV.

- **Sensitivity analysis.** Choose a baseline row, output and input parameters. Only rows changing one selected parameter relative to the baseline are compared. Elasticity is undefined for a zero baseline.
- **Multi-objective analysis.** Choose at least two objectives and minimize or maximize each. Cogito filters existing candidates for non-dominated rows, keeps ties and links back to the source. It does not generate new candidates outside the table.

</details>

<details>
<summary><strong>10　Weekly reports, literature radar, slides and delivery</strong></summary>

- **Weekly reports.** Choose dates to collect records created or updated in the period. Edit the summary, discussion questions and plans. Tasks and reading picks reflect the current lists. Edits save locally and empty sections are omitted.
- **Literature radar.** Save search topics and browse recent Zotero additions or Crossref results from the past 90 days. Add deduplicated items to Sources or the report, ignore them or restore ignored entries. Crossref searches send your keywords to an external service.
- **Lab meetings.** Edit the title and sections, then export a Markdown report or generate a PowerPoint deck (`.pptx`).
- **Delivery checks.** Review missing pages or units, unverified evidence, unfinished responses and changed inputs. Export an offline HTML report containing evidence, response drafts and a reproducibility checklist. It excludes original attachments. Share approved scripts and inputs separately for collaborators who need to rerun an analysis.

</details>

<details>
<summary><strong>11　Phone access, sync, migration and backups</strong></summary>

**Check tasks from a phone.** On a trusted private network, open Settings → Remote devices. Select a project and permissions, start the service and generate a pairing code. Scan it and verify the HTTPS certificate fingerprint and device code before authorizing. Start with view-only access. Optionally allow stopping tasks or requesting follow-ups and retries. Handle approval requests on the desktop. Notifications work while the phone page is open and may fail in the background or on a locked screen. Revoke devices individually or stop the service to invalidate all pairings.

| Goal | Procedure and scope |
| --- | --- |
| Alternate between computers | Choose Sync across devices from the project menu. Use a trusted shared folder for research records, manuscripts, memory and selected files. Research records and manuscripts are replaced together. Use project export for chats and attachments. Preview differences and resolve conflicts. The destination shown by the arrow will be replaced. Packages are plain text and limited to 32 MB. |
| Move a whole project | Export the project, select the package and destination on the other machine, then preview and import. Check for secrets in chats, attachments and hidden files. Verify CLI sign-in, paths and local services again on the new computer. |
| Recover local work | In General, inspect automatic backups or create one manually. Finish tasks and verify the timestamp before restoring. Back up the project directory, Zotero library and openLCA database independently. |
| Free disk space | Clean up expired snapshots and unreferenced attachments older than seven days. Back up important files first. |

</details>

<details>
<summary><strong>12　Settings, accounts, MCP and shortcuts</strong></summary>

| Settings page | What you can do |
| --- | --- |
| General | Switch language, configure sending, notifications and tray behavior. Check the environment, backups and updates. |
| Projects & permissions | Check folders and permissions. Ask for review confirms a task before launch. Auto follows engine rules and retains project read-only settings. Turbo may access files outside the project. |
| Rules & instructions | Manage shared, project and scenario rules. Keep passwords and tokens out of instructions. |
| Skills | Inspect available skills and call them from the composer or with `/`. Check their tools and permissions first. |
| MCP servers | Add, edit, enable, disable or remove stdio and HTTP services. Check commands, addresses, environment variables and project grants. Built-in CLI review imports do not require enabling external writes. |
| Agents & quotas | Inspect agent configuration, available quotas, collaboration and permission options. |
| Engine connections | Detect a CLI or choose a path. Check versions and sign-in. Switch, rename or remove saved accounts where supported. Finish tasks before removing an account. |
| Appearance | Choose a theme, font, size, accent and motion settings. Enable reduced motion for fewer animations. |
| Task history | Inspect past dispatches and results when troubleshooting earlier calls. |
| Keyboard shortcuts | Change bindings or restore defaults if shortcuts conflict. |
| Remote devices | Pair phones, limit access by project, handle requests and revoke devices. |
| Diagnostics | Check live updates, connections, process and memory information, build identifiers, first-text and total latency, failures and interrupted tasks. Redact reports before sharing. |

**Default shortcuts**　`Ctrl+Alt+N` new chat · `Ctrl+K` global search · `Ctrl+P` open file · `Ctrl+Shift+P` command menu · `Ctrl+B` toggle sidebar · `Ctrl+,` settings

</details>

## Before you run a task

- **Permissions.** Ask for review prompts you before the task starts. Each CLI handles individual commands according to its own permission rules. Back up important projects or use version control before allowing file edits, scripts or database writes.
- **Privacy and costs.** A local CLI may send prompts, attachments and project files to the model provider. Check confidentiality requirements and remove secrets, personal information and research material you lack permission to share. Usage limits and fees depend on your provider account.
- **Zotero and openLCA.** Run these apps only when using their integrations. Enable Zotero's local API and download PDFs locally. In openLCA, open the target database and start the IPC server. Keep the same database open between preview and confirmation.
- **Multiple devices.** Use a trusted shared folder. Sync data is stored in plain text. Check the direction and selected files before applying changes. Full migration packages can include chats, attachments and hidden files. Keep them out of public repositories.

## Updates and troubleshooting

Check **Settings → General → About & updates**. If an older client misses a prerelease, download it from [Releases](https://github.com/jiatongsui10-dev/cgo-releases/releases). Back up your data, let running tasks finish, exit Cogito from the system tray and install into the same folder.

<details>
<summary>How do I verify the 1.0.0-beta.2 installer?</summary>

Open PowerShell in your download folder and run the following command.

```powershell
Get-FileHash .\CGO-1.0.0-beta.2-x64-setup.exe -Algorithm SHA256
```

Compare this hash with the SHA-256 digest beside the installer on the [release page](https://github.com/jiatongsui10-dev/cgo-releases/releases/tag/v1.0.0-beta.2). If it differs, do not run the installer. Cogito verifies update signatures separately from Windows publisher certificates.

</details>

<details>
<summary>What if a model stops responding, misses files or uses the wrong terms?</summary>

| Symptom | What to check |
| --- | --- |
| Cogito opens but the model does not respond | Check the CLI path and sign-in status in Engine connections, then confirm model access and remaining quota. |
| The model cannot find a paper or project file | Check the project above the message box, local file availability and CLI access to the folder. |
| Models keep using the wrong terminology | Check project memory and Settings → Rules & instructions, then verify the terminology in the context preview. |

</details>

Still stuck? [Open an issue](https://github.com/jiatongsui10-dev/cgo-releases/issues) with your Cogito and Windows versions, engine, steps to reproduce and a redacted error message. Remove account details, private paths and unpublished research before posting.
