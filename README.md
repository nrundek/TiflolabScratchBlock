# TiflolabScratchBlock

Accessible Scratch project editor for Windows, built for blind children and other screen reader users. Build, run and hear .sb3 projects using only the keyboard.

**Verzija:** 1.4

## Šta je novo

# Tiflolab_ScratchBlocks

An accessible editor for [Scratch](https://scratch.mit.edu) projects on Windows. It is made for blind children and anyone else who works with a keyboard and a screen reader.

In Tiflolab_ScratchBlocks, a project is a list of blocks in a standard Windows tree. You build it with the keyboard, run it inside the program, and read and hear what happens on the stage. Projects are saved as regular `.sb3` files and open in Scratch 3.

Publisher: [Tiflolab](https://tiflolab.eu)

**[Download Tiflolab_ScratchBlocks 1.4 for Windows](https://tiflolab.eu/wp-content/uploads/2026/12/AccessibleBlock/Tiflolab_ScratchBlocks.zip)** (ZIP, 5 MB)

## What's new in 1.4

- The program, previously called AccessibleBlocks, is now called Tiflolab_ScratchBlocks. The new version replaces the old one and keeps its settings. Projects in the old AccessibleBlocks folder in Documents stay where they are.

## What's new in 1.3

- A new project starts with an empty stage and no cat. Students add sprites and backdrops themselves with `Ctrl+L`, `Ctrl+Shift+L` and `F3`.
- A new example game, "Uhvati jabuku" (Catch the apple), with a challenge version. It is installed with the Croatian interface.

## Features

- **Keyboard only.** Every menu command has a shortcut, and no mouse is needed.
- **Standard Windows controls** that screen readers such as NVDA can read. A built-in voice is available for working without a screen reader.
- **The stage in words.** Speech, movement, costume changes and other events are announced and kept in a results list. The state of all sprites is one key away.
- **Runs projects with Scratch's own engine**, `scratch-vm`.
- **All the standard block categories** and custom blocks, plus the extensions Music, Pen, Video Sensing, Text to Speech, Translate and Makey Makey.
- **Quick block search.** Type part of a block's name instead of looking through a palette.
- **Sprites, backdrops and sounds** from the library of the installed Scratch app or from your own files, and sprites from simple shapes.
- **Example projects** are copied to the Tiflolab_ScratchBlocks folder in your Documents, where students can change them freely.
- **Keeps what it does not know.** Unsupported blocks in a project are preserved when you save.
- **English and Croatian** interface and block names.

## Requirements

| Component | Needed for |
|---|---|
| Windows 10 or 11, 64-bit | Everything |
| .NET Framework 4.8 | Everything. The installer offers it if it is missing. |
| Microsoft Edge WebView2 Runtime | Running projects. Building and saving work without it. |
| Scratch 3 from the Microsoft Store (optional) | The library of sprites, backdrops and sounds, and opening projects in Scratch |

Tiflolab_ScratchBlocks checks for WebView2 and Scratch when it starts and offers to get them. Installing Tiflolab_ScratchBlocks itself does not need an administrator password.

## Your first project

1. Start Tiflolab_ScratchBlocks. A new project opens with an empty stage and no sprites.
2. Add a sprite with `Ctrl+L` (Scratch library) or `Ctrl+Shift+L` (shape), then press `Ctrl+2` to go to its scripts.
3. Press `Ctrl+J` for a new script and choose when it runs: type "flag" and press `Enter`.
4. Press `Ctrl+B` to add a block, type "move steps" and press `Enter`. Type 50 and press `Enter`.
5. Press `Ctrl+B` again, type "say", choose the "say" block with the `Down` arrow if needed, and press `Enter`. Type "Hello" and press `Enter`.
6. Press `F5` to run the project and hear what happens.
7. Press `Ctrl+S` to save it, or `Ctrl+E` to save it and open it in Scratch.

## Main shortcuts

| Shortcut | Action |
|---|---|
| `Alt` or `F10` | Open the menus |
| `F6`, `Shift+F6` | Next or previous part of the window |
| `Ctrl+J` | New script |
| `Ctrl+B`, `Ctrl+Shift+B` | Add a block after or before the selected one |
| `Ctrl+U` | Add a block inside, at the end |
| `Enter` | Edit the values of the block |
| `Alt+Up`, `Alt+Down` | Move the block |
| `Alt+Right`, `Alt+Left` | Move the block into or out of a loop or condition |
| `Ctrl+L`, `Ctrl+Shift+L` | New sprite from the Scratch library or from a shape |
| `F3`, `Shift+F3` | Costumes (backdrops for the stage) and sounds |
| `F5`, `Shift+F5` | Run or stop the project |
| `F7`, `Shift+F7` | State of all sprites or of the selected sprite |
| `F8` | Repeat the last message |
| `F1` | Help and all shortcuts |

The complete instructions are in [HELP.txt](HELP.txt), and in Croatian in [UPUTE.txt](UPUTE.txt).

## Known limitations

- Blocks for devices (micro:bit, LEGO, Go Direct) cannot be added, and connecting to devices is not supported.
- Newer extensions, such as face sensing, are kept in the project but do not run here.
- Costumes cannot be drawn and sounds cannot be recorded. Both can be added from files.
- The inputs of a custom block cannot be changed once it is made.
- Pen drawings, colors and graphic effects are not described in words.
- Scratch 1.4 and 2 projects must first be opened and saved in Scratch 3.
- No backpack, signing in or sharing on scratch.mit.edu.

## Privacy

Tiflolab_ScratchBlocks sends nothing about you or your projects when it checks for updates, and it checks only when you ask it to. The Text to Speech and Translate extensions need the internet: when a project uses them, the text goes to the online services behind those extensions.

## Building from source

You need Windows with .NET Framework 4.8 and [Inno Setup 6](https://jrsoftware.org/isinfo.php). The C# compiler that comes with Windows is used, so Visual Studio is not required.

```powershell
powershell -ExecutionPolicy Bypass -File gradi.ps1
```

The program is built in `gradnja\program` and the installer in `instalacija`. Add `-Testovi` to build the tests as well.

| Folder | Contents |
|---|---|
| `izvor` | C# source, block lists, translations and the installer script |
| `pozornica` | The stage: `scratch-vm` and the code that reports what happens |
| `knjiznice` | WebView2 libraries |
| `primjeri` | Example projects |
| `testovi` | Tests |
| `licence` | Licenses of the bundled components |

Names and comments in the source are in Croatian. Development notes, also in Croatian, are in [RAZVOJ.md](RAZVOJ.md).

## License

Tiflolab_ScratchBlocks' own code is released under the [MIT License](LICENSE). Copyright © 2026 Tiflolab. The third-party components keep their own licenses.

## Third-party software

Tiflolab_ScratchBlocks includes scratch-vm, scratch-render, scratch-audio and scratch-storage, in versions published under the BSD 3-Clause license, and Microsoft Edge WebView2 libraries. Their licenses, and those of the packages they contain, are in the [licence](licence) folder. Scratch sprites and sounds are not included; they are read from the installed Scratch app.

Scratch is a project of the Scratch Foundation. Tiflolab_ScratchBlocks is not made, endorsed or supported by the Scratch Foundation.

## Contact

Tiflolab_ScratchBlocks is made by [Tiflolab](https://tiflolab.eu).


## Preuzimanje

- [Preuzmi Tiflolab_ScratchBlocks-1.4-setup.exe](https://github.com/nrundek/TiflolabScratchBlock/releases/download/v1.4/Tiflolab_ScratchBlocks-1.4-setup.exe)
- [Stranica izdanja (Release)](https://github.com/nrundek/TiflolabScratchBlock/releases/tag/v1.4)

## Slike aplikacije

![Slika aplikacije 1](screenshots/Tiflolab_ScratchBlocks-1.4-snimka.png)

---
*Objavljeno pomoću programa GH Programs.*
