# VibeVJ — live visuals, show control and lighting

**VibeVJ** is a VJ (video jockey) and live-show application: live visuals, video clips, audio reactivity,
projection mapping, LED output, a lighting desk and 3D stage, driven by MIDI, a web remote and AI agents.
It is written in ShizoScript 3 and GLSL, is built on two core ideas:

- **Everything is a generator.** Every picture source, effect, audio input, light output, network feed and UI
  view is a generator. The engine loads each one, gives it a window or a clip and manages it end to end.
- **Design your own UI.** Split the screen into areas, place any view in an area, drag views into one another
  and save layouts and presets. The interface is composed by the user, not fixed.

## Quick links

- [User wiki](wiki/README.md) — task-oriented docs, tutorials and screenshots
- [Agent onboarding](AGENTS.MD) — architecture, contracts and extension guide
- [ShizoScript 3](https://github.com/shizotech/shizoscript3) — the runtime this development version requires
- Standalone builds: [Windows](https://github.com/shizotech/shizoengine3_standalone), [Linux](https://github.com/shizotech/shizoengine3_standalone_linux)


![VibeVJ — Clipview with clips playing, beside the assets and the timeline](preview.png)

## What it can do

| Area | What it gives you |
| --- | --- |
| **Live performance** | Play clips in a [Clipview](wiki/Clipview.md) or [CueList](wiki/CueList.md): layers, columns, Live/Next, Autoplay, transitions and master controls. The [timeline](wiki/Timeline.md) adds BPM, tap tempo, loops, lanes, cues and shows; Show mode locks notches and edits. |
| **Generator graph** | A [Patchview](wiki/The-Screen.md#views-and-tabs) is a node canvas: each generator is a window, links are drawn as cables. Put any picture/source/effect generator in it, arrange it, and link its controls into other generators. |
| **Control linking** | Any control with a notch can drive another: LFOs, audio analysis, buttons, clips, lights, MIDI and more. [Links](wiki/Linking.md) include cable view, link options, envelopes and the Links overview. |
| **Video, audio and content** | Play video clips and use NDI, Spout/Syphon or camera inputs; draw text; audio input analysis gives beat, energy, break and drop. Visual generators can be GLSL shaders, FFGL plugins, Python scripts or native C ABI assets; [Python generators](wiki/Python-Generators.md) and [shader assets](wiki/Assets.md) are first-class. |
| **Projection mapping and LEDs** | [MapLab](wiki/Output-and-Devices.md#maplab) maps several slices of inputs to outputs with warp grids, masks, edge blending and effects. LEDMapper draws strips, bars and matrices from a picture onto [Art-Net/DMX](wiki/Output-and-Devices.md#art-net) or fixtures; LEDController and Philips Hue outputs are included. |
| **Lighting desk** | A [lighting desk](wiki/Lighting-Desk.md) for physical and virtual lamps: programmer, palettes, cue stacks and executors. Virtual lamps can stand for MapLab slices or shader looks, so light and projection follow the same cues. Phaser effects, DJ phrases and cue triggers are built in. |
| **3D stage and fixtures** | Set up real and virtual lamps in the [fixture setup](wiki/Output-and-Devices.md#fixtures) and see moving heads, pars and LED bars in its 3D view. The [Stage](wiki/Stage.md) places the room, truss and set as 3D models (STEP, 3MF, STL, OBJ, GLB and point clouds/splats). |
| **DJ booth** | Read Pioneer Pro DJ Link through DJ Watch or a network card, and Denon StageLinQ players through a network card (*Source* › *Network card*): tempo, beats, bars, phrases, drops, cues, deck artwork and DJ mixer faders/EQ. Start cues at [DJ Link phrases](wiki/Lighting-Desk.md#dj-link-phrases), send deck [timecode](wiki/Timeline.md#timecode-from-the-decks) and [TCNet](wiki/Timeline.md#tcnet) from the timeline, or output DJ events as [MIDI](wiki/Output-and-Devices.md#dj-midi-out) (SoundSwitch). |
| **MIDI and web remote** | [MIDI learn/mapping](wiki/MIDI.md) maps controllers to any notched control and feeds hardware back (motor faders, lights). A phone or tablet controls transport, blackout and clips through the [web remote](wiki/Web-Remote.md). |
| **Agents and extension** | Connect an AI agent through the MCP server and `vibevj_*` tools; an agent can inspect and edit the graph, change controls, play clips and run the show. New generators are assets: ShizoScript 3 scripts and GLSL shaders, Python scripts, native C ABI plugins (C/C++/Rust/Zig) or FFGL plugins (`.dll`, `.bundle`, `.so`). |

## Gallery

| | |
| --- | --- |
| **Composable UI — split areas, any view, your layout**<br>![Composable UI](wiki/media/overview.png) | **Patchview — the generator graph**<br>![Patchview node graph](wiki/media/patchview-canvas.png) |
| **Control linking — cable view and Links overview**<br>![Links view](wiki/media/links-view.png) | **MapLab — multi-slice projection mapping**<br>![MapLab projection mapping](wiki/media/maplab.png) |
| **3D fixture view — lamps and beams**<br>![Fixture setup in 3D](wiki/media/fixture-setup-3d.png) | **Lighting desk — programmer, palettes and cues**<br>![Lighting desk programmer](wiki/media/lighting-desk-programmer.png) |
| **DJ Link phrases — Intro, Buildup, Drop and Break start cues**<br>![Executors with DJ Link phrases](wiki/media/lighting-desk-executors.png) | **MIDI mapping — MIDI learn on any control**<br>![MIDI learn](wiki/media/midi-learn.png) |
| **Stage — the room, set and fixtures in 3D**<br>![Stage menu](wiki/media/stage-menu.png) | **Web remote — phone or tablet control**<br>![Web remote on a phone](wiki/media/webremote-phone.png) |

## Run the editable version

This is the **editable development version** of VibeVJ; the source lives at the repository root.

1. Install **ShizoScript 3** from [shizotech/shizoscript3](https://github.com/shizotech/shizoscript3) so `shz` is available.
2. Clone this repository.
3. From the repository root run `shz __init__.shio` (or use your locally built ShizoScript executable in place of `shz`).

The portable builds need nothing installed: [Windows](https://github.com/shizotech/shizoengine3_standalone) (`VibeVJ.exe`) and
[Linux](https://github.com/shizotech/shizoengine3_standalone_linux) (`VibeVJ.out`) are single bundled applications. Use
[Getting started](wiki/Getting-Started.md) for your first project, then [Tutorials](wiki/Tutorials.md) for a whole result
from visuals on the beat to a show.


## Project structure

```
.
├── __init__.shio          # entry point
├── assets/                # generators, shaders, views, mapping, fixtures, stage models, textures
├── engine/                # generator wrapper, contracts, extension loaders, views, menus, runtime
├── src/                   # menu UI and the screen layout
├── wiki/                  # user wiki (the Help window shows these pages)
├── projects/              # saved and start projects
├── templates/             # project templates
├── AGENTS.MD              # agent/developer onboarding
├── SPECIAL_CONTROLS.MD    # special keys and controls
└── README.md
```

## Documentation

- **User wiki** — [wiki/README.md](wiki/README.md) is the visual manual shown by the **?** button / F1: getting started,
  tutorials, linking, clips, MIDI, output, lighting, stage and troubleshooting. It is the best place to learn what a
  feature does and how to use it.
- **Agent onboarding** — [AGENTS.MD](AGENTS.MD) explains the architecture, generator contract, UI rules and
  scripting pitfalls for agents and developers. [SPECIAL_CONTROLS.MD](SPECIAL_CONTROLS.MD) lists special keys and controls.
- **Authoring guides** — [assets/ASSET_GUIDE.MD](assets/ASSET_GUIDE.MD) for generators and [assets/Shaders/SHADER_GUIDE.MD](assets/Shaders/SHADER_GUIDE.MD)
  for GLSL shaders.
- **Built-in reference** — `shz docs` prints every namespace, type and function of this build; `shz docs <keyword>` searches it; `shz mcpdocs` serves the same reference as an MCP server. Run `shz --help` for the CLI (`--check`, `-p "<code>"`, `--interactive`, `--testrun`, `--find`, `--paths`, `--verbose`). The language guide and deep dives live in `shizotech/system/miniagent/skills/shizoscript/` next to the installed `shz` (see [ShizoScript 3 section in onboarding](AGENTS.MD)).

## Extend and automate

- **Write a generator** — add an asset under `assets/Generators/`: a script asset (`<Name>.asset/src/__init__.shio`), a
  shader (`<Name>.asset/src/__init__.glsl`), a Python generator (`<Name>.py/src/__init__.py`), a native asset (`<Name>.asset/src/__init.native`,
  a C ABI plugin in C/C++/Rust/Zig) or an FFGL plugin (`.dll`, `.bundle` or `.so` in `assets/FFGL/`). Textures
  (`.png`, `.jpg`), `.txt` files and videos (`.mp4`, `.mov`, `.mkv`, `.webm`, ...) are generators too. Script assets have two
  forms: class assets derive from `GeneratorModule` and export `create(generator, node)` (the required method is
  `build(generator, node)`); legacy assets use the optional hooks (`entry`, `dispatcher`, `save_state`, `load_state`, ...).
  Extension loaders live in `engine/generators/extensions/`; the contract and examples are in the
  [authoring guides](assets/ASSET_GUIDE.MD).
- **Compose the UI** — views are generators too: Patchview, Clipview, CueList, Tabview, Links and Show split into
  areas, drag/drop and presets. Save a view or an area as a preset and reuse it in other projects.
- **Drive it with an agent** — VibeVJ exposes `vibevj_*` tools over MCP when the server is started in the sidebar's *AI* tab › *MCP* tab (*Start server*);
  the repository's `.agent/skills/` and [agent onboarding](AGENTS.MD) describe the workflow. Agents, MIDI and
  ShizoScript all edit the same generator graph and parameters.

## License and notes

- Distributed under the **Non-Commercial Software License v1.1** (`LICENSE.md`); third-party components are listed in `THIRD_PARTY_NOTICES.md`.
- `engine/assets/` and `engine/processes/` are engine-internal glue — do not change them unless you are changing the engine.
- Screenshots are the current pages of `wiki/media/`. Every user-facing feature has its own page under `wiki/`; start at [wiki/README.md](wiki/README.md).
