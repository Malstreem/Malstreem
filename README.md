# Hi, I'm Arman

I build things for the web, mostly in TypeScript. Lately I've been working on testing apps that run across several browser tabs, and on keeping browser tools fast with large data.

## Current projects

### [Frontend Distributed Systems Lab](https://github.com/Malstreem/frontend-distributed-systems-lab)

A testing framework for apps that keep several browser tabs in sync. It controls when each message between real Chromium tabs arrives, can delay, drop, duplicate or reorder them, and replays any failure from a seed. In early development.

`TypeScript` `Playwright` `BroadcastChannel`

### [JSON Inspector](https://github.com/Malstreem/json-inspector)

A JSON editor that shows the document as an interactive graph. Parsing runs in a Web Worker, and a small WebAssembly module works out which parts of the graph are on screen. It can also be loaded as a Chrome extension.

`TypeScript` `CodeMirror` `WebAssembly` `Web Workers`

<a href="https://github.com/Malstreem/json-inspector">
  <img src="https://raw.githubusercontent.com/Malstreem/json-inspector/main/public/example-overview.png" alt="JSON Inspector with the editor on the left and the graph on the right" width="700">
</a>

## Smaller experiments

- [microfrontends](https://github.com/Malstreem/microfrontends): separate React apps combined into one with Webpack Module Federation
- [simple-lexical-analyzer](https://github.com/Malstreem/simple-lexical-analyzer): a small lexer in TypeScript
- [p5_FRACTAL](https://github.com/Malstreem/p5_FRACTAL): a Mandelbrot set you can move around and zoom with the keyboard

## Tools I use

TypeScript, JavaScript, React, Vite, Webpack, Playwright, Vitest
