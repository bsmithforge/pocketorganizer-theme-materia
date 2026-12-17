<p align="center">
  <img src="docs/banner.png" alt="Materia, a theme for PocketOrganizer: blue windows with silver edges, a dotted font, five coloured orbs, and a white glove pointing at a menu" width="100%">
</p>

<p align="center">
  <a href="https://github.com/bsmithforge/PocketOrganizer"><img src="https://img.shields.io/badge/for-PocketOrganizer-0000b0?style=flat-square" alt="For PocketOrganizer"></a>
  <img src="https://img.shields.io/badge/status-new-f0e442?style=flat-square" alt="Status: new">
  <img src="https://img.shields.io/badge/JavaScript-none-38c8e8?style=flat-square" alt="No JavaScript">
  <a href="#credits"><img src="https://img.shields.io/badge/made%20from-materia--ui-5ce46c?style=flat-square" alt="Made from materia-ui"></a>
</p>

# Materia

**Keep track of your things like it's 1997.**

A theme that makes [PocketOrganizer](https://github.com/bsmithforge/PocketOrganizer) look and sound like the menus of *Final Fantasy VII*: blue windows with silver edges, a dotted font, a pointing glove, and a blip for every move.

<img src="docs/home.png" alt="The home screen of PocketOrganizer with the theme: a menu and four blue windows with lists, and the glove pointing at a song" width="100%">

## Use it

PocketOrganizer looks for themes in the folder `themes` of its data folder.

```sh
git clone https://github.com/bsmithforge/pocketorganizer-theme-materia
docker compose cp pocketorganizer-theme-materia pocketorganizer:/data/themes/materia
```

Where the data folder is on your own disk, clone it straight into `data/themes/materia`. Then reload the page and choose **Materia** in the menu with light and dark. Its sounds can be turned off in the same menu.

If something can't be used any more, add `?plain` to the address to see the page without the theme, and [tell us about it](https://github.com/bsmithforge/pocketorganizer-theme-materia/issues).

## Window colours

<img src="docs/colours.png" alt="Six windows, named Classic, Mako, Crimson, Amethyst, Midnight and Gold" width="100%">

So far everyone gets Classic. The others are in `theme.css`, but PocketOrganizer has no way to choose between them yet. To use one for everybody, copy its values over those at the top of `theme.css`.

## What is here

| | |
|---|---|
| `theme.json` | Its name, whether it is light or dark, and which sound belongs to which moment |
| `theme.css` | The whole look, in the order that its first lines say |
| `fonts/`, `pictures/`, `sounds/` | Unchanged from materia-ui. Not all of them are used |
| `docs/` | The pictures on this page, and `art.html`, which draws the banner and the window colours with the theme itself |
| `original/` | The styles and the sound player of materia-ui, to work from. The theme doesn't load them |

## How it behaves

- **The hand** points at the current line of the menu, and at whatever has the focus or the mouse in menus, lists and on buttons. There is always room kept for it, so nothing moves and no words are covered. It holds still for people who ask for less movement.
- **Orbs** are green for on and off, and yellow where only one can be chosen. Types are orbs in their own colour.
- **Long texts** stay in an ordinary font, because dots are tiring to read.
- **Windows inside windows** are plain boxes, so that forms stay calm.

## What comes next

- [x] Colours, fonts and the six window colours
- [x] Windows: panels, dialogs, menus and the side menu
- [x] Buttons and lists, with the hand beside what is chosen
- [x] Fields, switches and choices, with the orbs and their sockets
- [x] A check of every screen by keyboard, on a phone, from right to left, and with reduced motion
- [ ] A way to choose one of the six window colours, which needs a change in PocketOrganizer
- [ ] The hand in search results and beside the tabs of a list, once those have names

## Credits

- Made from [materia-ui](https://github.com/bruceblay/materia-ui) by **Bruce Blay**, at commit `f23751a`, under the MIT license in [LICENSE](LICENSE). The colours, styles, pictures and sounds come from there.
- **Reactor7** by Caveras, [CC BY-NC-SA 3.0](fonts/Reactor7-LICENSE.txt), which doesn't allow commercial use.
- **Silkscreen** and **Press Start 2P**, which the theme doesn't use yet, under the [SIL Open Font License](fonts/OFL.txt).
- The idea of making it one stylesheet comes from [Materia UI for Obsidian](https://github.com/specblades/obsidian-materia-ui) by specblades.

An unofficial project by fans, not for sale. *Final Fantasy VII* is a trademark of Square Enix Holdings Co., Ltd., which has nothing to do with this.
