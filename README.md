<p align="center">
  <img src="docs/banner.png" alt="Materia, a theme for PocketOrganizer: blue windows with silver edges, a dotted font, five coloured orbs, and a white glove pointing at a menu" width="100%">
</p>

<p align="center">
  <a href="https://github.com/bsmithforge/PocketOrganizer"><img src="https://img.shields.io/badge/for-PocketOrganizer-0000b0?style=flat-square" alt="For PocketOrganizer"></a>
  <img src="https://img.shields.io/badge/status-not%20ready%20yet-e83838?style=flat-square" alt="Status: not ready yet">
  <img src="https://img.shields.io/badge/JavaScript-none-38c8e8?style=flat-square" alt="No JavaScript">
  <a href="#credits"><img src="https://img.shields.io/badge/made%20from-materia--ui-5ce46c?style=flat-square" alt="Made from materia-ui"></a>
</p>

# Materia

**Keep track of your things like it's 1997.**

A theme that makes [PocketOrganizer](https://github.com/bsmithforge/PocketOrganizer) look and sound like the menus of *Final Fantasy VII*: blue windows with silver edges, a dotted font, a pointing glove, and a blip for every move.

> [!NOTE]
> **You can't use it yet.** PocketOrganizer can't load themes so far. That comes in [step 11 of its first phase](https://github.com/bsmithforge/PocketOrganizer/blob/main/docs/phase-1.md#11-finish), which also settles the names that a theme can rely on. Until then, this holds the colours, the fonts and everything else the theme will be made from. The picture above shows where it is going.

## Window colours

<img src="docs/colours.png" alt="Six windows, named Classic, Mako, Crimson, Amethyst, Midnight and Gold" width="100%">

## What is here

| | |
|---|---|
| `theme.json` | Its name, whether it is light or dark, and which sound belongs to which moment |
| `theme.css` | The look. So far colours and fonts |
| `fonts/`, `pictures/`, `sounds/` | Unchanged from materia-ui |
| `docs/` | The pictures on this page, and `art.html`, which draws them with the theme itself |
| `original/` | The styles and the sound player of materia-ui, to work from. The theme doesn't load them |

## What comes next

- [x] Colours, fonts and the six window colours
- [ ] Windows: panels, dialogs, menus and the side menu, with `--window` and `--edge`
- [ ] Buttons and lists, with the hand beside what is chosen
- [ ] Fields, switches and choices, with the orbs and their sockets
- [ ] A way to choose one of the six window colours
- [ ] A check of every screen by keyboard, on a phone, and with reduced motion

## Credits

- Made from [materia-ui](https://github.com/bruceblay/materia-ui) by **Bruce Blay**, at commit `f23751a`, under the MIT license in [LICENSE](LICENSE). The colours, styles, pictures and sounds come from there.
- **Reactor7** by Caveras, [CC BY-NC-SA 3.0](fonts/Reactor7-LICENSE.txt), which doesn't allow commercial use.
- **Silkscreen** and **Press Start 2P**, under the [SIL Open Font License](fonts/OFL.txt).
- The idea of making it one stylesheet comes from [Materia UI for Obsidian](https://github.com/specblades/obsidian-materia-ui) by specblades.

An unofficial project by fans, not for sale. *Final Fantasy VII* is a trademark of Square Enix Holdings Co., Ltd., which has nothing to do with this.
