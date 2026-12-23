# Ballot Ready WA

See only what's on your ballot. Type a Washington zip code and get one short sample ballot, explained in plain English.

**Try it:** https://surabhirajbhandari.github.io/ballot-ready-wa/

This is a design prototype from the Design Jam for Civics at the University of Washington on October 30, 2026. Our team of five asked how the Washington state voters' pamphlet could be easier for young voters to understand. We designed a new pamphlet cover with a QR code, and this phone guide for it to open.

> **Sample data only.** The candidates, districts, measures, endorsements and headlines are made up. This is not an official voting resource. Check your real ballot at [VoteWA](https://voter.votewa.gov/).

## What you can do

- **Type a zip code.** The map zooms in to your area and shows sample districts.
- **See one ballot.** Races and measures are grouped by federal, state, county and measures.
- **Learn what each job does.** Every race has a short explanation.
- **See what yes and no mean** for every measure.
- **Tap a word you don't know.** 19 voting terms, like "levy" and "bond", open a plain-English meaning.
- **Open a candidate.** See sample experience, endorsements and headlines.

Your zip code is only used on the page to look up a sample area. It isn't sent anywhere or saved.

## Not done yet

The prototype hasn't been tested with voters, and it isn't connected to real election data.

## Run it

It's one HTML file with no build step. Open `index.html` in a browser, or run this in the folder:

```sh
python3 -m http.server 8000
```

Then go to http://localhost:8000. The fonts load from Google Fonts.
