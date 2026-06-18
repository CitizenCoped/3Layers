# 3Layers

A three-layer process to break down the proper steps and components to prompt AI for maximum efficiency.

## What is included

- `index.html` - a standalone interactive 3-layer project planner.
- `AGENTS.md` - the AI Project Operating System instructions saved in the project root for AI agents to read first.

## Use the planner

Open `index.html` in a browser. Fill out the Spec, Verifier, and Environment checklist, then use the page actions to:

- save progress locally in the browser
- load saved progress
- generate a project-ready AI prompt
- copy the generated prompt

The page currently stores data in browser local storage. The Neon Postgres schema and API route notes in the page describe how to connect persistent database storage through a backend API later.

## Live demo

https://3-layer.vercel.app
