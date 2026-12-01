# Real estate: one approval queue, in production in eight days

Case page: [mindlyft.io/customers/legacy](https://mindlyft.io/customers/legacy)

## The problem

A real-estate firm in Philadelphia already had a plan: Make.com, Apps Script and Sheets, with an AI model on every email, over 11 to 13 weeks.

## What we built instead

Software they own: their own database and web app. In production 8 days after the first commit, and a full portal 12 days after that.

In size: 19,263 lines of TypeScript, 23 database tables, 85 functions and 4 scheduled jobs. 532 automated tests in 46 files run on every release. The app's history is 135 commits in seven weeks.

## Rules first, model second

67 written rules decide before any model is asked. A paid model only sees what the rules cannot settle.

One mailbox: 611 emails read, 83 dropped by written rules before any model, 528 turned into action cards. Across three mailboxes the app has read and sorted 1,479 emails, by its own count.

Briefings are written by rules, not a model, so a number in a briefing is the number in the books. I would make that trade again on any build that reports money.

## One decision per card

Each card asks one question with the evidence attached: approve, edit or reject. It shows which fields a rule decided, which the model did, and how sure the model was.

A card that asks two things gets one of them approved by accident.

## In the code, not in settings

- **Urgent items never approve themselves.** P0 and P1 actions always wait for a person. That is written into the code, not a setting.
- **Redaction comes first.** Account numbers, phone numbers and similar personal details become `[redacted]` before anything is stored or shown to a model.
- **Addresses are matched in code.** A building outside the portfolio is named and flagged as a possible deal, never guessed.
- **Their other systems stay read-only.** QuickBooks, Drive, Box and PropertyWare are only ever read, never written.

## What we did not automate

Nothing goes to tenants or vendors, and nothing is paid or changed outside the app without a person.

The owner's own account is that what used to sit between departments for days now moves in minutes. We have not measured hours saved, so that is his description, not our number.

## How it got built that fast

A two-person team, Mindlyft leading, both working with Claude Code. Most of the commits came from the founder in [multi-venture-operating-layer.md](multi-venture-operating-layer.md).

The case page keeps a list of what is not built yet. Read it before you read anything else there.
