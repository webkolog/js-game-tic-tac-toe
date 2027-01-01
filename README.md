# JS Game Tic-Tac-Toe

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![React: 18.3.1](https://img.shields.io/badge/React-18.3.1-61dafb.svg?logo=react&logoColor=white)](https://react.dev/)
[![Babel: 7.26.5](https://img.shields.io/badge/Babel-7.26.5-f9dc3e.svg?logo=babel&logoColor=black)](https://babeljs.io/)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26.svg?logo=html5&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6.svg?logo=css3&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/CSS)
[![Latest Release](https://img.shields.io/github/v/release/webkolog/js-game-tic-tac-toe?color=blue)](https://github.com/webkolog/js-game-tic-tac-toe/releases)

**Version:** 1.0

**Created Date:** 2027-01-01

**Last Updated:** 2027-01-01

**Compatibility:** Modern Web Browsers (HTML5, CSS3, ES6+, React 18.3.1 via CDN)

**Created By:** Ali Candan ([@webkolog](https://github.com/webkolog))

**Website:** [http://webkolog.net](http://webkolog.net)

**Copyright:** (c) 2027 Ali Candan

**License:** MIT License ([http://mit-license.org](http://mit-license.org))

---

**JS Game Tic-Tac-Toe** is a lightweight, zero-build, neo-brutalist 3×3 Tic-Tac-Toe game built with React 18 and Babel directly in the browser. It provides an accessible, responsive, and snappy two-player local gameplay experience with automatic win/draw detection and winning line highlighting.

## Features
- **Zero Build Setup:** Runs directly in any modern browser without Node.js, npm, or bundlers.
- **Two-Player Local Gameplay:** Smooth turn-based switching between `X` and `O`.
- **Automatic Win & Draw Detection:** Checks all 8 winning combinations after every move and announces draws automatically.
- **Winning Line Highlighting:** Visually highlights the winning 3-square combination.
- **Neo-Brutalist UI:** Crisp borders, bold typography, offset shadows, and responsive grid layout styled with pure CSS.
- **Accessibility Ready:** Includes semantic roles (`grid`, `status`), `aria-live="polite"` status announcements, and descriptive `aria-label` attributes on each square.
- **Instant Reset:** One-click reset button to start a fresh match immediately.

## Project Structure
```text
js-game-tic-tac-toe/
├── js-game-tic-tac-toe.html   # Main HTML file containing React & Babel logic
├── styles.css                 # Neo-brutalist styling and responsive layout
├── README.md                  # Project documentation
└── LICENSE                    # MIT License file

```

## Installation

Clone the repository to your local machine:

```bash
git clone https://github.com/webkolog/js-game-tic-tac-toe.git
cd js-game-tic-tac-toe

```

No package installation or build step is required.

## Usage

1. Ensure both `js-game-tic-tac-toe.html` and `styles.css` are in the same directory.
2. Open `js-game-tic-tac-toe.html` directly in any modern web browser (Chrome, Firefox, Edge, Safari).
3. Click any empty square to place your mark (`X` starts first).
4. Click **Reset Game** at any time to clear the board and start over.

## How It Works

* **Winning Combinations (`WINNING_LINES`):** Defines the 8 possible 3-in-a-row indices (3 rows, 3 columns, 2 diagonals) on the 9-cell board.
* **Winner Calculation (`calculateWinner`):** Iterates through `WINNING_LINES` to determine whether a player has won and returns both the winner (`"X"` or `"O"`) and the winning square indices.
* **State Management (`Board`):** Uses React `useState` hooks to track the current `squares` array and whose turn it is (`xIsNext`).

## Dependencies

All runtime libraries are loaded via CDN inside `js-game-tic-tac-toe.html` (an active internet connection is required):

* [React 18.3.1](https://cdnjs.cloudflare.com/ajax/libs/react/18.3.1/umd/react.development.min.js)
* [ReactDOM 18.3.1](https://cdnjs.cloudflare.com/ajax/libs/react-dom/18.3.1/umd/react-dom.development.min.js)
* [Babel Standalone 7.26.5](https://www.google.com/search?q=https://cdnjs.cloudflare.com/ajax/libs/babel-standalone/7.26.5/babel.min.js)

## License

This JS Game Tic-Tac-Toe project is open-source software licensed under the [MIT License](https://mit-license.org/).

```text
MIT License

Copyright (c) 2027 Ali Candan

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.

```

## Contributing

Contributions are welcome! If you find any bugs or have suggestions for improvements, please feel free to open an issue or submit a pull request on the [GitHub repository](https://github.com/webkolog/js-game-tic-tac-toe).

## Support

For any questions or support regarding JS Game Tic-Tac-Toe, you can refer to the project's [GitHub repository](https://github.com/webkolog/js-game-tic-tac-toe) or contact the author via [suspicious link removed].

```
