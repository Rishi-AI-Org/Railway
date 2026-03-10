# Indian Railway Empty Seat Calculator - Implementation Plan

## Problem Statement

Indian Railways wastes seat capacity due to partial bookings. Seat B1-22 might be booked A→C and E→G, while B1-24 is booked A→B and C→G. A traveler wanting B→E sees "no availability" — but could travel the full journey by taking B1-24 (B→C) then B1-22 (C→E). This tool finds such combinations.

---

## Research Findings: Why Chrome Extension is the Only Viable Approach

### No API Provides Seat-Level Data
| Source | Data Level | Seat Occupancy? |
|---|---|---|
| IRCTC (no public API) | N/A | No |
| RapidAPI IRCTC1 | Class-level ("5 seats in 3AC") | No |
| IndianRailAPI | Class-level counts | No |
| eRail API | Schedules, fares | No |
| NTES | Running status | No |

**Bottom line**: Every third-party API only tells you "5 seats available in 3AC" — none tells you WHICH seats are free or for WHICH segments. The only source of seat-level segment-wise data is the IRCTC Charts/Vacancy page itself.

### Where Seat-Level Data IS Available
- **IRCTC Charts/Vacancy page** (`irctc.co.in/online-charts/`) — after chart preparation
- Shows coach layout with color-coded seats (red=booked, green=vacant, yellow=partial)
- Segment-wise data format: `MMCT-DRD-Occupied`, `DRD-VAPI-Free`, etc.
- Accessible by train number + date (no PNR required)
- Chart prepared ~10 hours before departure (first chart), ~30 min before departure (final chart)
- TrainChart.in already parses this same data to show "hidden vacancies" — proving the concept works

### Legal Safety of Chrome Extension Approach
- **User is already logged in** and viewing the chart themselves
- **Extension reads DOM data** the user has already loaded — this is NOT scraping
- **No automated requests** to IRCTC servers — extension only processes what's on screen
- **All computation happens client-side** — no data leaves the browser
- **No IRCTC ToS violation** — we're not automating bookings, bypassing CAPTCHAs, or making unauthorized requests
- **Precedent**: Multiple tools (TrainChart.in, ChartVacancy.com, RailMitra) already parse chart data

### IRCTC Enforcement Context (Why We're Being Careful)
- IRCTC deactivated ~2.5 crore suspicious user accounts in Jan-May 2025
- An IIT graduate was arrested for building a Tatkal booking automation tool
- IRCTC strictly prohibits automated booking bots and CAPTCHA bypass
- **Our tool does NOT automate booking** — it only analyzes data the user already sees, making it fundamentally different from the prohibited tools

### Practical Booking Constraints Users Should Know
| Rule | Detail |
|---|---|
| Multi-segment booking is LEGAL | IRCTC's "Connecting Journey Booking" feature allows linking two PNRs |
| Monthly ticket limit | 12 tickets/month (Aadhaar-linked) or 6 (non-linked) |
| TTE authority | TTEs manage seat changes during journey; multiple tickets are valid |
| Seat change mid-journey | Physically changing seats is allowed and common |
| Chart availability window | Only ~10 hours before departure; limits how early users can plan |

---

## Costs

| Item | Cost |
|---|---|
| Development | $0 (all open source tools) |
| Chrome Web Store registration | $5 one-time |
| Hosting (if any web component added later) | Free (Vercel/Netlify free tier) |
| Domain (optional) | ~$10/year |
| Third-party APIs | Not needed |
| **Total MVP cost** | **$5** |

---

## Architecture

```
┌─────────────────────────────────────────────────┐
│              Chrome Extension                    │
│                                                  │
│  ┌────────────────┐    ┌─────────────────────┐  │
│  │ Content Script  │───>│  Algorithm Engine    │  │
│  │ (DOM Parser)    │    │  (Path Finder)      │  │
│  └────────────────┘    └─────────────────────┘  │
│         │                        │               │
│         v                        v               │
│  ┌────────────────┐    ┌─────────────────────┐  │
│  │ Extract seat    │    │  Injected UI Panel   │  │
│  │ occupancy from  │    │  (Results + Timeline │  │
│  │ IRCTC chart DOM │    │   visualization)     │  │
│  └────────────────┘    └─────────────────────┘  │
└─────────────────────────────────────────────────┘

All processing is 100% client-side. Zero server dependency.
No data leaves the user's browser.
```

