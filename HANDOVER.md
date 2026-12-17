# Handover — Geo Firefly profile page

Everything about this work, in one file. Written 9 December 2026.

## The live page

https://geofirefly.github.io/geo-profile-page/

This address opens for the owner and from other networks. It needs no sign-in and no settings change.

## The copies that exist

| Copy | Where | Notes |
| --- | --- | --- |
| Live page | GitHub Pages, repo `geofirefly/geo-profile-page` | One file, `index.html`. This is the link to give people. |
| The form | FormSubmit (`formsubmit.co`) | Active for `geofirefly419@gmail.com`. No account, no server. |
| Full app | repo `geofirefly/Geo_Profile_Project` (private) | Next.js on Cloudflare. Has a database, a private inbox at `/inbox` and email alerts. Its address is `geo-firefly-profile-jjlcfu.freebuff.site`, which some networks block. |
| Local copy on the owner's PC | `C:\Users\geofi\geo-profile-page` | `index.html`, `thanks.html`, `start.bat`. Run `start.bat`, then open `http://127.0.0.1:8080/index.html`. |
| Handover folder on the owner's PC | `C:\Users\geofi\Desktop\geo-profile-handover` | `site/`, `site-classic/`, `app/` (source), `screenshots/`. |

## What the page has

- Name, the line "A billion little things", and the intro: technical support for support people, since 1996.
- A band with 1996, 1 day, 2 ways.
- Three help cards: Technical support, Support for support teams, The jobs you put off.
- How it works: send a note, read the answer, agree the next step.
- About, with the owner's observation about guesses and assumptions.
- A message form that emails the owner, with Message, Feedback and Suggestion tags. A guard stops a double click from sending the note twice. If the send takes more than 12 seconds, the button returns and a line asks the visitor to wait a minute before a new send.

## Words that are still drafts

These were written by the assistant, not by the owner. Change them first:

- The three card sentences.
- "I work with people who have a clear goal and too many open questions..."
- "I keep advice short and direct..."
- The three steps under How it works.
- "1 day" and "2 ways" in the band.

The owner's own words are: the tagline, the intro line, and the observation paragraph in About.

## What is missing

- A real photo. The page shows the letters GF.
- Prices, or a way to ask for one.
- One or two short examples of work, or a client quote.

## Visit numbers

Open https://geofirefly.github.io/geo-profile-page/stats.html to see how many visits the page gets and how many reach each section.

The page counts itself with the free service Abacus. No account, no cookies, no personal data. The counter name is `geofirefly-geo-profile-page`.

One counter is readable on its own, for example: https://abacus.jasoncameron.dev/get/geofirefly-geo-profile-page/visit

Limits: robots and repeated visits from one person also count, so use the numbers to see the trend, not the exact number of people.

## How to change the page

Open `index.html`. All the text and all the styling are in that one file. Edit, save, commit to `main`. GitHub Pages serves the new version in about a minute.

## Known limits

- GitHub Pages is static. It cannot store notes in a database. The form sends each note by email instead.
- The private repo `Geo_Profile_Project` holds the version with the database and the inbox. That version needs a server, and its address is blocked on the owner's network.
- The custom domain is not bought. A domain costs about 10 US dollars a year and would make the address the owner's own.
