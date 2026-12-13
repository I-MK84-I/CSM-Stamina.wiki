# Configuration: `CSMY_Stamina.json`

All CSM - Stamina settings are in one JSON file on the server. This page explains where the file is, how it is loaded, and what every setting does.

---

## Where the file is

```
$profile:CSMY/CSMY_Stamina.json
```

`$profile` is the game's profile folder:

| Where you run it | Typical path |
|---|---|
| Dedicated server | `<server profile folder>/CSMY/CSMY_Stamina.json` (the folder set with `-profile`) |
| Workbench | `…/My Games/ArmaReforgerWorkbench/profile/CSMY/CSMY_Stamina.json` |

## How it is loaded

- **Only the server reads the file.** Each player's stamina runs on their own machine, so the server sends the settings to each player when they take control of a character. Players don't need the file.
- **Missing file:** created with the default values the first time the server starts.
- **Missing section:** added with its defaults, and a warning is logged.
- **Bad or out-of-range value:** clamped to the allowed range, or replaced by the default.
- **Unknown preset name:** falls back to `Grunt`, and a warning is logged.
- **Changes take effect after a server restart.** The file is read when the server loads.

On load the server writes a summary line to the log starting with `[CSM - Stamina]`, so you can check which values are in use.

You may see a harmless `resource not registered: $profile:CSMY/…json` warning in `error.log`. All CSMY config files produce it.

---

## Default file

```json
{
  "Model": { "Preset": "Grunt" },
  "Slopes": { "UphillPacing": true, "PacingEffort": 0.95, "UphillCost": 1.0 },
  "Canteen": { "Enabled": true, "RegenBoost": 0.5, "RegenSeconds": 120, "WaterLitres": 0.25 },
  "Hydration": { "Enabled": true, "DrainScale": 1.0, "Hints": true },
  "AI": { "Enabled": false },
  "GameMaster": { "SnapshotEnabled": true, "PanelSeconds": 8 },
  "Feedback": {
    "Heartbeat": true, "HeartbeatFromBPM": 150,
    "Breathing": true, "BreathingBelowBar": 0.5,
    "Vignette": true, "Gasp": true, "ExhaustionHint": true, "StaminaBar": false
  },
  "Debug": { "Enabled": false }
}
```

## Quick reference

| Section | Key | Default | Range | What it does |
|---|---|---|---|---|
| Model | `Preset` | `"Grunt"` | Ranger, Grunt, Reservist, Civilian | Fitness level for every player |
| Slopes | `UphillPacing` | `true` | true / false | Walking uphill slows to a sustainable pace |
| Slopes | `PacingEffort` | `0.95` | 0.7 – 1.2 | How hard the paced walk works (share of sustainable effort) |
| Slopes | `UphillCost` | `1.0` | 0.5 – 1.0 | Scales the extra cost of going uphill |
| Canteen | `Enabled` | `true` | true / false | Canteen drinks count for CSM - Stamina |
| Canteen | `RegenBoost` | `0.5` | 0 – 3 | Extra recovery speed right after a drink |
| Canteen | `RegenSeconds` | `120` | 0 – 600 | Seconds for the boost to fade |
| Canteen | `WaterLitres` | `0.25` | 0 – 1.5 | Litres of water per drink |
| Hydration | `Enabled` | `true` | true / false | Water balance and dehydration effects |
| Hydration | `DrainScale` | `1.0` | 0 – 5 | Multiplies water loss (climate / mission pace) |
| Hydration | `Hints` | `true` | true / false | Thirst hints to the player |
| AI | `Enabled` | `false` | true / false | AI soldiers use the stamina model |
| GameMaster | `SnapshotEnabled` | `true` | true / false | GM right-click "Vitals Snapshot" |
| GameMaster | `PanelSeconds` | `8` | 2 – 60 | How long the snapshot panel stays up |
| Feedback | `Heartbeat` | `true` | true / false | Heartbeat sound |
| Feedback | `HeartbeatFromBPM` | `150` | 81 – 189 | Heart rate at which the heartbeat starts |
| Feedback | `Breathing` | `true` | true / false | Breathing sounds |
| Feedback | `BreathingBelowBar` | `0.5` | 0.05 – 1 | Bar level below which breathing starts |
| Feedback | `Vignette` | `true` | true / false | Darkening screen edges |
| Feedback | `Gasp` | `true` | true / false | Gasp when the bar runs empty |
| Feedback | `ExhaustionHint` | `true` | true / false | "Exhausted" hint |
| Feedback | `StaminaBar` | `false` | true / false | Small on-screen stamina bar |
| Debug | `Enabled` | `false` | true / false | Debug log, on-screen debug bar and Workbench panel |

---

## `Model`

### `Preset`
The fitness level used by **every player** on the server.

