## 2026-12-28 — Gen1Recomp 0.4.21 compatibility refresh
- Raised the manifest engine requirement to `>=0.4.21` while preserving any existing upper bound.
- Audited the Gen1Recomp v0.3.57–v0.4.21 API changes. This API 2 mod keeps its existing hooks and registries; no Lua migration was required because API 1/2 contracts remain supported.
- Gameplay behavior, save formats, assets, and progression rules are unchanged.

## 2026-10-04 — Gen1Recomp 0.3.51 compatibility refresh

## 2026-10-06 — Gen1Recomp 0.3.57 compatibility refresh
- Raised the manifest engine requirement to `>=0.3.57` while preserving any existing upper bound.
- Audited the Gen1Recomp v0.3.54–v0.3.57 release and source diff; no Gen 1/Gen 2 public hook or Mod API change used by this mod required a Lua code change.
- This is a compatibility metadata/documentation refresh; gameplay behavior, save formats, assets, and progression rules are unchanged.

- Updated the manifest engine requirement to `>=0.3.51` for the current Mod API 2 runtime.
- Revalidated the existing public hook/registry surface without changing gameplay behavior, assets, save formats, or progression rules.
- This entry is a compatibility maintenance update; install the matching release build before testing.

# Changelog

## 0.2.0 — 2026-08-24

This release renames the player-facing mod title to **Gen 2 Case Style** and adds native Crystal coverage for Gen1Recomp `0.2.24` and later. The package remains a presentation-only formatter: it uses the existing Generation II manifest scope and `GameVersion.generation(playing) == 2` guard, so Gold, Silver, and Crystal share one safe renderer path while Generation I remains untouched.

The regression suite now explicitly loads the Crystal runtime and confirms that the formatter installs there. The stable internal hot-reload marker and all save-backed name-protection behavior are preserved.

## 0.1.2 — 2026-08-22

This release packages the corrected engine-authored preset formatting in a higher version so a launcher installation of the earlier 0.1.1 build can update normally. Its functional behavior is the corrected preset behavior documented below.

## 0.1.1 — 2026-08-22

This corrected release explicitly covers the engine-authored initial player-name presets on the Gold and Silver name-selection menu. They now use the same readable title case as other static UI text: `Gold`, `Hiro`, `Taylor`, and `Karl` in Gold, with the equivalent Silver presets formatted the same way.

The preset menu is not treated as user-entered data. The existing save-backed protection remains limited to actual player/rival names, Pokémon nicknames, custom box labels, and Day-Care names after they exist in the save.

## 0.1.0 — 2026-08-21

This initial public release adds **Gold/Silver Case Style** for the Gold and Silver builds of Gen1Recomp. It applies a presentation-only sentence-style formatter to engine-authored all-caps text at the shared Generation II font encoding boundary.

The release preserves player and rival names, party and boxed Pokémon nicknames, custom box names, and Day-Care names exactly as entered. It keeps common interface abbreviations such as HP, PP, TM, HM, EXP, ID, TV, CD, and KO uppercase, while normalizing native franchise terms including Pokémon, Pokédex, Pokégear, and Exp. All.

The package declares Generation II scope, uses `GameVersion.generation(playing) == 2` as a second runtime guard, and includes a standalone regression suite covering formatting, user-name protection, no-save-mutation behavior, and hot reload safety.
