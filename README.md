# Crossy Road (Three.js)

A small Crossy Road style game: hop a voxel animal across grass and busy roads without getting hit by cars and trucks. The repo holds two versions of the same game.

| Version | Live demo | Folder |
| --- | --- | --- |
| Next.js + React Three Fiber | [crossy-road-threejs-next.vercel.app](https://crossy-road-threejs-next.vercel.app) | `next-js/my-crossy-road-game` |
| Plain Three.js + Vite | [crossy-road-threejs.vercel.app](https://crossy-road-threejs.vercel.app) | `pure-three/my-crossy-road-game` |

![Crossy Road](docs/img/crossy-road.svg)

## How to play

- Move with the arrow keys, or tap the on-screen ▲ ◀ ▼ ▶ buttons on mobile.
- Each row you move forward adds to the score shown on screen.
- Cars and trucks end the run when they hit you.
- The Next.js version has a start menu where you pick a character (cat, dog, lion or bird) before you play, plus step and game-over sounds.

The game needs WebGL, so use a recent desktop or mobile browser.

## Tech stack

- **Next.js version:** Next.js 15 (App Router), React 19, Three.js, React Three Fiber and Drei, Zustand for state, Framer Motion, Tailwind CSS 4.
- **Plain version:** Three.js with Vite, no framework.

## Run locally

Next.js version:

```bash
cd next-js/my-crossy-road-game
npm install
npm run dev
```

Then open http://localhost:3000.

Plain Three.js version:

```bash
cd pure-three/my-crossy-road-game
npm install
npm run dev
```

Vite prints the local address (usually http://localhost:5173). `npm run build` makes a production build in `dist/`.

## Project layout

```
next-js/my-crossy-road-game/
  app/          pages (menu at /, game at /game) and game logic: input, movement, hit tests
  components/   3D pieces: map, grass, road, trees, cars, trucks, player skins, camera, lights
  store/        Zustand stores for game state, map, player and the chosen skin
pure-three/my-crossy-road-game/
  src/          the same game logic and components without React
```
