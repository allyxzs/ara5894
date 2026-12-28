# 🔬 ARA 5894 · Curator · Citizen Sky Science

[![CI](https://github.com/allyxzs/ara5894/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5894/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara5894/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara5894/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara5894/)

## About
A local-first, trilingual night sky agent for **Citizen Sky Science** in the **Curator** role. **Function:** Personal sky contributions report. Curate selections with criteria, personal rankings and local notes.

- 🔬 Personal sky contributions report
- 🔬 Citizen Sky Science: rank favorites with your own criteria
- 🔬 Let your eyes adapt to the dark for 20 minutes
- 🔬 Check date, place, Moon phase and sky conditions first

## Screenshot
![ARA 5894 screenshot](docs/screenshot.png)

## Demo
![ARA 5894 demo](docs/demo.gif)

## How to use
Open the live page, pick English, Português or Español (your choice is saved), and use the tools on the page. Your entries are saved automatically in this browser.

## Privacy, safety & limits
Everything runs locally: data stays in your browser (localStorage), with no accounts and no tracking. Sky safety: never look directly at the Sun; solar viewing only with a certified solar filter. Educational tool, not a substitute for official forecasts or observatory guidance.

## Development
Crystal is the primary language: the tested core lives in `src/ara5894.cr` with specs in `spec/ara5894_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
