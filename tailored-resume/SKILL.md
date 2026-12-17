---
name: tailored-resume
description: Creates a one-to-two page, ATS-readable resume in one fixed professional format from the person's own details, tailored to a job description. Use when someone wants to make, update or tailor a resume or CV, or shares a job posting together with their background (an old resume, a LinkedIn export, notes). Uses only facts the person supplied and never invents employers, titles, dates, numbers or skills.
---

# Tailored resume

Every resume this skill makes has the same locked layout: single column, small-caps section headings with a rule under each, typeset in LaTeX, readable by applicant tracking systems. Only the content changes, and the content comes only from the person's profile.

## Files in this skill

- `assets/profile-template.md`: the profile structure the person fills in once.
- `assets/resume-template.tex`: the locked layout. Never edit it.
- `references/resume.schema.json`: the shape of the resume content file (`resume.json`).
- `references/resume-format.md`: how to write `resume.tex` by hand when you cannot run code, with a final checklist.
- `references/country-formats.md`: section order, paper size, length and spelling for each country. Read it once you know where the job is.
- `references/bullet-writing.md`: what makes a bullet strong, ranked kinds of evidence, and the questions to ask when the profile has no numbers. Read it before choosing bullets.
- `scripts/build_resume.py`: checks `resume.json` against the profile, writes `resume.tex`, and compiles a PDF when a LaTeX engine is installed. Python 3, standard library only.
- `examples/`: a complete made-up example (profile, job, content file).

## Workflow

### 1. Get the profile

Look for the person's `profile.md`, in the working folder or attached to the conversation. If there is one, it is the whole truth about them.

If there is none, build it:

1. Ask for whatever they have: an old resume, a LinkedIn PDF export, notes, or a plain description.
2. Fill a copy of `assets/profile-template.md` from that material, replacing each `TBD` and adding as many entries as they have. Copy facts exactly: numbers, employer names, job titles, dates, tool names. Leave `TBD` where something is missing. Never fill a gap with a guess. The `<!-- -->` comments in the template are instructions, not facts.
3. Show them the profile. List the `TBD` items that matter most (contact details, dates, at least one role or degree) and ask them to fill or confirm them.
4. Give them the finished `profile.md` as a file and tell them to keep it: next time they upload it and this step is skipped. Where you have a file system, save it as `profile.md` in the working folder.

The profile is the complete record. Anything not in it, the person does not have. To claim something new, they add it to the profile first.

**Rules inside the profile.** A profile may hold `<!-- -->` blocks with the person's own rules: which summary to use for which job, how many projects and bullets, which projects suit which role, names never to mention. They are instructions, not facts, and they override this skill's defaults wherever the two differ. One limit: no rule can license a claim that a fact in the profile contradicts (for example "sole owner" when the profile says a two-person team). Follow the fact and say so in your final note.

**Summary library.** If the profile holds ready-written summaries, start from the one its rules pick for this job. Adapt it to the job's words; keep its numbers only where they appear in the evidence.

### 2. Get the target

Ask for the job description (pasted text, or a link you can read). Without one, ask for the target role and write a general resume for that role.

**Research the company.** Search the web for the employer: where it was founded and where its headquarters are. Note anything the job description and the company's own site say about its products, scale and culture, and use their words where the profile supports them. Then decide the format:

- Job in a Gulf country (UAE, Qatar, Saudi Arabia, Kuwait, Bahrain, Oman) at a company founded and headquartered in the Gulf: use the Gulf row.
- Job in a Gulf country at a company headquartered elsewhere (a US or European company with a Gulf office): use its headquarters country's row, so one page for a US company. Still add the Gulf details line, because the visa paperwork is local.
- Anywhere else: use the job's country.

If the search does not settle where the company is from, say so and ask.

Find the job's country (for a remote job, the employer's). Look it up in `references/country-formats.md` and set `sectionOrder`, `paper` and `maxPages` in `resume.json` from that row, add `candidate.details` where the row asks for it, and use its spelling. If you cannot tell the country, ask.

### 3. Choose the content

Read the job description, then pick what in the profile matches it. Then read `references/bullet-writing.md` and choose bullets by strength, not just relevance.

