# NYC Records by Common Ground

Ask Claude about a building, a school or a neighborhood in New York City. The answer comes from the city's public records and names the dataset and its date.

## What you can ask

- How many open violations does 1520 Sedgwick Avenue in the Bronx have, and how does that compare with the city?
- Compare the community districts of Brooklyn by open class C violations for each 10 homes.
- Show how math scores changed at M.S. 51 in Brooklyn, beside the city median.

It covers housing violations, recorded sales, rent-stabilized homes, flood risk, lots linked to the same owner, school results, residents, police records and totals of ICE arrests in New York.

## What is in this plugin

- **One connector**, the Common Ground server. It has 30 tools. None of them can change a city record. For a calculation, one tool makes a temporary table on our server, and another tool calculates with it.
- **One skill.** It tells Claude which tool fits a question, and to name the dataset, the date and the limits in each answer.

The plugin has no hooks and no scripts. It runs no code on your computer.

## The first time

Claude opens one page of ours with the conditions. Read it, then accept. You do not need an account, a password or a card.

## What it sends

Claude sends the server a search: a place, search words, a dataset and filters. It does not send your chat. The server does not store the search, with one exception: the temporary tables below. To answer faster, it can hold some search words in its working memory, without a link to you. It uses them for up to one hour. For some questions, the server asks the city's open data portal for the records.

**Temporary tables.** If a question needs a calculation, the server copies the public records that it needs to a temporary table. It keeps that table, with the place, the dataset, the columns and the filters, until about 30 minutes after the last use. Columns that we mark as personal data do not go in the table. Cloudflare stores the table and runs the calculation.

To stop abuse, the server counts how much each connection uses, and keeps a coded form of your network address for one day. The privacy policy has the details.

## Limits

- New York City only.
- Records can be wrong, old or incomplete. An open violation is a record. It does not show that the problem is still there.
- A temporary table has at most 200,000 rows.
- It cannot file a complaint or change a record. For that, contact NYC 311.
- The skill tells Claude not to name residents or other private persons.

Common Ground is not a service of the City of New York, and the city does not endorse it. Claude writes each answer and can make an error. Check the source before you make an important decision.

The MIT license covers the files in this folder. It does not cover the server or the city's records.
