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
- Accessible by train number + date (no PNR required)
- Chart prepared ~10 hours before departure (first chart), ~30 min before departure (final chart)
- TrainChart.in already parses this same data to show "hidden vacancies" — proving the concept works

### CONFIRMED: IRCTC Internal API Response Format (Verified from Live Data)

The IRCTC Charts/Vacancy page fetches berth-level data via internal API. Clicking "Berth Details" triggers an XHR request that returns JSON in this exact format:

```json
{
  "bdd": [
    {
      "cabinCoupe": null,
      "cabinCoupeNameNo": "1",
      "berthCode": "M",
      "berthNo": 2,
      "from": "NGP",
      "to": "PUNE",
      "bsd": [
        {"splitNo": 1, "from": "NGP", "to": "ANG", "quota": "HP", "occupancy": true},
        {"splitNo": 2, "from": "ANG", "to": "PUNE", "quota": "GN", "occupancy": false}
      ],
      "quotaCntStn": null,
      "enable": true
    }
  ],
  "coachName": "G1",
  "error": null
}
```

**Field Definitions**:
| Field | Description |
|---|---|
| `bdd` | Berth Detail Data — array of all berths in one coach |
| `bdd[].berthNo` | Berth number (1-80 typically) |
| `bdd[].berthCode` | `L`=Lower, `M`=Middle, `U`=Upper, `R`=Side Lower, `P`=Side Upper |
| `bdd[].cabinCoupeNameNo` | Cabin/coupe group number |
| `bdd[].from` / `bdd[].to` | Full route extent for this berth |
| `bdd[].bsd` | **Berth Split Data — THE KEY DATA: segment-wise occupancy** |
| `bsd[].splitNo` | Segment order (1, 2, 3...) |
| `bsd[].from` / `bsd[].to` | Station codes for this segment |
| `bsd[].occupancy` | `true` = occupied, `false` = **FREE** |
| `bsd[].quota` | Booking quota (GN=General, HP=Handicapped, SS=Special, TTE, LD, SFW) |
| `coachName` | Coach identifier (e.g., "G1", "B1", "S4") |

**This is perfect data for our algorithm.** Each berth's `bsd` array gives us exact segment-wise occupancy, which is exactly what we need to compute multi-seat travel paths.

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
// ===== RAW IRCTC API TYPES (matches actual API response) =====

// One segment's occupancy within a berth
interface BerthSplitData {
  splitNo: number;       // segment order (1, 2, 3...)
  from: string;          // station code, e.g., "NGP"
  to: string;            // station code, e.g., "ANG"
  quota: string;         // "GN" | "HP" | "SS" | "TTE" | "LD" | "SFW" etc.
  occupancy: boolean;    // true = occupied, false = FREE
}

// One berth's complete data from the API
interface BerthDetailData {
  cabinCoupe: string | null;
  cabinCoupeNameNo: string;
  berthCode: string;     // "L" | "M" | "U" | "R" | "P"
  berthNo: number;       // berth number (1-80)
  from: string;          // route start station
  to: string;            // route end station
  bsd: BerthSplitData[]; // segment-wise occupancy
  quotaCntStn: string | null;
  enable: boolean;
}

// API response for one coach
interface CoachChartResponse {
  bdd: BerthDetailData[];
  coachName: string;     // e.g., "G1", "B1"
  error: string | null;
}

// ===== ALGORITHM TYPES =====

// A free segment on a specific berth
interface FreeSegment {
  coach: string;
  berthNo: number;
  berthCode: string;     // "L" | "M" | "U" | "R" | "P"
  fromStation: string;   // station code
  toStation: string;     // station code
  fromIndex: number;     // position in route order
  toIndex: number;       // position in route order
}

// One leg of a recommended travel path
interface TravelLeg {
  coach: string;
  berthNo: number;
  berthCode: string;
  fromStation: string;
  toStation: string;
}

// A complete travel recommendation
interface TravelPath {
  legs: TravelLeg[];
  seatChanges: number;       // legs.length - 1
  coachChanges: number;      // times the coach changes between legs
}

