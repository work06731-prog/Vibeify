<div align="center">

# 🎵 VIBEIFY

### FEEL THE MUSIC.

**Your Music. Your Vibe. Your World.**

Vibeify is a modern music streaming experience designed for people who live and breathe music.<br/>
Discover songs, explore artists, enjoy personalized music experiences, and experience your<br/>
favourite tracks in a beautiful interface.

<br/>

<a href="https://vibeifymusic.vercel.app/">
  <img src="https://img.shields.io/badge/OPEN_VIBEIFY-1DB954?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Open Vibeify" height="34" />
</a>

<br/><br/>

<img src="https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white" alt="HTML5" />
<img src="https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white" alt="CSS3" />
<img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
<img src="https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black" alt="Firebase" />
<img src="https://img.shields.io/badge/PWA-5A0FC8?style=for-the-badge&logo=googlechrome&logoColor=white" alt="PWA" />
<img src="https://img.shields.io/badge/GitHub-Vibeify-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Repository" />

<br/><br/>

> **“Good music apps get out of the way. Everything you need is one tap away — play, next, like, search. Nothing else competes for attention.”**

</div>

---

<div align="center">

| 🎧 **13** hand-tuned themes | ⚡ **0** frameworks · **0** build steps | 🎼 **4** canvas timeline styles | 📦 **1** HTML file |
|:---:|:---:|:---:|:---:|
| Tune the look to your mood | Open it and it just runs | Wave · Bars · Dots · Line | The whole product in one place |

</div>

---

## 📖 About Vibeify

**Vibeify is a dark, distraction-free music player that treats music as the main character.**

Most streaming interfaces bury playback under endless shelves and banners. Vibeify takes the opposite route: a single, calm surface where discovery is generous but never loud — and where the player is always one glance away.

**Why it exists.** Vibeify began as a deliberate constraint: *one HTML file, no clutter, music that looks as good as it sounds.* No bundler, no framework, no runtime to babysit. Every gradient, shadow, spring and type pairing in the interface was shaped by hand — which is why the app feels like a product rather than a template.

**What that gives you:**

- **Beautiful discovery** — curated rows, artwork-forward tiles and editorial categories instead of an overwhelming wall of content.
- **A player worth looking at** — artwork-tinted Now Playing, a canvas timeline that animates with the track, and controls that respond instantly.
- **A listening profile that learns** — likes, history and a weighted taste model quietly shape what you see next.
- **The same experience everywhere** — a responsive layout for desktop, tablet and phone, plus installable full-screen mode on mobile.

---

## ✨ Features

<table>
<tr>
<td width="50%" valign="top">

### 🎵 Music Discovery

- Search **songs, albums, artists and playlists** from one bar
- Recent searches remembered on your device
- Editorial **Explore** shortcuts — Bollywood, Punjabi, English Hits, Lo-Fi, Romantic, Indie
- Artist-led browsing with top tracks and albums
- Artwork-forward tiles for albums and playlists

</td>
<td width="50%" valign="top">

### 🔥 Only Bangers

- A dedicated **endless** feed of hits
- Filter chips: All · Bollywood · Punjabi · English · Party
- **Infinite scroll** — the next batch loads before you reach the bottom
- **Play all** and **Shuffle** in one tap
- "Not interested" to skip a track and never see it again

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🎧 Music Player

- Play / pause, previous, next
- **Shuffle** and **Repeat**
- Canvas **seek bar** with four visual styles
- Volume slider and mute
- Full-screen **Now Playing** with artwork backdrop
- **Queue panel** ("Up next") with track count
- **Media Session** support — lock-screen and notification controls
- Resume the last track you were playing, from where you left off

</td>
<td width="50%" valign="top">

### ❤️ Personal Music Experience

- **Liked Songs** library
- Listening **history** and played-track tracking
- Profile with stats: liked songs, songs played, artists
- **Made for you**, **Daily Mix**, **Discover Weekly**, **Hidden gems**
- **Because you listen to…** and **Similar to "…"** rows
- Taste profile that adapts to what you actually play

</td>
</tr>
<tr>
<td width="50%" valign="top">

### ☁️ Authentication & Cloud Sync

