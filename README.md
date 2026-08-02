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

## Notes on the source recipes

Six recipes are flagged **Steps reconstructed** in the app. Their printouts were cut off,
covered by a marker, or had a blank instructions section, so those steps were written from
the ingredient list and are unverified. Check them the first time you cook them.

Four recipes carry a note about a suspect number in the original: honey glazed salmon
(printed as 2 servings but the amounts read as one), grilled chicken summer salad
(chicken listed twice), garlic parmesan salmon (8 oz of parsley, corrected to 2 tbsp), and
kickin' broccoli macro bowl (apple cider vinegar used in step 10 but missing from the ingredient list).

Nutrition on the cards is shown **per serving**, converted from the printed recipe totals.
