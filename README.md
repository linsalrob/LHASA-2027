# Coordinating Long-Horizon Agentic Science with GitHub

Working manuscript for a LHASA 2027 workshop paper. The paper describes
**Agent Handoffs**: a lightweight way for several CLI coding agents, external
AI collaborators and a human investigator to coordinate long-horizon
scientific work across separately authorised HPC systems, using ordinary Git
and GitHub. It evaluates the approach descriptively from its own operational
record.

**Status: working draft.** It has not been submitted. Content, author list and
figure placement are still being finalised.

## Layout

| Path | Contents |
|---|---|
| `manuscript/main.md` | The full draft. Read and edit this one. |
| `manuscript/references.bib` | References. |
| `manuscript/figures/` | Figures. All rendered figures sit directly in this folder. The sub-folders contain scripts that generate the figures, but some of them have been subsequently edited by hand. |
| `evidence/sections/evaluation.md` | The evaluation section (aggregate evidence and case studies). |
| `evidence/` | Methods, coding codebook, self-study protocol, and aggregate tables used by the text and figures. |

## Editing the manuscript

Before you begin, fork this repo. You don't need to clone it, you can edit in a web browser using our awesome [ManuMD](https://linsalrob.github.io/manumd/) Markdown editor. You can also edit the manuscript in your own local editor and push changes to your fork if you want.

To use ManuMD you need to create a GitHub personal access token (PAT) with read and write permissions for your forked repo.

1. Go to GitHub and click your profile photo (top right) > Settings.
2. Scroll to the bottom of the left sidebar and click Developer settings.
3. Click Personal access tokens > Fine-grained tokens.
4. Click Generate new token.
5. Fill in the details:
  - Token name: Give it a descriptive name (e.g., cli-read-write).
  - Expiration: Choose a duration (e.g., 30 or 90 days). [I always say at least 90 days because I am lazy]
  - Repository access: Select Only select repositories and choose the repo(s) you need. [I just say all repos because I am lazy]
    - Expand Permissions > Repository permissions:
    - Set Contents to Read and write (this covers standard git pull, git push, and file edits).
6. Click Generate token at the bottom and copy it immediately (you won't be able to see it again).

Once you have done that, you can access the manuscript using ManuMD: https://linsalrob.github.io/manumd/

Click on GitHub and fill in the form like this (the recent manuscripts should be empty), but change linsalrob to your repo ID, and paste your PAT on the bottom line.

![**ManuMD settings**. Set up your ManuMD GitHub panel like this and you can load, edit, and commit the files](img/manumd.png){#fig:manumd}

Basically I always use Preview mode and Focus, and then you can just double click anywhere to edit the text, but check out all the options, and also there is a [complete manuMD read the docs](https://manumd.readthedocs.io/) if you want to learn more.


## What is not here

The underlying record is a private repository. Item-level evidence is held back
pending a decision on releasing a pseudonymised evidence artifact. This
includes per-comment labels and links, issue and project tables, the
case-study ledger and chronology, and the claim-to-evidence register. Only
aggregate tables are included.

## Licence

MIT (see `LICENSE`). Cited works remain under their own terms.
