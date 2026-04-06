# FIT Quiz 2009

An introductory **informatics / computer science** quiz originally built as **Adobe Flash** (`.swf`). It runs in modern browsers via **[Ruffle](https://ruffle.rs/)**, with **Bosnian** and **English** question sets loaded from XML.

The author built this as a student as part of a larger project. It was not officially used by the faculty—it was a small interactive piece aimed at making enrollment outreach a bit more engaging.

## Play online

**[https://milihwork.github.io/fit-quiz-2009/](https://milihwork.github.io/fit-quiz-2009/)** — open in a modern browser (no Flash plugin required; uses [Ruffle](https://ruffle.rs/)).

## Screenshots

![Language / menu](screenshots/gameplay_menu.png)

![Quiz in play](screenshots/gameplay_main.png)

## Features

- Multiple-choice questions (single answer and “select two” style)
- Difficulty levels, including an **expert** level that still holds up
- Language choice: **Bosanski** (`#bos`) or **English** (`#engl`) for questions and answers; some Flash UI text may remain in the original language

## Project layout

```
quiz_flash/
├── index.html          # Language selection
├── screenshots/        # README images
├── game/
│   ├── game.html       # Ruffle player + SWF loader
│   ├── game.swf        # Original Flash quiz (commit this binary)
│   ├── bos/            # Bosnian quiz XML (QuizData_*.xml)
│   └── engl/           # English quiz XML (QuizData_*.xml)
├── README.md
├── LICENSE
├── .gitignore
└── .gitattributes
```

## Run locally

This is a **static site**. Serve the **repository root** over HTTP (not `file://`), so the browser can load the SWF and XML reliably.

Examples from the project root:

```bash
npx serve 
```

Then open `http://localhost:3000/`.



## Third-party

- **[Ruffle](https://github.com/ruffle-rs/ruffle)** — Flash Player emulator (loaded from [unpkg](https://unpkg.com/) in `game/game.html`). See Ruffle’s license for redistribution details if you bundle it differently.

## License

See [LICENSE](LICENSE).


