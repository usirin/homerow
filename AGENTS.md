# homerow

A World of Warcraft: Forever addon that makes casual play nicer. First job: switch key
bindings between QWERTY and Colemak-DHm with one slash command.

## How we work

Use Matt Pocock's skills (the `mattpocock-skills` plugin, turned on in `.claude/settings.json`)
from planning to shipping. Keep it chill: small changes, plain words, no extra process.

## Design

- One addon, small files inside. No shared library.
- Keys are saved by position (for example "left home row, ring finger"), and a small table per
  keyboard layout turns positions into letters. WoW binds keys by the letter they type, and
  Karabiner or QMK do the Colemak remap, so the key in WASD's spot types W A R S.
- The game refuses key changes in combat: check `InCombatLockdown()`, and swap after
  `PLAYER_REGEN_ENABLED`. Back up the loaded binding set before `SaveBindings`.

## WoW: Forever facts (checked 2026-11-28, community sources)

- Released 2026-11-04. It runs on the modern (Mainline) engine, so write modern-WoW code, not
  Classic code: `C_Spell`, `C_Item`, `C_UnitAuras`, and no `GetSpellInfo` or `UnitBuff`.
- `.toc` needs `## Interface: 16001`. Use one plain `.toc` file.
- Mac addon folder: `/Applications/World of Warcraft/_forever_/Interface/AddOns/` (from guides;
  confirm with Battle.net, gear icon, "Show in Finder").
- Wrap every `RegisterEvent` in `pcall`: an event the client lacks breaks the whole file.
- `ReloadUI()` is blocked for addons; type `/reload`.
- References: https://warcraft.wiki.gg/wiki/Patch_1.60.1/API_changes,
  https://warcraft.wiki.gg/wiki/API:SetBinding, and the Forever notes in
  https://github.com/chriswa/wow-addon-claude-chat (no license: read it, don't copy it).