- **Continue with Google**
- **Email + password** sign-up and sign-in
- **Guest mode** — full app, nothing leaves your device
- Firebase-powered authentication
- Firebase **Realtime Database** sync of likes, history and taste
- Guest → account merge, and safe sign-out back to guest data

</td>
<td width="50%" valign="top">

### 🎨 Personalization

- **13 colour themes** — Graphite, Aurora, Sunset, Forest, Ocean, Rose, Mono, Midnight, Cherry, Sand, Mint, Lavender, Cyber
- **Smooth transitions** — fade between tracks
- **Volume normalizer** to even out loud and quiet songs
- **4 timeline styles** — Wave, Bars, Dots, Line
- Reduced-motion support for comfortable viewing

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📱 Progressive Web App

- **Installable** — "Install on this device" inside Settings
- Home-screen icon and full-screen app experience
- Registers a service worker for an offline-ready shell
- Apple mobile web-app meta tags for iOS

</td>
<td width="50%" valign="top">

### 🪄 The Details

- Animated **video splash** on load
- A dedicated **Only Bangers** world — its own palette and transition
- Ambient ember particles in the background
- **Keyboard shortcuts** for hands-on-keyboard listening
- **Connection test** in Settings for the music API

</td>
</tr>
</table>

---

## 🛠 Technology Stack

Everything below is what the source actually uses — no frameworks, no bundler, no server of its own.

| Layer | Technology | How Vibeify uses it |
|:---|:---|:---|
| **Markup** | HTML5 | Semantic shell, meta/PWA tags, hash-based routing |
| **Styling** | CSS3 | Hand-written design system — custom properties, 13 theme palettes, grid, container-relative type, `prefers-reduced-motion` |
| **Logic** | Vanilla JavaScript (ES modules) | All rendering, routing, state and playback — zero dependencies |
| **Rendering** | Canvas 2D | Four animated seek-bar styles drawn per frame |
| **Audio** | HTML5 `<audio>` + Web Audio | Playback, volume, fade transitions, normalizer |
| **OS controls** | Media Session API | Play, pause and skip from lock screen or notification shade |
| **Auth** | Firebase Authentication | Google sign-in, email/password, session persistence |
| **Data** | Firebase Realtime Database | Per-user likes, history and taste profile |
| **Music data** | JioSaavn-powered API | Search, metadata and 320 kbps stream URLs |
| **API host** | Cloudflare Worker | Edge-deployed proxy in front of the music API |
| **PWA** | Web App Manifest + Service Worker + install prompt | Installable, full-screen app experience |
| **Typography** | Google Fonts — *Instrument Serif* & *Plus Jakarta Sans* | Editorial display type with a modern UI face |
| **Media** | `animation.mp4`, `banger-splash.gif` | Splash intro and Only Bangers transition |

<div align="center">

<img src="https://img.shields.io/badge/No_framework-No_build_step-1DB954?style=flat-square" alt="No framework, no build step" />
<img src="https://img.shields.io/badge/Single_file-index.html-1572B6?style=flat-square" alt="Single file" />

</div>

---

## 🧭 How It Works

Vibeify is a **single-page, single-file application**. `index.html` owns the markup, the styles and the logic; a hash router swaps views (`#/home`, `#/search`, `#/bangers`, …) without a page reload, and one `<audio>` element drives every player surface in the app.

### Music discovery & playback

```mermaid
flowchart LR
    U(["👤 Listener"]) --> FE["Vibeify Frontend<br/>index.html"]
    FE -->|"GET /api/search/*<br/>/api/songs/:id<br/>/api/playlists"| API["Music API<br/>Cloudflare Worker"]
    API -->|"JSON: metadata, artwork,<br/>320 kbps stream URL"| FE
    FE --> PL["🎧 Player<br/>queue · shuffle · repeat · seek"]
    PL --> AU["HTML5 audio +<br/>Web Audio"]
```

### Accounts & personal data

