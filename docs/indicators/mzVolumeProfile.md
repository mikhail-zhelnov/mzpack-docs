---
sidebar_position: 3
title: "mzVolumeProfile"
description: "Volume profile and Market Profile (TPO) indicator with POC, Value Area, VWAP, LVN/HVN, stacked profiles, and TPO levels for NinjaTrader 8"
---

# mzVolumeProfile

The mzVolumeProfile indicator displays horizontal volume distribution across price levels overlaid on the NinjaTrader chart. It supports Volume Profile, TPO (Market Profile), and combined VP+TPO modes. Profiles can be created per session, daily, weekly, monthly, or by custom criteria, with up to 3 independent stacked profiles on the chart right margin.

**Data required:** Level 1 (tick data). Tick Replay is optional — enable for precise delta on historical data, or disable and use Minute accuracy for faster loading.

## Key Features

- **Multiple profile creation modes** — Session, Daily, Weekly, Monthly, Quarterly, Yearly, Composite, Custom, Volume-based, Delta-based, Tick-based, Continuous, RTH/ETH
- **3 profile views** — Ladders, Area, Contour
- **4 profile types** — Volume, BuySell, Delta, VolumeDelta
- **TPO (Market Profile)** with letters/blocks, Initial Balance, halfback, open/close markers
- **POC and Value Area** (VAH/VAL) with 6 level modes — Off, On, Naked, Extended, Developing, DevelopingNaked
- **VWAP** with configurable standard deviations
- **3 TPO level groups** with 10 level types each (Open, Close, High, Low, Mid, IB High, IB Low, TPO POC, TPO VAL, TPO VAH)
- **TPO structure** with single print lines and areas, poor highs, and poor lows
- **3 independent stacked profiles** on the chart right margin
- **Profile statistics** — Volume, Delta, High/Low, Range, POC, VAH/VAL, VWAP, Begin/End, TPOs
- **Custom profiles** with mouse interaction — add, divide, merge, unmerge, split
- **LVN/HVN detection** — Low Volume Nodes and High Volume Nodes with highlight, extended, and naked level modes
- **5 color modes** — Solid, Saturation, Heatmap, GrayScaleHeatmap, Custom
- **Profile accuracy** — Tick (precise) or Minute (fast)
- **Working time filter** with start/stop time
- **Custom S/R levels** with alerts (licensed builds)

## Profile Creation Modes

| Mode | Description |
|---|---|
| **Session** | One profile per trading session |
| **Daily** | One profile per calendar day |
| **Weekly** | One profile per week |
| **Monthly** | One profile per month |
| **Quarterly** | One profile per quarter |
| **Yearly** | One profile per year |
| **Composite** | Cumulative profile for all chart data |
| **Bar** | One profile per bar |
| **Bars** | One profile per N bars (set N via Creation value) |
| **Sessions** | Cumulated profile for N last sessions (stacked profiles only) |
| **Days** | Cumulated profile for N last days (stacked profiles only) |
| **Weeks** | Cumulated profile for N last weeks (stacked profiles only) |
| **Months** | Cumulated profile for N last months (stacked profiles only) |
| **Volume** | New profile when cumulative volume reaches Creation value |
| **Delta** | New profile when cumulative delta reaches Creation value |
| **Tick** | New profile every N ticks |
| **Custom** | Manually add profiles with mouse click |
| **Continuous** | Single continuous profile — use with Working time filter |
| **RTH_ETH** | Separate profiles for RTH and ETH sessions |
| **None** | No profile |

## Profile Views

| View | Description |
|---|---|
| **Ladders** | Horizontal histogram bars showing volume at each price level |
| **Area** | Filled area shape |
| **Contour** | Outline only — uses the **Contour** stroke setting for line style and color |

## Profile Types

| Type | Description |
|---|---|
| **Volume** | Total volume histogram |
| **BuySell** | Separate buy and sell volume ladders |
| **Delta** | Bid/ask delta histogram |
| **VolumeDelta** | Volume ladders colored by delta direction |
| **None** | Profile hidden |

## Color Modes

| Mode | Description |
|---|---|
| **Solid** | Uniform color for all ladders |
| **Saturation** | Color intensity scales with value — higher values are more saturated |
| **Heatmap** | Multi-color gradient from cool to hot |
| **GrayScaleHeatmap** | Monochrome intensity gradient |
| **Custom** | User-defined color thresholds — Percent or Value based |

