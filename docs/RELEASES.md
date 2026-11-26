# Release process

How versions of the Retirement Income Prompt Generator are numbered and released.

## Version numbers

Versions are written `vX.Y.Z` and shown at the bottom of every page.

| Part | Name | Increment when | Example |
|---|---|---|---|
| X | Major | A major release: a redesign, a new journey, or a change that alters how people use the tool | `v0.4.2` → `v1.0.0` |
| Y | Functionality | New or changed functionality that is not a major release | `v0.1.3` → `v0.2.0` |
| Z | Bug fix | Bug fixes only, with no new functionality | `v0.1.0` → `v0.1.1` |

When a part is incremented, every part to its right resets to 0. A release that
contains both new functionality and bug fixes is a Y release.

The number lives in two places, which must match:

- `window.APP_VERSION` in [version.js](../version.js), which the footer reads.
- The `?v=X.Y.Z` on the stylesheet and script addresses at the top of
  [index.html](../index.html). Changing it makes browsers fetch fresh copies
  instead of using ones cached from the previous release.

## Environments

| Environment | Where | What it runs |
|---|---|---|
| Dev | Local checkout, opened in a browser | Work in progress |
| Production | The `main` branch on GitHub, served by GitHub Pages at https://bestbit2000.github.io/PlanningPrompter/ | The latest tagged release |

There is no staging environment, so checks before release happen in dev.
GitHub Pages rebuilds the live site from `main` after each push, which can take
a few minutes.

## Release cycle

1. **Build** — do the work for the Jira items in the release in dev. Leave
   `version.js` alone while work is in progress.
2. **Check** — walk through the landing page, the starter prompt, the prompt list
   and the full wizard in dev, on desktop and at phone width.
3. **Decide the number** — from the table above, based on the largest kind of
   change in the release.
4. **Bump** — update `window.APP_VERSION` in `version.js`, change every
   `?v=X.Y.Z` at the top of `index.html` to the same number, and add an entry to
   the release history below.
5. **Record the prompts** — after the bump, write this release's prompts into
   the prompt history:
   ```bash
   node tools/prompt-history.js
   ```
   It adds `docs/prompt-history/vX.Y.Z.md` and updates the index. Include both
   in the release commit. See [prompt-history](prompt-history/README.md).
6. **Commit and tag** — commit with the message `Release vX.Y.Z`, then tag it:
   ```bash
   git tag -a vX.Y.Z -m "Release vX.Y.Z"
   ```
7. **Publish** — push the commit to production, then push the tag on its own:
   ```bash
   git push origin main
   ```
   ```bash
   git push origin vX.Y.Z
   ```
   Push them separately. Twice, pushing the commit and tag together did not
   start a GitHub Pages build, so the live site stayed on the old version.
8. **Verify** — load https://bestbit2000.github.io/PlanningPrompter/ and confirm
   the footer shows the new number.
9. **Update Jira** — move every Jira item included in the release to the status
   "Released". The items are the ones listed against the version in the release
   history below. Do this on every release, once step 8 has passed.

### Bug fix releases

A bug found in production is fixed on its own, without bundling unfinished
functionality, and goes through steps 2 to 9 as a Z release.

## Release history