```mermaid
flowchart LR
    U(["👤 Listener"]) --> AUTH["Auth sheet<br/>Google · Email · Guest"]
    AUTH --> FA["🔥 Firebase<br/>Authentication"]
    FA --> RTDB[("Firebase<br/>Realtime Database")]
    RTDB --> DATA["users/{uid}<br/>liked · recent · completed · taste"]
    DATA --> SYNC["☁️ Personal sync"]
    SYNC --> FE["Vibeify Frontend"]
    AUTH -.->|"Guest mode"| LOCAL[("localStorage<br/>this device only")]
```

### The path of a play

```mermaid
sequenceDiagram
    autonumber
    participant L as Listener
    participant V as Vibeify
    participant A as Music API
    participant P as Player

    L->>V: Tap a track
    V->>V: Update queue + Now Playing
    V->>A: GET /api/songs/:id
    A-->>V: Metadata + best stream URL
    V->>P: Load audio, fade in
    P-->>V: timeupdate
    V->>V: Redraw canvas timeline
    V->>V: Record taste signal, push to history
```

<details>
<summary><b>🔬 Engineering notes — what's actually under the hood</b></summary>

<br/>

- **Design tokens, not overrides.** A single set of CSS custom properties defines surfaces, text, accents and gradients. A theme only swaps the palette; layout never shifts between themes.
- **Four timeline renderers.** The seek bar is a canvas that can draw as a sine wave, a bar spectrum, a dot field or a plain line — all driven by the same ratio setter.
- **Weighted taste model.** Playback events (play, complete, like, skip, "not interested") feed a scored profile that ranks artists and seeds the personalized rows.
- **Daily Mix caching.** A date-keyed cache keeps the mix stable for the day instead of reshuffling on every visit.
- **Graceful account switching.** Guest data is snapshotted, merged into an account once (guarded by a flag), and restored on sign-out so nobody loses their library.
- **Resilient backend wiring.** Firebase SDK versions are tried in order, and Realtime Database URLs are probed across regions until one answers.
- **Honest failure states.** Every Firebase and API error maps to a human sentence — and the app keeps working offline with local data.

</details>

---

## 🚀 Installation & Setup

Vibeify needs **no build step and no dependencies**. You only need a static file server — a plain `file://` open will not work because the app uses ES modules, hash routing and a service worker.

### 1. Get the project folder

Clone your copy of the project, or download the folder from your repository:

```bash
git clone <your-repository-url>
cd <project-folder>
```

### 2. Run it locally

```bash
# Python 3 (preinstalled on macOS and most Linux distros)
python3 -m http.server 8080
```

Then open **http://localhost:8080**.

<details>
<summary><b>Other ways to serve the folder</b></summary>

<br/>

```bash
# Node
npx serve .

# VS Code
Right-click index.html → "Open with Live Server"
```

</details>

### 3. Configure Firebase (optional)

Vibeify runs fully in **guest mode** with no configuration. To enable accounts and cloud sync, point it at your own Firebase project:

