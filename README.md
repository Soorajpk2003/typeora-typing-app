# TYPEORA

<p align="center"><img src="./typeora-icon.png" width="120" alt="TYPEORA app icon" /></p>

**English and Malayalam touch-typing tutor**

TYPEORA combines guided lessons, timed games and a visual keyboard to help learners practise typing. The project includes a web app and a Windows desktop shell.

## Features

- 32 lessons covering English and Malayalam InScript typing
- Four timed games and an Improve coach
- Visual keyboard with finger guidance
- Light and dark themes
- Local learner profiles and saved progress
- Web and Electron desktop builds

## Get the source

Download [typeora-source.zip](./typeora-source.zip) and extract it. Open the `keypath` folder in a terminal, then run

```bash
npm install
npm run dev
```

Open the local address printed by Vite. For a production web build, run `npm run build`.

## Windows desktop build

On Windows, from the extracted `keypath` folder run

```bash
npm install
npm run dist:win
```

The build creates an installer in `release/`. The supplied installer is unsigned, so Windows may show a SmartScreen warning. The installer is not included in this repository.

## Technology

React, TypeScript, Vite, Tailwind CSS and Electron. The source includes the desktop entry point, build configuration and application assets.

## Project structure

| Path in source archive | Purpose |
| --- | --- |
| `src/core` | Lessons, keyboard layout, progress and account logic |
| `src/components` | Keyboard, drill runner and interface components |
| `src/features` | Home, lessons, games, coach and profile screens |
| `electron` | Desktop shell |
| `build` | Installer configuration and icons |

## Data and limitations

Accounts and progress are stored locally on the device. There is no server based password recovery. Export and import progress through the profile screen when moving between devices. This local account model is not intended for production authentication.

## AI assistance

The application was created using AI-generated code. Sooraj P K is the project owner. Review the source and validate builds before distributing it to learners.

## Contact

[Sooraj P K](mailto:soorajpk49@gmail.com)
