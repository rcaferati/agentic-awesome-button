# Awesome Button compatibility reference

Use this with [AGENTS.md](AGENTS.md) when a brief calls for an original feature, a specific integration contract or the full reusable family. The guide covers the shared interaction and its checks. This file supplies the details for reproducing particular behavior.

For a single feature, use its entry, the relevant host contract and the matching rows in F. Selecting a look leaves the host API and dispatch timing intact. For the full family, implement and verify every option the platform supports, including those off by default. Report platform limits and the equivalents you used.

Follow existing host contracts, units, overrides and user choices. Share behavior across variants. For open designs these recipes are starting points. Use exact values when matching a reference, preserving a contract or implementing the corresponding family defaults. Choosing a visual element alone does not select an entire recipe.

The defaults below combine several ports. Direct geometry and spinner feedback follow the native family. Basic draws on the native themes. Compact, directional hover and status text draw on React and Vue. When matching a particular port, use its public API and defaults. Report any conflict with the shared guarantees. A new implementation can use platform equivalents.

| Entry | Use for |
| --- | --- |
| [A](#a-appearance-and-placeholders) | Configurable layout, themes, slots, presets and placeholders |
| [B](#b-motion-and-feedback) | Reference motion, ripple and haptics |
| [C](#c-progress-presentations) | Reference progress presentations |
| [D](#d-label-changes) | Changing labels and scrambling |
| [E](#e-navigation-and-sharing) | Navigation and sharing |
| [F](#f-detailed-verification) | Detailed verification by feature |
| [G](#g-input-and-host-contracts) | Input, callbacks, accessibility and host integration |
| [H](#h-asynchronous-work) | Progress completion, rollback and recovery |
| [I](#i-reference-geometry-and-hover-options) | Reference geometry, pressure and hover options |

For the original palette or directional hover use values supplied in the brief or the corresponding optional [ORIGINAL-PALETTE.md](ORIGINAL-PALETTE.md) or [ORIGINAL-HOVER.md](ORIGINAL-HOVER.md). Choose either independently.

## A. Appearance and placeholders

Respect caller content and reading order. Mount stateful content once. Measure with the actual font, scale, locale and direction. Intrinsic width includes occupied slots, gaps, horizontal padding and both borders. Exclude decoration, transient overlays, depth and shadow. Remeasure when inputs change.

Resolve each field separately. Keep explicit values distinct from inherited ones so changing the theme preserves overrides and clearing one restores inheritance.

Treat nonfinite numbers as absent for optional fields and use defaults for required fields. Clamp negative dimensions and times to zero and opacity to 0…1. Preserve explicit zero width. Stretch only into a finite offer.

**Placeholder.** Missing main content or an explicit request makes the control unavailable. Icons and numeric zero count as content. Block input immediately, preserve width through the change and distinguish missing content from active work. Apply the same continuity when content returns. Stop motion while hidden, unmeasured or removed.

| Setting | Highest to lowest priority |
| --- | --- |
| Width | `stretch` in a bounded parent → fixed `width` → explicit `autoWidth` → variant → size preset → intrinsic |
| Face height | Explicit height → variant → size preset → 52 |
| Theme | Explicit configuration → name → index → default theme |
| Visual field | Direct override → variant → size preset → inherited style → default |

Center `before → main content → after` in reading order. Accept text, icons or custom content. With `between`, distribute free space between occupied slots. Center a lone item. Give an icon alone a square face with less horizontal padding. Mount stateful content once.

**Themes and variants**

Separate outer layout and face styling. Expose rest, hover, active, depth, shadow, foreground, border, placeholder, spinner and fill colors. Support typography, padding, gaps, raise, border width and radius. Individual corners override uniform radius and stay on their physical sides in both writing directions.

Accept a custom theme, name or zero-based index. Use the first registered theme on invalid lookup. Default to `primary` and `medium`. Missing sizes fall back to medium, then direct defaults.

| Variant | Treatment |
| --- | --- |
| `primary` | Filled accent face, deeper base and contrasting label |
| `secondary` | Light or neutral face, accent border and matching label |
| `anchor` or `link` | Distinct accent for navigation. The destination determines link semantics |
| `danger` | Destructive accent with an explicit action label |
| `disabled` | Muted palette. The disabled flag controls interaction |
| `flat` | Zero raise, invisible base and shadow, optional clear face |
| Social or custom key | Theme-defined colors and caller-supplied icon. See **E** for sharing |

Explicit `flat` wins even when disabled. Otherwise select disabled when `disabled` is true, else the requested variant. Fall back to primary, then direct defaults. Preserve zero depth for a flat button even if the theme has no flat colors. `transparent` clears face, base, shadow, border and placeholder colors while retaining geometry and feedback. Direct overrides win over transparency. Explicit disabled colors win while disabled.

For pressed color prefer `backgroundActive`. Otherwise composite `pressedOverlayColor` over the resting face. Blend once using `a` (press clamped to 0…1, see I). Ordinary opacity is `1 − (1 − activeOpacity) × a`. Progress buttons stay opaque. Blend from the displayed frame. Press supersedes hover. Avoid stacking tints with explicit state colors.

Reference layer order is resting color → decorative `extra` → pressed treatment → progress fill → content and indicator. Exclude extra and spinner from intrinsic width.

These defaults set geometry and type. Resolve colors per [Presentation](AGENTS.md#presentation). Named themes replace only the fields they specify.

Start visible, enabled and at rest. Animate size and placeholder by default. Leave progress, scrambling, ripple, external highlight and locked hover off.

| Property | Default |
| --- | --- |
| Face height, raise, corner radius, border | 52, 6, 18, no border |
| Width, padding, gap | Intrinsic, 16 on each side and 0 vertically, 10 between occupied slots |
| Label | Bold system type at 14 with line height 20 |
| Active opacity | 1 |

For a placeholder exchange, animate all occupied slots out as the placeholder enters. Animate back on restoration. Reserve 120 units only when no width is specified or already measured. Center a bar 55% of inner width and one line high. With `animatedPlaceholder` sweep a clipped band 40% of the bar width across and back every 3223 ms.

Sizes are width × face height before variant overrides. Either preset can use any palette.

| Preset | Icon | Small | Medium | Large | Raise / radius |
| --- | --- | --- | --- | --- | --- |
| Basic | 60 × 60 | 120 × 44 | 200 × 60 | 250 × 60 | 12 / 8 |
| Compact | 44 × 44 | 88 × 44 | 136 × 44 | 192 × 44 | 4 / 4 |

**Basic** uses 12-unit type for Icon and Small, 14 for Medium and 16 for Large. Icon uses 4 units of horizontal padding per side. The primary variant sets height to 60 even for Small. Direct height still wins.

**Compact** uses a 4-unit gap, semibold 14-unit text and line height 24.

## B. Motion and feedback

| Change | Reference motion |
| --- | --- |
| Press | Immediately on down, move from the displayed position to full press (`p = 1`, see I). Use `pressInAnimationDuration`, falling back to `animationDuration` (140 ms) and cubic ease-out |
| Release or cancellation | Spring from the displayed position to the current hover pose or zero at rest. Reference mass 1, stiffness 447.4, damping 21.25, initial velocity 0. Allow a small upward rebound, then settle exactly at the target |
| Size | Animate width and height over 175 ms with cubic Bézier `(0.3, 0.05, 0.2, 1)`, including fixed/auto changes. Apply initial geometry directly. With `animateSize` off, omit size interpolation only. Coordinate content per [Content, sizing and change](AGENTS.md#content-sizing-and-change) |
| Direct style | Interpolate changed fields over `animationDuration` with `animationCurve` (default cubic ease-out). Include built-in label size and line height. Custom content owns its typography |
| Palette | Interpolate changed colors once over 200 ms with cubic ease-out. Include variant, theme and transparency changes |

These spring settings reproduce the original implementations. Flutter and React Native Reanimated use the values above. Swift and Kotlin use stiffness 280 and damping 20. The original fallback with `springRelease` off or no spring available is a 100 ms ease-out.

For a new interpretation, follow [Physical credibility](AGENTS.md#physical-state) and verify the visible rebound at actual size. For a held progress action, start the return after progress feedback. Reduced motion takes precedence.

- On accepted pointer activation with `ripple`, expand and fade a clipped circle from the input point to the farthest corner. Keep the message clear as the ripple crosses it. Clean up on interruption. Cancellation produces no ripple.
- With `hapticOnPress` enabled and supported, give one light impact after committing a pointer or touch press and before `onPressedIn`. Swift enables this by default. Skip keys, assistive actions and rejected downs.

## C. Progress presentations

Both recipes follow [Progress](AGENTS.md#progress). Keep the host’s completion contract. Use [H](#h-asynchronous-work) for the reference lifecycle and full family. A spinner communicates activity only. Give the confirmed outcome a distinct cue, including when work finishes before the spinner appears. Keep requested timing for the phases shown and skip obsolete steps.

**Spinner.** Coordinate these phases with the current operation.

1. **Exchange.** Preserve the row's layout space. Over 300 ms, scale and fade the entire row from 1 to 0 and a centered spinner from 0 to 1. For normalized time `t` interpolate with `1 − cos(πt/2)³ × cos(1.2πt)`. Clamp opacity and prevent negative scale. Use a native spinner or a 22-unit, round-ended 270° arc rotating every 850 ms.
2. **Fill alongside the exchange.** Translate a full-width layer behind both inside the face clip. At fraction `f` its offset is `(f − 1) × innerWidth`. Reverse the sign for right-to-left. Advance linearly from 0 to 1 over `progressLoadingTime` (3000 ms). Even at zero duration, a full bar never completes the action.
3. **Completion.** Finish any remaining visible fill over 120 ms with cubic ease-out. Skip this step for a hidden or already full bar. Reverse the exchange from the displayed frame over 300 ms. In parallel with the reverse exchange, wait 120 ms, then fade the visible fill over 160 ms with cubic ease-out. Keep the result recognizable through restoration. After feedback, release any held face before unlocking.

For **status text** keep the same completion guard and callback order. Localize the reference labels `Wait..` and `Success!` or use the supplied copy.

- Animate the action row out as `loadingLabel` slides up. Ease the fill to 85% over `progressLoadingTime` (6000 ms here) and wait.
- On completion fill the remainder over 5% of the configured travel time, rounded up to at least 1 ms for the web recipe. Bring the result down from above. Use the supplied label or default to `resultLabel` for success and a meaningful localized error for failure. Keep the same hue.
- Hold the result for `releaseDelay` (500 ms). Animate the result and fill out as the action row returns. Stay busy through restoration and release.

In either mode `showProgressBar` defaults to true. When false, omit the fill and suppress pressed darkening while busy. Preserve spinner or status text, lock and callback order.

Exclude the spinner and all temporary status and result text from the accessible name. Mirror fill direction in right-to-left layouts.

These timed fills indicate activity. Never report their position as measured progress. With reduced motion, skip the visual transitions and loops. Use static cues, keep any enabled activity fill static and full-face during work, and preserve time to recognize the result.

## D. Label changes

For the same action and target, preserve gestures and active work as content or dimensions change. If the action or target changes, follow [the input contract](#g-input-and-host-contracts). Apply the shared principles even when the old and new content have equal widths. A genuine change of action name takes effect immediately for accessibility.

Coordinate layout with the currently displayed content and the latest target. Preserve fit throughout the change. When outgoing and incoming content share the face, keep the current meaning dominant. Discard stale measurements, delayed starts and completions. An intermediate frame must never become a new target. Layout must confirm fit before settling. A timer cannot prove it. Preserve grapheme clusters and scalable final wrapping.

For changing labels, measure the displayed and target rows. Intermediate strings may delay a frame or set a width floor.

Keep transient text on one line. Measure each candidate row before display. Round required physical pixels and final intrinsic width up, available pixels down. Hold the last fitting frame on overflow. Never shrink an unconstrained auto width below the visible row. Use elapsed frame time and skip missed frames.

Clip transient text only if fixed, stretch or parent constraints prevent fit. Preserve a clear cue within the space available. Avoid ellipsis and scaling. Resume scalable wrapping only after layout confirms the current final label at a fitting or genuinely constrained width. A timer cannot prove fit.

`textTransition` controls scrambling only. With it off (default), animate a readable exchange per [Content, sizing and change](AGENTS.md#content-sizing-and-change). Keep the fitting source while auto width grows. Begin the exchange as soon as the target fits. For shrink, transition to the narrower target before shrinking. At equal widths start the transition immediately. With size animation off, apply target geometry first. If constraints prevent fit, use [Content, sizing and change](AGENTS.md#content-sizing-and-change) without waiting for impossible width.

With `textTransition` on, scramble only between distinct nonempty text labels. Skip scrambling on mount and for custom content. Keep the action identifiable while letters resolve. Preserve continuity for the first and last letters and for clusters outside the randomization groups.

1. Split into Unicode grapheme clusters. Let `N` be the larger count and `d` the configurable stagger (7 ms). Slot `i`, starting at zero, begins at `i × d`. Until then show the source cluster or nothing for a new slot. Choose the randomization group from the source for existing slots and target for new slots.
2. Randomize active slots until resolved. Animate through the candidates without flashing or cutting between glyphs. Preserve letter case and width group (`iljtfr`, `acesuvxznhok`, `mwdbpqgy` or uppercase equivalents). Keep digits within `0123456789` and symbols within `#%&^+=-`. Leave other clusters intact, including spaces, accents and emoji.
3. At `(N − 1) × d + 10 ms` resolve one slot every `d`. Remove excess trailing slots from the end first, then resolve retained slots in reading order. Total time `T = 2 × (N − 1) × d + 10 ms`. At zero stagger resolve all at 10 ms.
4. For animated auto width, differences ≤ 0.5 logical unit count as equal for scheduling only. On growth animate width over `T`, starting text at `0.3 × T`. On shrink start text first, then width at `0.3 × T` for `T`. Animate toward the leading edge during shrink and back to center afterward. For fixed, equal or snapped widths start text immediately.

## E. Navigation and sharing

Style alone never launches an action. Preserve supplied destinations, including GitHub and YouTube. Use `x` as the style key with `twitter` as an alias. Accept caller icons for every service.

1. A custom action replaces automatic sharing. A supplied `href` or equivalent also bypasses automatic sharing. Preserve native navigation and alternate navigation gestures unless the action cancels them. Block navigation while unavailable.
2. For automatic sharing accept URL, title, message, image, recipient and phone. Prefer explicit values, then the current public page URL, title and preview image where available. Trim, omit empty fields and encode each value once. Map `x` to `twitter` for hosts that use the older key.
3. Validate the destination and required fields before opening anything. Prefer native sharing when it honors the requested destination. Otherwise use the service compose action, direct link or centered window (default 640 × 480, configurable). Stop on user cancellation. Launch operations requiring a live gesture inside the original event. Defer only work that can start later.

| Destination | Payload |
| --- | --- |
| Facebook, LinkedIn | URL |
| X | Message, URL or both |
| Pinterest | URL with optional image and description |
| Reddit | URL with optional title |
| WhatsApp | Optional digits-only phone. Join message and URL with a space. Require a phone or nonempty text |
| Messenger | Recipient username |
| Mail | Subject and body containing the message and URL |
| Instagram | Direct destination URL |

## F. Detailed verification

Choose the rows that could reveal a consequential mistake in the behavior under test. Check the same guarantees across different presentations.

| Exercise | Expected result |
| --- | --- |
| Resize while held and swap variants rapidly | All layers stay aligned. Latest style wins without restarting the hold or applying a second animation. |
| Combine width settings and theme overrides | Bounded stretch wins. Fixed zero beats auto. Variant height beats size, explicit height beats both. Switch Basic to Compact with radius 9. Raise changes from 12 to 4 and radius stays 9. Clear it to get 4. |
| Change palette during press and during work. Try both outcomes | Depth, position and action count stay fixed on swap. Check all surfaces through recovery against the current face, including any partially covered areas. |
| Hover without clicking, press and drag out. Try locked hover and `active` separately | With motion, a ready raised button responds through the face or its contents. Any dip reduces the shadow. Press continues from there. Check sides only for directional pressure. Exit clears unlocked hover. Visuals never activate. Cancellation produces no ripple. |
| Tap once on an ordinary button. Include native touch on supported hosts. | One caller action even if the platform also delivers a click. With reference hooks expect `onPressIn → onPressedIn → onPressOut → onPress → onPressedOut`. |
| Press again during ordinary release | Continue from the displayed position. The old release cannot reset the new press or fire a stale callback. |
| Tap at 0, 50 and 100 ms with 100 ms debounce | First and third ordinary taps activate. A rejected progress request never enters busy state. |
| Drag out and back before commitment, then release | No action. One release even if multiple cancellation signals arrive. |
| Change a label or replace the handler for the same intent during a hold. Then change the action or target instead | Presentation and equivalent handler updates preserve the hold. A different action or target cancels it permanently, even if restored. A new gesture can use the replacement. |
| Replace or remove a long handler while held | Direct replacement fires once. Remove then re-add leaves this hold disarmed and allows a normal tap on release. |
| Disable a flat button or enter placeholder mode | No activation. The flat button stays flat. An unnamed placeholder has no focus stop. |
| Compare progress from a held key and a single assistive activation without a hold | One action per input, one accessible element. Both show work and its outcome. Only the held path depresses and releases the face. Atomic progress has start, action, completion and end without the four held callbacks. |
| Compare a held long press with the named assistive action | Each invokes the long action once without a tap. Only the held press has physical feedback and release callbacks. |
| Resolve immediately, during a transition and after extended work. Try both outcomes | No delay or movement left over from a skipped state. No premature finish. Recovery restores current content and availability without stealing focus. |
| Tap again while busy, call `next` twice, then replay it during a new run | One action and one finish for the first run. The next stays busy until its own completion. |
| Run the same action with a confirmed success and a confirmed failure | Keep the accessible name stable. Expose busy during work. Check for premature success. Compare each visible and announced result with the actual outcome. Each result is distinguishable and announced once. A fresh activation works after release. |
| Reject a task with a confirmed failure, then separately simulate a lost response and remount | Report the known failure once. A lost response leaves the outcome unknown. No conflicting submission before reconciliation, even after remount. |
| Register a completion callback and let the handler return before using it | Returning from a callback-based handler leaves the operation busy. Only its own completion can finish it. |
| Disable before `next` | Roll back once and ignore late completion. |
| Disable after `next` or remove the action before deferred delivery | Accepted completion survives disablement. Missing delivery rolls back with no action and one end callback. |
| Remove the control inside a callback | Suppress every later callback. |
| Interrupt changes of equal and unequal width | Content remains traceable. Only the latest target can settle or resize the control. |
| Change locale and text scale in a narrow parent | Preserve fit, reading order and accessible identity. |
| Enable reduced motion during work | Static presentation, same busy state and exactly one eventual completion. |
| Share with an override, a direct link, a missing recipient or user cancellation | No duplicate destination, unintended fallback or navigation from an unavailable control. |

### Reference checks

| Exercise | Expected result |
| --- | --- |
| Pause the 200 × 52 reference face with raise 6 at rest, half and full press | Match **I**. The label rides the face and adjacent controls stay still. |
| Compare Compact medium with the reference on the same surface | Compact reserves 136 × 48. Its 44-unit face travels 4 units. The exposed shadow goes from 2 units to zero regardless of palette. |
| Tap with the spinner and no bar. Try a long wait, then call `next(afterFinish)` synchronously on a fresh run | The spinner remains available during the wait. An immediate reply can skip it. After `onPressOut` expect `onProgressStart → onPress → onPressedOut → afterFinish → onProgressEnd`. Finish waits for `onPress` to return. |
| Finish at half fill, then try an error result | With full motion and a visible spinner fill, restoration begins at 120 ms. The exchange ends at 420 ms. Release a held face then if the result has had time to register. In text mode keep the error visible for the configured delay. |
| Replace equal-width labels and icons with scrambling off, then interrupt | Each exchange animates from the visible content without jumping. |
| Change text with large type, emoji, right-to-left content and a narrow parent | No split clusters or random announcements. Transient frames fit one line. Stable labels can wrap. |
| Change “Launch” to “View analytics dashboard” and back | At 7 ms stagger scrambling takes 332 ms. For animated auto width the second phase starts at 99.6 ms and ends at 431.6 ms. Check intermediate fit and rapid replacement. |

## G. Input and host contracts

Keep press feedback separate from activation. Own one initiating pointer or key per instance. Use stable bounds including hit padding. Ignore secondary pointers, repeats and duplicate events. Disabled, hidden, busy and placeholder states block new input. Busy still allows the current run to deliver its action and finish.

| Input | Required behavior |
| --- | --- |
| Eligible down | Call `onPressIn`, commit pressed state, call `onPressedIn` immediately, then animate. |
| Release inside | Claim once, stop the long timer and call `onPressOut`. Unless a long action fired, recheck eligibility, handler and debounce. If accepted, call `onPress` without a handle or start progress. Unless progress starts, return to the applicable pose in I and call `onPressedOut` at settlement. |
| Drag out, scroll takeover, lost capture or focus, disablement, hiding or placeholder entry during a hold | Cancel once. Stop the timer, call `onPressOut`, return to the applicable pose in I, then call `onPressedOut`. Re-entry and later up cannot activate. |
| Long hold | If armed at down and still eligible, invoke the long handler once at the system threshold (500 ms fallback). Only a delivered long action consumes the tap. On up or cancel, clean up once. |
| Keyboard or assistive activation | Follow native activation semantics. For a held key, use the held path and suppress any duplicate activation. A single activation without a hold is atomic. Apply the same action and debounce rules but skip the physical pose and its four callbacks. A named long action invokes only the eligible long handler. |

Accept the first eligible action. Ordinary and progress actions share monotonic debounce (`debouncedPressTime`, default 0 ms) from the last accepted action. Rejections never extend it. Long actions bypass it. A physical press without an action may animate but cannot start progress.

Bind a gesture to the intended action and its logical target. The host must expose changes to that identity. Before commitment, a change to either cancels the hold and any long timer. Returning to the original target cannot revive it. Dispatch to the latest committed handler for the same intent. Arm a long press only if its handler exists at down. Replacement takes effect immediately. Removal permanently disarms that hold. Capture `onPressedOut` before `onPressOut` for ordinary release or cancellation. For progress, capture it when final release begins.

Preserve distinct host hooks. `onPressedIn` confirms entry into the pressed state. The gesture can still be canceled before the action is accepted. A separate `onPressed` may observe the completed press animation and `onReleased` the settled release. Neither dispatches the action.

Use `onLongPress` for the long action. If the host also supplies an eventless `onLongPressAction`, it takes precedence for both held and assistive input. Never fabricate pointer events. Expose an assistive long action only when the handler can run without one.

Callbacks may remove or change the control. After each, recheck liveness, operation identity and eligibility for the next action. Disabling in `onPressIn` cancels before `onPressedIn`. Style, size or equivalent handler changes alone never cancel or replay a hold. Give gestures, releases, progress runs and content changes separate identities. On removal invalidate them first, stop timers, animations and listeners and emit nothing further.

Controlled `active` pins the face down independently of input until cleared. It never fires callbacks or overrides progress. Animate into and out of controlled and disabled appearances from the current pose. `visible` off removes the control from view, focus and hit testing and cancels a hold.

### Accessibility and integration

- Expose one native control. Use a button for actions and a link for navigation. Preserve focus and its visible indicator across changes. Avoid unintended form submission. Custom roots must reproduce native roles, focus and keys, including Enter and Space for buttons where applicable.
- Prefer `accessibilityLabel`, then target text, then the combined meaning of custom content. Name ambiguous and icon-only controls explicitly. Keep `accessibilityHint` separate. Exclude decorative, intermediate, hidden and measurement content from the name.
- Keep the action's accessible name stable through feedback. Preserve focus when the control remains focusable and respect any subsequent focus change. Expose busy before dispatch. Announce the actual outcome separately, once. Expose disabled and toggle states independently of visual pressure. Hide unnamed placeholders and mark named ones unavailable. Offer default and named long actions independently when eligible. Localize state and `accessibilityLongPressLabel`.
- Respect text scaling, contrast settings and minimum target size (often 44 or 48 logical units). Expand hit and semantic bounds together without overlapping neighbors. Mirror reading order, alignment, clipping and directional progress.

**Reduced motion** takes precedence even mid-transition. Settle directly to the appropriate static pose, including full depression for a held press. Skip animation, loops, intermediate frames and visual delays. Preserve recognizable states and time to understand the outcome. Keep callback order, long-press timing, debounce, deferred delivery and handle validity.

Use host conventions. Keep the action, destination and data under caller control.

Support custom roots, references, layout styles, focus options, test identifiers and extra attributes. Forward unrelated attributes and actions while protecting internal handlers, role and state. Route callbacks and native events through one activation decision. A registered consumer can supply the action and finish progress through the current handle. Internal forwarding alone never starts progress.

For navigation and sharing, follow E. Styling never authorizes an action.

## H. Asynchronous work

Only accepted actions with `progress` start a busy run. Give `onPress` a run-specific completion function. The combined interface below covers native completion callbacks and web results. For existing hosts preserve the actual signature, including the leading event in React and Vue. For a new full family support these calls or typed equivalents.

| Call | Meaning |
| --- | --- |
| `next()` | Finish this run successfully |
| `next(afterFinish)` | Finish and invoke the supplied callback once the control has released and unlocked |
| `next(true)` or `next(false, resultLabel)` | Finish with a success or failure outcome and an optional caller-supplied label |

Use the completion source defined by the host. In callback mode, a normal return or a resolved task that only arranged later work does not finish the run. In task mode, use the task's actual outcome. Handle throws and rejections as failures when they establish that the action failed. Guard all completion paths with the same one-use check.

The handle controls only the button. If the response is lost, let the host reconcile the original action and prevent conflicting submissions in the meantime. Never resubmit automatically on timeout, rollback or remount.

1. **Lock.** Set busy before calling `onProgressStart` once. For held input finish pressing to full depth (`p = 1`, see I) and stay down without a release flash. Atomic input skips the physical pose. Begin feedback immediately. Deliver the latest eligible `onPress(next)` for the accepted action and target once on the next event-loop turn or frame. Where the host requires a live gesture, dispatch inside the original event per E and skip deferred delivery.
2. **Resolve once.** Accept only the first valid completion. Capture outcome, `afterFinish` and `onProgressEnd` immediately. If synchronous, wait for the action and associated event deliveries to return before presenting the outcome. Ignore duplicate, stale or disposed handles.
3. **Return.** At recovery, return to the latest content and release the held face. Call `onPressedOut` when release settles. Atomic input skips the physical release and that callback but still transitions content. Restore current configuration, clear busy, call `afterFinish` then `onProgressEnd`. Disablement after the result is accepted preserves these callbacks.

Roll back if the original action or target is no longer available before delivery or the host disables the control or makes it a placeholder before accepting completion. The button's own busy lock never triggers rollback. Invalidate the handle, restore the current appearance, finish any physical release as above, clear busy and call `onProgressEnd` once. Skip `afterFinish`. Removal always stops further callbacks. Rolling back the button cannot undo an action already dispatched.

## I. Reference geometry and hover options

Use logical units, positive Y down. Reserve `W × (H + D)` with width `W`, face height `H` including padding and border, and raise `D`. Given total height, subtract `D` once for `H`. Allow shadow and rebound outside the stationary control.

One press value `p` drives the reference press. Rest is `0`, full press is `1`. Use `g = clamp(p, -0.25, 1)` for geometry and `a = clamp(p, 0, 1)` for paint. Center horizontally and draw back to front.

| Layer | Width | Height | Top Y |
| --- | --- | --- | --- |
| Flat translucent shadow | `0.98 × W` | `max(0, H − D)` | `2.5 × D − 0.5 × D × g` |
| Dark base | `W` | `H` | `D` |
| Moving face | `W` | `H` | `D × g` |

Match outlines. Omit zero-height shadows. At zero raise omit both base and shadow. Clip effects to the moving face. Keep the main cue clear of the clip and legible through press and rebound. Only the outer control handles input. Preserve real depth even with blur or scaling.

Use the direct raise of 6 unless a preset or explicit value applies. Basic uses 12 and Compact uses 4 across sizes. A face size alone never selects a preset. Honor flat mode.

Check a 200 × 52 face raised by 6 before pixel rounding. Reserve 200 × 58. The shadow is 196 × 46.

| Press | Face top | Base top | Base bottom | Shadow bottom |
| --- | --- | --- | --- | --- |
| Rest | 0 | 6 | 58 | 61 |
| Halfway | 3 | 6 | 58 | 59.5 |
| Fully down | 6 | 6 | 58 | 58 |

On down move from the current pose toward `p = 1`. For progress follow H. On ordinary release, cancellation or recovery, return from the displayed position. Settle at rest or the applicable hover pose unless controlled `active` still holds the face down. A new press interrupts ordinary release and invalidates its completion. Derive layers from displayed dimensions. Animate each property once. Finish on settlement, or immediately when motion is disabled.

Use the selected hover recipe for both face and shadow while hovering. Press takes over from the displayed pose, blending to full depth without adding both displacements. Clear transient hover on exit or touch. Track against the resting face. With `moveEvents` off use centered pressure. `lockedHover` holds it without enabling input.

Directional pressure is optional. Use the original choreography only if specified by the brief, the optional [ORIGINAL-HOVER.md](ORIGINAL-HOVER.md) or the host contract.
