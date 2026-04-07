# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A vanilla HTML/CSS/JavaScript Todo application contained in a single `index.html` file. No build tools, frameworks, or package manager.

## Development

Open `index.html` directly in a browser. No build step or server required.

## Architecture

- **Single-file app**: All markup, styles, and logic live in `index.html`
- **State**: Todos stored as an array of `{ id, text, completed }` objects, persisted to `localStorage` under the key `"todos"`
- **Rendering**: `render()` re-builds the full todo list HTML on every state change (add, toggle, delete, filter)
- **Filters**: Three view modes (all / active / completed) controlled by the `filter` variable
- **XSS protection**: User input is escaped via `escapeHtml()` using a DOM text node
