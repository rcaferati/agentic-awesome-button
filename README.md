<h1>
  <picture>
    <source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="assets/gallery-small-still.png">
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/gallery-still.png">
    <source media="(max-width: 600px)" srcset="assets/gallery-small.webp">
    <img src="assets/gallery.webp" width="840" alt="Agentic Awesome Button. An AI agent skill. Creative freedom. Predictable interactions. Any platform.">
  </picture>
</h1>

[![Designed with CAPE](assets/designed-with-cape.svg)](CAPE.md) [![Installs on skills.sh][skills-installs]](https://skills.sh/rcaferati/agentic-awesome-button) [![Installs on ClawHub][clawhub-installs]][clawhub]

[skills-installs]: https://img.shields.io/badge/dynamic/xml?url=https://www.skills.sh/rcaferati/agentic-awesome-button&query=%2F%2Fspan%5Bcontains%28.%2C%22total%20install%22%29%5D%2Ftext%28%29%5B1%5D&label=skills.sh%20installs&labelColor=30364d&color=583adb
[clawhub-installs]: https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fclawhub.ai%2Fapi%2Fv1%2Fskills%2Fawesome-button&query=%24.skill.stats.installs&label=ClawHub%20installs&labelColor=30364d&color=583adb
[clawhub]: https://clawhub.ai/rcaferati/skills/awesome-button

**An AI agent skill for designing and building expressive, animated 3D buttons across platforms.** You describe the action. Your agent designs the interaction and writes the code in your app’s UI framework. No additional button library required.

The skill follows [Creative Agency, Predictable Execution (CAPE)](CAPE.md). Your agent can turn [the same Save action](#one-action-four-interpretations) into a receipt printer or an instant camera. Both designs preserve your save handler and block repeat taps while it runs.

[**Install the skill**](#install-the-skill) · [See example prompts](#try-it-in-your-project) · [Download the playground](https://github.com/rcaferati/agentic-awesome-button/releases/latest/download/playground.html) · [Get AGENTS.md](AGENTS.md)

## Install the skill

Run this from your project and choose your coding agent when prompted.

```sh
npx skills add rcaferati/agentic-awesome-button
```

The [awesome-button skill](skills/awesome-button/SKILL.md) contains the same instructions as [AGENTS.md](AGENTS.md). For a one-off task, you can skip installation and attach that file or paste its contents into the conversation. Keep your existing project instructions in place.

<details>
<summary>Install with Codex, Claude Code or OpenClaw</summary>

Choose one installation method. Each uses the same instructions as the command above.

**Codex CLI**

```sh
codex plugin marketplace add rcaferati/agentic-awesome-button
codex plugin add awesome-button@rcaferati-buttons
```

**Claude Code**

```text
/plugin marketplace add rcaferati/agentic-awesome-button
/plugin install awesome-button@rcaferati-buttons
```

**OpenClaw via [ClawHub][clawhub]**

```sh
openclaw skills install @rcaferati/awesome-button
```

</details>

## Try it in your project

Ask your agent for an Awesome Button. A single sentence is enough.

> Design an Awesome Button for Flutter.

If you already know where the button belongs, tell the agent what matters there. Leave the other decisions open.

**Keep an existing action**

> Replace Save in our profile editor. Use our colors and keep the existing save handler. Show me a canceled press, a failed save and what happens if I tap twice while it’s saving.

**Explore different ideas**

> Design two Play buttons for a music app. Make one feel like a key on a vintage tape deck. Surprise me with the other. Use the same playback action for both.

**Design for the wait**

> Drawings in my sketchbook app can take a while to save. Design a Save button that fits the app. Show me an instant save, a long wait and a failure. I should be able to tell what happened with motion turned off.

When your agent can run the project, ask it to try the button at actual size and tell you what it verified. Test keyboard focus, reduced motion and what happens when you change your mind mid-press.

## Explore the playground

<picture>
  <source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="assets/showcase-small-still.png">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/showcase-still.png">
  <source media="(max-width: 600px)" srcset="assets/showcase-small.webp">
  <img src="assets/showcase.webp" width="840" alt="Six web buttons in action. A ticket launches a paper plane, a slingshot flexes, a rocket takes off, letter tiles turn, sound waves pulse and a record spins.">
</picture>

These recordings show six of the eight designs in the [offline playground](examples/playground.html). [Download the HTML file](https://github.com/rcaferati/agentic-awesome-button/releases/latest/download/playground.html) and open it in your browser. Try a quick tap, a long hold and a press that you cancel by dragging away.

## One action, four interpretations

Watch what happens inside each Save button. Ticket Press prints a receipt. Instant Photo develops a picture. Resonance reshapes a waveform. Relay flips individual letters into place.

<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: reduce)" srcset="assets/save-still.png">
    <img src="assets/save.webp" width="660" alt="Ticket Press, Instant Photo, Resonance and Relay each show a save in progress, a successful result and recovery, then repeat with a failed save.">
  </picture>
</p>

Each button gets the same simulated wait, first with success and then with failure. The face stays down while the work runs. Try a second tap in the playground and watch the action count.

These four designs came from the early **Creative** and **Remix** experiments. Some change color to show the outcome. The current guide keeps the surface in its original color family and leaves the agent free to invent how the result reads.

## What makes it an Awesome Button?

<picture>
  <source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="assets/press-small-still.png">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/press-still.png">
  <source media="(max-width: 600px)" srcset="assets/press-small.webp">
  <img src="assets/press.webp" width="840" alt="Slingshot and a plot of its measured face position. Hover lowers it slightly, a held press takes it to full depth and release carries it past the hover position before it settles.">
</picture>

The graph tracks the face of **Slingshot** during a real press, replayed at half speed. The peak just after release shows the rebound.

- **Pressure.** Hover feels like the beginning of a press. On contact, the face carries its contents down into a darker base. The shadow disappears at full depth. The target stays put.
- **Release.** The face rebounds before settling into place. Dragging away before release preserves the motion and cancels the action.
- **Progress.** When a release starts work, the same surface carries you through the wait, the confirmed result and recovery. A missing reply leaves the outcome open and repeat taps blocked.

## Choose the tone

<picture>
  <source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="assets/tone-small-still.png">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/tone-still.png">
  <source media="(max-width: 600px)" srcset="assets/tone-small.webp">
  <img src="assets/tone.webp" width="840" alt="Three Launch buttons. Springboard uses a small arrow, Slingshot stretches a cord behind a paper plane and Pocket Rockets sends a little rocket through a trail of stars.">
</picture>

Compare the arrow in Springboard, the tension in Slingshot and the little rocket in Pocket Rockets. A neutral request already invites an original idea. Ask for **a sober Awesome Button** on a work dashboard or **an exceptionally playful Awesome Button** in a game. You can set the tone without choosing the artwork or scripting the animation.

## Across platforms

<picture>
  <source media="(max-width: 600px) and (prefers-reduced-motion: reduce)" srcset="assets/platforms-small-still.png">
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/platforms-still.png">
  <source media="(max-width: 600px)" srcset="assets/platforms-small.webp">
  <img src="assets/platforms.webp" width="840" alt="High five on the web, Send kudos in Flutter, Save in a React editor, and three Save note buttons in SwiftUI, React Native and Jetpack Compose.">
</picture>

Two fresh agents got the current guide and a one-line request each. “Design an Awesome Button for the web” became **High five!** The Flutter request above became **Send kudos**, shown running in a browser. The React editor and three mobile note apps come from an earlier round. Look at how each one gives the same act of saving a note its own character.

## When you want an original feature

[AGENTS.md](AGENTS.md) stands alone for one button or a whole design system. Choose the details you want to specify.

| You want | Include |
| --- | --- |
| One original feature | The section on the [spinner](REFERENCE.md#c-progress-presentations), [long press](REFERENCE.md#g-input-and-host-contracts) or [sharing](REFERENCE.md#e-navigation-and-sharing) in [REFERENCE.md](REFERENCE.md) |
| The full reusable family | [REFERENCE.md](REFERENCE.md) and a request for every supported option and its [checks](REFERENCE.md#f-detailed-verification) |
| The original colors | [ORIGINAL-PALETTE.md](ORIGINAL-PALETTE.md) |
| The original directional hover | [ORIGINAL-HOVER.md](ORIGINAL-HOVER.md) |

## Origins and contributions

The guide draws on Awesome Button for [React](https://github.com/rcaferati/react-awesome-button), [Vue](https://github.com/rcaferati/vue-awesome-button), [React Native](https://github.com/rcaferati/react-native-awesome-button), [Flutter](https://github.com/rcaferati/flutter_awesome_button), [Kotlin and Jetpack Compose](https://github.com/rcaferati/kotlin-awesome-button), and [Swift, SwiftUI and UIKit](https://github.com/rcaferati/swift-awesome-button).

We write the instructions using **Creative Agency, Predictable Execution (CAPE)**.

> Maximize expressive freedom. Minimize uncertainty about the consequences of actions.

The agent can invent how the plane takes off. If you drag off the button before release, nothing should launch. To contribute, read [CAPE.md](CAPE.md) and show the failure your change prevents, the choice it leaves open and how to check both.

## License

This repository is released under the [MIT License](LICENSE). The skill distributed through [ClawHub][clawhub] is licensed under [MIT-0](https://spdx.org/licenses/MIT-0.html).

You may use these instructions to create Awesome Buttons for personal, commercial and proprietary projects. Independently created implementations do not inherit this repository’s license merely by following the guide.

When you share copies or substantial portions of the instructions or examples from this repository, preserve the applicable copyright and permission notices.

[Plugin privacy policy](PRIVACY.md) · [Get support](https://github.com/rcaferati/agentic-awesome-button/issues)
