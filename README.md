# Chrome Dino Run

A Java recreation of the offline dinosaur game from Google Chrome, built with
Swing and AWT. The player jumps over cacti that approach at an increasing speed,
and the game ends on collision.

## Gameplay

- Press `Space` or the up arrow to start the game and to jump.
- Obstacles appear at irregular intervals and the game speeds up over time.
- The current score reflects the distance travelled.
- After a collision, press `Space` to restart.

## Tech stack

Java, Swing and AWT for rendering and input, no external libraries.

## How it works

The game is driven by two `javax.swing.Timer` instances: a game loop firing every
`1000/60` ms to advance state and repaint at roughly 60 frames per second, and a
second timer placing a new cactus every 1500 ms.

Jumping is modelled with a velocity and gravity pair. A key press sets
`velocityY` to `-17`; each tick adds a constant `gravity` of `1` to it and then
adds the result to the dinosaur's `y` position, which produces an arc rather than
linear movement and needs no trigonometry.

Collision detection is a hand-written axis-aligned bounding box test. Two `Block`
objects overlap only when they overlap on both axes at once:

```java
return a.x < b.x + b.width &&
       a.x + a.width > b.x &&
       a.y < b.y + b.height &&
       a.y + a.height > b.y;
```

Rendering happens in an overridden `paintComponent` on a `JPanel`, and input is
handled by implementing `KeyListener`.

## Project structure

```
Chrome Dino/
  src/App.java              entry point, creates the window
  src/ChromeDinosaur.java   game panel, loop, input handling and drawing
  img/                      sprites for the dinosaur and cacti
```

## Getting started

Prerequisites: JDK 8 or newer.

```bash
git clone https://github.com/LarissaCojocaru/chrome-dino-java.git
cd "chrome-dino-java/Chrome Dino"
javac -d bin src/*.java
cp -r img bin/
java -cp bin App
```

The sprites are loaded with `getClass().getResource("./img/...")`, which resolves
against the classpath rather than the working directory, so `img/` has to sit at
the root of the compiled output. Copying it into `bin` after compiling satisfies
that.

The project also opens directly in VS Code with the Java extension pack: the
included `.vscode/settings.json` sets `src` as the source path and `bin` as the
output path, and the game can be started from `App.java`.