### Custom Color Mode

When Color mode is set to **Custom**, you choose between two sub-modes:

The sub-mode is selected with **Custom color mode** (default `Percent`).

**Percent** — 10 percentage-based tiers, each with its own color. Each ladder is colored by its value as a percentage of the profile's maximum:

| Setting | Default | Description |
|---|---|---|
| **0-10 %** | DarkRed | Color for ladders up to 10% of the profile maximum |
| **10-20 %** | Red | Color for ladders from 10% to 20% |
| **20-30 %** | Chocolate | Color for ladders from 20% to 30% |
| **30-40 %** | DarkOrange | Color for ladders from 30% to 40% |
| **40-50 %** | Orange | Color for ladders from 40% to 50% |
| **50-60 %** | Yellow | Color for ladders from 50% to 60% |
| **60-70 %** | Green | Color for ladders from 60% to 70% |
| **70-80 %** | LightGreen | Color for ladders from 70% to 80% |
| **80-90 %** | Teal | Color for ladders from 80% to 90% |
| **90-100 %** | DodgerBlue | Color for ladders from 90% to 100% |

**Value** — 5 absolute volume thresholds. The properties grid shows five consecutive **&gt;=** / **Color** pairs; a ladder takes the color of the highest threshold its volume reaches:

| Setting | Default | Description |
|---|---|---|
| **&gt;=** | 0 | 1st pair — volume threshold for the first tier, range: 0–∞ |
| **Color** | DarkRed | 1st pair — color applied at or above the first threshold |
| **&gt;=** | 1000 | 2nd pair — volume threshold for the second tier |
| **Color** | Red | 2nd pair — color applied at or above the second threshold |
| **&gt;=** | 10000 | 3rd pair — volume threshold for the third tier |
| **Color** | Orange | 3rd pair — color applied at or above the third threshold |
| **&gt;=** | 20000 | 4th pair — volume threshold for the fourth tier |
| **Color** | Yellow | 4th pair — color applied at or above the fourth threshold |
| **&gt;=** | 40000 | 5th pair — volume threshold for the fifth tier |
| **Color** | DodgerBlue | 5th pair — color applied at or above the fifth threshold |

## Settings Reference

:::note
**General**, **Orderflow**, and **Levels** settings are shared by all MZpack indicators and are documented in [Common Settings](./common-settings.md).
:::

### Common

| Setting | Default | Description |
|---|---|---|
| **Chart profiles** | VP | Profile type displayed on chart — TPO, VP, VP_TPO, or None |
| **Chart profile mode** | Session | How profiles are created (see Profile Creation Modes) |
| **RTH begin** | 08:30 | Regular Trading Hours start time |
| **RTH end** | 15:15 | Regular Trading Hours end time |
| **ETH** | true | Enable Extended Trading Hours |
| **ETH begin** | 17:30 | Extended Trading Hours start time |
| **ETH end** | 08:30 | Extended Trading Hours end time |
| **Profile creation value** | 5 | Creation threshold for value-based modes (Volume, Delta, Tick, Bars) |
| **Session break** | true | New session breaks profile when mode = Bars |
| **Profile accuracy** | Tick | Tick (precise, slower) or Minute (fast, approximate) |
| **Ticks per level** | 1 | Price level aggregation — set to 2+ to merge adjacent levels |
| **Border** | true | Show profile border |
| **Border** | Cyan, Dot, 1px | Border line style |
| **Background** | false | Show profile background fill |
| **Background** | DarkSlateBlue | Fill color used when the background is shown |
| **Background opacity, %** | 10 | Background transparency |
| **Buttons** | true | Show toolbar buttons |
| **Buttons font** | Montserrat, 10pt | Toolbar button font |

### Volume Profile