### User Flow
1. User logs into IRCTC normally
2. User navigates to Charts/Vacancy page and views a train's chart
3. Extension icon lights up (detects chart page)
4. Extension parses all seat data from the page DOM
5. A floating panel appears: "Where do you want to travel?"
6. User selects "From: Station X" → "To: Station Y" from dropdowns
7. Algorithm runs instantly and shows:
   - Direct seat options (if any single seat is free for the full journey)
   - Multi-seat paths: "Take B1-24 from X→M, then B1-22 from M→Y" (1 seat change)
   - Ranked by fewest seat changes, with berth type preferences

---

## Tech Stack
- **Language**: TypeScript (strict mode)
- **Build Tool**: Vite (fast, great Chrome extension support)
- **UI Framework**: React + Tailwind CSS (for the injected panel)
- **Testing**: Vitest (fast, TypeScript-native)
- **Extension**: Chrome Manifest V3
- **Package Manager**: pnpm

---

## Detailed Implementation Plan

### Phase 1: Core Algorithm (No UI, No Extension — Pure Logic)

#### Step 1.1: Data Model & Types
**File**: `src/algorithm/types.ts`

```typescript
// Represents a station on the train's route
interface Station {
  code: string;        // e.g., "NDLS", "MMCT", "BPL"
  name: string;        // e.g., "New Delhi", "Mumbai Central"
  index: number;       // position in the route (0-based)
}

// The train's full route
interface TrainRoute {
  trainNumber: string;
  trainName: string;
  stations: Station[];  // ordered list
}

// One seat's occupancy information
interface SeatOccupancy {
  coach: string;          // e.g., "B1", "S4"
  seatNumber: number;     // e.g., 22
  berthType: "LB" | "MB" | "UB" | "SL" | "SU";
  // Which segments this seat is OCCUPIED for
  // Each pair is [fromStationIndex, toStationIndex]
  occupiedSegments: [number, number][];
}

// One leg of a recommended travel path
interface TravelLeg {
  coach: string;
  seatNumber: number;
  berthType: string;
  fromStation: Station;
  toStation: Station;
}

// A complete travel recommendation
interface TravelPath {
  legs: TravelLeg[];
  seatChanges: number;       // legs.length - 1
  coachChanges: number;      // number of times coach changes
  hasLowerBerth: boolean;    // preference indicator
}

// Algorithm input
interface FindPathInput {
  route: TrainRoute;
  seats: SeatOccupancy[];
  fromStationIndex: number;
  toStationIndex: number;
  preferences?: {
    maxSeatChanges?: number;
    preferredBerthTypes?: string[];
    preferSameCoach?: boolean;
  };
}

// Algorithm output
interface FindPathOutput {
  paths: TravelPath[];       // sorted best-first
  totalSeatsAnalyzed: number;
  totalFreeSegmentsFound: number;
}
```

#### Step 1.2: Core Path-Finding Algorithm
**File**: `src/algorithm/solver.ts`

**Algorithm Design**:

The problem maps to a shortest-path problem on a DAG (Directed Acyclic Graph):

1. **Compute free segments per seat**:
   - For each seat between user's origin and destination, invert the occupied segments to get free segments
   - Example: Seat occupied [0,3] and [5,8] on a 10-station route → free at [3,5] and [8,10]
   - Filter to only segments overlapping with user's journey

2. **Build a directed graph**:
   ```
   SOURCE → (seat, freeSegment starting at origin)
   (seat, freeSegment ending at station X) → (other_seat, freeSegment starting at X)
   (seat, freeSegment ending at destination) → SINK
   ```
   Edge weight = 1 (each edge = one seat change)

3. **BFS from SOURCE to SINK** gives minimum-seat-change paths

4. **Rank paths** by:
   - Primary: fewest seat changes
   - Secondary: fewest coach changes
   - Tertiary: berth type preference match
   - Quaternary: prefer longer continuous segments (less disruption)

