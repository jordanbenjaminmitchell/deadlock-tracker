# Deadlock build tracker

What changed for your hero since the last patch? [Look up a hero or mode](reports/index.md) to see the builds that touched it, or jump straight to [Street Brawl](reports/street-brawl.md).

Each report compares values in the game files and links back to the source. A changed number tells you what was edited. It can take a match to see how that plays out.

**[Latest report](reports/latest.md) · [Recent changes](reports/recent-changes.md)**

<!-- RECENT_CHANGES_START -->
## What changed in Deadlock?

**Latest build recorded:** [6940](reports/builds/6940.md) on Dec 22, 2026 at 23:04 UTC.

**Tracker check:** Scheduled every five minutes. [See the most recent check and its time](https://github.com/jordanbenjaminmitchell/deadlock-tracker/actions/workflows/track.yml). GitHub may start a check late.

**History covered:** Oct 25, 2025–Dec 22, 2026 across 438 saved builds. [Browse by month](reports/index.md#updates-by-month).

### Latest update

This build changed game data, but there is no simple before-and-after value to highlight.

<a href="reports/infographics/latest.svg"><img src="reports/infographics/latest.svg" width="320" alt="This build changed game data, but there is no simple before-and-after value to highlight. Build 6940."></a>

[See everything found in build 6940](reports/builds/6940.md) · [Check the source](https://github.com/SteamTracking/GameTracking-Deadlock/commit/2005c4adc1d488383973e40c4a07795ad7fb563f).

### Previous updates

#### Build 6938 · Dec 22, 2026 21:57 UTC

Corrupted penalty defs\[0\] — Bonus per tier\[1\] changed from **-2** to **-3**.

<a href="reports/infographics/6938.svg"><img src="reports/infographics/6938.svg" width="280" alt="Corrupted penalty defs\[0\] — Bonus per tier\[1\] changed from -2 to -3. Build 6938."></a>

Key values in this update:

- **Corrupted penalty defs\[0\] — Bonus per tier\[1\]**: -2 → **-3**
- **Corrupted penalty defs\[0\] — Bonus per tier\[3\]**: -8 → **-5**
- **Corrupted penalty defs\[0\] — Bonus per tier\[4\]**: -11 → **-6**
- **Corrupted penalty defs\[10\] — Bonus per tier\[1\]**: -2 → **-3**
- **Corrupted penalty defs\[10\] — Bonus per tier\[2\]**: -5 → **-4**

[See all changes in build 6938](reports/builds/6938.md) · [Check the source](https://github.com/SteamTracking/GameTracking-Deadlock/commit/67e466e84973bf2c19dd629fb84605a5e1a111ee).

#### Build 6916 · Dec 20, 2026 09:38 UTC

This build changed data without a simple value to highlight.

<a href="reports/infographics/6916.svg"><img src="reports/infographics/6916.svg" width="280" alt="This build changed data without a simple value to highlight. Build 6916."></a>

[See all changes in build 6916](reports/builds/6916.md) · [Check the source](https://github.com/SteamTracking/GameTracking-Deadlock/commit/25ad7bc303b2e3e4c617a6bb63629e1e8961d40a).

#### Build 6915 · Dec 20, 2026 04:50 UTC

Rat King · Rule, Ratannia\! — Street brawl value changed from **9** to **7**.

<a href="reports/infographics/6915.svg"><img src="reports/infographics/6915.svg" width="280" alt="Rat King · Rule, Ratannia\! — Street brawl value changed from 9 to 7. Build 6915."></a>

Key values in this update:

- **Rat King · Rule, Ratannia\! — Street brawl value**: 9 → **7**
- **Celestial Blessing — Ability cooldown**: 30 → **40**
- **Seraphim Wings — Air bonus damage taken**: -40 → **0**
- **Paige · Bookwyrm — Street brawl value**: new setting **3m**
- **Solomon · Setup Bishop — Street brawl value**: new setting **5**

[See all changes in build 6915](reports/builds/6915.md) · [Check the source](https://github.com/SteamTracking/GameTracking-Deadlock/commit/1936827edbd39ed83ec99a35ffa138f7f6eda966).

#### Build 6909 · Dec 11, 2026 01:03 UTC

This build changed data without a simple value to highlight.

<a href="reports/infographics/6909.svg"><img src="reports/infographics/6909.svg" width="280" alt="This build changed data without a simple value to highlight. Build 6909."></a>

[See all changes in build 6909](reports/builds/6909.md) · [Check the source](https://github.com/SteamTracking/GameTracking-Deadlock/commit/ddfb25af194da8cad0328db996d842e45e3d9688).

<details>
<summary>Last five changes with a verified before and after</summary>

These are individual values, so several can come from one build.

- **Corrupted penalty defs\[0\] — Bonus per tier\[1\]**: -2 → **-3** · Dec 22, 2026 21:57 UTC · Build 6938 ([card](reports/infographics/recent/6938-b31213c6f3bc.svg); [full update](reports/builds/6938.md))
- **Corrupted penalty defs\[0\] — Bonus per tier\[3\]**: -8 → **-5** · Dec 22, 2026 21:57 UTC · Build 6938 ([card](reports/infographics/recent/6938-64f3e6599c3b.svg); [full update](reports/builds/6938.md))
- **Corrupted penalty defs\[0\] — Bonus per tier\[4\]**: -11 → **-6** · Dec 22, 2026 21:57 UTC · Build 6938 ([card](reports/infographics/recent/6938-81423fd21089.svg); [full update](reports/builds/6938.md))
- **Corrupted penalty defs\[10\] — Bonus per tier\[1\]**: -2 → **-3** · Dec 22, 2026 21:57 UTC · Build 6938 ([card](reports/infographics/recent/6938-994020119165.svg); [full update](reports/builds/6938.md))
- **Corrupted penalty defs\[10\] — Bonus per tier\[2\]**: -5 → **-4** · Dec 22, 2026 21:57 UTC · Build 6938 ([card](reports/infographics/recent/6938-4461c6d1148f.svg); [full update](reports/builds/6938.md))

</details>
<!-- RECENT_CHANGES_END -->

## Reading a build report

The tracker compares selected files from [SteamTracking](https://github.com/SteamTracking/GameTracking-Deadlock). Open **Check the exact source values** in a report to see the underlying data. Some names are development labels, and changes outside the tracked files won’t appear here.

Two examples show how to read the numbers.

- In [Street Brawl build 6794](reports/builds/6794.md), the fifth buy-time value dropped from **65 to 50**. Both builds had a value to compare.
- In [build 6819](reports/builds/6819.md), a minimum stroke distance of **15.0** appeared for Violet’s Living Ink. [The earlier files](docs/source-investigation-6819.md) give no previous value, so the report leaves it blank.

Cards use [Deadlock artwork](assets/icons/SOURCES.md) when a matching icon is available.

[How to run the tracker](docs/technical.md)
