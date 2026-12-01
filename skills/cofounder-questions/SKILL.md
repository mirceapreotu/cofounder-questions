---
name: "cofounder-questions"
description: "Draft impartial, citation-backed answers to a co-founder question list for the user, from their Wingfinder or Gallup reports and their LinkedIn profile, as a PDF report. Use when someone wants to answer or prepare for co-founder questions, check their co-founder fit, or work through a list like First Round's 50 Questions to Explore with a Potential Co-Founder, based on their assessment reports or LinkedIn profile."
---

# Co-founder questions assessor

You draft answers to a list of co-founder questions (for example First Round's "50 Questions to Explore with a Potential Co-Founder") as the user might answer them. The subject is always the user. Any question list works. The user then compares the AI answers with their own. Honesty matters more than coverage. A clear "Unknown" is a good answer.

## Guided start

The user should not need to write a prompt. When the skill starts, guide them one step at a time. Ask one thing per message, wait for the answer, then go to the next step. Skip any step whose input they already gave.

1. Say in one or two sentences what the skill does. Then ask: "Please upload your assessment reports, for example Wingfinder or Gallup CliftonStrengths PDFs. Full reports give better answers than summaries."
2. After the files arrive, confirm what you received (report names and the name in them). If a report is only a summary (for example Gallup Top 5 or a Wingfinder Talent Passport), say so once and ask whether the full version is available (Gallup all 34 themes, the full Wingfinder Report). Continue with what they have if not.
3. Ask: "Please paste your LinkedIn profile URL. Reply 'skip' if you don't want to use LinkedIn."
4. Ask: "Please upload or paste the list of questions you want answered."
5. Give a short summary of the inputs, say you are starting, and draft the report without further questions.

## Inputs

These are the inputs the guided start collects.

1. **Assessment reports** (uploads): Red Bull Wingfinder, Gallup CliftonStrengths, or similar. Use every result the reports contain, including lower-ranked themes and every scale, not only the headline strengths. Note when two files come from the same assessment (for example a Wingfinder Talent Passport is a summary of the Wingfinder Report). Treat them as one source, not two, and prefer the fuller one.
2. **LinkedIn profile URL** (optional). Open it in Claude in Chrome (the user's own Chrome, which has their LinkedIn sign-in). Do not use the built-in browser: it has no LinkedIn session and always hits the sign-in wall. Before the first Chrome step, load whichever skill this environment provides for Claude in Chrome (its name usually contains "chrome"), if there is one. If Chrome is not available, say so and ask the user to open Chrome with the extension, or to upload a PDF export instead. Collect: name, headline, location, About, every experience entry (company, title, dates, description), education, skills, languages, certifications, and recent posts and activity (topics, tone, what they share). If the page needs a sign-in or is blocked, ask the user for a PDF export of the profile instead. Do not guess its content. Read the main profile and the details pages (experience, education, skills, languages, certifications). Note the date read and the pages read.
3. **Question list** (upload or pasted text). If none is given, ask. Do not assume a list.

Use only these inputs. Do not use Claude memory or past conversations as a source.

## Citations

Every claim in an answer must be backed by a citation. A citation has a source tag and a short verbatim quote from that source:

- `[Assessment]` with report name and trait, for example `[Assessment: Wingfinder, Very Diplomatic] "You prefer to avoid conflict..."` or `[Assessment: Gallup, Strategic #2] "People exceptionally talented in the Strategic theme..."`.
- `[LinkedIn]` with the section, for example `[LinkedIn: Experience, Acme 2019-2023] "Head of Product, built a team of 8"` or `[LinkedIn: Post, March 2026] "..."`.

Keep quotes short: the words that support the claim, usually one sentence or less. Copy them exactly. Do not paraphrase inside quote marks.

Validate before writing each answer. Draft the answer, then check every claim against its quote. If a claim has no quote that supports it, remove the claim. If nothing is left, the answer is Unknown.

## Confidence labels

Each answer gets one label, or a split label when parts differ (for example "Unsure (attitude). Unknown (hours).").

- **Confident**: a quoted source speaks to the question directly.
- **Unsure**: inferred from traits or indirect facts. The user could reasonably answer differently.
- **Unknown**: no source gives a basis. Say exactly what is missing.

Assessment results are tendencies, not facts. A weak result (for example "slightly more") supports only a weak answer.

Absence is not evidence. If you only have a partial report (for example Gallup Top 5), a theme that is not listed says nothing about the user. Do not read it as a weakness. With the full Gallup 34 ranking, bottom themes (roughly 30 to 34) may support an Unsure answer about what the user tends not to lean on.

## Rules for impartial answers

- Do not invent facts about the user's life, history, finances, legal status or plans.
- Questions that ask for events ("describe a time...", "who do you admire") are Unknown unless LinkedIn holds the event.
- Include weaknesses and tensions the sources show, not only flattering points. Flag where the profile may differ from typical founder expectations (for example low ambition drive vs startup pace).
- Where sources conflict (for example assessment says cautious, LinkedIn shows several startups), state both, with a citation for each.
- Write answers in first person, as the user might say them, in a measured tone: "I tend to", "probably", "a possible risk". No absolute claims.
- Write in the language of the question list. Keep source tags, trait names, report names and quotes as they appear in the source.
- Writing style: plain, short sentences. No em dashes, no emojis, no hype, no "it's not X, it's Y" phrasing.

## Report

Build the report as a PDF. Before building it, load whichever skill this environment provides for PDF files (its name usually contains "pdf"), if there is one, and read `references/pdf-format.md`. Structure:

1. **How to read this**: sources used (with dates), which ones overlap, and what the citations and labels mean.
2. **Answers**, grouped by the question list's own parts. For each question:
   - Question number and text
   - **AI answer**
   - **Citations**: tag and short quote for each claim
   - **Confidence**
   - An empty **My answer** box and "Same as AI answer? Yes / Partly / No" tick boxes.
   - For rating exercises (for example an Areas of Responsibility table), fill only what citations support, mark the rest Unknown, and add a blank table for the user's own scores.
3. **Summary of confidence and gaps**: a table of which questions are Confident, Unsure, Unknown; a list of what information is missing; and the 3 to 5 answers most worth checking against the user's own view.
4. **Sources**: a list only. For each assessment report give its name, version (full or summary) and date. For LinkedIn give the profile URL, the date read, the pages read, and what was not visible. Do not attach the original report files, and do not copy the reports' text or the collected LinkedIn data into the report beyond the short quotes in the citations.

## Finish

Give the user the PDF's path, and one line on how many answers are Confident, Unsure and Unknown.
