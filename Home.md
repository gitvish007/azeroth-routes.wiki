**Azeroth Routes** points you toward the nearest dungeon, raid or exploration area your character still needs in **World of Warcraft 3.3.5a (build 12340)**. Start wherever you are in Kalimdor, the Eastern Kingdoms, Outland or Northrend. The addon reads your character’s achievements and advances when you earn credit.

[Download the latest addon ZIP](https://github.com/gitvish007/azeroth-routes/releases/latest) · [Report a problem](https://github.com/gitvish007/azeroth-routes/issues) · [MIT license](https://github.com/gitvish007/azeroth-routes/blob/main/LICENSE)

## Install and find your first stop

1. Exit WoW. On the release page, expand **Assets** and download the ZIP with `WoW-3.3.5a` in its name.
2. Extract the `AzerothRoutes` folder into your game’s `Interface/AddOns/` folder. The resulting path should be `Interface/AddOns/AzerothRoutes/AzerothRoutes.toc`. When updating, replace the previous addon folder.
3. Enable **Azeroth Routes** at character selection and log in. The login message shows the installed version.
4. Click the **teal-and-brass compass on the minimap** or enter `/aroute options`. On a new character, all three activities are enabled. Adjust the **Track** checkboxes to choose what you want to do. Drag the compass around the minimap rim to move it.
5. Outdoors, follow the navigation arrow. Click it or enter `/aroute next` to open the destination’s zone map. Hover over its pin for the name, coordinates and travel notes.

## Choose what to track

| Tab | How to browse | What the addon checks |
| --- | --- | --- |
| Exploration | Continent → Region → Area | The area’s discovery criterion. A completed zone achievement clears all its areas. |
| Dungeons | Expansion → Dungeon | The dungeon achievement or a qualifying repeat clear. Burning Crusade and Wrath dungeons track Heroic. |
| Raids | Expansion → Raid | The raid’s completion credit. Trial of the Crusader, Icecrown Citadel and the Ruby Sanctum track Heroic in either raid size. |

Each tab has its own **Track** checkbox. **Continent** controls exploration. **Expansion** is shared by Dungeons and Raids and offers Classic, Burning Crusade and Wrath. Your checked filters determine what you can browse even with tracking off. You can combine activities and locations using the checkboxes.

**Try it from Orgrimmar.** Enter `/aroute filter exploration`, then `/aroute continent kalimdor` to follow the nearest missing discovery in Kalimdor. Enter `/aroute kalimdor` to see the remaining pins. From Silvermoon, use `/aroute continent ek` and open the overview with `/aroute ek`.

## Read the arrow and use the map

| Click a numbered pin | Left-click | Right-click |
| --- | --- | --- |
| Continent map | Zoom into its zone | Zoom into its zone |
| Zone map | Make it your current destination | Mark it done |

Automatic navigation prefers unfinished stops on your current landmass. Pin numbers stay the same as you complete stops. The current target has a gold number. The map shows pending stops and queued repeats. A destination you **Make current** stays visible even if you turn off its activity or uncheck its location filter.

The arrow gives a straight-line bearing while you travel or browse another map. For crossings and hidden entrances, consult the pin’s travel notes. If your chosen destination is on another continent, the tracker names that continent and starts giving a bearing once you arrive. Inside a dungeon or raid, outdoor navigation pauses. When you leave, it refreshes your progress and resumes.

## Understand progress and farm an instance

- **Partial** means your character has Normal credit and still needs Heroic. Hover over the row to see why. One row and one pin cover both difficulties.
- **Make current** pins an area, dungeon or raid. On a completed instance it starts a farm run that waits for fresh qualifying credit. For example, your group’s Taragaman the Hungerer kill finishes a Ragefire Chasm repeat. For eligible Wrath Heroics, use the in-game **Dungeon Finder → Specific Dungeons** to queue and teleport inside when your party is ready.
- **Reset / redo** queues a repeat that stays pending when you switch destinations. To revisit a discovered area, use **Reset / redo**, then **Make current**. Coming within **7 yards** completes an already-credited exploration repeat. A first visit uses WoW’s discovery credit.
- **Mark done** manually completes a stop and hides its pin. **Use achievement** clears its override and reads the character’s earned credit again. Select a region in Exploration to apply a progress action to all its areas.

## Recover or reset navigation

| Control | When to use it |
| --- | --- |
| **Reset Navigation** | Release your chosen destination and resume following the nearest unfinished stop. A temporary farm run returns to its previous completion status. |
| **Reset position** or `/aroute reset` | Recover a missing navigation window near the top center. This also shows tracking and preserves filters and progress. To move the window, enter `/aroute unlock`, drag it, then enter `/aroute lock`. |
| **Global Reset** | Clear this character’s manual completions, queued repeats, repeat encounter progress and chosen destination across all continents. After you confirm, the addon rebuilds route progress from your achievements. |

## Chat commands

| Command | What it does |
| --- | --- |
| `/aroute` · `/aroute next` | Open your continent map or jump to your target’s zone. |
| `/aroute options` · `/aroute help` | Open settings or print the commands in chat. |
| `/aroute kalimdor` | Open a continent. Also accepts `ek`, `outland` and `northrend`. Add `next` or a pin number, for example `/aroute ek next`. |
| `/aroute filter dungeons` | Select one activity. Presets are `dungeons`, `raids`, `exploration`, `all` and `none`. |
| `/aroute expansion wrath` | Select the instance expansion. Presets are `classic`, `tbc`, `wrath`, `all` and `none`. |
| `/aroute continent outland` | Select exploration locations. Presets are `kalimdor`, `ek`, `outland`, `northrend`, `all` and `none`. |
| `/aroute redo "Ragefire Chasm"` | Reopen a named stop. Use `done` to mark it complete or `auto` to restore achievement tracking. |
| `/aroute redo zone "Durotar"` | Apply the action to a zone’s exploration stops. Also accepts `done zone` and `auto zone`. |
| `/aroute show` · `/aroute hide` · `/aroute toggle` | Show, hide or toggle navigation. |
| `/aroute unlock` · `/aroute lock` · `/aroute reset` | Allow dragging, lock the tracker, or restore its position. |

For the instance list by zone, including Wrath entrances in Kalimdor, see the [route catalog](https://github.com/gitvish007/azeroth-routes#wrath-dungeons-and-raids).