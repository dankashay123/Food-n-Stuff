# Kitchen

A personal recipe app. Single HTML file, no build step, no server, no accounts.
Runs from GitHub Pages and installs to the iPhone Home Screen.

## Put it online

1. Create a **public** repo. GitHub Pages does not serve private repos on the free plan,
   and the site has to be reachable for anyone else to use it.
2. Upload every file in this folder to the repo root:
   `index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`, `icon-512-maskable.png`
3. **Settings → Pages → Source: Deploy from a branch → main / (root) → Save**
4. Wait about a minute. The URL is `https://<your-username>.github.io/<repo-name>/`

## Install it on the phone

Open the URL in Safari (not Chrome, iOS only installs from Safari) →
Share → **Add to Home Screen**. It then runs full screen and works with no signal.

## What it does

- Search across titles, tags, and ingredients
- Filter by tag, favorites, or 40g+ protein; sort by protein, protein per calorie,
  calories, time, or what you have not cooked in a while
- Scale any recipe; the setting sticks per recipe
- Tick ingredients off while you cook; ticks clear when the app closes
- Cook mode: one step at a time, screen stays awake, each step shows the amounts it needs
- Shopping list from any set of recipes, merged and grouped by aisle, staples hidden
- Cook log: finishing cook mode records the date, so the app can tell you what has gone stale
- Share a recipe as a link; the whole recipe rides in the URL, so tapping it imports a copy
- Light and dark, following the phone

## What lives where

- The 20 recipes are baked into `index.html`. Anyone who opens the URL sees them.
- Anything you add, edit, favorite, or delete is stored **on that phone only**.
  There is no server, so your additions do not appear on your wife's phone and hers
  do not appear on yours. Shared seeds, private additions.
- **Add → Export a backup file** writes a JSON file with all your local changes.
  Do that before you clear Safari data or move to a new phone. Import restores it.

## Making a recipe permanent for everyone

Open `index.html`, find the `const SEED = [` block, and add an object in the same shape
as the ones already there. Commit. Then bump `CACHE` in `sw.js` (`kitchen-v1` → `kitchen-v2`)
so installed phones fetch the new version instead of the cached one.

**Bump the cache version on every content change.** Skipping it is the one reliable way
to end up staring at a stale app and wondering why the edit did not take.

## Aisles and staples

Ingredients are mapped to store sections in the `AISLE` table in `index.html`. Anything not
listed falls into Pantry. `STAPLE_DEFAULT` lists what the shopping list hides by default;
you can override any single item from **Add → Pantry staples**, which saves to that phone.

## Notes on the source recipes

Six recipes had printouts that were cut off, covered by a marker, or had a blank instructions
section: spicy honey glazed salmon bowl, Korean ground beef and kimchi bowls, balsamic chicken,
grilled chicken summer salad, lower carb overnight oats, and garlic parmesan salmon. Their steps
were written from the ingredient lists. Worth checking the first time you cook them.

Nutrition is shown per serving. Where the printout listed macros, those are used as-is. Where it
did not, the numbers are calculated from the ingredient list.
