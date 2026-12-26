# Original Awesome Button hover

Use this directional pressure recipe when the brief requests the original hover or the host already uses it. It works with any palette, size or progress treatment. Keep the input, press and accessibility rules in the guide.

## Motion

Track only when the resting face has a positive measured width. Divide the pointer’s horizontal distance from the physical left edge by that width. Use the same bounds throughout. Positive Y points down. Transform the face around its center, carrying its content with it. Leave the base, hit area and layout still.

| Position across the face | Face | Shadow |
| --- | --- | --- |
| Below 30% | Skew vertically by −1° | Skew vertically by +1° and lift 0.5 unit |
| 30% through 65% inclusive | Lower 1 unit | Lift 1 unit |
| Above 65% | Skew vertically by +1° | Skew vertically by −1° and lift 0.5 unit |

These values assume the default hover pressure of 1 and a raised face. Multiply each displacement and angle by the host's hover pressure. If the available depth is too shallow, scale the response down to leave room for the press. Keep flat variants flat. Ease into each pose and blend toward the hover color over about 150 ms. Start from the displayed frame when the pointer crosses a boundary or leaves.

Track movement by default for this recipe. With `moveEvents` off, show the middle pose during hover. With `lockedHover` on, keep the middle pose even after exit. A press overrides both. Clear transient hover on exit or touch. Reduced motion uses a static cue and skips the transforms.

## Check the boundaries

On a 200-unit face with 4 units of depth at default pressure, move from 59 to 60 units, then from 130 to 131. Expect left, middle, middle, right. At center, the face and shadow each travel one unit in opposite directions. Press from there and check that the shadow disappears at full depth. Retrace the path, press near either edge and cancel. Check that skew yields smoothly to pressure and no action fires. Repeat with tracking off, locked hover and reduced motion separately. Defer tracking at zero width and resume after measurement.