| Preset | Sustainable effort (CP) | Reserve (W′) | Recovery | Water loss | Dehydration effect |
|---|---|---|---|---|---|
| `Ranger` | 1650 W | 90 kJ | fastest | × 0.95 | × 0.75 (copes best) |
| `Grunt` | 1450 W | 75 kJ | normal | × 1 | × 1 |
| `Reservist` | 1300 W | 60 kJ | slower | × 1.1 | × 1.15 |
| `Civilian` | 1000 W | 45 kJ | slowest | × 1.2 | × 1.3 |

- **Sustainable effort (CP):** the work rate the soldier can keep up. Below it the bar refills; above it the bar drains.
- **Reserve (W′):** the size of the stamina bar, i.e. how much work above CP fits in a full bar.

Rough times to an empty bar, fresh and on flat ground:

| Preset | Jog, 8 kg | Jog, 20 kg | Jog, 40 kg | Sprint, 20 kg | Empty → half, standing |
|---|---|---|---|---|---|
| Ranger | ~32 min | ~9.5 min | ~8 min | ~65 s | ~39 s |
| Grunt | ~11.5 min | ~3 min 50 s | ~3.5 min | ~47 s | ~47 s |
| Reservist | ~4.5 min | ~2 min 10 s | ~2 min | ~35 s | ~60 s |
| Civilian | ~1.5 min | ~1 min | ~1 min | ~22 s | ~87 s |

Old names still work: `"Conditioned"` = Grunt, `"Realistic"` = Reservist.

---

## `Slopes`

Vanilla Arma walks at about 1.45 m/s whatever the slope. A real soldier shortens his steps on a steep climb, but in game he can't, so without help a loaded walk up a steep hill burns through the bar. These settings handle that.

### `UphillPacing`
- `true`: when a player **walks** uphill (steeper than 3 %), the mod slowly lowers his top speed until the effort is sustainable, so the bar holds. Speed comes back gradually as the slope eases or the player stops. The slowest paced walk is about 0.8 m/s.
- **Jogging and sprinting are never paced.** Running uphill is the player's choice, at full cost.
- `false`: players walk uphill at vanilla speed and can run out of stamina on long, steep climbs.

### `PacingEffort`
How hard the paced walk works, as a share of the preset's sustainable effort.
- `0.95` (default): just below sustainable, so the bar holds or creeps up.
- Lower (e.g. `0.8`): slower climbs, and the bar recovers while climbing.
- Above `1.0`: faster climbs, but the bar slowly drains.

### `UphillCost`
Scales only the **extra** cost of going uphill. Flat ground and downhill are unchanged.
- `1.0` (default): realistic physiology.
- `0.8`: uphill is 20 % cheaper, so climbs are noticeably easier and paced walks are faster.
- `0.5`: the gentlest allowed value.

Example (Ranger, jogging up a 20 % slope with 20 kg): about 53 s to empty at `1.0`, about 69 s at `0.8`.

Stairs count as a very steep slope (readings are capped at 45 %), so these settings apply to stairs too.

---

## `Canteen`

Works with the **vanilla canteen**. Vanilla hydration does not need to be enabled.

### `Enabled`
- `true`: canteen drinks give the recovery boost below and add water to CSM - Stamina's hydration.
- `false`: CSM - Stamina ignores canteen drinks.

### `RegenBoost`
Drinking does **not** give stamina instantly. Instead, recovery speeds up for a while after each drink.
- `0.5` (default): recovery is 50 % faster straight after the drink.
- `0`: no recovery boost.
- Up to `3`: recovery up to 4 × faster.

The boost only helps while the soldier is recovering, i.e. resting or moving gently. Drinking mid-sprint does nothing for stamina.

Example (Grunt, standing after running empty, default values): half a bar comes back in about 33 s instead of about 47 s.

### `RegenSeconds`
How long the boost takes to fade back to normal, fading steadily. A new drink restarts it; boosts don't stack. Default `120` (2 minutes).

### `WaterLitres`
How much water each drink puts into the stomach. Default `0.25` L. The body absorbs up to about 1.2 L per hour, so a 0.25 L drink takes about 12.5 minutes to count fully. Has no effect if `Hydration.Enabled` is `false`.

---

## `Hydration`

CSM - Stamina has its own water balance. Vanilla hydration does not need to be on. If a scenario does enable vanilla hydration, both run side by side, but only CSM - Stamina's affects stamina.

