# Solution Alternatives Partner SA02f

Last updated: 2026-12-31

A web page that helps users set the boundaries of a problem, in any field, choose which criteria matter most, and write a brief for any AI assistant. The assistant then helps them compare at least five solutions and narrow them step by step. No AI runs on the page, and nothing a user types is sent anywhere.

- `index.html`: the whole page. Edit "COURSE SETTINGS" near the top of its script for each course: instructor contact, AI policy, course files, and which AI tools each organization has cleared.
- `use-cases.html`: what has been tried, what worked and what did not, and other likely uses. It is plain HTML with no script. Update it, and the version in its footer, after each new test.
- `.nojekyll`: tells GitHub to serve the files as they are.

Direct links open the page already set for one audience: add `#student`, `#nonprofit` or `#drexel-senior-design` to its address. Add others under `links` in COURSE SETTINGS.

Engineering criteria are in `CRIT` (from Knowledge Reference v02). Every other field takes ten from `LIB`, listed or reworded in `SETS`. Users can mark any of the ten n/a, which leaves it out, and add up to five of their own. Word every criterion so that more is better. `FIELDS` holds the disciplines, products and examples for each field. The number of decisions shown to users comes from `cost()`. If you change the stages in `brief()`, change `cost()` to match.

New in SA02: a stage that checks each solution against what could go wrong, before ranking. It uses the list in a needs specification, or asks users for the three worst problems first. `SPECREAD` says what is carried over from a needs specification, and `TEST` holds the test checklist.

**SA02f (2026-12-31)**: the guide link on the first screen has a book symbol and larger type.

**SA02e (2026-12-31)**: links, on the first screen and in the footer, to the guide to the AI Partners, a website drawn from a Gemini Notebook. They go through a short page on AI Partners Home.

**SA02d (2026-12-29)**: the feedback request in the AI chat has a link to click, with the plain address under it in case the link opens a search page.

**SA02c (2026-12-29)**: the feedback request in the AI chat now stands apart at the end of the final reply, with a heading and bold text.

**SA02b (2026-12-29)**: feedback links in the footer and the last step, a line in the brief so that the AI chat shows the link with the final result, and an email address for problems. The links open short pages on AI Partners Home, which lead to one Google Form.

To update the version, change `VERSION` at the top of the script in `index.html`. The page, the brief and the saved files all show it. Change the title and date in this file too.

To publish: put these files at the top of a public repository, then choose Settings, Pages, Deploy from a branch, main, / (root).
