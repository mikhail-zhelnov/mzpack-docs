---
title: "MZpack Indicators w/ Divergence 4.4.5"
authors: [mzpack]
tags: [indicators]
---

MZpack Indicators 4.4.5 adds TPO single prints, poor highs, and poor lows to mzVolumeProfile.

<!-- truncate -->

## Added

- **TPO Single Prints** can be displayed as lines or shaded areas. Choose `NextPeriod` or `AllFollowingPeriods` handling and extend them to the profile end, the chart edge, or until price intersects them.
- **Singles: show unconfirmed areas** displays provisional areas after the originating TPO period closes. The area can narrow or disappear until the following period closes. This option is off by default.
- **Poor High and Poor Low** lines compare extremes within the current profile, against the preceding profile, or both. Set the matching tolerance in TPO price increments.

## Fixed

- Removed the forced garbage collection call during indicator cleanup.

See the [TPO Structure guide](/docs/indicators/mzVolumeProfile#tpo-structure) for settings and examples.
