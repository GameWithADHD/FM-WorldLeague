# FM27 World League (v1.5)

*Created by **B13ZT***

A single-file global pyramid database for **Football Manager 27** featuring **1,116 real men's clubs from 79 nations** across **10 tiers**, **62 divisions**, **9 custom cups**, **20 authentic World B & World U19 leagues**, **404 custom awards**, and an official **19-Logo Companion Pack**.

👉 **Download latest release:** [GitHub Releases](https://github.com/GameWithADHD/FM-WorldLeague/releases) | [Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3848784028) | [FM Scout](https://www.fmscout.com/a-fm27-world-league.html)

---

## Pyramid Structure

Every division has **18 clubs (34 league matches)** for fast, competitive seasons with room for major cup runs and international breaks. All tiers from **Tier 2 to Tier 10** feature single-leg **Promotion Playoffs** (higher seed at home, yellow cards & bans reset before playoffs).

| Tier | Competition | Divisions | Clubs | Promotion (per division) | Relegation (per division) |
| :--- | :--- | :---: | :---: | :--- | :--- |
| **1** | **World Premier League** (`WPL`) | 1 | 18 | — | 3 direct |
| **2** | **World Championship** (`WCh`) | 1 | 18 | 2 direct + 1 playoff (`3rd–6th`) | 4 direct |
| **3** | **World League 1** (`WL1`) | 2 | 36 | 1 direct + 1 playoff (`2nd–7th`) | 3 direct |
| **4** | **World League 2** (`WL2`) | 2 | 36 | 2 direct + 1 playoff (`3rd–6th`) | 4 direct |
| **5** | **World Division 1** (`WD1`) | 4 | 72 | 1 direct + 1 playoff (`2nd–7th`) | 3 direct |
| **6** | **World Division 2** (`WD2`) | 4 | 72 | 2 direct + 1 playoff (`3rd–6th`) | 4 direct |
| **7** | **World Conference 1** (`WC1`) | 8 | 144 | 1 direct + 1 playoff (`2nd–7th`) | 3 direct |
| **8** | **World Conference 2** (`WC2`) | 8 | 144 | 2 direct + 1 playoff (`3rd–6th`) | 4 direct |
| **9** | **World Alliance 1** (`WA1`) | 16 | 288 | 1 direct + 1 playoff (`2nd–7th`) | 3 direct |
| **10** | **World Alliance 2** (`WA2`) | 16 | 288 | 2 direct + 1 playoff (`3rd–6th`) | — |
| **Total** | **10 Tiers** | **62** | **1,116** | | |

---

## 9 Custom Cups

All knockout ties use single-leg extra time & penalties, cup-tied rules on major senior cups, and lower-tier-always-home draws where applicable.

1. **World Champions Cup** *(72 clubs, Season 2+ / 2027+, £100M cumulative)* — 3-stage Champions League-style tournament:
   - *Preliminary Round:* 16 Tier 10 champions → 8 winners
   - *Group Stage:* 64 clubs in 16 groups of 4 (home & away, 6 FIFA-break-free Wednesdays, 4-pot seeded draw)
   - *Knockout (R32 → Wembley Final):* Seeded R32, yellow cards cleared before R32, lower-tier-at-home from R16 onward
2. **World FA Cup** *(Tiers 1–10, all 1,116 clubs, 70% home gate receipts, £50M cumulative)*
3. **Super League Trophy** *(Tiers 1–3, 72 clubs, £22.5M cumulative)*
4. **World Challenger Cup** *(Tiers 4–6, 180 clubs, £13M cumulative)*
5. **World Shield** *(Tiers 7–8, 288 clubs, £7.5M cumulative)*
6. **World Trophy** *(Tiers 9–10, 576 clubs, £4.4M cumulative)*
7. **World Super Cup** *(2 clubs, Wembley season curtain-raiser, Season 2+ / 2027+, WPL Champion vs. World FA Cup Winner)*
8. **World B FA Cup** *(All 1,116 B/II teams, partial-tier safe)*
9. **World U19 FA Cup** *(All 1,116 U19 teams, partial-tier safe)*

---

## Key Features

- **Authentic B-Teams & U19 Leagues:** 10 **World B Leagues** (U23 + max 4 over-age players) and 10 **World U19 Leagues** mirrored 1-to-1 with Tiers 1–10 — preserving real B-teams (*Castilla*, *Bayern II*, *Jong Ajax*, *Juventus Next Gen*, etc.), original players, and coaching staff with unrestricted squad movement.
- **Partial-Tier Save Support:** Only loads reserve/youth leagues for active playable tiers, with cascading cup fallbacks so smaller saves run fast and error-free.
- **Calibrated Economy & Travel Realism:** Balanced TV revenue, scaled prize money across all 10 tiers, 1-year parachute payments (Tiers 1–5), repaired €0 ticket prices, calibrated transfer values, and intercontinental travel cost compensation across all 91 playable competitions.
- **Quality of Life & Match Rules:**
  - **5 substitutions from 12** (max 3 stoppages + extra-time sub in cups)
  - Permanent squad numbers, no registration caps, **no Brexit work permits**
  - Clean tiebreakers (`Goal Difference → Goals For → Games Won`) and **no VAR**
  - Separate discipline tracks for League, Cup, World B, and World U19
  - Two transfer windows (`21 Jun – 1 Sep` & `1 Jan – 1 Feb`, with Transfer Deadline Day) + 183-day Bosman rule
  - **404 custom awards** (monthly Player/Manager of the Month & Team of the Year across all 62 divisions)
  - Top-5 World Premier League qualification spots clearly highlighted for the World Champions Cup

---

## Installation

### 1. Database (`.fmf`)
1. **Steam Workshop:** Subscribe on the [Steam Workshop page](https://steamcommunity.com/sharedfiles/filedetails/?id=3848784028) — **OR** download the `.fmf` manually from [GitHub Releases](https://github.com/GameWithADHD/FM-WorldLeague/releases) / [FM Scout](https://www.fmscout.com/a-fm27-world-league.html) and place it in your FM27 `editor data` folder:
   - **Windows:** `Documents\Sports Interactive\Football Manager 27\editor data\`
   - **macOS:** `~/Library/Application Support/Sports Interactive/Football Manager 27/editor data/`
2. Start a new career in FM27, click **Database** in the top-right, enable **FM27 World League**, and select **England** (choose how many tiers you want playable).

> **Load-Order Tip:** Load *FM27 World League* as your only (or first) custom competition database so custom competition IDs match the Companion Logo Pack.

### 2. Official 19-Logo Companion Pack *(Optional)*
1. Download `FM27_World_League_Logo_Pack_v1.5.zip` from [GitHub Releases](https://github.com/GameWithADHD/FM-WorldLeague/releases).
2. Extract the ZIP and copy the `graphics` folder directly into your FM27 user folder (safe to merge with existing packs):
   - **Windows:** `Documents\Sports Interactive\Football Manager 27\`
   - **macOS:** `~/Library/Application Support/Sports Interactive/Football Manager 27/`
3. In FM27 go to **Preferences → Interface**:
   - Uncheck *Use caching to decrease page loading times*
   - Check *Reload skin when confirming changes in Preferences*
   - Click **Reload Skin**

---

## License & Permissions

*FM27 World League* by **B13ZT** is released for personal, non-commercial use only.  
Personal edits for your own saves are welcome, but please do not re-upload, mirror, or redistribute modified versions without prior written permission. See [LICENSE](LICENSE) for full terms.
