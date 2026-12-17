# Geo Firefly — profile page

Live page: https://geofirefly.github.io/geo-profile-page/

Download the page as one file: https://github.com/geofirefly/geo-profile-page/raw/main/index.html

## The message form

The form sends a real note to geofirefly419@gmail.com. The visitor types a name, an email and a note, then presses Send. The button sends one note only: extra clicks while the note sends are ignored, and the button shows "Sending..." until the page changes. If the send service is slow, the button works again after 12 seconds, and a line asks the visitor to wait a minute before a second send.
No email app is needed. The note arrives by email with the visitor's address in Reply-To, so you can answer straight away.

It uses the free service FormSubmit (formsubmit.co). The form is active. The first test notes are already in the inbox.
FormSubmit can be slow, show its own error page, or put a note in the Spam folder. The note still arrives by email. Check Spam too.

If the form ever stops, open https://formsubmit.co and activate it again with the same email address.

## What is on the page

- Your name, the line "A billion little things", and your intro.
- Three help cards: Technical support, Support for support teams, The jobs you put off.
- About me, your email, and your reply time.
- The message form.

## Visit numbers

The page counts visits and which sections people reach. It needs no account, sets no cookies and stores nothing about the visitor.

Read the numbers here: https://geofirefly.github.io/geo-profile-page/stats.html

The page sends one small request when it opens, and one more each time a section scrolls into view. A section counts when about a third of it is on the screen. One session counts each thing only once, so a refresh does not add to the number.

The counts come from the free service Abacus (abacus.jasoncameron.dev). The counters are private to the address: nobody can list them, but anyone who knows the name can read one. The name is `geofirefly-geo-profile-page`. Read one counter without changing it, like this:

`https://abacus.jasoncameron.dev/get/geofirefly-geo-profile-page/visit`

The keys are `visit`, `hero`, `help`, `how`, `about` and `contact`.

Limits: a robot that loads the page also counts, so treat the numbers as a rough guide, not an exact count of people. The service is free and has no promise of uptime. If it ever goes down, the page still works; only the numbers stop.

## How people find the page in search

- The page title is "Geo Firefly — Technical support and advice since 1996".
- The search description is one short line: who you help, since 1996, and the form.
- `sitemap.xml` lists the page for search engines. Its address is https://geofirefly.github.io/geo-profile-page/sitemap.xml.
- The page also carries a small block of structured data (schema.org `Person`). It tells search engines your name, your job, your address on the web and your email.
- `thanks.html` is marked `noindex`, so the thank-you page does not compete with the main page in search.

A robots.txt file has no effect here. Search engines read it only at the root of a site, and this repo is served from a subfolder. To speed up the first listing, add the sitemap to Google Search Console once.

## Edit the page

Open `index.html`. All the words and the styling are in that one file.
Change the text between the tags, save, and commit. The page updates in a minute.
If you change the page much, also change the date in `sitemap.xml`.