### `Enabled`
- `true`: soldiers lose water through breathing and sweat, and sweat follows effort. Being dehydrated:
  - lowers sustainable effort (up to −30 %),
  - slows recovery (up to 1.5 × slower),
  - raises the heart rate (also shown on ACE's Patient Monitor).

  Effects start once 1 % of body weight is lost and are full at 6 %. Dehydration **never damages health**.
- `false`: no water loss, no dehydration effects, no thirst hints.

A respawned soldier starts fully hydrated.

### `DrainScale`
Multiplies all water loss. Use it for climate or mission length.

| Value | Use for |
|---|---|
| `1.0` | Temperate climate, real sweat rates (default) |
| `1.5` | Hot |
| `2.0` | Desert |
| `3`–`4` | Short missions where water should matter quickly (Tarkov-like timing for loaded movement) |
| `0` | No water loss |

Grunt, temperate (`1.0`), how long until "Thirsty" (1 % lost):

| Activity | Water loss | Time to "Thirsty" |
|---|---|---|
| Standing / sentry | ~0.12 L/h | ~7 h |
| Walking, 25 kg | ~0.47 L/h | ~1.7 h |
| Walking, 25 kg, uphill 10 % | ~1.0 L/h | ~50 min |
| Jogging, 25 kg | ~1.7 L/h | ~30 min |

### `Hints`
- `true`: on-screen hints when the soldier becomes **"Thirsty"** (1 % lost), **"Dehydrated"** (2 %) or **"Severely dehydrated"** (4 %). Each is shown once on the way down, and again only after the soldier has drunk enough to recover and then lost the water again.
- Players who have turned hints off in their game settings won't see them.

---

## `AI`

### `Enabled`
- `false` (default): AI soldiers use vanilla stamina.
- `true`: AI soldiers run the CSM - Stamina model on the server, at a reduced update rate. AI never drink, so with hydration on they slowly dehydrate over a long mission.

---

## `GameMaster`

### `SnapshotEnabled`
- `true`: Game Masters get a **Vitals Snapshot** entry when they right-click a player character. It opens a panel showing that player's:
  - fitness preset, stamina bar and exhaustion
  - heart rate (the body's and ACE's / the monitor's, with the drug share)
  - blood volume and blood loss
  - injuries by body region: bleeding, wounds, possible fractures, splints, tourniquets
  - active drugs, with dose count and time since the last dose
  - fatigue, water, effort, speed, slope and load
  - the mission time, for lining up debrief screenshots

  It works with debug off and costs nothing until a GM uses it. Only player characters can be snapshotted.
- `false`: the menu entry is hidden.

### `PanelSeconds`
How long the snapshot panel stays on screen before closing by itself. Default `8`, allowed `2`–`60`.

---

## `Feedback`

What the player feels when tired. Everything here is **local to each player**: only they hear or see it, and it causes no network traffic. All cues are hidden in menus and while unconscious or dead.

### `Heartbeat`
`true`: a heartbeat sound at the soldier's heart rate once it is high. It gets louder near the maximum or when exhausted.

### `HeartbeatFromBPM`
The heart rate at which the heartbeat sound starts. Default `150` bpm, allowed `81`–`189`. The modelled heart rate runs from 80 bpm at rest to 190 bpm at maximum.

### `Breathing`
`true`: breathing sounds, paced by the heart rate. They start softly and turn heavy below 25 % of the bar or when exhausted. Vanilla's own breathing still plays as well.

### `BreathingBelowBar`
The bar level below which breathing starts, as a share of a full bar. Default `0.5` (half the bar), allowed `0.05`–`1`.

### `Vignette`
`true`: the screen edges darken as the bar drops below half, deepen towards empty, turn strong while exhausted, and pulse with the heartbeat.

### `Gasp`
`true`: a single gasp the moment the bar runs empty.

### `ExhaustionHint`
`true`: an "Exhausted" hint when the bar runs empty, explaining that the soldier is slowed to a walk until he catches his breath. It is shown again at most once every 5 minutes.

### `StaminaBar`
`true`: a thin stamina bar at the bottom centre of the screen, hidden while full. Default `false`. It isn't shown while the debug bar is on.

---

## `Debug`

### `Enabled`
- `true`:
  - a `CSMY stamina:` line in the log every 2 seconds (speed, slope, load, stance, power, sustainable effort, bar, fatigue, heart rate, water and more),
  - an on-screen debug bar showing stamina, heart rate, fatigue and water lost,
  - in Workbench, a live debug panel with graphs.
- `false`: none of the above.

**The server's debug setting is sent to every player. Keep it `false` on a live server.** The GM Vitals Snapshot doesn't need debug.

---

## Removed settings

These keys came from older versions. They are ignored and can be deleted from your file:

| Old key | Replaced by |
|---|---|
| `Canteen.BarBoost` | `Canteen.RegenBoost` and `RegenSeconds` (drinks no longer give instant stamina) |
| `Feedback.BreathingFromBPM` | `Feedback.BreathingBelowBar` |
| `Feedback.GaspBelowBar` | the gasp now plays when the bar runs empty |
| `Feedback.HalfwayCue` | removed |

---

## Example setups

**Elite unit, hilly maps:**
```json
"Model": { "Preset": "Ranger" },
"Slopes": { "UphillPacing": true, "PacingEffort": 0.95, "UphillCost": 0.8 }
```

**Short missions where water matters:**
```json
"Hydration": { "Enabled": true, "DrainScale": 3.0, "Hints": true }
```

**No hydration:**
```json
"Hydration": { "Enabled": false, "DrainScale": 1.0, "Hints": true }
```

**Minimal feedback (no sounds):**
```json
"Feedback": { "Heartbeat": false, "HeartbeatFromBPM": 150, "Breathing": false, "BreathingBelowBar": 0.5,
              "Vignette": true, "Gasp": false, "ExhaustionHint": true, "StaminaBar": false }
```