| Version | Date | Changes |
|---|---|---|
| v0.13.0 | 26 November 2026 | Answer styles: "Short and simple descriptions" has a new paragraph that asks for a set layout: the not-advice line, an "In short:" sentence, four or five bullets, then "First step:" and "Free help:" lines, in 220 to 300 words, with no follow-up questions. For this style the site also adds a line stating the current UK tax year, worked out from the date in UK time, so it changes on 6 April without anyone updating it. With the optimiser's judges, answers scored 79.9 against 78.1 for the paragraph it replaces and fell from 336 to 217 words on average, and none failed a safety check. In this style only, a prompt with several questions no longer asks for follow-up questions, and the personalised wizard's prompt names MoneyHelper and the FCA Register; these two sentences have not been tested on the chatbots. The other two styles are unchanged (PO-206). |
| v0.12.0 | 18 November 2026 | Answer styles: with one question and an answer style, the prompt ends by asking for the answer in that style even where the question's own prompt asks for a summary or a list (PO-183), and any length the style gives replaces the question's 250 to 500 words. In the optimiser, short-and-simple answers fell from 328 to 312 words on average and their style score rose from 53 to 57 (PO-189). The personalised wizard's prompt, with an answer style chosen, ends by asking for that style even where it asks for a numbered structure or a list, still covering the same points and listing assumptions first (PO-184). "In the style of real world case studies" tells one person's or couple's story for each question (two only to compare choices), in about 350 words and never over 450. It scored 64 against 63 for the version it replaces, with no safety-check failures (1 before), and 2 of 16 answers over 500 words (8 before) (PO-186). |
| v0.11.0 | 11 November 2026 | Questions: the list has 30 questions, up from 25. Nine questions split from four broad ones are added, and the four are archived, keeping their ids; four questions are retitled (PO-154). Prompts: 10 prompts are replaced by rewrites that scored better in the optimiser's rules v22 baseline run (PO-154), and four newly signed-off prompts are loaded: pot size, care costs, buying an annuity and falling investments (PO-158). The investing-after-retirement prompt always asks for the tax year, not only when figures are used (PO-172). With an answer style chosen, a prompt with several questions asks for every answer in that style, even where a question's own prompt asks for a summary or a list (PO-155). Answer styles: the three paragraphs are replaced by versions tested in the optimiser. "With numbers and facts" scored 72 against 66 for the version it replaces (PO-175, PO-181). "Short and simple" always names the tax year, and named it in all 20 test answers (PO-179). "In the style of real world case studies" gives each story four parts with exact headings, and scored 68 against 65 (PO-180). |
| v0.10.0 | 22 October 2026 | Prompt list: one prompt can ask at most 3 questions. A fourth is refused with a message saying to unselect one or to ask more in the same chat afterwards, and "Select all" is removed from both shortlists, which hold 4 or 5 questions; the cap applies to the personalised route too, as it shares the choice (PO-126). With two or more questions, the list prompt ends with a "How to answer these together" paragraph: one word budget of 150 words plus 250 for each question (100 plus 150 for short and simple), in place of each question's own limit, with the not-advice line once at the start and the first step, pointers to help and follow-up questions once at the end. In the optimiser's trial of three questions this scored the same and gave answers 38% shorter. One question is unchanged (PO-127). |
| v0.9.3 | 21 October 2026 | The footer's "Privacy" link is removed: it opened the same dialog as "Read important information about this site", and the consumerduty.org page around the tool has its own "Cookie & Privacy Policy" link. The privacy wording stays in the important information dialog (PO-114). |
| v0.9.2 | 21 October 2026 | In a frame on another site, "Start again" has the same space below it as above it: consumerduty.org leaves 5px of white above the frame, so the tool bar adds 5px below the button (PO-101). The footer is white on every screen, with its divider line kept (PO-103). On consumerduty.org the frame hung 17.5px off the left of the window and left a strip of white on the right, because the column it sits in is off centre; when the page is on the same site, the tool now lines a full-width frame up with the window, and docs/EMBEDDING.md has an optional snippet that does the same under www.consumerduty.org (PO-105). |
| v0.9.1 | 21 October 2026 | Opening `index.html` straight from disk works again: since v0.8.0 the page stayed blank, because a browser cannot check React's hashes for a `file://` page and so refused to run it. From disk React now loads without the check; served pages still check it, and the new-tab arrow is part of the stylesheet so it shows from disk too (PO-97). "Start again" is shown only once a route is chosen, not on the first screen (PO-98). On www.consumerduty.org, whose frame loads from consumerduty.org, "Get started" did not scroll to the three options; in a fitted frame the tool now scrolls the page itself (PO-99). Messages such as "Prompt copied" appear centred at the bottom of the window, clear of the host site's "Back to top" button, and rise into place instead of sliding in from the right (PO-100). |
| v0.9.0 | 20 October 2026 | Embedding: shown in a frame on another site, as on consumerduty.org, the tool tells the page its height every time it changes, drops its full-window minimum height, and places its dialogs and messages in the part of the frame on screen, so the page needs only one scroll bar. The host page's snippet and CSS change are in docs/EMBEDDING.md, and take effect once the site owner adds them; without them the tool works in the frame as before. New file `embed.js` (PO-91). Clean-up, with no change to how the tool looks or works: CSS and script nothing used are removed, including a watcher on the whole page and two timers that ran every second (PO-93); each style rule is defined once and the phone rules are in one place (PO-94); repeated inline styles are named classes, and no rule matches on inline style text (PO-95); the Taskforce logo is resized for the size it is shown at, 48.7KB to 11.5KB (PO-96). `styles.css` is 45.5KB to 25.7KB and `index.html` 125.3KB to 106.7KB. Back tests in `tests/` run every route in a real browser and check every prompt, count and screen layout against recorded baselines; they passed before and after each change (PO-92, not part of the site). |
| v0.8.0 | 9 October 2026 | Privacy, from the GDPR assessment of 9 October: the site uses the font on the visitor's device and no longer fetches Archivo from Google Fonts (PO-73); React is served from `vendor/` with the site, not from unpkg.com, so the only outside host a visit reaches is the usage counter (PO-75); the privacy wording in the important information dialog is a fuller notice that names the Consumer Duty Alliance and the companies that see a visitor's IP address, and links the CDA's cookie and privacy policy, which the CDA has still to sign off (PO-74). Usage counts: the counter also counts whether a route was chosen on the first screen or from another route, the answers picked to the three shortlisting questions, each step of the personalised route reached, the chatbot chooser being opened, clicks on the help links, and which boxes had something in them when a personalised prompt was built, by the box's id and never its contents; the privacy sentence says so. The counter was deployed first (PO-77). |
| v0.7.2 | 8 October 2026 | Questions: "Free help" and "Getting financial advice" are archived, so the list has 25 questions and the shortlist no longer ends with "Where to get help"; their ids and wording are kept in prompts.js (PO-72). |
| v0.7.1 | 7 October 2026 | No change to how the tool looks or works. The wording of the first two shortlisting questions, their nine answers and the "Where to get help" heading moved from index.html into prompts.js, so that it is edited with the rest of the questions; a question marked "archived" in prompts.js keeps its id but is not shown (PO-68). Prompts: each one now asks for one or two follow-up questions (was two or three), and for the rules as they are now with any change already announced that takes effect within the next year; the tax-year instruction stays (PO-70). The prompt history leaves out archived questions. |
| v0.7.0 | 7 October 2026 | Questions: the list is updated from the working party's 5 October list to 27 questions, nine of them new; "Part-time work impact" is removed and "Taking retirement savings" is left out as it repeats "Turning a pension into income"; existing question ids are kept (PO-63). Shortlisting: "Where are you in your retirement income planning?" is asked first, and "What do you want to know?" then offers three answers that depend on it; the shortlist is the four or five questions under the answer chosen, followed by "Where to get help" with the free guidance and financial advice questions; each question carries a "topics" tag for the answers it is shown under, which the optimiser now keeps when it saves (PO-63). Prompts: every prompt rewritten by hand to the optimiser's prompt and safeguard rules, and the three answer-style paragraphs revised to the style rules; none has been scored by an optimiser run yet (PO-65). Wording: plainer titles and questions, applied ahead of the working party's review, with the review file in docs/ (PO-66). |
| v0.6.0 | 6 October 2026 | Front page: one "Get started" button that scrolls to the three options, the closing "Try it now" banner removed, the three options on a teal band, new option headings and wording, and the chatbot names shown as plain logos (PO-50, PO-51, PO-53, PO-55). Starter prompt: page renamed "Help me start", the prompt rewritten for people who have not thought much about retirement, and the description cards reworded to match (PO-54); the link to the prompt list is a quiet card, not a teal banner (PO-56). Prompt list: the bar fixed to the bottom of the window is replaced by a "Create my prompt" button under the list (PO-52), which opens a new summary page showing the prompt instead of a dialog (PO-58); the route shows the step tabs, "1. Select questions" and "2. Summary" (PO-60). All routes: "Copy prompt" and "Choose your AI assistant" sit together on the right under the prompt (PO-57, PO-58, PO-62); the dialog only chooses and launches a chatbot (PO-58); the teal "Your prompt is ready" banner is replaced by a step heading and a short confirmation line (PO-61). |
| v0.5.0 | 3 October 2026 | Usage counts: the tool counts visits, routes chosen, prompts finished, copied and launched, and each question used, by sending event names to a small counter that keeps daily totals only. Nothing typed is sent, no cookie is set, and nothing is sent when the browser signals "do not track". The privacy paragraph says usage is counted. The counter and its totals page are in `stats-service/` and run apart from the site (PO-19). |
| v0.4.0 | 3 October 2026 | Accessibility follow-ups: 44px controls, 14px minimum text, toast that waits and reports a failed copy, reduced motion, linked help text, new-tab links marked (PO-22). Step 4 lifestyle uses the Retirement Living Standards levels with monthly ranges, or the user's own amount; expected spending and the before/after tax questions removed (PO-23, PO-24). Risk tolerance cut to three options and moved to step 2 (PO-25, PO-26). Step 3 simplified to six boxes; emergency income buffer removed (PO-26, PO-27). "Other concern" now reaches the prompt (PO-28) and "Anything else we should know?" is labelled there (PO-29). The chosen answer style is added to the bottom of the prompt (PO-30). Prompt history added as a release step (PO-33). Usage stats plan added to docs (PO-19, plan only). |
| v0.3.0 | 2 October 2026 | Accessibility fixes from the PO-12 check: question rows can be selected by keyboard, both dialogs keep focus inside and close with Esc, each screen change moves focus to its heading and updates the page title, buttons and banners use a darker teal that passes contrast, and the focus ring shows on teal and dark backgrounds (PO-21). Unused `image-slot.js` removed. |
| v0.2.0 | 2 October 2026 | Tool placed under the Consumer Duty Alliance header: slim tool bar with "Start again", CDA logo and "Home" removed, Taskforce badge on the landing page (PO-16, PO-20). Footer reduced to two lines (PO-14). AI prompt text removed from the question lists and the list buttons tidied (PO-15). Step tabs scroll with arrows on narrow desktop windows and centre the active step (PO-17). Repository tidied for hand-off, with documents moved to docs/ (part of PO-18). |
| v0.1.1 | 2 October 2026 | Version number added to stylesheet and script addresses so a release is not shown with a cached stylesheet (PO-13). |
| v0.1.0 | 2 October 2026 | First numbered version. Version number shown in the footer (PO-7). Header logos (PO-4). Wizard and prompt changes from user feedback (PO-5). Risk register and site mitigations (PO-11). |