| Setting | Default | Description |
|---|---|---|
| **Profile type** | Volume | Volume, BuySell, Delta, VolumeDelta, or None |
| **Profile view** | Ladders | Ladders, Area, or Contour |
| **VA, %** | 68 | Value Area percentage |
| **Show last N profiles** | -1 | Show only last N profiles (-1 = all) |
| **Position** | Left | Profile placement — Left, Right, or RightOnChartMargin |
| **Width, %** | 50 | Profile width as percentage of bar space (-100 to 100) |
| **Relative width** | false | Scale width of profiles relative to each other across all chart profiles |
| **Profile: left margin, px** | 0 | Left margin in pixels |
| **Profile: right margin, px** | 10 | Right margin in pixels |
| **Contour** | Gray, 2px | Line style for Contour profile view |
| **Color mode** | Solid | Solid, Saturation, Heatmap, GrayScaleHeatmap, or Custom |
| **Custom color mode** | Percent | Percent (10 tiers) or Value (5 thresholds) |
| **VA color** | RoyalBlue | Value Area ladder color |
| **VAH/VAL color** | Gray | Ladders outside Value Area |
| **Buy color** | LightGreen | Buy-side ladder color (BuySell mode) |
| **Sell color** | Red | Sell-side ladder color (BuySell mode) |
| **Opacity, %** | 50 | Ladder fill transparency |
| **Values: show** | None | Display values on ladders — Volume, Delta, BidAsk, or None |
| **Values: 1K divider** | true | Divide displayed values by 1,000 |
| **Values: color** | White | Values text color |
| **Values: font** | Montserrat, 10pt | Values font |
| **Delta: show** | false | Show delta histogram alongside profile |
| **Delta: % of profile width** | 20 | Delta histogram width relative to profile (-100 to 100) |
| **Delta: positive** | LimeGreen | Positive delta color |
| **Delta: negative** | Red | Negative delta color |
| **Delta: opacity, %** | 100 | Delta histogram transparency |
| **Delta: saturation** | false | Enable delta color saturation |
| **Profile: developing border** | Yellow, Dot, 1px | Border style for the developing (current) profile |
| **Profile: ladders borders** | false | Show borders around individual ladders |
| **Profile: labels font** | Montserrat, 11pt | Profile label font |
| **Custom profile: unique settings** | false | Each custom profile has unique settings accessible via buttons |
| **Custom profile: add = Mouse Left +** | LeftCtrl | Key modifier to add a custom profile |

### Volume Profile Levels

| Setting | Default | Description |
|---|---|---|
| **POC: mode** | On | POC level mode — Off, On, Naked, Extended, Developing, DevelopingNaked |
| **POC: line** | DarkOrange, Dash, 2px | POC line style |
| **Developing Tick POC** | false | Show developing Tick POC line |
| **Tick POC: line** | Red, Dash, 2px | Tick POC line style |
| **VAH/VAL: mode** | On | VAH/VAL level mode — Off, On, Naked, Extended, Developing, DevelopingNaked |
| **VAH/VAL: line** | Gray, Dash, 1px | VAH/VAL line style |
| **Levels values** | Price | Value displayed at level lines — Price, Volume, Delta, or None |

#### Level Modes Explained

| Mode | Description |
|---|---|
| **Off** | Level not displayed |
| **On** | Level drawn within profile boundaries only |
| **Extended** | Level extends from profile to chart right edge |
| **Naked** | Level extends until price touches it (then disappears) |
| **Developing** | Level updates in real time as the profile builds |
| **DevelopingNaked** | Developing + disappears when price touches the level |

### LVN/HVN (Low/High Volume Nodes)

LVN (Low Volume Nodes) and HVN (High Volume Nodes) identify price levels in the volume profile where volume is significantly low or high. These levels often act as support/resistance (HVN) or areas where price can move quickly through (LVN).

#### Detection Methods

| Method | Description |
|---|---|
| **LocalExtrema** | Detects local minima (LVN) and maxima (HVN) by comparing each price level to its N neighbors on each side |
| **PercentOfPOC** | LVN = levels below a threshold % of POC volume; HVN = levels above a threshold % of POC volume |

#### LVN/HVN Settings

