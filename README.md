<div align="center">
  <img src="assets/hero.svg" width="100%" alt="ASCII banner: ganddtn40 — maintainer of Openbot Infinite. Stack: TypeScript, Electron, SolidJS, Rust. Based in Indonesia." />
</div>

Maintainer of **[Openbot Infinite](https://github.com/ganddtn40/openbot-infinite)** — a local-first Windows desktop workspace with OpenCode Infinite built in. Electron and SolidJS on the outside, a Rust sidecar for the engine, SQLite underneath.

## Openbot Infinite

<img align="right" width="76" src="https://raw.githubusercontent.com/ganddtn40/openbot-infinite/main/build/icon-production.png" alt="" />

A Windows desktop app for working with agents: channels, threads, routines and workflows, per-agent models and reasoning, shared channel chats with delegation, a persistent browser agents can inspect and drive, a marketplace for agents and skills, plus IP rotation and Auto JB when a free-tier limit is reached.

- **Current release** — [0.0.6](https://github.com/ganddtn40/openbot-infinite/releases/latest), Windows 10+ x64 · NSIS installer and portable EXE
- **Role** — maintainer (creator: Lune)
- **Links** — [repository](https://github.com/ganddtn40/openbot-infinite) · [releases](https://github.com/ganddtn40/openbot-infinite/releases) · [report a bug](https://openbot-infinite-feedback.vercel.app/)

<br />

<img src="assets/openbot-infinite.webp" width="100%" alt="Openbot Infinite desktop app with an OpenCode Infinite session open" />

## Stack

What Openbot Infinite runs on:

- **Desktop** — TypeScript, Electron, SolidJS, Vite (electron-vite), Tailwind CSS, Kobalte
- **Engine** — Rust sidecar (edition 2024, Tokio) bundled into the app, with the OpenCode Infinite plugin in TypeScript
- **Local data** — SQLite with versioned schema migrations; a separate host process for agent databases
- **Build and ship** — Bun workspaces, electron-builder, NSIS installer and portable EXE, GitHub Releases
- **Checks** — Vitest, Biome, Storybook

GitHub's language breakdown for the repo: TypeScript, CSS, HTML, JavaScript, Rust, PowerShell, Shell and NSIS.

---

<p align="center">
  <a href="https://github.com/ganddtn40/openbot-infinite">Openbot Infinite</a> ·
  <a href="https://github.com/ganddtn40/openbot-infinite/releases">Releases</a> ·
  <a href="https://openbot-infinite-feedback.vercel.app/">Report a bug</a> ·
  <a href="https://discord.com/users/1548011913173270569">Discord</a>
</p>
