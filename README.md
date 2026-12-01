# Breakout 2.0

Breakout in C++ and OpenGL, my second attempt at it. It follows the Breakout chapter of [LearnOpenGL](https://learnopengl.com) by Joey de Vries.

<p align="center">
  <img width="45%" src="documentation/game.gif" alt="Gameplay">
  <img width="45%" src="documentation/chaos-small.gif" alt="Chaos power-up post-processing">
</p>

## Features

- Sprite renderer and resource manager for shaders and textures
- Levels loaded from text files
- Ball and paddle collision with resolution
- Particle trail on the ball
- Power-ups: speed, sticky paddle, pass-through, paddle size, confuse and chaos
- Post-processing pass for screen shake, confuse and chaos effects

## Building

Windows and Visual Studio 2019:

```sh
buildproject.bat
```

or run premake directly:

```sh
premake\premake5.exe vs2019
```

Then open the generated solution and build.
