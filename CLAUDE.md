# Apartment Search

A single-file Claude artifact (`index.html`, no build step) and the capabilities it declares (`capabilities.json`).

## When someone asks to set up their own copy

They may not be technical: do the steps yourself, and keep explanations short.

1. Get this repository's files if you don't have them (a plain `git clone` of the public address; no GitHub account needed). Publish `index.html` from disk as a new, private artifact in their account, unchanged unless they ask for changes. Do not push anything to this repository.
2. Declare the capabilities exactly as in `capabilities.json`. Without `db` nothing is saved to the account; without `sample` Claude can't read listings or search; `assets` holds photos of places and floor plans. If you have no tool that publishes artifacts, say so and point them to the "No Claude Code?" steps in the README.
3. Give them the link on a line of its own, and ask them to open it on their phone.
4. Get it onto their home screen. Setup isn't finished until this is done, because people don't come back to a page buried in their artifacts. Ask which phone they have, then give only that phone's steps from the README, one short list. On an iPhone, start with the Safari or Chrome steps, and offer the building icon version if they want a nicer icon. Ask them to tell you when the icon opens the page, and help if it doesn't.
5. If they're doing this with someone, tell them to put both names in the form, then share the page with that person as an Editor.
6. Suggest one first thing to do: add a listing they already like from a screenshot, or open Find and have Claude search.

Leave the database empty. The page asks for names and the rest the first time it opens.

## When changing the page

- Data: `listings/<id>`, `votes/<id>__<a|b>`, `profile/setup`, `profile/pri_a`, `profile/pri_b`, `profile/pick`, `profile/stuff` (their furniture sizes), `finds/latest`. A listing also holds `layout` (rooms in feet) and `placed` (where each piece stands). The two people are always `a` and `b`; names live only in `profile/setup`. Keep these paths and the localStorage keys: people have data under them.
- It has to work for one person and for two. Check both. `duo()` tells them apart.
- Never write to the database on load.
- Listings, Claude's answers, names and links are untrusted text: `esc` before they join HTML, and `okUrl` before they become a link.
- Keep names, commute addresses and home notes out of any call with `webSearch: true`. `wants()` is the only profile text those calls use. `judge` sees the private details and must never search.
- three.js loads only when someone opens a place in 3D. Keep it out of the first load. If it can't load, room sizes and fit checks still have to work.
- Rooms Claude guessed from photos are marked `approx` and the page says so.
- A must-have, price or fee the listing doesn't give stays unknown. Never let Claude fill it with a guess.
- Keep the rule in the prompts against describing who lives in an area, or its crime or safety.
- `icon.png` and `APP_ICON` in the page are the same picture; change both.
- No one's real places, names or addresses belong in this repository.
- Check at 360px wide, at iPhone size and on desktop, in light and dark.
