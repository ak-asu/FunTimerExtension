# Fun Timer Extension

A Manifest V3 Chrome/Edge browser extension that schedules timed animations — balloons or rockets — injected directly into any web page at a date and time you choose.

![JavaScript](https://img.shields.io/badge/JavaScript-ES2020-f7df1e?logo=javascript&logoColor=black)
![React](https://img.shields.io/badge/React-19-61dafb?logo=react&logoColor=black)
![Manifest V3](https://img.shields.io/badge/Manifest-V3-4285f4?logo=googlechrome&logoColor=white)
![License](https://img.shields.io/badge/License-ISC-green)

---

## Screenshots

| Configuration tab (filled) | Timers tab (populated) |
|:---:|:---:|
| ![Config filled in](screenshots/02-config-filled.png) | ![Timers list with three scheduled timers](screenshots/03-timers-populated.png) |

**Animations firing on a page** (overlay injected by the content script — page remains fully interactive):

| Balloons animation | Rockets animation |
|:---:|:---:|
| ![Balloon overlay mid-flight](screenshots/06-animation-balloons.png) | ![Rocket overlay mid-flight](screenshots/07-animation-rockets.png) |

---

## Overview

Fun Timer Extension lets you configure a named timer that fires at a specific date and time, then overlays a full-screen balloon or rocket animation on the active tab — or every open tab simultaneously. Timers persist across browser restarts via `chrome.storage` and `chrome.alarms`, and can be set to repeat. It is useful as a productivity nudge, a prank, or a scheduled visual reminder.

---

## Highlights

- **Scheduled animations via Chrome Alarms API** — timers survive browser restarts because they are backed by `chrome.alarms`, not `setTimeout`; the service worker re-registers all stored timers on install.
- **Cross-tab broadcast** — a single timer can inject animations into every open tab simultaneously using `chrome.scripting.executeScript` with dynamic content script injection.
- **Two distinct animation types** — balloons (`balloon1.svg`) and rockets (`rocket1.svg`) are rendered as DOM overlays with `z-index: 9997–9998` and `pointer-events: none`, so they never interrupt page interaction.
- **Repeat mode** — after firing, a timer can automatically reschedule itself, enabling recurring visual reminders without user intervention.
- **React 19 popup UI** — the extension popup is a tabbed React app (Configuration / Timers) built with Webpack 5 and Babel, keeping the UI layer cleanly separated from the extension runtime.
- **Region selection scaffold** — a `SnippingTool` component captures mouse-drag coordinates for scoped animation targeting (UI wired, backend hookable).

---

## Features

### Timer Management
- Create named timers with a datetime picker
- View all active timers sorted by scheduled time
- Delete individual timers or clear all at once
- Timers persist via `chrome.storage.local` and survive browser restarts

### Animations
- **Balloons** — 5 SVG balloons float upward from randomized horizontal positions with staggered animation delays
- **Rockets** — 5 SVG rockets launch upward in the same pattern
- Animations auto-remove from the DOM after 7 seconds
- Full-screen overlay with `pointer-events: none` — pages remain fully interactive

### Targeting
- Trigger on the active tab only, or broadcast to all open tabs
- Skips internal browser pages (`chrome://`, `edge://`) automatically

### Configuration
- Repeat toggle — timer reschedules itself after firing
- Region selector — full-screen or selected-region targeting (coordinate capture via drag-select overlay)

---

## Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| UI Framework | React 19 | Popup component tree and state management |
| Build Tool | Webpack 5 | Bundles React app; copies static extension assets to `dist/` |
| Transpiler | Babel (`@babel/preset-env`, `@babel/preset-react`) | ES module + JSX compilation |
| Extension Runtime | Chrome Extensions Manifest V3 | Service worker, alarms, storage, scripting APIs |
| Styling | CSS (vanilla) | Popup layout, animation keyframes |
| Animation Assets | SVG | `balloon1.svg`, `rocket1.svg` rendered as CSS background images |

---

## Architecture

```mermaid
flowchart TD
    subgraph Popup["Popup (React)"]
        CT[ConfigTab] -- "saveConfig()" --> MSG1
        TL[TimerListTab] -- "deleteTimer()" --> MSG2
    end

    MSG1["chrome.runtime.sendMessage\ncreateTimer"] --> BG
    MSG2["chrome.runtime.sendMessage\nremoveTimer"] --> BG

    subgraph BG["Background Service Worker"]
        BG1[onInstalled → loadTimers]
        BG2[chrome.alarms.onAlarm → triggerAnimation]
        BG3[chrome.storage.local]
        BG1 --> BG3
        BG2 --> BG3
    end

    BG2 -- "scripting.executeScript\n+ sendMessage TRIGGER_ANIMATION" --> CS

    subgraph CS["Content Script"]
        CS1[startBalloonsAnimation]
        CS2[startRocketsAnimation]
    end

    CS1 -- "DOM overlay, 7s TTL" --> Page[Any Web Page]
    CS2 -- "DOM overlay, 7s TTL" --> Page
```

---

## How It Works

1. **Configure** — Open the popup, enter a timer name, pick a datetime, choose an animation type (balloons or rockets), and set repeat/all-tabs options.
2. **Persist** — On "Add", the config is saved to `localStorage` (popup scope) and a `createTimer` message is sent to the background service worker, which stores the timer in `chrome.storage.local` and registers a `chrome.alarms` entry with the calculated delay in minutes.
3. **Survive restarts** — On extension install/update, `loadTimers` reads all stored timers from `chrome.storage.local` and re-registers their alarms, ensuring scheduled timers survive browser restarts.
4. **Fire** — When an alarm fires, the service worker reads the timer config, calls `triggerAnimation`, and — if repeat is enabled — immediately reschedules the alarm.
5. **Inject** — `triggerAnimation` uses `chrome.scripting.executeScript` to inject `contentScript.js` into the target tab(s), then sends a `TRIGGER_ANIMATION` message specifying the animation type.
6. **Render** — The content script creates a fixed-position DOM container, appends 5 animated SVG elements at random horizontal positions with staggered delays, and removes the container after 7 seconds.

---

## Setup

**Prerequisites:** Node.js 18+, a Chromium-based browser (Chrome or Edge)

```bash
# Clone
git clone https://github.com/ak-asu/FunTimerExtension.git
cd FunTimerExtension

# Install dependencies
npm install

# Build (outputs to dist/)
npm run build

# Development build with source maps
npm run build -- --mode=development
```

**Load in browser:**

1. Open `chrome://extensions/` (or `edge://extensions/`)
2. Enable **Developer mode**
3. Click **Load unpacked** and select the `dist/` folder

---

## Usage

**Creating a timer:**

1. Click the extension icon in the browser toolbar to open the popup
2. On the **Configuration** tab:
   - Enter a label (e.g., `Lunch break`)
   - Pick a date and time using the datetime picker
   - Select animation: `Balloons` or `Rockets`
   - Choose **Full Screen** or **Selected Region**
   - Toggle **Repeat** to reschedule after firing
   - Toggle **Trigger on all tabs** to broadcast across every open tab
3. Click **Add** to register the timer

**Managing timers:**

- Switch to the **Timers** tab to see all scheduled timers sorted by time
- Click **Delete** on any timer to cancel it immediately
- Click **Delete All** to clear every timer and stop all alarms

**What fires:**

When the scheduled time arrives, 5 SVG balloons or rockets appear across the page, float upward over 5 seconds, and disappear after 7 seconds — without blocking any interaction on the page.

---

## Key Decisions

| Decision | Rationale | Tradeoff |
|---|---|---|
| `chrome.alarms` over `setTimeout` | Alarms persist through service worker suspension and browser restarts; `setTimeout` in a service worker is unreliable | Alarms have a minimum 1-minute resolution |
| Manifest V3 service worker | Required for modern Chrome extensions; improves security and resource efficiency | Service workers can suspend, requiring alarm-based scheduling instead of long-running background pages |
| Dynamic content script injection via `scripting.executeScript` | Avoids permanently injecting scripts on all pages at load time; scripts only run when an animation is triggered | Adds a round-trip between background and content script per trigger |
| SVG assets as CSS background images | Simple, scalable, no canvas or WebGL dependency | Animation variety is limited to CSS keyframe transforms |
| React for the popup | Keeps the UI declarative and easy to extend with new timer options | Adds Webpack/Babel build overhead for a relatively small popup surface |

---

## Innovation / Notable Work

The most technically interesting aspect is the **alarm persistence and recovery pattern**: on every install/update event, the service worker reads `chrome.storage.local` and re-registers all stored timers as `chrome.alarms`. This means a timer set for next Tuesday will still fire even if the user restarts their machine — a non-obvious requirement for this class of extension that most prototype implementations miss.

The **cross-tab broadcast** path is also worth noting: rather than assuming a content script is already loaded, the background script calls `scripting.executeScript` to inject it fresh before sending the `TRIGGER_ANIMATION` message. This defensive injection pattern avoids silent failures on tabs that were opened before the extension was installed.

The `SnippingTool` component shows forward-looking architecture: it captures a drag-select bounding box via a full-viewport overlay (`z-index: 10000`, `cursor: crosshair`) and returns pixel coordinates through a callback, laying the groundwork for spatially scoped animation rendering without relying on any external library.

---

## About

Built to explore the full Manifest V3 extension architecture — service workers, the alarms API, cross-context messaging, and dynamic script injection — while keeping the user-facing experience lighthearted. The project demonstrates how to bridge a React popup UI with a persistent background runtime in a way that survives browser restarts and cross-tab scenarios.
