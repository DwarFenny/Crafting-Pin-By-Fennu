# Crafting Pin - By Fennu (test build)

Test build for GAMMA.

## Use

- At a workshop, select an unlocked recipe and press `Alt+\` to pin or unpin it.
- In the inventory, select a weapon, outfit, or helmet and press `Alt+\` to pin or unpin it. You can also use its right-click action when SortingPlus is enabled.
- Press `Alt+=` to show/hide the pinned UI. The key and modifier for both actions can be changed in MCM.
- Required items are listed on the left side of the HUD; matching items in the player's backpack are highlighted.
- Use the **HUD layout and appearance** MCM section to adjust scale, width, position, font family/size, and background opacity.
- If Wearable Devices is installed, enable its compatibility option in MCM to add a fourth Promin page and allow up to 17 simultaneous pins. Press `4` while the Promin is raised to open it. The page automatically fits as many pinned items as the screen can show. Use the mouse wheel or Page Up/Page Down to change the active pin. Press Delete to enter the orange-highlighted removal mode, select a pin, and press Enter to remove it. Delete or Backspace exits removal mode; changing pages or lowering the Promin also clears it. The WD-configured exit key (Mouse 4 by default) closes the Promin.
- With Wearable Devices installed and the Vektor watch in the Arcs Monochromatic theme, press `4` while the watch is raised to open the Crafting Pins face. The face shows the selected pinned item (or recipe) and its requirement counters. Rows are fitted to the round screen (wider in the middle) and long names wrap; when the content does not fit, the mouse wheel scrolls the text. Page Up / Page Down (configurable in the **Wearable Devices page shortcuts** MCM section) change the selected pin, Delete toggles removal mode, Enter removes the selected pin, and Delete or Backspace leaves removal mode. Markers are compact: `+` available, `-` missing, `!` missing part, `45%` worn part. Crafting Pin adds this face itself from its own script (face 5 is registered with the Vektor host when the game loads the script). No Wearable Devices files are changed.
- Use the **Wearable Devices page appearance** MCM section to change the Promin page font and size. The font list uses short, directly readable names. The **Wearable Devices page shortcuts** section configures navigation, removal-mode, confirmation, and cancel keys/modifiers. Crafting Pin's regular pin/unpin and visibility shortcuts are ignored while the Promin is open, so they do not conflict with WD controls.

The weapon parts check uses GAMMA's Weapon Parts Overhaul missing-part marker. The right-click context-menu action and inventory highlighting use SortingPlus APIs when SortingPlus is enabled. The inventory hotkey, crafting pins, and HUD do not require it.

This is an early test build. Material counts are taken from the player's inventory (excluding the belt); workshop stash contents are not counted. Test in a disposable save and report script errors or UI overlaps.

## Suggested checks

1. Pin a weapon with a missing part (for example, a bolt). Its row should say `MISSING` and name the absent component.
2. Put the matching spare part in the player inventory. The row still says `MISSING` because that describes the weapon; the spare should no longer be highlighted.
3. Pin a weapon with a damaged but installed part. Its row should say `WORN <condition>%` and name the component.
4. Pin an unlocked crafting recipe and check that its item counts update after moving materials into or out of the player inventory.
5. With Wearable Devices enabled in MCM, raise the base-tier Promin and press `4`; check the fourth page, automatic multi-pin layout, Delete removal mode, and exit/re-entry behavior.
