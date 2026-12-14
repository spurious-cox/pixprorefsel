# PixProRefsel 1.6.5

Shrinks or grows the active selection in Pixelmator Pro with a slider, and
shows the change live as you drag.

"Refsel" is short for Refine Selection: a condensed version of Pixelmator Pro's
Refine Selection command, with the shrink and grow slider on its own.

Requires macOS 13 or later on Apple silicon, and Pixelmator Pro. Both the 3.x
build and the Creator Studio build work; the app drives whichever one is in
front.

## Using it

PixProRefsel is a small floating panel that stays above Pixelmator Pro and
never takes focus from it, so you can leave it up while you work.

1. Make a selection in Pixelmator Pro.
2. Drag the slider. Left shrinks the selection, right grows it, and the
   selection follows as you drag.
3. Let go. The size is fixed and the slider returns to the center, ready for
   the next nudge. Nudges add up.
4. To refine the amount you just applied, type a new number in the **Change**
   field and press Return, for example 0.9 to 1. The change is replaced, not
   added to. The field stays available until you drag again or change the
   selection some other way.

**New Layer** turns the selection into a shape on its own layer, in one click
and with no empty layer left behind. The menu beside it puts the new layer
above or below the current one (your choice is remembered), and the new layer
becomes the current layer. The color well between **Help** and **Dismiss** sets
the shape's fill color (bright red to start), and is remembered too. The Change field stays on screen showing the amount,
but can no longer be edited, since the layer is now the latest step.

The **Units** menu chooses how the amount is shown: pixels, centimeters or
inches. Centimeters and inches use the document's resolution, and your choice
is remembered. The slider covers 200 pixels each way, and a shrink stops short
of erasing the selection.

Each drag is one step in Pixelmator's undo history, so Undo reverses it.
**Hide Help** and **Help** show and hide the help text; **Dismiss**, or closing
the window, quits the app.

The panel stays with Pixelmator Pro: it is shown only while a Pixelmator window
is on screen. It lives on that one Space only, so swiping through other
Spaces never shows it (the Colors panel behaves the same), and it moves to the display that
window is on. Move it where you like once; it returns to the same place
relative to the Pixelmator window each time. It is not attached, so moving the
Pixelmator window leaves it where it is.

## Emulating a shape stroke

PixProRefsel can stand in for a stroke around a layer's outline: select the
outline, grow the selection by the stroke width, then click **New Layer** with
*Below current layer*.

The new shape is completely filled, not an outline. Enlarged and placed below
the original layer, it shows around the edge and can look like a stroke. Unlike
a real stroke, it is not attached to the shape: if you move, resize or edit the
original layer, the new shape stays where it was.

## Notes

- A selection has to be active, and a document open, or the panel says so.
- The first time you use it, macOS asks to let PixProRefsel control Pixelmator
  Pro. Allow it.

## Updates

When it opens, PixProRefsel asks GitHub whether a newer release exists — at most
once a day, giving up after three seconds — and says nothing if you are up to
date or offline. If there is a newer one, it shows in the status line:

    Update available: X.Y.Z  —  brew upgrade --cask pixprorefsel

It only ever reports: nothing is downloaded and nothing replaces itself.

## Problems or suggestions

Please open an issue at
https://github.com/spurious-cox/pixprorefsel/issues

## Keep all the PixPro apps in one place

[Flache](https://github.com/spurious-cox/flache) is a floating dock for the apps you choose, shown and hidden with a hotkey. Make a PixPro panel in it and every PixPro app is one click away while you work in Pixelmator Pro.

## Trademarks

Pixelmator and Pixelmator Pro are trademarks of the Pixelmator Team Ltd. PixPro apps are independent and are not affiliated with, endorsed by or sponsored by Pixelmator or Apple.
