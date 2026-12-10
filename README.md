# U.S. Military Footprint

An interactive world map of major U.S. military installations and access sites.

**[Open the map](https://inventory50.github.io/us_military_footprint/)**

## What it shows
- 70 sites across 10 regions: North America, Europe, Asia, Middle East, Africa, Oceania, Southeast Asia, South America, the Caribbean, and Central America
- Sites color-coded by region
- Search box to jump to a base by name, country, or branch
- Filters by theatre, branch (Army, Navy, Air Force, Marine Corps, Space Force, Other), and type
- Marker shapes show type: circle = U.S. soil, square = overseas base, ring = access site, dashed circle = in flux (reactivating or drawing down)
- Click a marker for the base name, branch, type, and notes
- Pin coordinates were checked against airfield reference data (Dec 2026); any pin that is not verified is flagged as approximate in its popup

## Running it locally
Open `index.html` in any browser. Site data is embedded in the file. The Leaflet library, fonts, and map tiles load over the internet, so a connection is required.

## Hosting
Served with GitHub Pages: Settings > Pages > Deploy from branch > `main` / root.

## Notes
- Compiled from open-source reporting and Google Places data. Not an official DoD source.
- A sample of major sites, not a complete list. Many are host-nation access sites rather than sovereign U.S. bases.
- Last updated Dec 2026.

## Files
- `index.html` - the map (HTML, CSS, JS, and data in one file)
- `.gitattributes` - line-ending normalization
