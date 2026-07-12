# Minecraft Music Resource Packs

A set of **layered** music resource packs. Instead of one monolithic pack, the
Survival overworld music is broken into a base "eraser" plus toggleable layers,
so you can mix and match exactly the music you want.

Each pack ships in two flavors:

- **(default)** — for **1.20.3+** (tested on 1.21.1). Uses the current track
  filenames (`aria_math`, `key`, …).
- **… pre-1.20.3** — for **1.18 – 1.20.2**. Uses the old filenames
  (`creative1`–`6`, `calm1`/`hal2`/…).

Use the flavor that matches your game version; don't enable both.

## How Minecraft music works (the short version)

Since 1.18, overworld music is chosen by biome:

- **Generic biomes** (plains, ocean, savanna, …) fall back to the default pool,
  the `music.game` sound event.
- **19 "special" biomes** (forest, desert, jungle, caves, mountains, cherry
  grove, …) each have their **own** playlist event, e.g. `music.overworld.forest`.

Vanilla's playlists are *curated mixes* of two track sources, with per-track
weights:

- **Volume Alpha** — the original C418 tracks (Key, Sweden, Haggstrom, Mice on
  Venus, …). Present in the general pool **and** in most biome playlists.
- **New Music** — the 2021+ tracks by **Lena Raine, Kumi Tanioka & Aaron Cherof**
  (Left to Bloom, Wending, Aerie, Stand Tall, …). Also spread across the general
  pool and the biome playlists.

(The Creative tracks — Aria Math, Taswell, … — are C418's *Volume Beta*, and in
vanilla play only in Creative mode.)

## The packs

| Pack | What it does |
|------|--------------|
| **No Survival Music** | Silences all Survival overworld music (`music.game` + all 19 biome events). The base layer to build on. |
| **Volume Alpha Music** | Restores the original C418 tracks to their vanilla spots & weights. |
| **New Music** | Restores the 2021+ tracks (Raine / Tanioka / Cherof) to their vanilla spots & weights. |
| **Creative Music (Global)** | Adds the 6 Creative tracks to the general pool only (plays in generic biomes). |
| **Creative Music (Everywhere)** | Adds the 6 Creative tracks to the general pool **and every biome** — no exceptions. |
| **Vanilla Deep Dark Music** | Forces the Deep Dark back to its vanilla (ominous) music. Layer *above* a Creative pack to keep Ancient Cities eerie. |
| **Underwater Music** | Adds the underwater music to normal gameplay. |

**No Survival Music + Volume Alpha Music + New Music == vanilla**, exactly
(verified: same tracks, same weights, in every event). The Creative and
Underwater packs are extras layered on top.

**Keeping the Deep Dark ominous:** Creative Music (Everywhere) covers *every*
biome, the Deep Dark included. If you'd rather keep the Ancient City eerie, add
**Vanilla Deep Dark Music** *above* your Creative pack — it pins the Deep Dark to
its vanilla tracks regardless of what's below it.

## Load order (important!)

Higher in the in-game **Options → Resource Packs → Selected** list = higher
priority. The eraser must sit **below** the layers that add music back:

```
┌─ top of the Selected list (highest priority) ──────────────────┐
│  Vanilla Deep Dark Music    ← optional; must be above Creative  │
│  Creative Music (Global) OR (Everywhere)   ← pick one           │
│  Underwater Music                                               │
│  New Music                                                      │
│  Volume Alpha Music                                             │
│  No Survival Music          ← the base                          │
└─ Default (vanilla) ─────────────────────────────────────────────┘
```

- Enable **Global or Everywhere**, never both.
- **Vanilla Deep Dark Music** only does anything alongside a Creative pack, and
  must sit *above* it to win.
- The **restore** packs (Volume Alpha / New Music) are meant to sit on top of
  **No Survival Music**. Enabling them without it would *duplicate* those tracks
  on top of vanilla.

## Recipes

| You want… | Enable (top → bottom) |
|-----------|-----------------------|
| Vanilla + Creative in open areas *(the classic add-on)* | `Creative Music (Global)` |
| Vanilla + Creative everywhere | `Creative Music (Everywhere)` |
| …but keep the Deep Dark ominous | `Vanilla Deep Dark Music` → `Creative Music (Everywhere)` |
| Replace **Volume Alpha only**, keep new music, add Creative | `Creative (Everywhere)` → `New Music` → `No Survival Music` |
| Replace **all** Survival music with Creative | `Creative (Everywhere)` → `No Survival Music` |
| …same, but keep the Deep Dark ominous | `Vanilla Deep Dark Music` → `Creative (Everywhere)` → `No Survival Music` |
| Original C418 only (no new music) | `Volume Alpha Music` → `No Survival Music` |
| New music only (no C418) | `New Music` → `No Survival Music` |
| Total overworld silence | `No Survival Music` |

Add **Underwater Music** on top of any recipe. Nether, End, menu, and
Creative-mode music are left untouched by all of these.

## Installing

1. Copy the pack folder(s) into `.minecraft/resourcepacks/`.
2. In game: **Options → Resource Packs**, move the packs you want into
   **Selected**, and drag them into the order shown above.
