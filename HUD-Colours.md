# HUD Colours

**Commander → HUD colours.** Recolour your HUD with **EDHM** (Elite Dangerous HUD Mod), or with the game's own colour matrix (no mod needed).

## EDHM setup
1. Install EDHM. The easiest way is [EDHM-UI](https://bluemystical.github.io/edhm-api/).
2. ED Toolbox finds your game folder (`…\Products\elite-dangerous-odyssey-64`) from EDHM-UI's settings or the usual Steam, Epic and Frontier paths. Otherwise use **Browse…**.
3. "EDHM installed" turns green when the `EDHM-ini` folder is found.

## Themes
- The list shows **Current settings** (what the game uses now), your themes, and **EDHM-UI's themes**.
- Click one to load it into the editor.

## Editor
- The same settings as EDHM-UI: 760 values in 12 groups (Panels, Reticles, Ship panels, Shields, Radar, On-foot HUD…).
- **Colours:** click the swatch for RGB(A) sliders, or type a hex value.
- **Brightness:** sliders. **Modes:** dropdowns. **On/off:** checkboxes.
- **Filter settings** finds anything, e.g. `shield`, `radar`, `text`.

## Buttons
| Button | Does |
|---|---|
| **Apply to game** | Backs up your HUD, writes the theme into EDHM-ini. Then **press F11 in game**. |
| Save as theme | Saves it in ED Toolbox's themes (EDHM-UI format) |
| Save to EDHM-UI too | Also puts it in EDHM-UI's Themes folder |
| Export zip… | A zip that EDHM-UI (or ED Toolbox) can import |
| Import… | EDHM-UI theme zips, `ThemeSettings.json`, or older ini themes |

## Backups
- A backup is made automatically before every apply or restore. **Back up now** makes one manually.
- Each backup has the EDHM-ini files and the game's colour matrix file.
- You can **Restore** it, **Open in editor**, or save it as a **Zip**.

## Game HUD colour matrix (no mod)
- Edits `GraphicsConfigurationOverride.xml`, with a before → after preview and presets (Blue, Green, Purple, White…).
- **Restart the game** to see the change.

Credits: EDHM by psychicEgg, EDHM-UI by Blue Mystic (theme template GPL-3.0).
