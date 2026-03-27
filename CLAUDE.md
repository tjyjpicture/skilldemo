# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A single-file HTML landing page for "NEXUS" - an AI solutions company. The page is written in Chinese and features a modern dark theme with animations.

## Tech Stack

- Pure HTML5 + CSS3 + JavaScript (no frameworks, no build tools)
- Google Fonts: IBM Plex Sans and Syne
- Custom CSS variables for theming

## Viewing the Page

Since this is a static HTML file, simply open [index.html](index.html) in a browser. No build step or server is required.

```bash
# Serve locally (optional, but useful for live reload)
npx serve .
```

## Code Structure

- All styles are inline within a single `<style>` tag
- All JavaScript is inline within a single `<script>` tag at the bottom of `<body>`
- The page uses CSS custom properties (variables) defined in `:root` for consistent theming
- Sections use a `.reveal` class for scroll-triggered animations
