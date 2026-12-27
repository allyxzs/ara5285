# 🏗️ ARA 5285 · Planner · Sustainable Construction

[![CI](https://github.com/allyxzs/ara5285/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5285/actions/workflows/ci.yml)
[![Pages](https://github.com/allyxzs/ara5285/actions/workflows/pages.yml/badge.svg)](https://allyxzs.github.io/ara5285/)
![Crystal](https://img.shields.io/badge/Crystal-core-000000?logo=crystal)
![License](https://img.shields.io/badge/license-MIT-green)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md) · [Live page](https://allyxzs.github.io/ara5285/)

## About
A local-first, trilingual circular agent for **Sustainable Construction** in the **Planner** role. Plan tasks, deadlines, budget and countdown.

- 🏗️ Getting started with Sustainable Construction
- 🏗️ Sustainable Construction routine
- 🏗️ Common Sustainable Construction mistakes
- 🏗️ Sustainable Construction review

## Screenshot
![ARA 5285 screenshot](docs/screenshot.png)

## Demo
![ARA 5285 demo](docs/demo.gif)

## How to use
Open the live page, pick English, Português or Español (your choice is saved), and use the tools on the page. Your entries are saved automatically in this browser.

## Privacy & limits
Everything runs locally: data stays in your browser (localStorage), with no accounts and no tracking. Educational tool only: general guidance that does not replace official rules and services.

## Development
Crystal is the primary language: the tested core lives in `src/ara5285.cr` with specs in `spec/ara5285_spec.cr`; `index.html` is the local-first web interface mirroring that logic.

```sh
crystal spec
node tests/run.mjs
```
