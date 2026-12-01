# Countdown.JS

A lightweight countdown timer built with HTML, CSS, and vanilla JavaScript.

## Preview

Open [`version03/index.html`](./version03/index.html) in a browser to use the latest implementation.

The timer supports:

- Separate hours, minutes, and seconds controls
- Start, stop, and reset actions
- Increment and decrement controls
- A live countdown shown in the browser tab title
- Saved timer values in `localStorage`
- Hold-to-adjust controls

## Project Versions

This repository contains three implementations that show the project evolving:

| Version | Description |
| --- | --- |
| [`version01`](./version01/) | Basic second-based countdown with start, stop, increase, decrease, and reset controls |
| [`version02`](./version02/) | Countdown split into hours, minutes, and seconds, with saved timer values |
| [`version03`](./version03/) | Latest version with hold-to-adjust controls, improved styling, and live tab title updates |

## Getting Started

No build tools or dependencies are required.

### Run locally

1. Clone the repository:

   ```bash
   git clone https://github.com/hassanouammou/Countdown.JS.git
   cd Countdown.JS
   ```

2. Open the latest version:

   ```bash
   # macOS
   open version03/index.html

   # Windows
   start version03/index.html

   # Linux
   xdg-open version03/index.html
   ```

You can also start a local server:

```bash
python3 -m http.server 8000
```

Then visit `http://localhost:8000/version03/`.

## Usage

1. Set the hours, minutes, and seconds with the up and down controls.
2. Select **Start** to begin the countdown.
3. Select **Stop** to pause it.
4. Select **Reset** to return all fields to `00`.

The latest version stores the current hours, minutes, and seconds in the browser's `localStorage`, so the values remain available after a page reload.

## Technologies

- HTML5
- CSS3
- JavaScript
- Font Awesome
- Satoshi font

## Repository Structure

```text
Countdown.JS/
├── version01/
├── version02/
└── version03/
```

Each version contains its own HTML, CSS, and JavaScript files.
