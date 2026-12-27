# Strength-Eater chart: design note

> Status: **agreed** (2026-12-27). Change this note first when the design changes.

One screen of a larger game. It shows what the player wears, what they carry, and the powers
their body and gear give them, drawn as a curve over a honeycomb chart.

## Layout

```
+--------------+-------------------------------------------+
| Character    |                                           |
| (6 slots)    |        Strength-Eater chart               |
|--------------|        (honeycomb + curves)               |
| [filter  X]  |                                           |
| Inventory    |                                           |
| grid, scrolls|  [horizontal scroller]                    |
+--------------+-------------------------------------------+
| Numbers strip (full width)                               |
+----------------------------------------------------------+
```

## The chart

- **Background:** a honeycomb of uniform (regular) hexagons, about **8 rows** high.
- **X axis = powers.** Each full hexagon in the bottom row is one letter. We start with
  **A to J**, about **6 letters visible** at once; a **horizontal scroller** under the chart moves
  along the rest.
  The position is continuous: A+0,5 is the same place as B-0,5.
  The letters are pairs of opposites: a power's counterpart sits two letters away
  (for example a fire spell and fire resistance).
- **Y axis = strength versus control.** Low on the chart is raw strength (a powerful blast where
  you stand); high is control (a weaker attack that reaches far). Players pick their own balance.
- **The curve:** each source (body trait or item) adds a curve; all of them are summed into the
  final curve.
- **Lit (bold) hexagons:** every hexagon the final curve passes through. Each lit hexagon is a power
  the player has, at that strength-to-control level. This includes the hexagons in the shifted rows
  that sit between two letters; what those mean is for the larger game to decide.

### Curve shapes

Every source gives three numbers: **height**, **width** and **position** (on the X axis).

| Source | Typical shape |
|---|---|
| Body traits (strong muscles, horns, wings, fish tail, ...) | form the baseline curve |
| Armour | low and wide: helps many powers a little |
| Weapon | narrow and high, *or* low with a hump on each side of its position |

Maths: a single hump is a bell curve (a Gaussian) with that height, width and centre.
The two-hump shape is two smaller bells, one on each side of the position.

### Selecting an item

- Clicking an inventory item selects it. Clicking a full slot selects the item worn there
  (and filters the inventory, see below).
- **Inventory item selected:** draw the item's own curve, and the final curve you would have
  with it added to your build.
- **Worn item selected:** draw the item's own curve, and the final curve you would have
  *without* it (what you would lose).
- The overlays are drawn on top of the real curve and never change which hexagons are lit.

## Character and inventory

- **Slots:** head, chest, left hand, right hand, legs, feet.
- **Drag and drop** to equip (inventory to slot) and unequip (slot to inventory).
  Dropping onto a full slot swaps: the old item goes back to the inventory.
- **Tooltip** on hover, showing the item's name and its three values.
- **Filter:** clicking a slot shows only the inventory items that fit that slot. A bar just above the
  inventory shows the filter, with an **X** on the right to go back to all items.
- **Worn items are not shown in the inventory.**
- The inventory grid is 4 columns wide and scrolls.

## Numbers strip

One column per curve source: body traits first, then the six worn items. Each column shows
height and width on top and position on the bottom line, as letter plus offset
(for example `A +0,3`). Numbers use a decimal comma, as in the sketch.

## Scope

**In this screen:** everything above, with a small set of made-up body traits and items as sample data.

**Belongs to the larger game (not built here):** combat; damage or warnings when a power is
stronger than its resistance (a warning may be added here later); what the in-between hexagons mean;
loot; saving and loading; changing body traits.
