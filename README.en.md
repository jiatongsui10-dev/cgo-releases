<p align="center"><a href="https://github.com/jiatongsui10-dev/cgo-releases#readme">简体中文</a>　|　<strong>English (current)</strong></p>

![CGO for Windows with Codex, Claude Code and Antigravity](showcase/cover-en.png)

<p align="center">
  <strong>Bring multiple models into one research project to read papers, check data and revise manuscripts.</strong>
</p>

<p align="center">
  <a href="https://github.com/jiatongsui10-dev/cgo-releases/releases/download/v1.0.0-beta.1/CGO-1.0.0-beta.1-x64-setup.exe"><strong>↓ Download for Windows x64</strong></a> · <a href="https://github.com/jiatongsui10-dev/cgo-releases/releases/tag/v1.0.0-beta.1">v1.0.0-beta.1</a> · <a href="https://github.com/jiatongsui10-dev/cgo-releases/issues">Report an issue</a>
</p>

<p align="center">
  <a href="#quick-start">Quick start</a>　/　<a href="#revise-a-paper">Revise a paper</a>　/　<a href="#before-you-run-a-task">Permissions and privacy</a>　/　<a href="#updates-and-troubleshooting">Updates and troubleshooting</a>
</p>

## From reviewer comments to a final draft

Open a reviewer comment in the right panel. Choose **Discuss options** to compare approaches or **Start collaboration** to assign roles. When you return to the project, the dashboard shows which comments still need attention.

[![CGO desktop showing the Reviews panel for a sample battery life cycle assessment](showcase/reviews-en.png)](showcase/reviews-en.png)

<p align="center"><sub>Windows desktop · Fictional battery LCA project · Click any screenshot to enlarge</sub></p>

## Discuss an idea or revise a draft?

| Group discussion | Manuscript rewrite |
| :--- | :--- |
| [![Choose participants, models and reasoning effort](showcase/group-en.png)](showcase/group-en.png) | [![Assign a model to each stage of a manuscript rewrite](showcase/rewrite-en.png)](showcase/rewrite-en.png) |
| **Still weighing options?** Pick participants and reasoning effort. Ask for independent blind reviews or set up a debate. Join the discussion or attach new evidence at any time. | **Have a draft and evidence?** Assign one model to rewrite, another to check the text against the original, and a third to finalize it. Compare versions before saving. |

## Research tools

| Reading and writing | Data and experiments |
| :--- | :--- |
| **Zotero and PDF reading**<br>Translate selected text, compare methods, values and units in a literature matrix, then jump back to the source page. | **Reproducibility**<br>Record experiment runs and track which results may need another look when input data changes. |
| **Manuscript checks**<br>Check facts, citations and numerical consistency. Preview updates to linked data and citations before applying them. | **Life cycle assessment (LCA)**<br>Connect to a local openLCA database, browse flows and processes, and build inventories in input and output tables. |
| **Project memory**<br>Keep study boundaries, terminology and writing conventions across chats. Preview the project context before sending a task. | **Model collaboration**<br>Assign design, implementation and review to different models. Follow progress on the timeline and comment on individual lines of a code change. |

## Quick start

> **You only need one model CLI.** Bring an account you can sign in to with Codex, Claude Code or Antigravity. CGO does not include model accounts or free credits. The desktop app works without the Antigravity plugin.

1. **Install CGO.** Download the Windows `.exe` above, run it and choose an installation folder. The updater uses `.sig`, `.blockmap` and `latest.yml`. This repository distributes desktop releases only. GitHub's source archives do not contain the app.
2. **Connect an engine.** Open **Settings → Engine connections** and select a provider. CGO detects installed command-line tools. If yours is missing, follow the installation and sign-in prompts. If detection fails, select the CLI executable manually and check your sign-in status.
3. **Start a chat.** General questions work without a project. To work with files, add a project folder and click **+** beside its name. For your first run, use a folder containing only sample files.
4. **Try a read-only request.** Choose a model, reasoning effort and **Ask for review** below the message box. Send the prompt below and compare the response with your sample folder.

