# Del Mar Highlands Town Center, 1989–2026

A 3D reconstruction of Del Mar Highlands Town Center (Carmel Valley, San Diego) for every year from its opening to December 2026: buildings, terrain, parking, and the business behind each door, with a playlist for each year.

Everything is in one file, `index.html`. It needs no build step and no server code.

## Hosting on GitHub Pages

1. Create a repository and add `index.html` (and this README) at its root.
2. In the repository: **Settings → Pages → Build and deployment → Deploy from a branch**, choose `main` and `/ (root)`, and save.
3. After a minute the page is live at `https://<user>.github.io/<repo>/`.

The page loads three.js from cdnjs, OrbitControls from jsDelivr and the Barlow typeface from Google Fonts. Everything else (geometry, tenant records, playlists) is inside the file.

## Music

The page opens on a welcome screen: pick a year, keep or switch off the music, and press **Let's go**. Music is on by default. The **Music** pill, first in the toolbar, shows a live waveform while it plays. Tap it to open the playlist, where you can pause, skip, set the volume, or turn on the mall-acoustics filter and the plaza ambience. Pausing is remembered on that browser.

Each year has eight songs: national hits from Billboard's year-end chart plus San Diego radio (91X) favourites and local artists. They play as 30-second previews from Apple's public iTunes Search API, so no account or setup is needed. The music follows the year slider: move to another year while something is playing and the playlist changes after a moment. Links beside each song open it in Spotify or Apple Music.

Inside the Claude artifact viewer, outside audio is blocked, so there the card shows the list and links only.

## What is in the model

- **Years 1989–2026**, each shown as it stood at year's end. The slider's ticks mark construction and demolition.
- **297 tenancy records** for 256 businesses, each with dates, suite, a confidence grade and its sources.
- **Fly over**: a guided pass by every building, naming who was there that year.
- **Pins** merge into counted pins when they would collide; tap one to zoom in and separate them.
- **Touch controls** work as in a maps app: one finger moves the map; two fingers pinch to zoom, twist to turn, and slide up or down together to tilt. With a mouse: drag to move the map, right-drag (or Shift-drag) to turn and tilt, scroll to zoom toward the pointer.
- **Photos**: each business card lists dated photos of that business at the centre (350 entries for 147 businesses and landmarks). Openly licensed ones (KartaView street views, USDA aerials, Flickr and Wikimedia Commons under CC licences) are resized copies in `photos/`, shown with credit and licence. All-rights-reserved Flickr photos are shown through Flickr's own embed, so they stay on Flickr, credited and linked back. Newspaper and other photos appear as link previews built from each page's share image, the way a messaging app shows a shared link.
- **Sources & method** (top right) documents the research, the photographs used, the known limits and the open questions.

## Known limits, in short

- 1989–2002 rests on city tax certificates alone; chains are mostly missing from those years.
- No aerial photo exists before 1995 or after May 2024 in the sources used.
- The Wayback Machine could not be reached during research and the centre's own website refused automated requests, so "today" means "in the latest record found", not checked on site.
- Suite partitions, storey heights and a few outlines (Building AA, Building S) are schematic.

The full list is in the page under Sources & method.
