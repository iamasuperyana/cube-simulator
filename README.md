# Cube Simulator

A Rubik's cube simulator that runs in your browser, with a coach that teaches you to solve it step by step. This is my first project on GitHub.

## Features

- Turn the cube by swiping, with buttons or from the keyboard
- Scramble, undo and reset
- A coach that looks at your cube and suggests what to do next
- An option to hide the moves, so you can practice on your own

## How to use it

1. Download `index.html` and open it in a web browser. There is nothing to install.
2. Tap **Scramble**.
3. Follow the coach, or switch off **Show me the moves** and try it yourself.

## Moves

Each letter turns one side clockwise, as if you were facing that side.

| Letter | Side | Center color |
| --- | --- | --- |
| U | Top | Yellow |
| D | Bottom | White |
| L | Left | Red |
| R | Right | Orange |
| F | Front | Green |
| B | Back | Blue |

An apostrophe means counterclockwise (`R'`), and a 2 means a half turn (`R2`).

## The 7 steps

1. White cross
2. White corners
3. Middle edges
4. Yellow cross
5. Match the cross
6. Position the corners
7. Twist the corners
