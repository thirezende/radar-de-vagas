# Radar de Vagas

A personal job-search engine. Every morning it collects marketing leadership openings, reads each one, scores how well it fits my career, and lets me download a cover letter and CV tailored to that specific job in under a minute. Then it helps me reach the recruiters behind those jobs, with a note written for each person.

**Quer usar?** A versão aberta, em português, está em [radar-de-carreira](radar-de-carreira/LEIA-ME.md): uma skill que qualquer pessoa pode instalar. MIT license.

I built it because job boards optimize for volume, not fit. I wanted fewer, better applications, each one written for the job in front of me, and none that claims something I can't back up in an interview.

## How it works

1. **Collect.** A scheduled AI run reads my job-alert emails (LinkedIn, Indeed, Gupy, Sólides), searches career pages and job boards, and confirms which applications I already sent.
2. **Read before scoring.** No job gets a score until its full description has been read. If it can't be found anywhere, the job is flagged as unread and capped at 70.
3. **Score from 0 to 100** on six criteria I defined (see [criteria.md](criteria.md)): function, seniority, location, requirements, sector and freshness.
4. **Flag the central gap.** If a job is built around something I can't prove with delivered work, it stays in the queue with the gap, the risk and how well the rest fits. I decide whether to discard it.
5. **Show it in a portal** where I sort, discard (the reasons feed the next day's search) and track each application from "applied" to "offer".
6. **Generate the kit on click.** One button sends the job description and my verified career facts to Claude, which writes the cover letter and adjusts the CV to the job's keywords. The page then builds a text-based, single-column PDF that ATS systems can read ([kit-pdf.js](kit-pdf.js)).
7. **Reach the people behind the job.** I look up the recruiters at each target company; it checks them against my official LinkedIn data export and writes a connection note and a follow-up message for each person. I send them myself and track every contact in the portal (see [outreach.md](outreach.md)).

## Rules the AI has to follow

- Only facts from my verified career base go into a letter or CV. No invented numbers, tools, clients or titles.
- Job keywords are used only where they are true for me.
- Letters open with "Bom dia," or "Dear hiring team," and follow my tone of voice ([tom-de-voz-ia](https://github.com/thirezende/tom-de-voz-ia)).
- Titles, companies and dates come straight from the career base, never from the model.
- It never applies, sends invitations, messages recruiters or types passwords on my behalf.

## What is in this repository

| File | What it is |
|---|---|
| `criteria.md` | Scoring criteria, salary flags and the central-gap rule |
| `kit-prompt.md` | The instructions the model receives to write each kit |
| `kit-pdf.js` | Dependency-free PDF generator (real text, Helvetica, A4, letter fitted to page 1) |
| `outreach.md` | How recruiter outreach works and the rules it follows |

My personal data, my career base and the people I contact are not published here.

## Built with

Claude (Anthropic) for the scheduled runs, the scoring and the writing; a Claude artifact for the portal and its database; Gmail and Google Drive connectors. I defined the problem, the criteria, the rules and the voice; Claude wrote most of the code.