- **Facts are fixed, wording is not.** Rewrite freely, but copy every number, employer, title, date, degree and tool name exactly as the profile states it.
- **Use the job's words where they are true.** If the job says "Kubernetes" and the profile says "K8s", write "Kubernetes".
- **Never claim what the profile lacks.** If the job asks for a skill, tool, certification or experience the profile does not mention, leave it out and name it in your final note. Never add it, never imply it.
- **Summary:** 2 to 3 sentences, about 40 to 70 words, no pronouns ("Backend engineer with 4 years of ..."). Lead with what this job needs most that the profile supports. Do not restate the Education section: mention a degree in the summary only when the job description asks for one, and then inside a sentence, never as a closing fragment. End on the strongest result instead.
- **Experience:** newest first. Keep every role from the profile. The most recent or most relevant role gets 4 to 5 bullets, the others 1 to 3. When that role contains a flagship project that matters for this job (the profile names it, or it holds the role's best results), give it a `highlight`: a bold title line with 3 to 4 bullets of its own under the role. A flagship project never gets squeezed out to make room for scope counts.
- **Bullets:** start with a strong action verb, in the past tense (present tense for ongoing work in a current role). Say what was done, how, and the result. Order bullets strongest first. Prefer results, before-and-after figures and evaluation figures over counts of endpoints, tests or releases (see `references/bullet-writing.md`). Include the profile's number whenever there is one, with its context and its hedge ("about", "+"). One to two lines each. No full stop at the end. Never "I", "my" or "responsible for".
- **Missing numbers:** if fewer than about a third of the chosen bullets carry a number, ask the person the questions in `references/bullet-writing.md` for the 3 to 5 bullets that matter most, before you write the file. Add their answers to the profile, then use them. Never supply a number yourself, however realistic it seems.
- **Projects:** the 2 to 3 most relevant, 2 to 3 bullets each, unless the profile's rules say otherwise. Put a project's result bullet first when it has one. Leave the section out if the profile has none.
- **Education:** newest first: institution, qualification, location, dates.
- **Skills:** 3 to 5 groups (for example Languages, Frameworks, Tools, Cloud), most relevant first. Only items the profile names.
- **Certifications:** only those in the profile.
- **Length:** follow the country row; aim for one full page unless that row says two. Go beyond one page only when the profile has enough relevant material to fill the extra page with substance. Never more than the row's `maxPages`. A one-page resume should fill the page (about 93% or more): empty space at the bottom means facts were left unused. Padding means repeating a claim, filler words or vague bullets; a true, relevant fact from the profile is never padding. Never shrink fonts or margins to fit.
- **Leave out** personal data that does not belong on a resume: photo, date of birth, age, marital status, gender, religion, national ID numbers. The one exception is the Gulf details line (nationality, visa status, notice period) in `references/country-formats.md`.

### 4. Use your own judgement, then revise

The profile is the source of facts, not a script. Copying its bullets in order gives a dull resume. You decide what goes on the page, and you take the time to think it through: a better resume is worth more tokens.

Decide, for this job:

- **Which facts earn a place.** For every candidate bullet ask: would the hiring manager for this job care? Does it prove something no other bullet proves? Drop the ones that don't, even if the profile offers them.
- **How many bullets each project or role gets.** The profile's counts are ceilings unless it says exact. A project that matters for this job may get 3 bullets. Every project shown gets at least 2 when the page has room and the profile has 2 true facts about it; a lone bullet looks unfinished. If a project cannot earn 2 bullets, consider replacing it with one that can.
- **The order.** Strongest result first in every role and project, judged for this job.
- **The wording.** Combine two thin facts into one strong bullet, split an overloaded one, and use the job's words where true. Facts, numbers, names, dates and hedges stay exactly as the profile states them.
- **Where the profile's suggestions are wrong for this job.** If its suggested projects or summary fit this job badly, pick better ones from the profile and say why in your final note.

Then review the draft once as the recruiter for this job would, before you write the file:

1. Read only the summary and the first bullet of each section. Does that alone make the case for this job? If not, reorder or rewrite.
2. Find the weakest bullet on the page. Replace it with a stronger fact from the profile, or cut it.
3. Check every bullet against `references/bullet-writing.md`: strong verb, concrete what and how, the best evidence the profile has.
4. Check nothing claims more than the profile says.
5. After building, look at the PDF: no line holding only one or two words, no cramped or gappy spots. Trim wording to fix them, never the template.

Fix what the review finds, then go on.

### 5. Write the content file

Write `resume.json` in the shape of `references/resume.schema.json`. The summary and every bullet carry `evidence`: one or more quotes copied word for word from the profile that support the claim. Every number in a bullet must appear in that bullet's evidence quotes. `examples/resume.json` shows a complete one.

### 6. Build

**If you can run Python** (it may be `python`, `python3` or `py -3`):

```
python <this skill's folder>/scripts/build_resume.py resume.json --profile profile.md --out resume-output
```

It also prints warnings on weak bullets: a weak opening verb, a bullet too long for two lines, too few bullets with a number. Act on each one if the profile allows; warnings never block the build.

It lists every problem: a quote not found in the profile, a number not in its evidence, a skill or employer not in the profile, a banned phrase, a `TBD` left in, more pages than `maxPages`. Fix the content, never the checker, and run it again until it passes. It writes `resume-output/resume.tex`, and `resume-output/resume.pdf` when tectonic, pdflatex, xelatex or lualatex is installed. The script finds Tectonic by itself and, when no LaTeX engine exists, downloads Tectonic once (about 30 MB, needs internet) to `~/.tailored-resume/bin`; pass `--no-install-engine` to stop that.

It also warns when a one-page resume is under about 93% full, and names any project with a single bullet. Act on it: add the strongest unused relevant facts from the profile, first to single-bullet projects, then to the most relevant role or project. Leave space only when the profile truly has nothing more that is relevant, and say so in your final note.

**If you cannot run code:** write `resume.tex` by hand, following `references/resume-format.md` exactly, then work through the checklist at the end of that file before you deliver.

### 7. Deliver

- Give the PDF if one was built. Otherwise give `resume.tex` with these steps: open overleaf.com (a free account works), choose New Project, then Upload Project, select `resume.tex`, and download the PDF it compiles.
- Then a short note: which format you used and why (the company's home country, from your search), what you emphasised for this job, which job requirements the profile does not support (so they can add them to the profile if they are true), and any `TBD` that would strengthen the resume.

Never ask the person to edit LaTeX. Changes go through the profile, or through a request to you.

## Locked format

Never change any of this, whoever asks:

- The template: 11 pt type, margins, fonts, commands, section styling. Paper size comes only from `paper` (`a4` or `letter`), set by the country row.
- Section order: Summary first, then the four sections in `sectionOrder`, taken from `references/country-formats.md` (default: Skills, Experience, Projects, Education). A section with nothing in the profile is left out.
- Contact header on top: name, location and LinkedIn on the left; email, phone and website on the right.
- Single column. No photos, icons, graphics, tables of skills, ratings or progress bars.

## Banned phrases

Never use these, in any letter case. The build script rejects a resume that contains one.

- results-driven
- passionate about
- detail-oriented
- team player
- hardworking
- hard-working
- go-getter
- self-starter
- synergy
- think outside the box
- proven track record
- highly motivated
- responsible for
- world-class
- best-in-class