**Complexity**: O(S × N) where S = seats (~1000), N = stations (~50). Sub-millisecond for typical trains.

#### Step 1.3: Comprehensive Tests
**File**: `src/algorithm/solver.test.ts`

Test scenarios:
```
1. TRIVIAL: Single seat free for full journey → returns 1-leg path
2. TWO-SEAT: Need exactly one seat change → returns 2-leg path
3. THREE-SEAT: Need two changes → returns 3-leg path
4. NO PATH: Fully booked, no combination works → returns empty
5. MULTIPLE OPTIMAL: Two different 2-leg paths exist → returns both
6. PREFER SAME COACH: 2-leg in same coach preferred over 2-leg across coaches
7. BERTH PREFERENCE: When multiple equal paths, prefer lower berth
8. EDGE - FIRST TO LAST: Journey = full route
9. EDGE - ADJACENT STATIONS: Journey = 1 segment only
10. LARGE SCALE: 1000 seats, 50 stations → still fast
```

---

### Phase 2: Chrome Extension — DOM Parser

#### Step 2.1: Reverse-Engineer IRCTC Chart Page Structure
**File**: `src/extension/parser.ts`

The IRCTC Charts/Vacancy page is a JavaScript SPA. After the user loads a chart:
- Coach list appears as clickable tabs/buttons
- Each coach shows a visual seat layout
- Each seat is a DOM element with:
  - Coach number
  - Seat/berth number
  - Berth type (LB/MB/UB/SL/SU)
  - Color coding (booked/vacant/partial)
  - On click/hover: shows passenger's from→to stations

**Parser strategy**:
1. Wait for chart to fully render (MutationObserver or polling)
2. Find all coach elements
3. For each coach, find all seat elements
4. For each seat, extract occupancy data
5. Build the route's station list from the chart header
6. Return structured `SeatOccupancy[]` data

**Note**: The exact DOM selectors will need to be determined by inspecting the live IRCTC page. The parser should be designed to be easily updatable if IRCTC changes their page structure.

#### Step 2.2: Extension Manifest
**File**: `extension/manifest.json`

```json
{
  "manifest_version": 3,
  "name": "Railway Seat Path Finder",
  "version": "1.0.0",
  "description": "Find available seat combinations for your train journey",
  "permissions": ["activeTab"],
  "content_scripts": [{
    "matches": ["*://www.irctc.co.in/online-charts/*"],
    "js": ["content.js"],
    "css": ["content.css"]
  }],
  "action": {
    "default_popup": "popup.html",
    "default_icon": "icon.png"
  }
}
```

Key: We only need `activeTab` permission — no broad permissions, no background scripts making requests.

#### Step 2.3: Content Script
**File**: `extension/content.ts`

- Detects when chart data is loaded on the page
- Triggers the parser
- Injects the UI panel into the page

---

### Phase 3: Chrome Extension — UI

#### Step 3.1: Injected Panel
**File**: `src/extension/panel.tsx`

A floating, draggable panel injected into the IRCTC page:

```
┌─────────────────────────────────┐
│  🚂 Seat Path Finder    [─] [×] │
├─────────────────────────────────┤
│                                  │
│  From: [Dropdown: Station List]  │
│  To:   [Dropdown: Station List]  │
│                                  │
│  Berth: [Any ▼] Coach: [Any ▼]  │
│                                  │
│  [🔍 Find Available Paths]       │
│                                  │
├─────────────────────────────────┤
│  ✅ Found 3 paths                │
│                                  │
│  Path 1 (0 seat changes):       │
│  ┌─ B1-22 (LB) ─────────────┐  │
│  │ Station C ──────> Station F│  │
│  └───────────────────────────┘  │
│                                  │
│  Path 2 (1 seat change):        │
│  ┌─ B1-24 (UB) ─────────────┐  │
│  │ Station C ──────> Station D│  │
│  └───────────────────────────┘  │
│          ↕ change at Station D   │
│  ┌─ B1-22 (LB) ─────────────┐  │
│  │ Station D ──────> Station F│  │
│  └───────────────────────────┘  │
│                                  │
│  Path 3 (2 seat changes):       │
│  ...                             │
└─────────────────────────────────┘
```

