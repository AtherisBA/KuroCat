# Spec: customizable keyboard & mouse colors ("desk theme")

Goal: let the user recolor the 3D keyboard and mouse (e.g. a pink GravaStar
Mercury K1 Sakura keyboard + a white Logitech G Pro X2 mouse with a black top),
via settings.json, the MCP `update_settings` tool, and a preset row in the menu.

## Data model

New optional settings field `deskTheme` (camelCase in JSON, `desk_theme` in Rust),
an object whose fields are all optional hex strings `#rrggbb`:

| field            | replaces current hard-coded value (src/keyboard3d.ts)        |
|------------------|---------------------------------------------------------------|
| `caseColor`      | base `#202229`                                                |
| `bezelColor`     | bezel `#2c2f38`                                               |
| `plateColor`     | plate `#181a20`                                               |
| `keycapColor`    | base keycap top `#f9f8f3`, side `#dad7cd` (derive side ~15% darker) |
| `modKeyColor`    | mod keycap top `#e6e4db`, side `#c4c0b4` (derive side)        |
| `accentKeyColor` | orange keycap top `#f59b2e` (atlas, incl. line ~383), side `#c4741a` (derive) |
| `legendColor`    | legend text on base/mod keys `#2b2d34`                        |
| `accentLegendColor` | legend text on accent keys `#ffffff`                       |
| `mouseBodyColor` | mouse dome side/lower color `#cbc8be` / 2D fallback `#f4f4f0` |
| `mouseTopColor`  | mouse dome top/button-area color `#f7f7f2`                    |
| `mouseWheelColor`| wheel `#555966` (both the material and the lerp base at ~line 1123) |

A missing/empty/invalid field means "use the original default" — with no
`deskTheme` at all the app must look exactly as before.

## Changes (follow how `collarColor` is wired end to end)

1. `src-tauri/src/config.rs`: add `DeskTheme` struct (all `Option<String>` or
   `String` defaulting to empty, `#[serde(default, rename_all = "camelCase")]`),
   field `desk_theme` on the settings struct with `#[serde(default)]`, and
   `normalize_desk_theme()` that keeps only valid `#rrggbb` (lower-cased) values.
   Call it where `normalize_collar_color` is called (load and in lib.rs ~941).
2. `src-tauri/src/mcp.rs`: add `deskTheme` (object with the fields above, each
   `{"type":"string","description":"hex #rrggbb"}`) to the `update_settings`
   input schema, and apply it in the handler (merge: only supplied fields
   change; a field set to "" resets it to default). `get_settings` must return it.
3. `src/keyboard3d.ts`: add `public setDeskTheme(theme: DeskTheme | undefined): void`
   that recolors live without rebuilding the scene where possible (materials,
   instance colors, keycap atlas — regenerating the atlas texture is acceptable).
   Keep the pressed-key glow (`hitColor`) and right button (`rightBtnColor`) logic
   unchanged. Put defaults in one exported `DEFAULT_DESK_THEME` constant.
4. `src/catEngine3d.ts`: expose `setDeskTheme()` passing through to the desk.
5. `src/main.ts` and `src/obsMain.ts`: add `deskTheme?` to the settings type and
   call `engine3d.setDeskTheme(settings.deskTheme)` next to `setCollar(...)`.
6. `src/menuMain.ts` + `menu.html`: in the same section as the collar buttons, add a
   "Keyboard" preset row with 3 buttons: `Classic` (clears deskTheme), `Sakura`
   (pink keyboard + white/black mouse, values below), `Snow` (all-white keyboard:
   case `#f2f2f0`, bezel `#e4e4e0`, plate `#d8d8d4`, keycaps `#ffffff`, mod `#eeeeea`,
   accent `#9ec9ff`, legend `#3a3d46`). Use existing i18n mechanism; add the label
   key to every file in `locales/` (English text is fine for non-English files).

Sakura preset values:
case `#f6c9d8`, bezel `#fbdbe6`, plate `#eab4c8`, keycap `#ffe4ee`, mod `#fbd0df`,
accent `#ff8fb8`, legend `#b0577a`, accentLegend `#ffffff`,
mouseBody `#f5f5f3`, mouseTop `#1e1f22`, mouseWheel `#2a2b2f`.

## Out of scope
- 2D renderer (`catEngine.ts drawKeyboard`) — leave unchanged.
- New keyboard layouts (75%).
- Android entry.

## Acceptance
- `npx tsc --noEmit` passes.
- Rust compiles (`cargo check` in src-tauri if cargo is available).
- Without `deskTheme`, rendering code paths use identical colors to before.
