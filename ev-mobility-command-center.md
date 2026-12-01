# EV mobility rentals: three systems, one command center

Case page: [mindlyft.io/customers/bijliride](https://mindlyft.io/customers/bijliride). Status: in production and in use.

## The problem

The company rents EV two-wheelers to gig drivers in five Indian metros. Its telecalling ran on three things that never talked: Google Sheets, a dialer and the app database.

You could hear the cost on the phone. Riders who were already paying were still on the cold-call lists.

## What we built

A command center over the three, instead of a fourth system. Three systems of record became one.

Counted on the company's own data on 24 May 2026:

- 138,066 registrations matched
- 60,171 unique leads reconciled, one record per rider
- 1,518 paying riders taken off the cold-call lists

Those are their records, matched. We did not generate a single lead.

By the company's own account, manual record-update work dropped 70 to 80%, and overall admin load fell by about 30%. Both figures were reported to us. We did not estimate either.

## Design rules that mattered

- **Sources are read, never rewritten.** The sheets, the dialer and the database stay theirs.
- **The call list is derived.** Their own lead list is never edited, and every removal can be reversed.
- **Only exact matches take someone off a list.** Close is not good enough to stop a call.
- **Fuzzy merges have a bar.** A match below 0.85 confidence is never merged on its own. It waits in a merge queue for a person.
- **KYC data is never brought in.**

The 0.85 bar is there because a wrong merge is worse than a duplicate. A duplicate costs one extra call. A wrong merge quietly joins two riders' histories, and nobody notices until one of them gets the other's follow-up.

## What we did not automate

Merges, follow-ups and messages to riders. Each one waits for a person to approve, edit or reject it.

The case page has a film of the command center. It is illustrated with sample data, not real screens.
