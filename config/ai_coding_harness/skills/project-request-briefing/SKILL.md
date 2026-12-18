---
name: project-request-briefing
description: Analyze a request to build or change something in a software system (a new integration with a customer's or vendor's system, a customer-specific feature, a change to an existing flow, a data migration or import) and publish one shareable briefing page with four tabs - an overview with the open questions and what each source says about them, the request itself, how the codebase handles this kind of thing today, and upkeep instructions. Every claim links to its source. Use it whenever someone wants to understand or share a request to build or change something before working on it - "brief me on this thread", "write up what this ticket is asking for", "what do we know about the X integration and what's still open", "make a page I can share with the team about this ask" - even if they never say "briefing". Also use it when given a link to an existing briefing page to update.
argument-hint: "<Slack thread or Jira ticket link> [more links] [what you already know]"
---

# /project-request-briefing

The page answers three things for someone who was not in the conversation: what is being asked and why, what we already have that is closest to it, and what is still unknown and who can answer it.

With a link to an existing briefing page in the arguments, skip the steps below: read the page with `read_artifact` and follow its Upkeep tab, which holds that page's own rules.

## Inputs

| Input | Required | If missing |
|---|---|---|
| The Slack thread or Jira ticket that raised the request | Yes | Ask for it and stop. Never search for a likely thread and assume it is the one. If the person wants help finding it, offer candidates from a Slack search and let them pick. |
| Other links: Slack threads, Drive documents, T3 sessions, vendor docs | No | Find more in step 1. |
| What the person already knows | No, but ask | Decisions from meetings, who owns what, history with the customer or vendor, things they suspect: anything the written sources may not say. If the arguments hold none, ask once, in the same message as any other question: "Anything you know that the threads and docs may not say? Say 'no' to go ahead." It also tells you what to search for. |
| A page title | No | Use "<customer or team> <subject>", and say in the hand-over that they can rename it. |

The thread or ticket is required because the earlier way of guessing it from a Slack search picked plausible but unconfirmed threads, and a briefing built on the wrong thread is worse than none.

## Rules

