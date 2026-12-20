# Tic-Tac-Toe

A two-player Tic-Tac-Toe game built with React and Vite. Two people take turns on the same device.

## Features

- **Editable player names**: click **Edit** next to a player, type a new name, then click **Save**. The winner message uses the saved name.
- **Active player highlight**: the player whose turn it is gets highlighted.
- **Move log**: each move is listed as the symbol and the square chosen (row, column, counted from 0), newest first.
- **Win and draw detection**: the game checks all eight winning lines (three rows, three columns, two diagonals) and declares a draw when all nine squares are filled with no winner.
- **Rematch**: the **Rematch!** button clears the board and the log. Player names are kept.

## Tech stack

- [React 19](https://react.dev/)
- [Vite](https://vitejs.dev/) for the dev server and builds
- ESLint with the React, React Hooks and React Refresh plugins

## Getting started

You need [Node.js](https://nodejs.org/) and npm.

```bash
npm install
npm run dev
```

Then open the local URL Vite prints, usually http://localhost:5173.

## Scripts

| Command           | What it does                                   |
| ----------------- | ---------------------------------------------- |
| `npm run dev`     | Starts the development server with hot reload |
| `npm run build`   | Builds the app for production into `dist/`    |
| `npm run preview` | Serves the production build locally           |
| `npm run lint`    | Runs ESLint on the project                    |

## Project structure

```
├── index.html                  # HTML entry point
├── public/                     # Logo and background images
└── src/
    ├── index.jsx               # Mounts the React app
    ├── index.css               # Global styles
    ├── App.jsx                 # Game state: turns, players, winner and draw logic
    ├── winning-combinations.js # The eight winning lines
    └── components/
        ├── Player.jsx          # Player name, symbol and Edit/Save button
        ├── GameBoard.jsx       # The 3×3 grid of squares
        ├── Log.jsx             # The list of moves
        └── GameOver.jsx        # Win or draw message and Rematch button
```

## How it works

The app keeps a single piece of game state: the list of turns played so far. The board, the current player, the winner and whether it's a draw are all derived from that list on each render, so they can't get out of sync with each other. A rematch just empties the list.
