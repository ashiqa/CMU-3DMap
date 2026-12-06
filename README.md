# Campus Pulse — CMU 3D Map

Campus Pulse is an interactive 3D-style map for exploring Carnegie Mellon University's campus. It brings buildings, rooms, occupancy insights, events, amenities, and free-food alerts into one searchable view so students can understand what is nearby, find a quieter place to study, and choose the fastest route to their destination.

## Demo
<a href="https://drive.google.com/file/d/1lLlYm-kDcpcW9mD7H970-WJEYqlefdZ9/view?usp=sharing">
  <img src="https://drive.google.com/thumbnail?id=1lLlYm-kDcpcW9mD7H970-WJEYqlefdZ9&sz=w1200" alt="Watch the Campus Pulse CMU 3D Map demo" width="800">
</a>

Watch the full Campus Pulse demo on Google Drive (https://drive.google.com/file/d/1lLlYm-kDcpcW9mD7H970-WJEYqlefdZ9/view?usp=sharing)

## What happens when you open it

1. The app opens on a 3D-style overview of CMU with selectable buildings and campus pins.
2. Search for a building, room, food alert, event, bathroom, or printer, or select an item directly on the map.
3. Compare estimated occupancy across libraries, study spaces, and other campus locations to find a less crowded option.
4. A detail card shows the destination's location, useful attributes, description, and—where available—photos or an indoor-floor preview.
5. Select Navigate here to draw a route, or ask the campus assistant for a recommendation in natural language.
6. Change filters, camera presets, zoom, crowd glow, route visibility, or the rain scenario without leaving the map.

## Features

- Unified campus search — Find buildings, indoor rooms, events, free food, bathrooms, and printers from one search field. Press ⌘ K to jump to search.
- Interactive campus map — Select buildings and pins, zoom in or out, reset the view, and switch between the campus overview and featured-building cameras.
- Discovery layers — Show or hide free-food, event, bathroom, and printer pins independently.
- Occupancy insights — Compare how busy libraries, study spaces, and other campus locations are before deciding where to go. The current prototype visualizes simulated crowd activity and is designed to support live occupancy data.
- Nearby events — Discover events happening around campus, see when and where they take place, and navigate to them from the same map.
- Conversational campus assistant — Ask practical questions in everyday language and receive a destination or route recommendation on the map. For example:
  - “I'm running late—give me the fastest shortcut.”
  - “Which library is least crowded right now?”
  - “What events are happening near me?”
- Destination details — View building descriptions, floor information, amenity attributes, event times, food countdowns, and image galleries.
- Visual routing — Navigate here draws an active route and keeps the selected destination visible on the map.
- Indoor preview — Explore selectable demo rooms and switch floors in supported buildings before choosing a room destination.
- Campus context — Toggle simulated crowd glow and a rain scenario to see how the interface can adapt to changing conditions.
- Accessible interactions — Buildings, pins, rooms, controls, and search results include keyboard and screen-reader support.

## Run locally

No package installation or build step is required. From the repository root, start a local server:

python3 -m http.server 4173 --bind 127.0.0.1

Then open http://127.0.0.1:4173 (http://127.0.0.1:4173).

## Data notes

- Building footprints are a small local subset derived from OpenStreetMap and are attributed in the interface.
- Pins, occupancy and crowd activity, routes, and indoor room geometry are demonstration data unless the interface explicitly identifies a live data source.
- Indoor geometry is a product preview and is not blueprint-derived; it should not be used for emergency, accessibility, or safety-critical navigation.
- The app uses local assets and has no runtime image-service dependency.

## Integration

Selecting Navigate here dispatches a campus-pulse:navigate browser event. The event detail identifies the destination type and includes the relevant building, pin, room, floor, and coordinate data.

window.addEventListener("campus-pulse:navigate", ({ detail }) => {
  console.log(detail.destinationType, detail);
});
