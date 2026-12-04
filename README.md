# talk-enhancer

Talk at the EnhanceR Symposium 2026: "Teaching Git, GitHub, and coding agents to researchers who do not come from IT". Lars Schöbitz, Global Health Engineering, ETH Zurich.

## Status

Accepted on 28 October 2026 for the Show-and-Tell session: 20 minutes of talk and 5 minutes of questions, held once or repeated in two sessions depending on the final programme. The proposal was sent on 18 August 2026.

## Event

EnhanceR Symposium 2026, "AI in Scientific Coding Workflows". Monday 30 November 2026, Paul Scherrer Institute, Villigen, Auditorium WHGA/001. Website: <https://symposium.enhancer.ch/>.

## Slides

- **Slides on Zenodo:** <https://doi.org/10.5281/zenodo.24844567>, the deck as presented on 30 November 2026, as a PDF and as a self-contained HTML file.
- **Slides in the browser:** <https://ghe-open.ch/slides/enhancer-2026.html>

## Abstract

Global Health Engineering (GHE) is an interdisciplinary research group of 15 people at ETH Zurich. We work with partners in resource-constrained countries, and most of us come from disciplines with little computing tradition. Digital skills in our sector are low, and it shows in the output. Little data is published following FAIR sharing principles, and almost no work is computationally reproducible. GHE responded by hiring an Open Science Specialist who comes from research in the sector rather than from IT. I am that specialist, and I am not a research IT expert.

The talk makes that missing expertise its starting point. Experts carry mental models they no longer notice, e.g., an expert treats reading an error message as a normal step, while a novice reads it as proof they did something wrong. Material built on expert mental models fails novices, who often stay quiet because they fear being judged for how they use technology. I will show how we design against that fear in our two-part workshop series, Agents for Scientists. The foundation workshop, Git & GitHub for Scientists, teaches seven Git commands, the branch-and-PR cycle, and GitHub Issues and Project boards through participatory live coding, and spends explicit time on the aspects where beginners give up: authentication, merge conflicts, and committing on the wrong branch. The follow-up workshop, Agentic Coding for Collaboration and Scientific Work, teaches risk assessment, the handling of personal and sensitive data, and working with Claude Code as a versioned, reviewable collaborator. The foundation workshop materials are published as Open Educational Resources and will continue to evolve with each iteration.

For years we battled to establish our coding, data, and writing workflows on Git version control, and the struggle was rooted in our non-IT backgrounds. AI tools, and coding agents in particular, have lowered that barrier, and we are using the gain to invest further in rigorous, transparent, and reproducible research. We teach Git first because version control makes agent use traceable and disclosable, and that record is what lets a novice work with an agent confidently. I will close with what our non-restrictive approach to agent access has changed in the group, and with the blind spots I would ask this expert audience to check for in their own teaching material.

## Files

- `proposal.qmd`: the submitted proposal (event, focus area fit, abstract), rendered to `proposal.docx` for sending.
- `outline.md`: the outline of the talk, with my own words per section and the slide plan. The deck is built from it.
- `slides/deck.qmd`: the slides (built from the outline on 23 November 2026, with placeholders), a Quarto revealjs deck. The three charts are drawn in the deck from the files in `data/`.
- `data/commits_by_person.csv`: commits by group member, by rank and without names, taken from the data file of the RDC 2026 talk with the same script. Students are left out, so the file has 17 rows.
- `data/feedback_items.csv` and `data/survey_counts.csv`: feedback and survey counts of the Git for Scientists workshop at the Research Data Conference 2026, copied from the learnings repository of Git for Scientists with `R/get-learnings-data.R`.
- `slides/img/`: photos of post-it notes from the feedback round of that workshop. The drawings in the deck are built by `slides/img/make_drawings.js` (needs the npm package roughjs).
- `slides/references.bib`: the references cited in the deck.
- `AI-USE.md`: the declaration of AI use for this talk.
- `zenodo/`: the metadata of the Zenodo record and the script that created it.