| Setting | Default | Description |
|---|---|---|
| **LVN/HVN: detection** | LocalExtrema | Detection method — LocalExtrema or PercentOfPOC |
| **LVN/HVN: neighbors** | 7 | Number of neighbors on each side for LocalExtrema detection (1–20) |
| **LVN: mode** | Off | LVN level mode — Off, Highlight, Extended, Naked, HighlightAndExtended, HighlightAndNaked |
| **LVN: threshold, %** | 20 | LVN threshold as percent of POC volume (PercentOfPOC mode) |
| **LVN: max count** | 5 | Maximum number of LVN levels to display (1–50) |
| **LVN: end of session** | true | Stop naked LVN lines at session boundary |
| **LVN: highlight** | Green | LVN ladder highlight color |
| **LVN: highlight opacity** | 90 | LVN highlight transparency (1–100) |
| **LVN: line** | Green, Dot, 2px | LVN level line style |
| **LVN: level values** | None | Value displayed at LVN level lines — Price, Volume, Delta, or None |
| **HVN: mode** | Off | HVN level mode — Off, Highlight, Extended, Naked, HighlightAndExtended, HighlightAndNaked |
| **HVN: threshold, %** | 70 | HVN threshold as percent of POC volume (PercentOfPOC mode) |
| **HVN: max count** | 5 | Maximum number of HVN levels to display (1–50) |
| **HVN: end of session** | true | Stop naked HVN lines at session boundary |
| **HVN: highlight** | Red | HVN ladder highlight color |
| **HVN: highlight opacity** | 90 | HVN highlight transparency (1–100) |
| **HVN: line** | Red, Dot, 2px | HVN level line style |
| **HVN: level values** | None | Value displayed at HVN level lines — Price, Volume, Delta, or None |

#### Node Level Modes

| Mode | Description |
|---|---|
| **Off** | Node detection disabled |
| **Highlight** | Highlight the node price levels on the profile ladders |
| **Extended** | Draw level lines extending to the chart right edge |
| **Naked** | Draw level lines that extend until price touches them |
| **HighlightAndExtended** | Highlight ladders + extended level lines |
| **HighlightAndNaked** | Highlight ladders + naked level lines |

### Volume Profile VWAP

| Setting | Default | Description |
|---|---|---|
| **VWAP: mode** | Dynamic | Last, Dynamic, DynamicStdDev1, DynamicStdDev2, or None |
| **VWAP: line** | SteelBlue, Dash, 2px | VWAP line style |
| **VWAP: Sigma 1** | 1 | First standard deviation multiplier |
| **VWAP: Std deviation #1** | RoyalBlue, 1px | First deviation band line style |
| **VWAP: Sigma 2** | 2 | Second standard deviation multiplier |
| **VWAP: Std deviation #2** | Brown, 1px | Second deviation band line style |

## TPO (Market Profile)

TPO (Time Price Opportunity) displays the time distribution of price activity using letters or blocks. Each letter/block represents one time period (default 30 minutes) during which a price level was traded.

| Setting | Default | Description |
|---|---|---|
| **Letter period, min** | 30 | Duration of one TPO letter/block period |
| **Presentation** | Letter | Display as Letter or Block |
| **Split** | false | Unfold (split) each TPO period separately |
| **Stretched** | false | Stretch TPO to fill available width |
| **Width, %** | 80 | Maximum TPO width as percentage (1–100) |
| **Position** | Left | TPO placement — Left, Right, or RightOnChartMargin |
| **Rotate colors** | false | Cycle through 6 colors for consecutive periods |
| **Letter/block color 1** | Red | First color in the rotation (**Rotate colors** only) |
| **Letter/block color 2** | Orange | Second color in the rotation |
| **Letter/block color 3** | Yellow | Third color in the rotation |
| **Letter/block color 4** | LimeGreen | Fourth color in the rotation |
| **Letter/block color 5** | DodgerBlue | Fifth color in the rotation |
| **Letter/block color 6** | Sienna | Sixth color in the rotation; the cycle restarts from color 1 |
| **Letters font** | Montserrat, 12pt | TPO letters font |
| **Open: letter** | true | Highlight the opening letter |
| **Close: letter** | true | Highlight the closing letter |
| **Open: marker** | true | Show open price marker |
| **Close: marker** | true | Show close price marker |
| **Open period color** | Lime | Color for the opening period |
| **Close period color** | Magenta | Color for the closing period |
| **Open/close profile color** | White | Color for open/close markers on the profile |
| **Show POC** | false | Highlight the TPO POC row |
| **POC: letters/blocks** | false | Use distinct color for POC letters/blocks |
| **POC color** | Goldenrod | TPO POC highlight color |
| **VA, %** | 68 | TPO Value Area percentage |
| **VA box** | true | Draw a box around the Value Area |
| **VA letters/blocks** | true | Use distinct color for VA letters/blocks |
| **VA color** | DodgerBlue | TPO Value Area color |
| **POC/VA opacity, %** | 15 | POC/VA highlight transparency |
| **Show IB** | true | Show Initial Balance range |
| **IB, min** | 60 | Initial Balance period in minutes |
| **IB color** | Chocolate | Initial Balance highlight color |
| **Show Halfback** | false | Show halfback (midpoint) level |
| **Halfback color** | SaddleBrown | Color of the halfback line — the midpoint between the session high and low |

