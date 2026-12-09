# Geo Firefly — profile page

Live page: https://geofirefly.github.io/geo-profile-page/

Download the page as one file: https://github.com/geofirefly/geo-profile-page/raw/main/index.html

## The message form

The form sends a real note to geofirefly419@gmail.com. The visitor types a name, an email and a note, then presses Send.
No email app is needed. The note arrives by email with the visitor's address in Reply-To, so you can answer straight away.

It uses the free service FormSubmit (formsubmit.co). The form is active. The first test notes are already in the inbox.

If the form ever stops, open https://formsubmit.co and activate it again with the same email address.

## What is on the page

- Your name, the line "A billion little things", and your intro.
- Three help cards: Technical support, Support for support teams, The jobs you put off.
- About me, your email, and your reply time.
- The message form.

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
