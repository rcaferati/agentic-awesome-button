# Original Awesome Button palette

Use these values when the brief explicitly requests the original colors. Choose the requested palette independently of layout, motion and progress style. Keep caller overrides. Where this sheet leaves a state unspecified, use the relationships in the guide.

## Reference

| Role | Color |
| --- | --- |
| Face / base | `#2563EB` / `#1D4ED8` |
| Label and spinner | White |
| Shadow, placeholder and progress fill | Black at 15% each |
| Pressed overlay | Black at 8% over the resting face |
| Disabled face / base | `#B8C6DB` / `#98A9C2` |
| Disabled shadow / label | Black at 10% / `#F8FAFC` |

## Basic and Compact

Basic uses the native Basic theme. Compact uses the declared Vue web colors. Start from the reference colors and replace the listed roles. An explicit pressed color replaces the pressed overlay. Use the guide's color relationships for states without a supplied color.

| Role | Basic | Compact |
| --- | --- | --- |
| Primary face / base | `#4688C5` / `#31608B` | `#1E88E5` / `#1565C0` |
| Primary hover / pressed | Derive hover / `#3B72A5` | `#1976D2` / `#1669BB` |
| Primary progress fill / spinner | `#295075` / `#B3E5E1` | Inherit |
| Shadow at rest and while disabled | Inherit | Black at 30% |
| Disabled face / base | `#DFDFDF` / `#CACACA` | `#AFAFAF` / `#888888` |
| Disabled label | `#B6B6B6` | `rgb(149.5, 149.5, 149.5)` |

**Check enabled labels, too.** White text on the resting primary face has a contrast ratio of 3.76:1 on Basic and 3.68:1 on Compact. Both fall below the [WCAG AA minimum of 4.5:1 for normal-size text](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html). The reference blue gives 5.17:1 with white text.

Check legibility on the rendered surface, including the progress fill. The original web implementations can render different pressed shades under the pointer. Where adjustment is open, improve legibility and report the change. For example, `#333333` is a more readable disabled label on Compact. If exact values are required and conflict with contrast requirements, flag the affected state and propose the smallest adjustment before changing a locked value.
