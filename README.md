# Tic Tac Toe

A simple browser-based Tic Tac Toe game for two players, built with HTML, CSS, and JavaScript.

## Project Goal
Provide a lightweight, interactive Tic Tac Toe game that runs entirely in the browser.

## Key Features
- 3x3 interactive game board
- Two-player turn-based play (O and X)
- Win detection (rows, columns, diagonals)
- Winning tiles highlighted
- No dependencies or build step

## Tech Stack
- HTML5
- CSS3
- Vanilla JavaScript

## Project Structure
```text
Prodigy_WD_03/
├── index.html      # Game page markup
├── tictactoe.css   # Board and UI styles
└── tictactoe.js    # Game logic (turns, moves, win detection)
```

## Setup & Run
1. Clone or download this repository.
2. Open `index.html` in any modern browser.

Optional (local server):
```bash
python -m http.server 8000
```
Then open `http://localhost:8000`.

## How to Play
1. Player **O** starts.
2. Click an empty tile to place your mark.
3. Players alternate turns.
4. The first player to get 3 in a row (horizontal, vertical, or diagonal) wins.
5. Refresh the page to start a new game.

## Workflow
```mermaid
flowchart TD
    A[Page loads] --> B[setGame() builds 3x3 board]
    B --> C[Player clicks tile]
    C --> D{Tile empty and game active?}
    D -- No --> C
    D -- Yes --> E[Mark board + update UI]
    E --> F[checkWinner()]
    F --> G{Winner found?}
    G -- Yes --> H[Highlight winning tiles and stop game]
    G -- No --> I[Switch player]
    I --> C
```