> List only the filenames at the top level of this project. Group them into papers, data, code and unknown types. Do not read file contents or create, edit or delete files.

## Revise a paper

Suppose a reviewer asks why two LCA studies report carbon emissions that cannot be compared directly.

**1. Import the comments.** Remove confidential details from the decision letter, attach it to a chat in your manuscript project and send this prompt.

> Import each reviewer comment into the current project's research workspace. Preserve reviewer numbers, wording and order. Separate editorial requests from reviewer comments. Show me a preview first.

Click **Preview reviews** in the response, check each entry and confirm. If no preview appears, open **Research workspace → Reviews → Import reviews** and paste the comments with a blank line between entries.

**2. Check the evidence.** Import both papers. Compare functional units, system boundaries and emission factors in the literature matrix. Verify page numbers, table references and units in the PDFs. If one study reports emissions per kilogram of product and the other per kilowatt-hour, flag them as incomparable unless you can justify a conversion.

**3. Assign the rewrite.** Above the message box, open **Collaboration → Research presets → Manuscript rewrite**. Choose a model for each stage. Include the original passage, the reviewer comment and the evidence you verified.

> Draft a paragraph explaining the limits of this comparison. During review, check each unit, boundary and citation against the supplied evidence. In the final version, give me the revised paragraph and a separate response to the reviewer. Mark unsupported claims as “needs verification.” Do not invent numbers, page references or citations.

All three stages run in read-only mode. Compare the numbers, units and conclusions with the original, then click **Save final text** to save a separate manuscript version.

## Before you run a task

- **Permissions.** Ask for review prompts you before the task starts. Each CLI handles individual commands according to its own permission rules. Back up important projects or use version control before allowing file edits, scripts or database writes.
- **Privacy and costs.** A local CLI may send prompts, attachments and project files to the model provider. Check confidentiality requirements and remove secrets, personal information and research material you lack permission to share. Usage limits and fees depend on your provider account.
- **Zotero and openLCA.** Run these apps only when using their integrations. Enable Zotero's local API and download PDFs locally. In openLCA, open the target database and start the IPC server. Keep the same database open between preview and confirmation.
- **Multiple devices.** Use a trusted shared folder. Sync data is stored in plain text. Check the direction and selected files before applying changes. Full migration packages can include chats, attachments and hidden files. Keep them out of public repositories.

## Updates and troubleshooting

Check **Settings → General → About & updates**. If an older client misses a prerelease, download it from [Releases](https://github.com/jiatongsui10-dev/cgo-releases/releases). Back up your data, let running tasks finish, exit CGO from the system tray and install into the same folder.

<details>
<summary>How do I verify the 1.0.0-beta.1 installer?</summary>

Open PowerShell in your download folder and run the following command.

```powershell
Get-FileHash .\CGO-1.0.0-beta.1-x64-setup.exe -Algorithm SHA256
```

The expected SHA-256 is `4F565A5569307BFAD700C0EFC98FF42BDB512BC2972F021C1A9F2001E9DEBA7D`. If it differs, do not run the installer. CGO verifies update signatures separately from Windows publisher certificates.

</details>

<details>
<summary>What if a model stops responding, misses files or uses the wrong terms?</summary>

| Symptom | What to check |
| --- | --- |
| CGO opens but the model does not respond | Check the CLI path and sign-in status in Engine connections, then confirm model access and remaining quota. |
| The model cannot find a paper or project file | Check the project above the message box, local file availability and CLI access to the folder. |
| Models keep using the wrong terminology | Check project memory and Settings → Rules & instructions, then verify the terminology in the context preview. |

</details>

Still stuck? [Open an issue](https://github.com/jiatongsui10-dev/cgo-releases/issues) with your CGO and Windows versions, engine, steps to reproduce and a redacted error message. Remove account details, private paths and unpublished research before posting.
