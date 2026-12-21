# Holiday Push TV

Full-screen TV page for December 2026 invoicing. It cycles through an overview, a team race and a rep leaderboard for the 1-5 and 6+ teams, 15 seconds per slide.

Live at https://nko614.github.io/holiday-push-tv/ (GitHub Pages, served from `main`). The repo and the page are public.

Files: `index.html`, `grinch.jpg`, `channel-grinch.jpg`. They have to sit in the same folder on any static host.

Add `#one-to-five` or `#six-plus` to the address to show one team only.

If a TV cuts off the edges, add `?size=90` to the address to draw the picture at 90% of the screen. Any percentage works, and it goes before the `#` part: `?size=90#six-plus`.

## Updating the numbers

All data is in the `<script type="application/json" id="seed">` line of `index.html`. There is one block per team (`onefive`, `sixplus`).

1. Take a screenshot of the latest invoicing results for each team.
2. Give the screenshots to Claude in this folder and ask it to update the data.
3. Claude sets each rep's `amount`, adds reps that are new, and sets `asOf` (date of the figures) and `updatedAt` (UTC time) for the team.
4. Commit and push. GitHub Pages rebuilds in about a minute.

A new rep needs a `team` code. The screenshots do not show it, so Claude has to ask.

`goal` is the team goal for the month. Open TVs reload every 15 minutes and show the new numbers after the hosted copy is updated.