#### Step 3.2: Seat Timeline Visualization
**File**: `src/components/SeatTimeline.tsx`

Horizontal timeline showing the journey with seat assignments:

```
C ━━━━[B1-24 UB]━━━━ D ━━━━[B1-22 LB]━━━━ F
                    ↑ change here
```

---

## Project Structure

```
Railway/
├── src/
│   ├── algorithm/
│   │   ├── types.ts          # Data model interfaces
│   │   ├── solver.ts         # Core path-finding algorithm
│   │   ├── solver.test.ts    # Comprehensive tests
│   │   └── utils.ts          # Helper functions
│   ├── extension/
│   │   ├── parser.ts         # IRCTC DOM parser
│   │   ├── parser.test.ts    # Parser tests with mock HTML
│   │   ├── panel.tsx         # Injected UI panel
│   │   └── content.ts        # Content script entry point
│   └── components/
│       ├── SeatTimeline.tsx   # Journey timeline visualization
│       ├── PathCard.tsx       # Single path result card
│       └── StationDropdown.tsx # Station selector
├── extension/
│   ├── manifest.json          # Chrome extension manifest
│   ├── popup.html             # Extension popup
│   └── icons/                 # Extension icons
├── package.json
├── tsconfig.json
├── vite.config.ts             # Build config for extension
├── vitest.config.ts           # Test config
└── irctc_webbrowser_plan.md   # This file
```

---

## Build Order (Sequential Steps)

| # | What | Why |
|---|---|---|
| 1 | Project setup (pnpm, Vite, TypeScript, Vitest) | Foundation |
| 2 | `types.ts` — Data model | Everything depends on this |
| 3 | `solver.ts` — Core algorithm | The heart of the tool |
| 4 | `solver.test.ts` — Tests | Verify algorithm correctness |
| 5 | `parser.ts` — DOM parser skeleton | With mock HTML tests |
| 6 | `manifest.json` + `content.ts` — Extension shell | Can test on IRCTC page |
| 7 | `panel.tsx` — Injected UI | User-facing functionality |
| 8 | `SeatTimeline.tsx` — Visualization | Polish |
| 9 | Testing on live IRCTC page | Real-world validation |
| 10 | Chrome Web Store submission | Distribution |

---

## Future Enhancements (Post-MVP)

1. **OCR from screenshots**: User takes screenshot of chart → Tesseract.js extracts data (for users who can't use extension)
2. **Firefox extension**: Port to Firefox Add-ons
3. **Mobile companion**: React Native app where user manually inputs data
4. **Berth swap suggestions**: "If passenger X agrees to swap, you get a single seat for the full journey"
5. **Historical patterns**: Track which trains commonly have partial vacancies
6. **Notification**: Alert when chart is prepared for a saved train
7. **Multi-class support**: Combine different class seats (e.g., 3AC for part, 2AC for part)

---

## Key Technical Decisions

1. **Why Vite over Webpack?** Faster builds, better TypeScript support, simpler config for Chrome extensions
2. **Why React for injected panel?** Reusable components, good for the interactive UI; small bundle with tree-shaking
3. **Why BFS over Dijkstra?** All edges have weight 1 (one seat change), so BFS gives shortest path optimally
4. **Why client-side only?** Zero infrastructure cost, zero privacy concerns, zero legal risk
5. **Why Manifest V3?** Chrome requires V3 for new extensions; V2 is being deprecated

---

## Risks & Mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| IRCTC changes DOM structure | Parser breaks | Modular parser with version detection; easy to update selectors |
| Chart doesn't show segment data on initial load | Missing data | MutationObserver to wait for full render; fallback to manual input |
| Chrome Web Store rejects extension | Can't distribute | Distribute as unpacked extension + GitHub; clear description avoids ToS issues |
| Users confused by multi-ticket booking | Bad UX | Clear instructions in results: "Book these as separate tickets" with links |
| Very long routes (50+ stations) | Slow algorithm | Already O(S×N) which is fast; add progress indicator if needed |
| IRCTC adds anti-extension measures | Extension blocked | Fallback to manual input mode; OCR from screenshots |
