# dw-studio (archived)

DWE Studio was a desktop workbench for the dwe engine, built with Electron. It put a code editor, the engine tree,
a terminal and controls to build and run `dwe-game` in one window.

It is no longer maintained and is kept here for reference only. It lived in
[dw-engine](https://github.com/Indie-Modding-Games/dw-engine) under `apps/studio` until it moved here with its
history.

## What is here

- `apps/studio`: the Electron app (`npm ci`, then `npm run dev`); `apps/studio/README.md` describes its files
- `apps/studio-vscode`: an early static mockup of an editor-style layout
- `packages/tooling/studio-run.sh`: the run command Studio used inside a dw-engine checkout
- `docs/studio.md`, `docs/es/studio.md`: its old documentation page in English and Spanish

The code expects to sit inside a dw-engine checkout (it builds `dwe-game` and `dwx` with `packages/tooling/dev.sh`).

## License

MIT, see [LICENSE](LICENSE).
