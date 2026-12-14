# oralita_md

My personal Obsidian vault. Not the technical brain (that lives in [swe-knowledge](https://github.com/oat431/swe-knowledge) and [general-knowledge](https://github.com/oat431/general-knowledge)), just my actual life written down: fitness, my home lab, musicals, paper rabbit holes at midnight, wishes for friends' gacha pulls. It syncs between my laptop and tablet, and it's public mostly so I can't get lazy with it.

## Pre-flight: set up `~/knowledge_base`

This repo is part of a series that lives side by side in one folder, `knowledge_base` in your home folder. Notes and agent skills point at each other with paths like `~/knowledge_base/swe-knowledge/…`, so the folder name and the repo names matter.

1. **Create the folder** if you don't have it yet (once per machine):

   ```powershell
   New-Item -ItemType Directory -Force ~\knowledge_base
   ```

   On Linux or macOS: `mkdir -p ~/knowledge_base`
2. **Clone into it.** Keep the default folder names. Clone this repo, plus any others from the series you want:

   ```bash
   cd ~/knowledge_base
   git clone https://github.com/oat431/oralita_md.git
   ```

3. **Open it in Obsidian** as a vault from `~/knowledge_base/oralita_md`.

| Repo | What it holds |
|---|---|
| [swe-knowledge](https://github.com/oat431/swe-knowledge) | Software engineering: SWEBOK v4, six Bodies of Knowledge, ship-day checklists |
| [cs-knowledge](https://github.com/oat431/cs-knowledge) | Computer science body of knowledge |
| [ai-knowledge](https://github.com/oat431/ai-knowledge) | AI engineering |
| [general-knowledge](https://github.com/oat431/general-knowledge) | Thai curriculum ป.1–ม.6, humanities, book notes |
| [occupation-knowledge](https://github.com/oat431/occupation-knowledge) | Occupations by lineage of work, including the software engineer career paths |
| [document_template](https://github.com/oat431/document_template) | Document templates for spec-driven development |
| [hermes_config_backup](https://github.com/oat431/hermes_config_backup) | Hermes agent souls, skills and the setup runbook |
| [oralita_md](https://github.com/oat431/oralita_md) ← this repo | Personal notebook: fitness, home lab, papers, musicals |

`~` is your home folder: `C:\Users\<you>` on Windows, `/home/<you>` on Linux, `/Users/<you>` on macOS. Don't rename the cloned folders: links between repos rely on the names.

## What's in here

- **[fitness/](https://github.com/oat431/oralita_md/tree/main/fitness)**: training programs and gym knowledge (protein meal templates, warmup protocols, what to do when the gym is packed), plus the boring-but-useful stuff like blood panel baselines and monthly measurements.
- **[home-lab/](https://github.com/oat431/oralita_md/tree/main/home-lab)**: my server rabbit hole. Installation guides, deployments, database and microservice components, and Obsidian LiveSync so this vault itself stays in step across devices.
- **[daily-paper/](https://github.com/oat431/oralita_md/tree/main/daily-paper)**: paper reading notes. Mostly AI and CS: Bitcoin, DeepSeek, MiMo, Qwen, spec-driven development, whatever made me stop scrolling.
- **[book/](https://github.com/oat431/oralita_md/tree/main/book)**: book summary vaults, one folder per series. First up: the Divergent series, story-arc notes for all five works plus character deep dives. Spoilers are the whole point.
- **[personal/](https://github.com/oat431/oralita_md/tree/main/personal)**: the grab bag. AI landscape notes for 2026, my brand and visual identity, meta-learning, and musicals (Hamilton, Epic, Les Mis, La La Land, Anastasia, and counting).
- **[audio/](https://github.com/oat431/oralita_md/tree/main/audio)**: headphone nerdery. IEM listening setup, EQ experiments, gear verdicts.
- **[wishes/](https://github.com/oat431/oralita_md/tree/main/wishes)**: a library of short wish snippets, from luck to new beginnings. It started as a Viking Rune Wish that accidentally pulled a friend's rare gacha item, and now it's a whole system. See the [overview](https://github.com/oat431/oralita_md/blob/main/wishes/00_overview.md) for the origin story.
- **[writing/](https://github.com/oat431/oralita_md/tree/main/writing)**: writing craft knowledge and prompts. The practice folders stay on my machines only.
- **[templates/](https://github.com/oat431/oralita_md/tree/main/templates)**: fill-in masters for writing, fitness, research, finance, brand, and online cards.
- **media-art/**: photos and visual experiments. Still an empty shelf (git ignores empty folders), photos will land here eventually.

## What's not in here

Some folders are gitignored on purpose: writing practice, drafts, and a couple of personal notes. Public repo, private life. Anything with real PII never leaves my machines.

## How it runs

- **[CLAUDE.md](https://github.com/oat431/oralita_md/blob/main/CLAUDE.md)** is the operating charter for AI agents working in this vault. Yes, I gave my AI partner house rules. It works better that way.
- Plain Obsidian conventions: wikilinks, YAML frontmatter, numbered notes, one overview note per folder where it matters.
- Everything here is public domain under [The Unlicense](https://github.com/oat431/oralita_md/blob/main/LICENSE). Take what's useful.