- **Every claim on the page has a link**: a Slack message permalink (built from the message's full `ts`: `https://<workspace>.slack.com/archives/<channel>/p<ts without the dot>`, with the workspace taken from the input link; a rounded time gives a link to nothing), a document, a code path on the default branch, or a public page. Readers will act on the page, so they need to be able to check any line. Something the person told you is cited as "per <first name>, <date>". Most readers cannot open an earlier Claude session, so a point taken from one links the Slack message or document the session relied on when there is one; when there is none, cite the session by title and date with a one- or two-sentence summary of what it concluded and what that rested on. A claim with no link at all goes in as Partly, never as settled.
- **The newest first-hand source wins, and disagreements are shown.** When two sources disagree, use the one whose fact was established later: a later count, decision or document. A later message that rounds or repeats an older figure ("~900" after a deck measured 989 of 991) does not overturn it. Use the newer one and say on the page that the older one said otherwise, with both links: an older figure in a Slack message was once overturned by a newer deck, and the reader needs to see both. When what the person told you conflicts with a written source, put both on the page and ask them in the hand-over which stands. Write dates as dates ("15 December"), never "recently".
- **Mark your own reading.** An inference nobody stated is labelled "My reading, not confirmed by anyone" on the page, so nobody mistakes it for something a customer or teammate said.
- **The first version holds only what the sources and the person said.** Questions you think of yourself are proposed in chat after the hand-over, and go on the page only once the person picks them. The page is shared, and an unvetted question reads as the team's.
- **Ask before editing a shared page when a request is unclear**, including a message that looks cut off. Say what you would change and wait. A wrong edit to an org-shared page goes live for everyone who has it open.
- **Privacy.** Leave customer employees' names off the page; use their role ("the customer's IT lead"). Your own company's staff appear by first name. Never put keys, passwords, sign-in details, government ID numbers, dates of birth or other sensitive personal data on the page, even partly. If the repo documents its own rules for sensitive data (look for a PII, SPI or privacy guide in its agent docs), follow them too.
- **Simplest form, on the tab that needs it.** A list of links stays a list. A table is for rows that share columns. A colour key goes on the tab whose content uses it, never the page header.
- **Read only.** Gathering reads Slack, Jira, Drive and the code; it never posts, comments, reacts or requests access on anyone's behalf.

## 1. Gather

Run these in parallel. Keep a list of every source you could not open, with the reason; it goes in the hand-over. Use what the person told you to pick search terms and to know which threads matter.

- **Slack.** Read the thread from the input, then the last two months of its channel, and read every thread there that touches the subject. Search all channels (`slack_search_public_and_private`) for the vendor, product and customer names, and read the threads you find. Note who asked what, and which questions in the threads nobody has answered.
- **Jira.** If the input is a ticket, read it, its comments and its linked tickets. Search for other tickets on the same subject.
- **Drive.** Open every Google document linked from those threads (`read_file_content`; `download_file_content` for a PDF over 80 pages). A document that opens empty counts as could not open.
- **Earlier sessions.** `t3_thread_search` with the vendor, customer and subject names. Read the matching threads; they often hold questions already drafted. Those questions count as coming from the sources, not as your own proposals, so they go on the first version, cited as the rule on links says.
- **Outside documentation.** Search the web for the vendor's API or product documentation. Record whether each page is public or needs a sign-in. A third party's public notes on the same API (a connector guide, an SDK) count as a source; say whose they are.
- **The codebase.** Start one to three `Explore` agents in the foreground (`run_in_background: false`, so you wait on the result instead of polling it), asking each for a very thorough search; one agent can take all three briefs: one for any existing code that names the vendor or subject (`git grep -il` first), one for the nearest thing we do today for each piece of the ask, and one for the system the request would plug into (how data comes in and goes out, what triggers each flow, whether each flow reads, writes or both). Ask each for file paths and a summary, not code.

## 2. Reconcile

- Write down the request as the sources state it: why it exists, the specific ask (split into steps if the sources split it), who owns each step, where it stands, and any deadline or capacity limit.
- If the sources weigh two or more shapes for the solution, name each shape. It gets a diagram.
- For each piece of the ask, name the closest thing we do today, with code paths.
- If two names are used for one thing (a company and its product, an old and new name), pick one, and add a one-line note under the page title.
- Build the question list from the sources only. Each question table has exactly four columns: the question, why it matters, what we know so far, who can answer. The status opens the "what we know so far" cell, as a coloured label, followed by what the sources say and a link for each claim, in that cell, even when the question cell already links where it was asked; readers check the answer, not the question. The statuses:
  - **Not found**: nothing in any source.
  - **Partly**: some of it is answered, or nobody with authority has confirmed it.
  - **Answered**: settled by someone who can settle it, with a link.
- Group the questions under short headings by who or what can answer them (for example: how the vendor's API behaves, what the feature should do, how we handle the data).

## 3. Build the page

Call the artifact `guide` with intent `other`, then with topics `pages`, `design` and `diagrams`, before writing. Make a plain HTML page, not a Docs-type document, even if the guide suggests one: the hash tabs and SVG diagrams need a page you write yourself. Write one `index.html` in the scratchpad. Tabs switch on the URL hash (`#overview`, `#request`, `#current`, `#upkeep`) so each tab can be linked to; the Overview opens by default. Put SVG marker definitions in one hidden SVG outside the tabs, so arrowheads do not depend on a hidden tab.

**Overview**

1. Two or three sentences: who, what, and whether any of it exists in our code.
2. Link cards to the other three tabs, one line each.
3. **What is settled**: decisions already made by someone who can make them, one bullet each, with a link. A proposal, an offer or a plan in a deck is not settled until the other side has agreed to it; put it in the questions as Partly.
4. **Outside documentation** (only if there is any): a plain list of links, each with a few words on what it is. When we cannot read the main documentation, open the section with a callout that says so, why (portal sign-in, no contract), and what that means for the questions below.
5. **Questions to get answered**: a paragraph with the date the sources were checked and any source that may hold more answers but could not be opened, then one table per group.
6. Optional: **What we need back from <person or step>**, a list, when a step in the ask will produce what the build depends on.

**The request**: why it exists, the ask (a table only if it has steps with owners), where it stands, a diagram for each shape being weighed, the open questions people asked in the thread, and a two-column table: piece of the ask, closest thing today.

**How we handle <subject> today**: the high-level map of the system the request plugs into. One overview diagram, then one diagram or table per part. Show the direction of every flow (read, write or both) and what triggers it (a change inside the system, a person's action, a schedule, a call from outside). Put the colour key for direction at the top of this tab. End with a note on how it was put together: read from code at a named commit on a date (link code paths at that commit), not production, and which flags, settings and schedules were not checked.

**Keeping this up to date**: instructions a later session can follow from the page alone.

- New question: which table it goes in, fill all four columns, mark it Not found until there is a source, and check it is not already covered.
- New answer: one or two sentences with a link and date; Partly versus Answered as defined above; answered rows stay in place; a decision that shapes the build also gets a line under What is settled; fix the Request tab if the answer contradicts it.
- Every update: change the "checked on" date, keep the privacy rule, and leave the current-state tab alone unless our own code changed.
- Where to look: the channel and threads, the people or steps expected to produce answers, and each source that could not be opened.
- The page is the only copy. A later session reads the artifact and edits it with `edit_version`.

## 4. Check and publish

1. Publish with `publish_files`; it starts private.
2. Look at the rendered page once: `html_render` cannot open a page at a hash, so for each tab write a copy of `index.html` with that tab opening by default, `html_preview` the copy and look at it (`html_render` too, if you are the session the person is talking to). Delete the copies afterwards. Check that tabs switch, arrowheads show, no diagram label overlaps another, and wide tables scroll instead of overflowing. Fix and republish if needed.
3. Search the page text for anything the privacy rule forbids before handing over.

## 5. Hand over

Reply with:

- The link, and that the page is private until they share it.
- Two or three lines on what the page says, and the count of questions by status.
- Every source you could not open, with the reason.
- Every line on the page marked as your own reading.
- Where two sources disagreed and which one the page follows, and anything the person told you that a written source contradicts, asking which stands.
- Your proposed further questions, numbered, with one line each on why it matters. Say none are on the page and ask which to add.
