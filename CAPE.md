# How CAPE guides Agentic Awesome Button

**Creative Agency, Predictable Execution**

> Maximize expressive freedom. Minimize uncertainty about the consequences of actions.

The instructions are part of the agent's working environment. If several agents make the label float above the moving face, first check whether the guide says which layer owns the label. One clear relationship can fix that mistake and still leave the agent free to invent a new design.

## Give each file one job

| File | Reader | Test |
| --- | --- | --- |
| [README.md](README.md) | Someone discovering Awesome Button | Can they recognize the interaction and give an agent a useful brief? |
| [AGENTS.md](AGENTS.md) | A coding agent in a target project | With this file and a brief alone, can it design and verify a button or a set of variants? |
| [REFERENCE.md](REFERENCE.md) | An agent matching original features or integration contracts | Alongside the guide, can it reproduce one requested feature independently or verify the full family? |
| [ORIGINAL-PALETTE.md](ORIGINAL-PALETTE.md) | Someone requesting the original colors | Can they supply the exact values without changing the size or behavior? |
| [ORIGINAL-HOVER.md](ORIGINAL-HOVER.md) | Someone requesting the original tilt | Can they reproduce its motion without specifying a theme? |
| `CAPE.md` | A contributor changing the instructions | Can they explain which choice a rule preserves and which failure it prevents? |

Keep each rule with its checks. The standalone guide must work when copied into a new project with no access to this repository or the original libraries. The reference can point into the guide. The guide must never depend on the reference. Examples in the README illustrate what a person might ask for. They never become extra requirements for every build.

## Start with the decision

Use the four CAPE specifications when they change the work. A wording correction may need only a readback.

| Specification | Questions for a contributor |
| --- | --- |
| Objective | Is the user asking for one control, alternatives to choose from or a reusable family? What must feel familiar? What may change and what must stay untouched? |
| Environment | What can the host render, measure, cancel and announce? Which facts must the agent know before it commits to an approach? |
| Resources | What will it cost to choose, build, verify and recover? Can a single Save button stay simple while leaving time to check a failed save? |
| Agent | Can the agent find the relevant rule, choose a native implementation and detect an incorrect result with the tools available? |

## Organize the guide around the work

Keep **Identity** brief enough to recognize the control. Describe how an ordinary press returns and how a press that starts progress stays down. Put shared guarantees, presentation principles and checks in **Behavior**. A request for a design system can involve many variants and still leave the agent free to design the interaction.

Use **REFERENCE.md** for original recipes, optional features, integration contracts and their detailed checks. A request for one feature selects the relevant entries. A request for the full reusable Awesome Button family selects every supported option, including those off by default. The original palette and directional hover remain independent choices.

Test two questions separately. Does removing a trait from the button cost it its identity? Does omitting that instruction cause agents to lose the trait? A shorter guide helps when it leaves more room for useful judgment while preserving the caller's choices. Check the quality of an ordinary press and cancellation as well as the more elaborate states.

**Creative agency** needs an objective. A request for an Awesome Button already calls for a distinctive interaction. The guide takes responsibility for that expectation. The agent decides what idea suits the action, how it develops through the gesture, work and recovery, and how strongly to express it in the user’s setting. A sober request calls for as much care and invention as a playful one. Preserve the user's explicit choices, including requests for fidelity.

Review the response itself. Does the idea suit both success and failure? Rich detail can support a single meaning. A small gesture can carry the whole idea. A comparison without artwork can help diagnose a problem. An illustration may itself carry the interaction.

Explore in proportion to the open decisions. A known defect may need one targeted correction. For an open brief, consider how different ideas would serve the same action. A private preview of one interaction can help before the agent extends it to a family. Ask what makes the response feel particular to the action, design and setting. Leave the number of alternatives and the choice to sketch up to the agent. Stop when further exploration is unlikely to improve the result within the available resources.

## Specify intent and invariants. Leave expression open.

Check physical state, action state and presentation independently. Can a press be canceled without dispatch? Can an accessible activation succeed without a held press? If the visual transition is interrupted or removed, do the same accepted actions still produce the same outcomes? These questions apply even if the host uses one object for all three responsibilities.

For each state, define the fact a person must be able to recognize, what makes it true and what cannot coexist with it. Check those facts against the action log. A state name describes a responsibility. It supplies no screen copy. A fast completion can skip the visible wait while the input lock, dispatch and outcome still occur. A skipped state should leave no movement behind.

