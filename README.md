# Frontend devcontainer

This is a lightweight devcontainer based on Alpine linux (`node:24-alpine` image).

What's included:

- Node
- npm
- pnpm
- make
- git
- bash
- ripgrep (rg)

## Why

### pnpm

Because right now it's probably the best package manager for the node ecosystem.

### make

It's very convenient to use `make` as a replacement for scripts in `package.json`.
For more details, read [this blog post](https://evg.posthaven.com/using-make-in-frontend-projects).

### ripgrep

I don't like how global search in VS Code is done. Sublime text does it way better.

You can use ripgrep to search in the VS Code terminal. Then you can open files with `Cmd + click`.

## Customizations

This devcontainer comes with the "Volar" and "Eslint" extensions installed (in VSCode). If you don't need them, remove them from the `.devcontainer.json` file.
