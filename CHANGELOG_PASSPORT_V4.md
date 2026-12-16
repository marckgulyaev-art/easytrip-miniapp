# EasyTrip Passport / Trips v4

## Mini App
- Removed the separate Favorites destination from the bottom navigation and removed its screen.
- A single saved destination is stored in Passport planned countries, not as a separate trip card.
- The Trips section is reserved for complete saved recommendation collections; individual destination cards are no longer duplicated there.
- Removed the duplicate per-destination "Add to My Trips" action from the saved-collection details.
- Removed the Trips tab inside Passport; Passport tabs are Stamps, Countries, Map, and Rewards.
- Replaced the schematic continent illustration with a real political world map using country polygons and borders from world-atlas TopoJSON, rendered with D3 Geo and TopoJSON Client.
- Countries are colored by status: green visited, gold planned, grey unverified history. Country polygons are clickable and open the country details.

## Notes
- Map boundaries and rendering libraries are loaded from jsDelivr at runtime; an internet connection is required to render the detailed map.
- Backend was not changed.
