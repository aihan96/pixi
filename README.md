# Falling Shapes

A small interactive canvas application built with TypeScript, PixiJS, and
Vite. Random shapes are created in the application, fall from the top of the
screen, and can be added or removed by the user.

## What the project does

The app uses a PixiJS application to render a full-window canvas. It
automatically generates random shapes at a configurable rate and moves them
downward at a configurable gravity level. Shapes are removed after they move
past the bottom edge of the screen.

Users can:

- click an empty area of the canvas to add a shape at that position;
- click an existing shape to remove it;
- increase or decrease the automatic spawn rate from 0 to 10 shapes per second;
- increase or decrease gravity from 0 to 100;
- view the live number of shapes and their combined approximate area.

Each shape is randomly selected as a triangle, square, pentagon, hexagon,
circle, ellipse, or star. Shape sizes and colors are also randomized.

## Technology

- TypeScript
- PixiJS 8
- Vite
- PixiJS developer tools

## Requirements

- Node.js
- npm

## Run locally

```sh
npm install
npm run dev
```

Vite will print the local development URL in the terminal.

## Available commands

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server. |
| `npm run build` | Type-check the project and create a production build. |
| `npm run preview` | Preview the production build locally. |
