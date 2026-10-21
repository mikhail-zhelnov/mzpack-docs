---
title: "MZpack Strategies API w Divergence 2.4.18 — Core 4.4.4"
authors: [mzpack]
tags: [strategies, api]
---

This maintenance update brings MZpack Indicators Core 4.4.4 to Strategies/API 2.4.18. It fixes indicator creation errors, improves live indicator stability, and fixes Footprint session-level rendering on secondary data series.

<!-- truncate -->

## Bug Fixes

- **mzFootprint: session levels on secondary data series** — fixed index or key errors that could stop the indicator when rendering session POC/VAH/VAL lines with `DataSeriesIndex` greater than 0 while new bars were being added.

## Indicators Core 4.4.4

- **Indicator creation** — fixed the `Unable to create indicator instance` error.
- **mzVolumeProfile: LVN/HVN** — fixed intermittent `Index was out of range` and `Object reference not set to an instance of an object` errors that could interrupt live profile rendering. The fix also covers node highlights and access to `IVolumeProfile.LVNs` / `HVNs` from strategies.
- **mzVolumeProfile: developing TPO profiles and levels** — fixed concurrent-update errors affecting cumulated and split TPO profiles, `DevelopingNaked` POC/VAH/VAL lines, and the `VWAP: Last` line during real-time rendering.
- **mzVolumeProfile: VWAP deviation bands** — fixed index errors and bands drawn against the wrong bars when the VWAP and deviation series differed in length or changed during rendering. Deviation values are now matched to their corresponding bars.
- **mzBigTrade: click-to-stack** — fixed an error that could terminate the indicator when a bar was clicked to stack its trades during live updates.

## Version Information

- MZpack Strategies/API: **2.4.18**.
- Included Indicators Core: **4.4.4** (previously 4.4.3).
- See the [Strategies/API 2.4.18 release notes](./2026-10-06-mzpack-strategies-api-2-4-18.md) for streaming Data Export, Pattern dashboard controls, and Footprint Action Signal Probe features.