// Algorithm input
interface FindPathInput {
  stationOrder: string[];        // ordered station codes on this train's route
  coachData: CoachChartResponse[]; // data from all coaches
  fromStation: string;           // user's origin station code
  toStation: string;             // user's destination station code
  preferences?: {
    maxSeatChanges?: number;
    preferredBerthCodes?: string[];  // e.g., ["L", "R"] for lower berths
    preferSameCoach?: boolean;
  };
}

// Algorithm output
interface FindPathOutput {
  paths: TravelPath[];       // sorted best-first
  totalBerthsAnalyzed: number;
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

### Phase 2: Chrome Extension — Data Interceptor

#### Step 2.1: Intercept IRCTC's Internal API Responses
**File**: `src/extension/interceptor.ts`

**Key Discovery**: The IRCTC Charts/Vacancy page is a React SPA that fetches berth data via XHR/Fetch calls when the user clicks "Berth Details" for each coach. The response is clean JSON (`CoachChartResponse`) — no DOM parsing needed!

**Interceptor strategy** (two approaches):

**Approach A — XMLHttpRequest/Fetch Interception (Preferred)**:
- Content script injects a small script that monkey-patches `XMLHttpRequest.prototype.send` and `window.fetch`
- Intercepts responses matching the berth details API endpoint pattern
- Parses the JSON response and stores `CoachChartResponse` objects
- No additional network requests — just reads what the page already fetches

**Approach B — DOM Observation (Fallback)**:
- Use MutationObserver to detect when berth details are rendered in the DOM
- Extract data from rendered elements
- Less reliable than API interception but works if IRCTC changes their API format

**Data collection flow**:
1. User opens Charts/Vacancy and enters train + date
2. Extension activates and starts intercepting XHR responses
3. User clicks through coaches and "Berth Details" (or extension auto-triggers these clicks)
4. Extension collects `CoachChartResponse` for each coach
5. Once all coaches are collected, the algorithm can run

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
│   │   ├── interceptor.ts    # IRCTC XHR/Fetch response interceptor
│   │   ├── interceptor.test.ts # Interceptor tests with mock API data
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
| 5 | `interceptor.ts` — XHR/Fetch response interceptor | With mock API response tests |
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

## Testing Strategy (Solving the "No Live Data During Development" Problem)

Since chart data is only available ~10 hours before train departure, we can't rely on live data during development. Solution:

1. **Save real API responses as test fixtures**: The JSON response you captured is our first fixture. Save responses from different trains/coaches to build a test corpus.

2. **Mock data generator**: Build a function that generates realistic `CoachChartResponse` objects with configurable parameters:
   - Number of berths per coach (typically 64-80)
   - Number of segments (based on train route length)
   - Occupancy percentage (e.g., 85% occupied)
   - Station codes from real routes

3. **Stress testing**: Generate 15+ coaches × 72 berths × 5 segments = 5,400+ berth-segment combinations to verify algorithm performance.

4. **Real fixture from the verified capture** (NGP→PUNE train, coach G1):
   - 80 berths, multiple segments per berth
   - Free segments found: berths #2, #4, #21, #23, #26, #27, #31-38, #71, #74, #75, #77
   - Station codes: NGP, AJNI, WR, ANG, BD, AK, SEG, DDCC, PUNE
   - Mix of quotas: GN, HP, SS, TTE, LD, SFW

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
| IRCTC changes API response format | Interceptor breaks | Version detection on response shape; easy to update parser |
| User must click "Berth Details" per coach | Manual effort | Auto-trigger clicks via content script, or batch-collect as user browses |
| Chrome Web Store rejects extension | Can't distribute | Distribute as unpacked extension + GitHub; clear description avoids ToS issues |
| Users confused by multi-ticket booking | Bad UX | Clear instructions in results: "Book these as separate tickets" with links |
| Very long routes (50+ stations) | Slow algorithm | Already O(S×N) which is fast; add progress indicator if needed |
| IRCTC adds anti-extension measures | Extension blocked | Fallback to manual input mode; OCR from screenshots |