Review the ordinary instructions and their tests together. Would a clear, accessible interpretation fail solely because it chose another presentation? Keep the physical signature and action guarantees in the guide. For example, every implementation must ignore a stale completion during a new save. The exact completion callback signature and delivery order belong in [the reference](REFERENCE.md#h-asynchronous-work).

**Design craftsmanship** asks the agent to judge its work at rest. Give it a still view at the intended size so it can see how the type, shape, color and artwork fit together. The agent decides what feels finished for the setting. A reference style or a checklist of decorative details would narrow that choice.

**Economy of expression** is our application of CAPE to the button face. Preserve the information people need while reducing the effort of finding it. Check visual hierarchy in motion. Compare the busiest moment with and without a competing cue. Does it support the action, make the pressure easier to feel or add character while keeping the meaning clear? Give agents a preview of each distinct interaction so they can judge that balance in their own design. Leave the composition open.

## Keep the button recognizable

When a rule changes, compare it with the original interaction and the relevant implementations. Follow the behavior through press, cancellation, release and interruption. When ports differ, preserve their public contracts in existing projects. For a new host, state a reproducible reference and explain any meaningful exception beside the rule.

- **Invariants** protect an observable result. The face carries its content while the hit area stays still. A visual effect cannot dispatch a second action.
- **Reference defaults** let two agents reproduce and compare a known example. A reference radius helps check a theme. It leaves the designer free to choose the shape of a music player's Play button.
- **Capabilities** can be selected independently. A social palette doesn't authorize sharing. Hiding the progress fill must leave the busy state intact.
- **Creative freedom** belongs wherever a new choice preserves the brief and the guarantees. Try changing materials, typography or feedback before adding another mandatory preset.

Keep color relationships in the guide and the original values in the optional palette sheet. Compact fixes proportions and typography while leaving hue open. Once chosen, the resting face supplies the shades for every interaction. Test Save in two palettes. Do both sides of the moving fill and both results still belong to the same button? Check the label throughout. The original React and Vue error overlay uses red. The guide deliberately keeps failures in the button's own color family and communicates the result with words or symbols. Preserve explicit host overrides.

Separate the behavior that makes a control trustworthy from the recipe for a particular look. A long save must remain visibly pending, block duplicate submissions and finish only on a real outcome. A sliding label, a fill curve and the duration of a reveal belong to a reference design. Put those details beside the corresponding reference checks. Keep the common checks valid for a design that uses none of them.

Hover pressure anticipates the press. A ready raised button can yield as a whole or convey the load through its contents. Does that light pressure carry into contact? A moving decoration alone may leave the button feeling untouched. With motion enabled, look for a physical reaction beyond color alone. Check that the shadow recedes when the face dips and that the target stays still. Compare rest, hover and full pressure. Zero face travel can still convey pressure through the contents. Reserve the original tilt for a requested recipe. Test a static cue with reduced motion.

Preserve the intention of a gesture. Change a label or refresh a handler for the same action and target during a hold. It should still work. Switch the target or action before commitment and release. Neither the original nor the replacement should fire. After dispatch the host still owns the original operation, even if the button disappears. Compare a physical hold with a single activation event. Both can start work and communicate the outcome. Only the held gesture has a physical press and release.

**Physical credibility** applies to the entire gesture. Show the agent its own entry, hold, release, interruption and cancellation while it can still revise. Compare a tap with a hold on the same depth scale. Look for weight, resistance and an elastic return that respects the actual contact. A shorter press may reverse before bottoming out. The ratio, timing and curve belong to the design. Keep a held progress button down through work.

Separate correctness checks from design review. Observe the action at the caller and inspect the geometry independently. Give the agent evidence while it can revise its own work. In a release study, a shorter and longer rise at the same peak can isolate timing. Keep such comparisons optional. Reserve other authors’ work for evaluation.

**Material coherence** applies across the same path. Inspect the silhouette at actual size, then magnify the corners and the junction of face, base and shadow to diagnose gaps, stray lines or conflicting light. A borderless face can look as convincing as one with a rim. The preview should reveal the choices the agent made, without grading them against a particular finish.

Visual continuity applies to each visible change. Watch the words and icons with the face held still. An obvious text jump breaks the continuity even with a moving fill. A change fully concealed during a continuous movement can preserve it. Check an early reply as well as an ordinary one. Can you follow the content when a new state interrupts an unfinished transition? Leave the choreography open and keep reduced motion and action timing independent.

**Motion stability** protects intentional movement against incidental drift and changes in sharpness. Give authors their own rendered frames and compare the path of the face with its contents under changes of size, origin, density and zoom. Exercise real input paths. A synthetic event can miss native styling. Keep unmeasured cases explicit. A shifting highlight can change contrast without moving the text. Review doubtful frames before drawing conclusions. Leave the rendering technique open.

Perceptual clarity protects the meaning during that motion. Pause on the weakest frame at actual size. Can you identify a clear cue without looking at the previous frame? A continuous path can still leave the face nearly empty or crowd it with competing messages. Test early success and early failure. Compare the same interval after each reply, since different controls may dispatch at different times. Keep the choice of cue open across languages, icon sets and layouts.

Movement first is a preference. Follow the changing content relative to the face. Can you see it travel while it is legible? A moving fill can distract from a label that only fades. Compare the path into each result and back at normal speed. Leave the direction, distance and grouping open. If added travel makes a crowded exchange harder to read, favor clarity. Reduced motion still takes precedence.

Temporal coherence protects the sequence. Show a complete interaction at normal speed first. Does each step have time to register? A result that spends most of its time entering can disappear just as it becomes readable. Then interrupt the entrance and try an immediate reply. A quick reply may skip a distinct waiting presentation. The control must still acknowledge the input, lock, dispatch and communicate the real outcome on time. Choose test delays in the harness. Leave the pacing to the implementation.

Keep the common path short. State a shared decision once, preserve explicit exceptions and check every input route that could bypass the rule. Cut repeated explanation before cutting a condition needed to act correctly.

## Review in both directions

Predict the effects of a change. Compare independent evidence against both that prediction and the user's brief. Distinguish which choices the instructions allow, which can be built and verified within the available budget, and which this agent delivered. A good example demonstrates one route. Similar designs alone cannot establish that another choice was unavailable.

| Trial | What could expose a mistake? |
| --- | --- |
| **Change the intention.** Start two identical Basic buttons. Override the radius on one, switch both to Compact, then clear the override. | Inspect both at each step. If the override leaks to the other button, disappears on theme change or persists after clearing, the two choices are coupled. |
| **Keep the intention fixed.** Finish save A, start B, then replay A's completion. Repeat with immediate completion for A and with reduced motion. | Trace callbacks and announcements. B must remain busy until its own completion. A final screenshot could hide an early release. |
| **Change the evidence.** Simulate a confirmed failure and a timeout after a successful write. | Only the confirmed failure warrants a failure message. For the timeout, check that the host can recover the original result without sending a second write. |
| **Change the requested tone.** Keep the same guide, action, preview tools and constraints. Try an unqualified request, then ask for restraint or playfulness. | Does the unqualified interaction have character? Does the tone change without losing pressure, clarity, action semantics or accessibility? Record where independent authors converge and where their behavior differs. |
| **Change the presentation.** From the same starting point, request two different ways to communicate the same action. | Can each be selected deliberately? Does each preserve the action and make its outcome clear with motion off? Check each against its brief. |

Choose [README briefs](README.md#try-it-in-your-project) that could expose the effects of the change. Exercise all affected paths for a shared rule. When comparing guides, hold the task, agent setup, tools, limits and success criteria fixed. Test a preview change separately. Record what changed, the verification and repair effort, and any unverified cases.

- Give the agent **AGENTS.md** and the brief alone for the profile editor, music app and drawing app. Check that the editor keeps its existing action, both Play designs are possible and the drawing app can have its own waiting sequence.
- Add **REFERENCE.md** for a compatibility trial. Request one feature first. Does the rest of the design stay open? Then request the full family and check every supported option against [the feature checks](REFERENCE.md#f-detailed-verification).
- Supply each original sheet separately with **AGENTS.md**. Does choosing the palette leave the hover open? Does choosing the tilt leave the colors open?

When a failure escapes, locate the missing rule, late evidence or execution error. Add the smallest useful check beside the rule or in the preview. Test it against a known failure and a legitimate alternative. For example, count actions at the caller on a touch device. Different event sequences can each deliver one action.

For a fidelity trial, give independent agents the same brief and guide without showing them the originals or one another’s work. When rendering is available, give each agent a private preview of its own submission. Save the first build, its observations and any revisions. Keep preview access instructions separate from the design brief. Compare the final builds with the originals using the same inputs, dimensions and observation points. If the originals differ, identify the reference you chose.

Distinguish a revision after self-review from a fresh attempt. When both the guide and preview access change, report the observed differences and leave their causes open. If agents repeatedly make the same choice, ask whether it harms the brief. Before turning a failure into a universal rule, try to name a valid interpretation the rule would exclude. Prefer a narrower correction when one would protect both.

## Bound the work

Keep trials reversible. Recheck the target and revision before applying a change. Preserve concurrent edits, unrelated controls and requested alternatives. Choosing a favorite grants no permission to publish it or delete the others.

A lost reply to a save or publication leaves the outcome unknown. The button never retries automatically. The host checks the original result. A host retry of the same authorized intent and identifier requires a service that atomically binds both to one result, rejects conflicting reuse and covers late arrivals. A replacement requires evidence the original had no effect and cannot take effect later. Otherwise pause that action, preserve evidence and continue independent work.

Choose checks in proportion to the decision. Could a control pass the checks and still fail the brief? Spend effort on evidence that could change the design, expose a consequential error or establish a missing guarantee. For example, changing a color may call for a contrast check through feedback. Changing dispatch logic also calls for checking each way to activate the button. Keep reusable probes in the preview so the agent can spend its effort on interpretation and repair.

Finish when the brief is met and the relevant checks are accounted for. Report deliberate choices, measured results and remaining uncertainty. Distinguish a review of the instructions from a test of a running button.

*Adapted for this repository from the Draft 0.1 agent guide to The CAPE Principle for Agentic Systems by Rafael Caferati and CAPE contributors.*
