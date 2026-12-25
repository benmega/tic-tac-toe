# Tic Tac Toe

This repository contains a collection of different implementations of the classic Tic Tac Toe game.  
Each version demonstrates the same core gameplay with different technologies:

- **Tkinter (Python GUI):** A desktop version built with Python’s standard GUI library.
- **HTML / CSS / JavaScript:** A browser-based version that runs fully in the frontend.

## Purpose
The goal of this project is to showcase multiple approaches to building the same game.  
It can serve as a learning resource for comparing GUI development in Python with web development in HTML/JS/CSS.

## Requirements
- **Tkinter version:** Python 3 with Tkinter, which is part of the standard library. There is nothing to install with pip.
- **Browser version:** any web browser. It needs no server, build step or external libraries.

## Running
Tkinter version, from the repository folder:

```bash
python main.py
```

Browser version: open `index.html` in a web browser, for example by double-clicking it.

## How it plays
Both versions show a 3x3 board. Click an empty cell to place a mark; clicking a filled cell does nothing. Marks alternate between X and O, and neither version shows whose turn it is.

A row, column or diagonal of three matching marks ends the game with "X wins!" or "O wins!". A full board with no winner ends it with "Cat's Game!". The result appears in a pop-up (a message box in Tkinter, `alert()` in the browser), and the board clears when the pop-up is dismissed.

Who moves first differs between the two:
- **Tkinter:** the first mark placed is an O. The turn is not reset after a game, so the player who did not make the last move goes first in the next game.
- **Browser:** X always moves first, including after a reset.

## Files
- `main.py` - the Tkinter version (3x3 grid of buttons in a fixed 450x450 window).
- `index.html` - the browser version (HTML, CSS and JavaScript in a single file).
