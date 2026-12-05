# Del Mar Highlands Town Center, 1989–2026

A 3D reconstruction of Del Mar Highlands Town Center (Carmel Valley, San Diego) for every year from its opening to December 2026: buildings, terrain, parking, and the business behind each door, with a playlist for each year.

Everything is in one file, `index.html`. It needs no build step and no server code.

## Hosting on GitHub Pages

1. Create a repository and add `index.html` (and this README) at its root.
2. In the repository: **Settings → Pages → Build and deployment → Deploy from a branch**, choose `main` and `/ (root)`, and save.
3. After a minute the page is live at `https://<user>.github.io/<repo>/`.

The page loads three.js from cdnjs, OrbitControls from jsDelivr and the Barlow typeface from Google Fonts. Everything else (geometry, tenant records, playlists) is inside the file.

## Music

The playlist card (♪ Playlist) lists eight songs for the chosen year: national hits from Billboard's year-end chart plus San Diego radio (91X) favourites and local artists. On a self-hosted copy it can also play them, three ways.

| Source | Needs | What plays |
|---|---|---|
| **Previews** | Nothing | 30-second clips from Apple's public iTunes Search API, run through a filter that makes them sound like a shopping-centre sound system. "Plaza ambience" adds a quiet bed of crowd, traffic and fountain noise. |
| **Spotify** | A Spotify Premium account and a free Client ID | Full tracks through Spotify's Web Playback SDK. |
| **Apple Music** | An Apple Music subscription and a MusicKit developer token | Full tracks through MusicKit on the Web. |

The music follows the year slider: move to another year while something is playing and the playlist changes after a moment.

### Spotify setup

1. Go to <https://developer.spotify.com/dashboard>, create an app, and tick **Web API** and **Web Playback SDK**.
2. Under **Redirect URIs** add the exact address of your page, including the trailing slash, for example `https://<user>.github.io/<repo>/`.
3. While the app is in development mode, add each Spotify account that will use it under **User Management**.
4. Copy the **Client ID** (not the secret; the page uses the PKCE flow and never needs a secret).
5. Either paste it into `index.html` near the top:

   ```html
   window.DMH_CONFIG={spotifyClientId:'YOUR_CLIENT_ID',appleDeveloperToken:''};
   ```

   or leave that empty and enter the Client ID in the playlist card when you choose Spotify. It is then kept in that browser's local storage only.

Choosing **Spotify** in the card sends you to Spotify to sign in and brings you back to the year you were on.

### Apple Music setup

1. You need an Apple Developer Program membership. Create a **Media ID** and a **MusicKit private key** under Certificates, Identifiers & Profiles.
2. Sign a developer token (a JWT, ES256, valid for up to six months) with that key. Add an `origin` claim listing your page's origin (for example `["https://<user>.github.io"]`) so the token only works there.
3. Put the token in `DMH_CONFIG.appleDeveloperToken`, or paste it into the playlist card when you choose Apple Music.

A developer token in a web page is visible to anyone who views the source. That is how MusicKit on the Web is designed to work; the `origin` claim is what limits its use. The token expires, so it has to be replaced at least every six months.

### Things to know

- Full tracks from Spotify and Apple Music play through each service's own player, unaltered. The "mall acoustics" filter applies to previews only, because the services' terms do not allow their streams to be processed, and their players do not expose the audio.
- Browsers only start audio after a click, so the first play always needs one.
- Three of the 304 songs have no Apple Music match; the card skips them or falls back to a search.
- Inside the Claude artifact viewer, outside audio and sign-in are blocked. There the card shows the list and links only.

## What is in the model

- **Years 1989–2026**, each shown as it stood at year's end. The slider's ticks mark construction and demolition.
- **297 tenancy records** for 256 businesses, each with dates, suite, a confidence grade and its sources.
- **Fly over**: a guided pass by every building, naming who was there that year.
- **Pins** merge into counted pins when they would collide; tap one to zoom in and separate them.
- **Touch controls** work as in a maps app: one finger moves the map; two fingers pinch to zoom, twist to turn, and slide up or down together to tilt. With a mouse: drag to orbit, right-drag to move, scroll to zoom.
- **Sources & method** (top right) documents the research, the photographs used, the known limits and the open questions.

## Known limits, in short

- 1989–2002 rests on city tax certificates alone; chains are mostly missing from those years.
- No aerial photo exists before 1995 or after May 2024 in the sources used.
- The Wayback Machine could not be reached during research and the centre's own website refused automated requests, so "today" means "in the latest record found", not checked on site.
- Suite partitions, storey heights and a few outlines (Building AA, Building S) are schematic.

The full list is in the page under Sources & method.
