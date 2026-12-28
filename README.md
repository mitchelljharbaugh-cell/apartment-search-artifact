# Apartment Search

A place to collect, compare and choose your next rental, for one person or two. It runs as a Claude artifact and works well on a phone.

- **Add a place in seconds.** Paste a listing or add screenshots. Claude fills in the rent, fees, size, laundry, parking and pet rules. You check it before it's saved.
- **See the real monthly cost.** Rent plus the required fees, against the most you'd pay.
- **Have Claude look.** It searches the web for places in your city and budget, with a link to each one.
- **Know the catch.** Claude checks each place against your must-haves and names the biggest drawback.
- **Check the commute.** Claude gives a rough guess, and one tap opens the real route in Google Maps.
- **Walk through it in 3D.** Add a picture of the floor plan, or photos of the rooms, and Claude builds the place in 3D. Enter your sofa, bed and table sizes once, and see whether they fit in each place.
- **Vote on your own.** With two people, neither sees the other's vote until they've cast their own.
- **Compare and choose.** Say what matters to each of you, see every place side by side, then ask Claude to pick one and say why.

## Make your own

You need a Claude account. Your copy is separate from everyone else's: your own places, your own votes, and Claude's answers run on your own plan.

Paste this into Claude Code (on the web at claude.ai/code, in the desktop app, or in a terminal):

```
Set up my own copy of the apartment search at https://github.com/mitchelljharbaugh-cell/apartment-search-artifact

Download it, read its CLAUDE.md, and follow the setup steps there. Create it as a new private artifact in my account, then walk me through putting it on my phone's home screen.
```

Then open your link, fill in your city and budget, and add a place. The first time you use Claude in it, you're asked for permission. Allow it.

**No Claude Code?** Download `index.html` and `capabilities.json`, attach both to a chat with Claude, and say: "Make this index.html an artifact exactly as it is, and declare the capabilities in capabilities.json."

## Use it with someone else

Put both names in when you set it up. Then open the page on claude.ai, tap **Share** and invite them as an **Editor**, so their places and votes are saved too. Each of you picks your own name at the top.

## Put it on your home screen

Do this as part of setup: it's what makes it feel like an app. The page shows these steps too, under **Put this on your home screen**.

**iPhone**

1. Open your page in Safari or Chrome.
2. Tap Share (in Chrome it's in the address bar), then **Add to Home Screen**.
3. Name it **Apartment Search**. If you see **Open as Web App**, turn it off. With it on, the icon may open Claude's home page.
4. Tap **Add**, then try the icon.

**iPhone, with the building icon**

1. Open your page on your phone, tap **Show me how**, then **iPhone, with this icon**. Touch and hold the icon to save it to Photos (it's also `icon.png` here).
2. Copy your page's link.
3. In the **Shortcuts** app, tap **+**, add the **Open URLs** action and paste the link.
4. Open the shortcut's details (the **i** button), then tap **Add to Home Screen**.
5. Tap the icon, choose **Choose Photo**, pick the saved icon, name it **Apartment Search** and tap **Add**.

**Android:** in Chrome, tap the three dots, then **Add to Home screen**. Choose **Create shortcut** if asked.

**Mac or Windows:** open the page in the Claude desktop app, then choose **Install as app** from its title menu.

## Good to know

- Claude can't open links to listing sites from inside the page. Pasting the listing's text or adding screenshots works best. A link or a building's name on its own gets looked up on the web instead.
- Web results can be old. Places found that way stay marked until you edit and save them.
- Web searches use your city, budget, bedrooms, pets, move date and must-haves. Names and where you go each day are left out.
- Rooms built from photos without printed sizes are estimates. Measure before you rely on them.
- Never send money before you've seen a place.

## Change it

Everything is in `index.html`; there is no build step.

| To change | Look for |
| --- | --- |
| What the fit score counts, and how | `CRIT` |
| What Claude pulls out of a listing | `FACTS`, `readListing` |
| How Claude judges a place | `judge` |
| How Claude searches | `findBox` |
| Furniture you can add, and its starting size | `KIND` |
| Dollars and square feet | `money`, `sq ft` |
| Colors | `:root` at the top of the styles |

Opened outside Claude, the page still works, but places stay in that one browser and Claude is off.