1. Create a project in the [Firebase Console](https://console.firebase.google.com/).
2. **Authentication → Sign-in method** — enable **Google** and **Email/Password**.
3. **Realtime Database** — create a database and note its URL.
4. Copy your web app config and replace the `FIREBASE_CONFIG` object near the top of the accounts section in `index.html` (search for `var FIREBASE_CONFIG`):

   ```js
   var FIREBASE_CONFIG = {
     apiKey: "YOUR_API_KEY",
     authDomain: "YOUR_PROJECT.firebaseapp.com",
     projectId: "YOUR_PROJECT_ID",
     storageBucket: "YOUR_PROJECT.appspot.com",
     messagingSenderId: "YOUR_SENDER_ID",
     appId: "YOUR_APP_ID"
   };
   ```

5. If your database lives outside the default region, put your URL first in `RTDB_CANDIDATES` (search for `var RTDB_CANDIDATES`) — the app tries each URL until one responds.
6. **Authentication → Settings → Authorized domains** — add `localhost` and your deployment domain (for example `your-app.vercel.app`).

> [!IMPORTANT]
> The Firebase values currently in the file belong to the Vibeify project. **Use your own project** for a fork — and never commit private keys, service-account JSON or database secrets. Vibeify only needs the public web config, and your database access must be protected by Realtime Database security rules.

### 4. Required assets

Keep these files next to `index.html`, since the app references them by relative path:

| File | Role | Required? |
|:---|:---|:---:|
| `index.html` | The entire application | ✅ Yes |
| `animation.mp4` | Splash intro video on first load | Optional — the splash falls back gracefully |
| `banger-splash.gif` | Transition art when entering Only Bangers | Optional |
| `manifest.json` | Web App Manifest for installability | Recommended for PWA |
| `sw.js` | Service worker for the installable, offline-friendly shell | Recommended for PWA |
| `apple-touch-icon.png` | Home-screen icon on iOS | Recommended for PWA |

> The app registers `sw.js` and loads `manifest.json`; if either is missing, the app still runs, but the **Install** option and offline shell won't be available.

### 5. Deploy

<table>
<tr><td width="50%" valign="top">

**▲ Vercel** (used for the live site)

1. Push the repo to GitHub.
2. **Add New → Project** and import the repository.
3. Framework preset: **Other**. No build command, no output directory — the root is served as static files.
4. Deploy, then add the new domain to Firebase **Authorized domains**.

</td><td width="50%" valign="top">

**🐙 GitHub Pages**

1. **Settings → Pages**.
2. Source: **Deploy from a branch** → `main` → `/ (root)`.
3. Open `https://<user>.github.io/<repo>/`.
4. Add that domain to Firebase **Authorized domains** if you use accounts.

</td></tr>
</table>

---

## 🔌 API Information

Vibeify reads all music metadata and streams from a **JioSaavn-powered API**, served through a Cloudflare Worker:

```text
https://saavn-extension.work06731.workers.dev
```

The worker is a thin edge proxy: Vibeify sends a plain query, and the worker returns normalised JSON — titles, artists, artwork sizes and stream URLs. The player then picks the best available stream (preferring **320 kbps**) and the sharpest artwork.

| Endpoint | Purpose |
|:---|:---|
| `GET /api/search/songs?query=&page=&limit=` | Search tracks |
| `GET /api/search/albums?query=&page=&limit=` | Search albums |
| `GET /api/search/artists?query=&page=&limit=` | Search artists |
| `GET /api/search/playlists?query=&page=&limit=` | Search playlists |
| `GET /api/songs/:id` | Full track details and stream URL |
| `GET /api/songs/:id/suggestions?limit=` | Related tracks ("Similar to…") |
| `GET /api/artists/:id` | Artist profile, top songs, albums |
| `GET /api/artists/:id/songs?page=&limit=` | Paginated artist catalogue |
| `GET /api/playlists?id=&limit=` | Playlist contents |
| `GET /api/albums?id=` | Album contents |

> [!NOTE]
> The API is a **public, read-only music source**. No Firebase private configuration, authentication tokens or secret keys are exposed by the frontend — the Firebase web config it carries is public by design, and access is enforced by your database rules.

---

## 🗂 Project Structure

```text
Vibeify/
│
├── index.html          # 🎵 The entire app — markup, styles and logic in one file
├── animation.mp4       # 🎬 Splash intro played on first load
├── banger-splash.gif   # 🔥 Transition art for the Only Bangers world
└── README.md           # 📖 You are here
```

Inside `index.html`, the file is organised top-to-bottom in the order it runs:

| Section | What lives there |
|:---|:---|
| `<head>` | Meta tags, PWA tags, fonts, theme colour |
| `<style>` | Design tokens, 13 theme palettes, components, responsive rules |
| Markup | Splash, sidebar, top bar, player, queue, Now Playing, settings, auth sheet |
| Utilities | Storage helpers, formatters, normalisers, API client |
| Features | Search, collections, artist pages, Bangers, personalized rows |
| Accounts | Firebase bootstrap, auth flows, cloud sync, guest merge |
| Router & wiring | Hash routing, keyboard shortcuts, PWA install, splash |

---

## ⌨️ Keyboard Shortcuts

| Keys | Action |
|:---|:---|
| <kbd>Space</kbd> | Play / pause |
| <kbd>/</kbd> | Jump to search |
| <kbd>Shift</kbd> + <kbd>←</kbd> | Previous track |
| <kbd>Shift</kbd> + <kbd>→</kbd> | Next track |
| <kbd>←</kbd> / <kbd>→</kbd> | Seek 5 seconds (when the timeline is focused) |

---

## 🗺 Roadmap

### ✅ Completed

- [x] Single-file architecture — no framework, no build step
- [x] Hash router with Home, Search, Liked, Only Bangers, Profile and About views
- [x] Search across songs, albums, artists and playlists, with recent searches
- [x] Album, artist and playlist detail pages
- [x] Curated discovery rows across Indian and global listening moods
- [x] Only Bangers — endless feed with mood filters, Play all and Shuffle
- [x] Full player: play/pause, prev/next, shuffle, repeat, seek, volume, mute
- [x] Queue panel and full-screen Now Playing with artwork backdrop
- [x] Canvas timeline with four styles — Wave, Bars, Dots, Line
- [x] Liked Songs, listening history and a stats-driven profile
- [x] Personalized rows: Made for you, Daily Mix, Discover Weekly, Hidden gems, Because you listen to…
- [x] Weighted taste model with "Not interested" feedback
- [x] Google and email/password authentication, plus guest mode
- [x] Firebase Realtime Database sync of likes, history and taste
- [x] Guest → account merge and safe sign-out
- [x] 13 themes, fade transitions, volume normalizer
- [x] Installable PWA with full-screen experience
- [x] Keyboard shortcuts and connection test

### 🚧 Planned improvements

- [ ] Richer recommendations with better cold-start suggestions for new listeners
- [ ] Smarter discovery — mood and tempo-aware browsing
- [ ] Deeper personalization: more control over what shapes the taste profile
- [ ] Enhanced mobile experience — gesture-based navigation and refined compact layouts
- [ ] Playback enhancements — crossfade tuning and finer equalizer control

### 🔮 Future possibilities

- [ ] Offline caching of favourite tracks for the installed app
- [ ] Synced lyrics view
- [ ] Shared playlists and collaborative queues
- [ ] Sleep timer and listening statistics over time

> Planned items are **not** available yet — the list above is a direction, not a feature claim.

---

## 🤝 Contributing

Vibeify is a personal project, but contributions, ideas and bug reports are genuinely welcome.

```bash
# 1. Fork the repository on GitHub, then:
git clone <your-fork-url>
cd <project-folder>

# 2. Create a focused branch
git checkout -b feat/your-improvement

# 3. Make your change and check it locally
python3 -m http.server 8080

# 4. Commit and push
git add .
git commit -m "feat: describe your change"
git push origin feat/your-improvement
```

Then open a **pull request** against `main` with:

- **What** you changed and **why**
- Screenshots or a short recording for UI changes
- Confirmation that it works on both desktop and a narrow mobile viewport

**House rules**

- Keep it dependency-free — the single-file, no-build philosophy is the point.
- Match the existing design language: tokens, spacing, motion and tone.
- Test both **guest mode** and a **signed-in** session if you touch accounts.
- One concern per pull request; describe behaviour changes clearly.

Found a bug or have an idea? Open an issue on the project's issue tracker — clear steps to reproduce help a lot.

---

## ⚠️ Disclaimer

Vibeify is an **independent, unofficial project** built for learning and for the love of music. It is **not affiliated with, endorsed by, or sponsored by Spotify, JioSaavn, or any music label, artist or rights holder.** Any resemblance in interface conventions is stylistic homage only.

All songs, artwork, metadata and trademarks belong to their respective owners. Vibeify does not host, store or distribute any audio files — it only displays data and streams returned by a third-party, publicly available API. Music availability, quality and licensing are entirely controlled by those rights holders, so tracks may appear, change or disappear without notice.

If you are a rights holder and would like content removed, please reach out through the project's issue tracker and it will be handled promptly.

**Please support the artists you love on their official platforms.**

---

<div align="center">

### Made with ❤️ and a passion for music.

**Vibeify — FEEL THE MUSIC.**

**Built by Krishna.**

<br/>

<a href="https://vibeifymusic.vercel.app/">
  <img src="https://img.shields.io/badge/Live_Website-1DB954?style=flat-square&logo=vercel&logoColor=white" alt="Live Website" />
</a>

<br/><br/>

<sub>© 2026 Vibeify · An independent project by Krishna</sub>

</div>
