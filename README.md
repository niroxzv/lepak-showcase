# Lepak

**Find the fairest place in Singapore for a group of friends to meet.**

Live at **[www.lepaksg.com](https://www.lepaksg.com)** · TikTok **[@lepak.sg](https://www.tiktok.com/@lepak.sg)**

<p align="center">
  <img src="assets/search-car.gif" width="560" alt="The search spreading across Singapore's roads from four friends at once, then the meeting spot appearing">
  &nbsp;
  <img src="assets/search-phone.gif" width="230" alt="The same search on a phone">
</p>

Everyone adds where they're starting from. Lepak searches the road network (or the buses and trains) from all of them at once, and picks the meeting place where the **longest trip is as short as possible**, so nobody gets stuck with a 50-minute journey while everyone else travels 10. The search plays out live on the map: what you see spreading is the actual search, not a canned animation.

> The source code is private. This repo shows what Lepak does, how it works, and the problems that were worth solving. I'm happy to walk through the code on request.

---

## What it does

- **Up to 6 friends.** Add a starting point by address, postal code or HDB block, or pick it on the map.
- **Car or Bus & MRT.** Bus & MRT covers buses, MRT and LRT, with a leaving time: now, peak hour, daytime or evening.
- **Where to meet:** malls, MRT/LRT stations, hawker centres, food courts or cafés.
- **Two rules:**
  - **Fair for everyone** makes the longest trip as short as possible.
  - **Least total time** makes everyone's trips added together as short as possible.
- **The result:**
  - each friend's route and travel time
  - other spots nearby
  - directions in Google Maps
  - a share link
- **Accounts:**
  - Google sign-in and saved groups
  - invite links, where a friend types only their name and starting point

<p align="center">
  <img src="assets/phone.png" width="760" alt="Phone screens: the result in dark mode, the spot's card with each friend's travel time, and light mode">
</p>

## How it finds the spot

**One search from everyone at once.** Every friend's search shares a single priority queue, so the search always grows whichever trip is shortest so far. Roads are settled in order of travel time across all friends. The first junction that every friend has reached therefore has the smallest possible longest trip: any junction with a smaller one would have been reached by everyone earlier. The search stops right there, having only explored roads within that time, instead of searching the whole island once per friend. Ties go to the lowest total.

**Then a real place.** Meeting places near that junction are scored with the same rule, and the best one becomes the spot.

**All in the browser.** The search runs in a Web Worker on a compact binary graph built ahead of time. There's no server work per search, and the order in which roads are settled drives the animation directly.

The engine was checked against a Python `networkx` reference: 300 generated cases under both rules, then 100 cases on the real Singapore graph.

## Architecture

```mermaid
flowchart LR
  subgraph offline["Built ahead of time (Python)"]
    OSM["OpenStreetMap extract"] --> P["Data pipeline<br/>osmnx, networkx, shapely"]
    LTA["LTA DataMall<br/>bus stops, routes, frequencies"] --> P
  end
  P --> DATA["Compact binary graph<br/>+ map shapes (~3 MB gzipped)"]
  subgraph browser["In the browser"]
    DATA --> W["Search engine<br/>(TypeScript, Web Worker)"]
    W --> UI["React app<br/>canvas map, tile workers"]
  end
  subgraph cloud["Cloudflare"]
    F["Pages Functions"] --> DB[("D1 database<br/>users, groups, invites")]
    F --> OM["OneMap<br/>address search"]
  end
  UI --> F
  UI --> G["Google sign-in"]
```

| Part | Built with |
|---|---|
| Data pipeline | Python: osmnx, networkx, shapely, geopandas, scipy, pytest |
| Search engine | TypeScript, no dependencies, runs in a Web Worker |
| Web app | React, Zustand, Vite, TypeScript, Canvas 2D (no map library) |
| Server | Cloudflare Pages Functions, D1 (SQLite) |
| Sign-in | Google Identity Services |
| Testing | Vitest, pytest, a custom headless-browser harness (Chrome DevTools Protocol, WebDriver BiDi, Playwright WebKit) |

**Size of the problem:**
- 23,954 road junctions, 45,674 road links, 2,976 meeting places and 734 named places
- for Bus & MRT, 5,210 bus stops and about 800 bus services, plus every MRT and LRT line
- everything loads once, about 3 MB compressed

## Problems worth solving

### Bus & MRT times close to reality, without timetables

LTA publishes bus stops, routes and how often buses come, but not timetables. So:
- **Hop times:** 16,194 of the 26,076 bus hops are timed from sweeps of LTA's live bus arrival data. The rest come from a speed model fitted to those.
- **Accuracy:** checked against Google Maps on 170 real trips, each looked up twice. Lepak lands within 2 minutes of Google on about 30% of trips and within 5 minutes on 68%.
- **The ceiling:** Google's own answers for the same trips, 90 minutes apart, agree within 2 minutes only 71% of the time. Without timetables, which bus meets which train is noise no model can recover, so the remaining gap is mostly that.

<p align="center">
  <img src="assets/search-bus-mrt.gif" width="560" alt="A Bus and MRT search: bus routes in each friend's colour and train lines in their own colours">
</p>

### Bus routes that look right

LTA's route shapes double back at almost every stop, which drew spikes, hooks and loops. Each route is now:
- cut where its stops sit beside the road
- given stops snapped onto the road line once, shared by every route that uses them
- traced so that any stretch running back over itself cancels out

Sideways jogs at stops went from 6,819 to 596.

### A smooth map with no map library

The map is drawn on canvas: roads, land, and the search's lines baked into tiles by a pool of Web Workers.
- **During a pinch or drag**, the cached tiles only move by CSS transform.
- **The sharp redraw** lands within milliseconds of the fingers lifting.
- **Big searches** prepare their animation a few milliseconds per frame, so starting one never stalls the screen.

### iPhone Safari's canvas memory limit

Safari caps total canvas memory, and past the cap a new canvas quietly comes back unusable, which froze the animation on iPhones. The map now:
- checks every canvas it creates
- draws straight onto the main canvas when memory runs out
- drops old tiles first

This was tested by simulating 60 MB and 30 MB limits in WebKit.

### Bugs from real users

Friends testing on their iPhones found things no test caught:
- **"No animation at all":** iOS's Reduce Motion setting made Lepak skip the whole search animation. The spread draws lines in place rather than moving the screen, so it now always plays; only the camera moves become instant.
- **A black, over-zoomed map** after adding a friend: the map framed itself against a tall sheet. It was reproduced on the live site, hot-fixed and verified the same day.
- **The Google button showing twice** for a moment on iOS: Google's placeholder and its real button sat one above the other. They now share one spot.

## Testing

- **A headless browser suite** (Edge with touch, Firefox, iPhone WebKit). Its 56 checks cover:
  - gaps in map tiles
  - routes drawn at the right size and place
  - frame times while zooming during a search
  - canvases being reset by the browser
  - theme switches
  - plus phone-flow tests, impatient-tapping tests and pinch-sharpness timing
- **Unit tests:**
  - the search engine against a Python reference
  - the data pipeline (pytest)
  - the API
- **Releases:** every change goes to a test site first and is checked there before it goes live.

## Updates

Newest first. Friends' feedback shaped a lot of these.

### Update 3: easier for first-timers

**3.1 · 31 Dec 2026**
- MRT stations are now the default place to meet
- Search understands block numbers, unit numbers and short names
- After you add someone, you're back on the main page and can see they went in
- The phone's Back button closes what's open instead of leaving the site
- Undo after removing someone, and a Clear button on the plan
- Works better on slow or dropped internet

**3.0 · 31 Dec 2026**
- Opens on an empty plan, with an example search playing on the map behind it
- Trips are written out as steps: which bus or train, and from where
- Car or Bus & MRT is asked up front
- Plainer words and bigger buttons
- Come back later and your group's answer is already there

### Update 2: Bus & MRT and a new map

**2.4 · 16 Dec 2026**
- Smoother phone cards: the plan slides away during a search and comes back after
- One tap to start searching for a friend's place

**2.3 · 16 Dec 2026**
- Lighter, smoother map animation
- Repeat visits load about 7 KB instead of about 560 KB

**2.2 · 7 Dec 2026**
- Moved to lepaksg.com
- Fixes from friends testing on their iPhones

**2.1 · 6–7 Dec 2026**
- A layout made for phones, with cards you can drag
- Bus routes that follow the road properly

**2.0 · 5–6 Dec 2026**
- Bus & MRT, with buses, MRT, LRT and time of day
- Map rebuilt for smooth zooming

### Update 1: first version

**1.0 · 28–29 Nov 2026**
- From idea to live site in two days: real Singapore roads, the fair-spot search, accounts, saved groups and invite links

<p align="center">
  <img src="assets/desktop-bus-mrt.png" width="820" alt="Desktop: four friends meeting at Bishan MRT by Bus and MRT">
</p>

---

Map data © [OpenStreetMap](https://www.openstreetmap.org/copyright) contributors (ODbL). Bus data from LTA DataMall. Address search by OneMap, Singapore Land Authority.
