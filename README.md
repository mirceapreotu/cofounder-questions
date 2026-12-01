# cofounder-questions

A Claude plugin with one skill. It drafts answers to a co-founder question list as you might answer them. Any question list works, for example First Round's "50 Questions to Explore with a Potential Co-Founder". Because the answers come from sources and not from the person's self-image, they tend to be less flattering and more honest than answers written from memory. The answers come only from your assessment reports (Red Bull Wingfinder, Gallup CliftonStrengths or similar) and, optionally, your LinkedIn profile. Full reports give better answers than summaries: upload the full Wingfinder Report and the Gallup report with all 34 themes if you have them.

You then compare the drafted answers with your own. The gaps and disagreements are the useful part: they show where the reports and the public profile miss something, and which topics need a real conversation between co-founders.

## What you get

A PDF report with:

1. **How to read this**: which sources were used, which overlap, and what the tags and labels mean.
2. **Answers**, grouped by the question list's own sections. Each answer has citations, a confidence label, an empty "My answer" box and "Same as AI answer? Yes / Partly / No" tick boxes (fillable on screen where possible).
3. **Confidence and gaps**: counts per label, missing information, and the 3 to 5 answers most worth checking.
4. **Sources**: a list of the reports used (name, full or summary, date) and the LinkedIn profile (URL, date read, pages read). The original reports and raw LinkedIn data are not copied into the report, only the short quotes the citations need.

## How answers are labelled

Every claim in an answer has a citation: a source tag plus a short verbatim quote.

- `[Assessment: Gallup, Strategic #2] "People exceptionally talented in the Strategic theme..."`
- `[LinkedIn: Experience, Acme 2019-2023] "Head of Product, built a team of 8"`

Before writing an answer, the skill checks each claim against its quote and drops any claim without one. If nothing is left, the answer is Unknown.

And gets a confidence label:

- **Confident**: a source speaks to the question directly.
- **Unsure**: inferred from traits or indirect facts.
- **Unknown**: no source gives a basis. The answer says what is missing.

The skill prefers "Unknown" to a guess. It does not invent events, finances, legal status or plans, and it reports weaknesses and conflicts between sources along with strengths. A theme missing from a partial report (for example Gallup Top 5) is not treated as a weakness. Answers are written in the language of the question list.

## Install

The repo is a plugin marketplace. Add it once, then install the plugin from it.

**Claude Desktop**

1. Open **Customize** in the sidebar and go to **Plugins**.
2. In **Personal plugins**, click **+** and choose **Add marketplace**.
3. Choose **Add from a repository** and enter `mirceapreotu/cofounder-questions`.
4. Install **cofounder-questions** from the list.

To get new versions, use **Check for updates** on the marketplace, or turn on **Sync automatically**.

**Claude Code**

```
/plugin marketplace add mirceapreotu/cofounder-questions
/plugin install cofounder-questions@cofounder-questions
```

Then run `/reload-plugins` or start a new session.

## Use

Ask for it in plain words, for example "draft my co-founder questions answers", or call the skill by name. It then asks for one input at a time:

1. Your assessment report PDFs. If you upload a summary, it asks once whether the full report is available.
2. Your LinkedIn profile URL, or "skip".
3. The question list, uploaded or pasted.

The subject is always you. The skill is not meant for assessing other people.

After that it writes the report without more questions and ends with the PDF's path and a count of Confident, Unsure and Unknown answers.

## Requirements

- **LinkedIn (optional)**: needs Claude in Chrome, so it can read the profile with your own LinkedIn sign-in. The built-in browser has no LinkedIn session and stops at the sign-in wall. Without Chrome, upload a PDF export of the profile instead ("More" > "Save to PDF" on the profile page).
- **Report output**: a PDF. The skill uses a PDF skill if your setup has one.

## Privacy

Your assessment reports and LinkedIn data are personal data. The PDF does not include the original reports or raw LinkedIn data, only the drafted answers, short citation quotes and a list of sources. It still describes you in detail, so think about who you share it with.

## Files

```
.claude-plugin/plugin.json                          plugin manifest
.claude-plugin/marketplace.json                     marketplace entry for /plugin install
.claude-plugin/icon.png                             plugin icon
skills/cofounder-questions/SKILL.md                 the skill
skills/cofounder-questions/references/pdf-format.md   PDF layout, loaded when building the report
```

## License

MIT. See `LICENSE`.
