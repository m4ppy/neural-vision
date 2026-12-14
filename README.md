# Neural Vision

Neural Vision is a scroll-driven 3D exhibition about artificial perception. Follow the camera through a pair of smart glasses into a virtual workspace, inspect tracked objects, and explore how different approaches to machine vision are represented.

All detections, confidence scores, and scene feedback are conceptual simulations for illustration.

![Awaken scene with 3D smart glasses above the words “Vision Beyond Human”][awaken]

## Screenshots

### Entering the lens

| Lens close-up                                                                   | Scan transition                                                 |
| ------------------------------------------------------------------------------- | --------------------------------------------------------------- |
| ![Close-up of the smart glasses with a targeting reticle inside the lens][lens] | ![Cyan scan effect as the camera passes through the lens][scan] |

### Perception

Hover over a bounding box to highlight an object, or click it to inspect its simulated tracking details.

| Annotated workspace                                                             | Object in focus                                                                |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ |
| ![Virtual workspace with cyan bounding boxes around tracked objects][workspace] | ![The cup highlighted in lime, with its tracking ID and confidence score][cup] |

### Intelligence

Explore YOLO, SpikeYOLO, and Vision-Language to see the 3D network change shape for each concept.

| YOLO                                     | SpikeYOLO                                                     | Vision-Language                                                                  |
| ---------------------------------------- | ------------------------------------------------------------- | -------------------------------------------------------------------------------- |
| ![YOLO represented as a cyan grid][yolo] | ![SpikeYOLO represented as clusters of lime nodes][spikeyolo] | ![Vision-Language represented as intertwining strands of nodes][vision-language] |

The exhibition continues with three simulated smart-glasses modes: Object Recognition, Obstacle Awareness, and Scene Understanding.

## Run locally

Use Node.js 24 and npm. From the repository root, run:

```sh
npm ci
npm run dev
```

Open the local URL printed by Vite.

| Command           | Purpose                      |
| ----------------- | ---------------------------- |
| `npm run build`   | Create a production build    |
| `npm run preview` | Preview the production build |
| `npm test`        | Run the Vitest suite         |
| `npm run lint`    | Check the code with ESLint   |

## Project structure

Neural Vision uses React, TypeScript, TanStack Start, Three.js, and React Three Fiber. The exhibition text renders on the server, and the WebGL scene loads after mount.

- [`src/neural/timeline.ts`](src/neural/timeline.ts) shares section heights between the page and the camera timeline.
- [`src/neural/data.ts`](src/neural/data.ts) and [`src/neural/layouts.ts`](src/neural/layouts.ts) define exhibition content, simulated detections, and 3D layouts.
- [`src/neural/scene/`](src/neural/scene/) renders the 3D scenes. Its `Director.tsx` advances the camera and updates the overlays each frame.
- [`src/neural/ui/`](src/neural/ui/) contains the page sections, controls, and detection overlays.

This project was built with Lovable. [Open the project in the Lovable editor](https://lovable.dev/projects/b0f1194e-02d6-44b7-bfb9-bfafcb8647bd).

[awaken]: screenshots/Screenshot%202026-11-22%20at%2011.47.09%E2%80%AFPM.png
[lens]: screenshots/Screenshot%202026-11-22%20at%2011.47.20%E2%80%AFPM.png
[scan]: screenshots/Screenshot%202026-11-22%20at%2011.47.27%E2%80%AFPM.png
[workspace]: screenshots/Screenshot%202026-11-22%20at%2011.47.35%E2%80%AFPM.png
[cup]: screenshots/Screenshot%202026-11-22%20at%2011.47.41%E2%80%AFPM.png
[yolo]: screenshots/Screenshot%202026-11-22%20at%2011.47.52%E2%80%AFPM.png
[spikeyolo]: screenshots/Screenshot%202026-11-22%20at%2011.47.59%E2%80%AFPM.png
[vision-language]: screenshots/Screenshot%202026-11-22%20at%2011.48.06%E2%80%AFPM.png
