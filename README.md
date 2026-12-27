# Pepsi Max Tracker

A small, installable-style web app for tracking Pepsi drinks through the year.

## Features
- Log Pepsi type, can/bottle/fountain/glass, volume, quantity, date and time.
- Optional drink cost and an editable caffeine estimate.
- Shopping: record bulk or individual purchases by date, product, container, quantity and total price. Prices count towards spending in the month bought; leave the drink cost blank to avoid counting it twice. Shopping does not add to consumption or caffeine totals.
- Year overview, monthly totals, type/container breakdowns and personal records.
- Milestone achievements.
- Edit and delete drink and shopping entries.
- Export a year's drink and purchase entries as CSV or back up/restore all entries as JSON. Older drink-only backups still work and preserve existing shopping entries.
- Offline caching after the first successful visit.

## Publish with GitHub Pages
1. Upload the contents of this folder to the **root** of your `Pepsi-max-tracker` repository (so `index.html` is at the top level, not inside another folder).
2. In GitHub, open **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select branch **main** and folder **/(root)**, then save.
5. Once GitHub Pages finishes publishing, the site address should be:
   `https://aimeeisconfused.github.io/Pepsi-max-tracker/`

## Add it to an iPhone
1. Open the published address in **Safari**.
2. Tap **Share** → **Add to Home Screen**.
3. Open it from the new home-screen icon.

## Data and privacy
Entries are saved in local browser storage on the device where they are entered. They are not synced between devices or uploaded to a server. Export the JSON backup regularly, especially before changing device or browser. Caffeine values are estimates and can be edited to match product packaging.
