# Simon Says Game

An interactive, browser-based **Simon Says** memory game built with vanilla **HTML, CSS, and JavaScript**. Follow an expanding sequence of flashing colored tiles, advance through levels, and test how far your memory can go.

## Features
- **Keyboard Start:** Press any key to launch the game from the start screen.
- **Random Sequence Generation:** Adds a new random color step after every cleared round and tracks the full pattern.
- **Visual Flash Feedback:** Highlights both the game's cue tiles and player clicks with timed visual effects.
- **Level Tracking:** Updates the current level dynamically as difficulty scales up.
- **Sequence Validation & Restart:** Checks each click against the expected sequence and resets the game on a mismatch so you can start again immediately.

## How to Play
1. Press any key to start the game.
2. Watch which colored tile flashes on screen.
3. Click the tiles in the exact same order shown by the game.
4. Each completed round adds one more tile to the sequence and moves you to the next level.
5. Clicking the wrong tile ends the game — press any key to play again.

## Project Structure
```text
Simons-game/
├── index.html      # Page structure and game layout
├── style.css       # Tile styling, layout, and flash effects
├── practice.js      # Game logic, sequence tracking, and event handling
└── README.md       # Project documentation
```

## Tech Stack
- **HTML5** — Page structure and layout
- **CSS3** — Colored tiles, styling, and flash transitions
- **JavaScript** — Game logic, event listeners, `setTimeout`, and DOM manipulation

## Run Locally
1. Clone this repository:
   ```bash
     git clone https://github.com/mayank680/Simons-game.git
   ```
2. Open the `Simons-game` folder in VS Code.
3. Open `index.html` directly in your browser, or run it using the **Live Server** extension.

## Key Concepts Practiced
- Managing game state with JavaScript flags and arrays
- Handling keyboard and click event listeners
- Timing visual cues using `setTimeout`
- Updating UI elements dynamically via DOM selectors
