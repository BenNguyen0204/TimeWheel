# Day Clock

A 24-hour clock that colors itself in based on your daily schedule. Plain HTML, CSS, and JavaScript, with nothing to install.

![Day Clock screenshot: dark theme showing a day filled with Sleep, Class, Work, and Gym blocks](docs/screenshot.png)

## Features

- Add time blocks with a start, end, label, and one of 16 colors
- Each block fills its section of the 24-hour clock face
- Blocks can cross midnight (e.g. `23:00` to `07:00`)
- When blocks overlap, the newest one is drawn on top
- The hour hand and digital time follow your computer's clock
- Dark / light theme
- Blocks and theme are remembered in `localStorage`

## Tech stack

| Layer    | Tools                                |
| -------- | ------------------------------------ |
| Frontend | HTML, CSS, JavaScript (no libraries) |
| Storage  | Browser `localStorage`               |

## Project structure

```
TimeWheel/
├── index.html            # Page structure
├── style.css             # Layout and dark / light themes
├── script.js             # Clock, form, theme toggle, saving
├── docs/
│   └── screenshot.png    # UI screenshot used in this README
└── README.md
```

## Getting started

```bash
git clone https://github.com/BenNguyen0204/TimeWheel.git
```

Open `index.html` in any modern browser.

## Usage

1. Enter a start and end time in 24-hour format (e.g. `14:30`)
2. Type a label (e.g. "Class")
3. Pick a color
4. Click **+** to add the block to the clock

To remove a block, click the **×** next to it.

## Good to know

- Data stays in your browser. It doesn't sync across devices, and clearing site data erases it.
- A block can't start and end at the same time, so a full 24-hour block isn't possible.
