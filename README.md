# SF Restaurant Picker

A single-page, self-contained web app that picks a Bay Area restaurant for you based on a vibe.

Pick one or two vibes (Date Night, Big Group, Chill, Dive-y, Treat Yourself, Late Night,
Cozy, Solo, Brunch, Impress), optionally narrow by neighborhood (grouped by city:
San Francisco, Berkeley, Oakland) and price, and the app suggests a matching spot — with a
"View on Google Maps" link and a "Pick again" button.

## Usage

Open `index.html` in any browser. No build step, no server, no dependencies — the background
photo and all data are embedded, so it works fully offline.

## Data

Restaurants live in `bay_area_restaurants.csv` (source: `bay_area_restaurants.xlsx`) and are
baked into the `RESTAURANTS` array in `index.html`. Columns: name, cuisine, city,
neighborhood, price (`$`–`$$$$`), vibes (comma-separated), notes.
