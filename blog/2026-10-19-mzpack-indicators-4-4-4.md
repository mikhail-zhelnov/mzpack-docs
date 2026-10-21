---
title: "MZpack Indicators w/ Divergence 4.4.4"
authors: [mzpack]
tags: [indicators]
---

This maintenance release fixes indicator creation errors, improves real-time rendering stability in mzVolumeProfile, and prevents mzBigTrade from stopping when click-to-stack is used during live updates.

<!-- truncate -->

## Bug Fixes

- **Indicator creation** — fixed the `Unable to create indicator instance` error.
- **mzVolumeProfile: LVN/HVN rendering** — fixed intermittent errors that could stop the profile from rendering on a live chart with Low Volume Nodes or High Volume Nodes enabled. These included `Index was out of range` and `Object reference not set to an instance of an object`. Node highlights are covered by the same fix.
- **mzVolumeProfile: developing TPO profiles and levels** — fixed concurrent-update errors that could interrupt rendering of cumulated and split TPO profiles, `DevelopingNaked` POC/VAH/VAL lines, and the `VWAP: Last` line. These could appear as `Collection was modified` or index/key errors during real-time updates.
- **mzVolumeProfile: VWAP deviation bands** — fixed `Index was out of range` errors and bands drawn against the wrong bars when the VWAP and deviation series differed in length or changed during rendering. Deviation values are now matched to their corresponding bars.
- **mzBigTrade: click-to-stack** — fixed an error that could terminate the indicator when a bar was clicked to stack its trades while live trade data was being updated.

## Compatibility

- NinjaTrader 8.0.27+
- Requires MZpack API 2.4.13+ for strategy use.
- MZpack API / Strategies remains at 2.4.18.
