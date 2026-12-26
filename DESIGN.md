# MargaAI design

**Audience:** a dealer or dispatcher choosing which warehouse should ship, on a desk screen or a phone at a depot.

**Identity:** a night-shift control panel beside a daylight map. Near-black panel, warm off-white work
surface, one hazard red used only for risk. Colour tokens live in `frontend/src/styles.css`.

**Type:** Plus Jakarta Sans; 15px titles, 13px body, large figures for ETA, vehicles and fuel.

**Layout:** from 768px a 360px panel sits left of the map. Below that the map takes the top 48% of the
screen and the form scrolls under it. The navigation scrolls sideways if it does not fit.

**Map:** OpenStreetMap tiles by default (`VITE_TILE_URL` to change). The public OSM servers are for
light use; use a provider of your own before real traffic.