**Notes:**
- TPO letters rotate through 6 colors when **Rotate colors** is enabled
- When there is not enough room for letters, blocks are rendered automatically
- **Split** (unfold) shows each TPO period separately side by side
- **IB** (Initial Balance) = the first N minutes of the session (default 60 min)

## TPO Levels

TPO levels project key price levels from profiles as horizontal lines across the chart. There are **3 independent level groups**, each configurable to track different profiles.

### T-Index Concept

Profiles are indexed using **T-index**: the most recent profile is T0, the one before it is T1, and so on. T-index determines which profile's levels are drawn.

### Per-Group Settings (repeated for groups #1, #2, #3)

| Setting | Default | Description |
|---|---|---|
| **Enable** | #1: true, #2/#3: false | Enable this level group |
| **Attach to** | All | Attach levels to a specific T-index profile (T) or all profiles (All) |
| **Attach to T -** | 0 | T-index of the profile to attach to (when Attach to = T) |
| **Naked by** | Any | How naked levels are canceled — by specific T profile (T), next profile (Next), or any profile (Any) |
| **Naked by T -** | 0 | T-index for naked cancellation (when Naked by = T) |
| **End of Day** | true | Cancel naked levels at end of day |
| **Value position** | None (#1), AboveRight (default) | Position of value labels on level lines |

Each group has **10 level types**, each set to `Disabled`, `Extended`, or `Naked`. `Extended` draws the level forward from its profile; `Naked` draws it only until price trades through it.

| Setting | Default (#1) | Description |
|---|---|---|
| **Open** | Disabled | Session/profile open price |
| **Close** | Disabled | Session/profile close price |
| **High** | Disabled | Session/profile high |
| **Low** | Disabled | Session/profile low |
| **Mid/Halfback** | Disabled | Midpoint between high and low |
| **IB High** | Disabled | Initial Balance high |
| **IB Low** | Disabled | Initial Balance low |
| **TPO POC** | Naked | TPO Point of Control |
| **TPO VAL** | Naked | TPO Value Area Low |
| **TPO VAH** | Naked | TPO Value Area High |

### Shared Line Styles

| Setting | Default | Description |
|---|---|---|
| **Open line** | DodgerBlue, 1px | Open level line style |
| **Close line** | Blue, 1px | Close level line style |
| **High line** | Red, 2px | High level line style |
| **Low line** | LimeGreen, 2px | Low level line style |
| **Mid line** | Navy, 2px | Mid/Halfback level line style |
| **IB High line** | Orange, 1px | IB High level line style |
| **IB Low line** | DarkOrange, 1px | IB Low level line style |
| **TPO POC line** | Goldenrod, 2px | TPO POC level line style |
| **TPO VAL line** | ForestGreen, Dash, 2px | TPO VAL level line style |
| **TPO VAH line** | Crimson, Dash, 2px | TPO VAH level line style |
| **Value color** | LightGray | Level value text color |
| **Value font** | Montserrat, 11pt | Level value font |

## TPO Structure

Use the **TPO structure** settings to show single prints, poor highs, and poor lows on chart profiles. The two extension settings are off by default. Choose a mode for the structure you want to display.

| Extension | What it shows |
|---|---|
| **Off** | Hides the structure. |
| **ProfileEnd** | Extends the line or area to the end of its source profile. |
| **ChartEnd** | Extends the line or area to the right edge of the chart. |
| **UntilIntersection** | Projects the line or area until later price activity ends the extension. |

### Single Prints

A single print is a price level reached in just one TPO period, in a move beyond the range of earlier periods in the same profile. A run of neighboring single prints can be shown as a shaded area. By default, the next TPO period must close to confirm which levels remain single prints.

| Setting | Default | Description |
|---|---|---|
| **Singles: extension** | Off | Selects the extension mode for single prints. |
| **Singles: handling** | NextPeriod | For **ProfileEnd** and **ChartEnd**, **NextPeriod** keeps the range confirmed by the next TPO period. **AllFollowingPeriods** also applies fills from later periods in the source profile. **UntilIntersection** tracks later price visits with either setting, including visits in later profiles. |
| **Singles: as area** | On | Draws the range as a shaded area. Turn it off to draw a line at the single print price. |
| **Singles: show unconfirmed areas** | Off | Shows a provisional area when its originating TPO period closes. It can narrow or disappear before the next TPO period closes. Applies when **Singles: as area** is on and an extension is enabled. |
| **Singles: line** | DarkTurquoise, Dash, 1px | Styles the single print line or area outline. |
| **Singles: area opacity, %** | 15 | Sets the opacity of the area fill. |

A partial fill narrows the area along its full length. With **UntilIntersection**, a full fill or a print beyond the far edge ends the extension at that chart bar. When the extension ends on a later bar, the area remains visible from its origin through that bar in both the standard TPO view and **Split**. This includes fills within the same TPO profile.

For example, with a 30-minute TPO period, a candidate from 09:30–10:00 can appear at the 10:00 TPO boundary when **Singles: show unconfirmed areas** is on. With it off, the area can appear after the 10:00–10:30 TPO period closes if the candidate is confirmed. **Profile accuracy** controls the resolution of the input data, while **Letter period, min** controls the timing of TPO periods. Historical **Minute** data reconstructs price visits from minute bars. **Tick** data can show a different sequence of visits.

### Poor Highs and Poor Lows

A **Poor High** marks matching highs. A **Poor Low** marks matching lows. The comparison can use TPO periods in the same profile, compare profile extremes with the preceding profile, or use both. Within one profile, the line is confirmed when the later TPO period matches and is drawn from the first matching period. A higher high between two highs or a lower low between two lows invalidates that pair.

| Setting | Default | Description |
|---|---|---|
| **Poor high/low: extension** | Off | Selects the extension mode for poor highs and poor lows. |
| **Poor high/low: compare** | Both | Uses **WithinProfile**, **PriorProfile**, or **Both**. |
| **Poor high/low: tolerance, TPO increments** | 0 | Maximum difference between the two extrema, measured in TPO price increments. Zero requires an exact match. |
| **Poor high: line** | OrangeRed, Dash, 1px | Styles Poor High lines. |
| **Poor low: line** | LimeGreen, Dash, 1px | Styles Poor Low lines. |
| **Labels** | On | Shows **SP**, **PH**, and **PL** with their prices. |

In **UntilIntersection** mode, the extension ends on the first eligible later chart bar whose price reaches or crosses the level. A Poor High ends at a print at or above its price. A Poor Low ends at a print at or below its price.

## Profile Statistics

Summary information displayed above each profile.

| Setting | Default | Description |
|---|---|---|
| **Volume** | true | Show total volume |
| **Delta** | Delta | Delta display mode — Delta, BidAsk, or None |
| **High/Low** | true | Show profile high and low prices |
| **Range, points/ticks** | false | Show price range in points and ticks |
| **POC** | false | Show POC price |
| **VAH/VAL** | false | Show VAH and VAL prices |
| **VWAP** | false | Show VWAP price |
| **Begin/End** | false | Show profile begin and end times |
| **TPOs** | true | Show TPO count |

## Stacked Profiles

Up to **3 independent volume profiles** rendered on the chart right margin. Each stacked profile can display a different time period, creation mode, and profile type. Stacked profiles support cumulation and time shifting.

### Per-Profile Settings (repeated for #1, #2, #3)

| Setting | Default (#1) | Description |
|---|---|---|
| **Show** | VP | Profile type — TPO, VP, VP_TPO, or None |
| **Mode** | Session | Profile creation mode |
| **Creation value** | 0 | N for cumulated/shifted profiles (e.g., Sessions[2] = last 2 sessions) |
| **Type** | Volume | Volume, BuySell, Delta, VolumeDelta, or None |
| **Presentation** | Area | Ladders, Area, or Contour |
| **POC/VAH/VAL mode** | Extended | Off, On, or Extended |
| **POC** | RoyalBlue, Dash, 3px | POC line style |
| **VAH/VAL** | Coral, Dash, 2px | VAH/VAL line style |
| **Delta** | false | Show delta alongside stacked profile |

Stacked profiles #2 and #3 default to **None** (disabled).

### Shared Stacked Settings

| Setting | Default | Description |
|---|---|---|
| **Delta width, %** | 80 | Delta histogram width relative to stacked profile (-100 to 100) |
| **Left margin, px** | 50 | Left margin for stacked profiles |
| **Right margin, px** | 0 | Right margin for stacked profiles |
| **Legend** | true | Show profile legend |

### Creation Value Examples

- **Sessions[2]** — cumulated profile for the last 2 sessions
- **Daily[1]** — profile for 1 day ago
- **Monthly[0]** — current month's profile
- **Session[0]** — current session (developing profile)

A stacked profile is "developing" if it contains the last chart bar.

Extended POC/VAH/VAL lines from stacked profiles start at the profile edge and continue to the right.

## Profile Interaction

Profile interaction features let you modify profiles directly on the chart via toolbar buttons.

- **Splitting (unfolding)** — unfold TPO profiles to show each period separately
- **Dividing** — click the Divide button, then click a bar to split the profile at that point
- **Merging** — merge a profile with its left or right neighbor
- **Unmerging** — undo a merge (not available in Custom mode)

Profile interaction is **not available** in Composite modes.

## Custom Profiles

When Chart profile mode is set to **Custom**:

- Add a profile by holding **Mouse Left + LeftCtrl** (configurable) and clicking on the chart
- Enable **Custom profile: unique settings** to give each custom profile its own type, view, and color settings (accessible via on-chart buttons)
- The last added custom profile has T-index = 0

## Profile Accuracy and Calculate Modes

| Loading Time | Real-time Performance | Calculate | Historical Resolution | Real-time Resolution |
|---|---|---|---|---|
| Normal | Normal | OnEachTick | 1 Tick | 1 Tick |
| Fast | Normal | OnEachTick | 1 Minute | 1 Tick |
| Fast | Fast | OnBarClose | 1 Minute | 1 Minute |

**Tick accuracy:**
- Provides the most precise volume distribution and delta
- Enable **Tick Replay** for accurate delta on historical data
- Higher CPU and loading time

**Minute accuracy:**
- Disable Tick Replay and use a minute-based chart period (e.g., 30 Min)
- Historical volumes are spread proportionally across each minute bar's price range; up-bar volume = buy, down-bar volume = sell
- Significantly reduces loading time
- Recommended for large profiles (weekly, monthly, yearly, TPO)

## Working Time

Filter when the indicator processes market data using General > **Working time filter** with **Start time** / **Stop time**.

- Supports overnight sessions (Stop time falls on the next day)
- Recommended to use with **Continuous** profile mode when Working time filter is enabled

| Setting | Default | Description |
|---|---|---|
| **Working time** | false | Enable working time filter |
| **Start time** | 08:30 | Data processing start time |
| **Stop time** | 15:30 | Data processing stop time |

## Levels (Licensed Builds)

Custom support/resistance levels drawn on the chart with mouse interaction. The **Levels** group is identical across all MZpack indicators — see [Common Settings › Levels](./common-settings.md#levels) for the full parameter reference, including the per-level dialog settings.

## General

| Setting | Default | Description |
|---|---|---|
| **Optimize render performance** | true | Limit rendering time to free CPU/GPU resources |
| **Maximal render time, ms** | 100 | Maximum rendering time before frames are skipped. The chart may flash — adjust for a balance between performance and visual comfort |

## Performance Tips

- Set **Ticks per level** to 2+ for instruments with many price levels
- Set **Profile accuracy** to **Minute** for large profiles (weekly, monthly, yearly)
- Use **OnBarClose** calculate mode with Minute accuracy for maximum performance
- Toggle TPO visibility via the eye button when TPO is not needed
- Set **MaximalRenderMs** to 20–50 ms for responsive charts (chart may flash briefly)
- Close unused shadow workspaces and remove unused indicators

## Non-Bid/Ask Data Support

Some markets (Forex, cryptocurrencies, NSE/Indian stock market) do not provide historical bid/ask data. Without it, all historical trades appear on the Bid side only.

**Solution:** Set `Orderflow > Calculation mode` to **UpDownTick** for these instruments.

**Hybrid mode (NSE):** NSE data providers do not transmit historical bid/ask data. Use **Hybrid** mode, which applies UpDownTick calculation for historical data and BidAsk for real-time data.

**Recommendation:** For Forex pairs, use the relevant futures contract (e.g., 6E for EURUSD) to get accurate bid/ask data and full order flow features.
