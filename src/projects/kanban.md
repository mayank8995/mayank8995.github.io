---
title: Kanban Dashboard
description: Trello-style board with multiple boards, columns and cards, drag and drop, inline editing and local persistence, built on a normalized, reducer-driven state model.
tags: [React, TypeScript, Vite, useReducer, Context API, Vitest]
role: Frontend build
year: 2026
impact:
  [
    { value: "O(1)", label: "normalized state for card lookups and moves" },
    {
      value: "0 deps",
      label: "state and drag and drop with no extra libraries",
    },
  ]
live: "https://kanban-dashboard-95ni.onrender.com/"
code: "https://github.com/mayank8995/kanban-dashboard"
featured: false
order: 1
---

## Overview

A small Trello-style Kanban board: multiple boards, columns and cards you can drag, edit and delete, saved in the browser. I built it to show clean structure and clear reasoning rather than a long feature list, with every design choice written down and justified.

## What it does

- **Multiple boards** you can create, switch between and delete
- **Columns and cards** with add, inline edit and delete
- **Drag and drop** for cards within and across columns, with a live drop indicator
- **Keyboard fallback**: arrow buttons move cards between columns without a mouse
- **Persistence** to `localStorage` with a versioned key, so data survives a reload
- Deleting a column cleans up its cards automatically

## How it's built

**Stack:** React and TypeScript in strict mode on Vite. State uses `useReducer` with Context, split into a state context and a dispatch context so components that only send actions never re-render on data changes. Drag and drop uses the native HTML5 API, and the reducer is covered by Vitest unit tests. Linting with oxlint, formatting with Prettier.

**Data model:** state is normalized. Boards, columns and cards each live once in a lookup table keyed by id, and parents keep an ordered list of child ids. Finding a card is O(1), moving one only edits two id arrays, and untouched cards keep their reference so `React.memo` skips them.

## What I focused on

- One pure reducer as the only place data changes, so bugs have one place to live and tests are deterministic
- A typed action union with an exhaustive `never` check, so the compiler catches a missing or malformed action
- Keeping transient UI state (drag indicator, edit mode, form drafts) local instead of in the global store
- Documenting trade-offs and next steps: Redux Toolkit or Zustand at scale, dnd-kit for touch and screen readers, fractional indexing and optimistic updates with a real backend
