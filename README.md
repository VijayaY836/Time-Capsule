# Afterlight — Digital Time Capsules

Afterlight is a polished single-page web app for creating digital time capsules. It lets you write a message, attach photos, choose an unlock date or time, and keep everything hidden until that moment arrives. The experience is designed to feel thoughtful and tactile, with a warm, storybook-style interface and live countdowns for each capsule.

Demo Video : https://drive.google.com/file/d/1J1JJc6Tgo1-kLgdOx_VnbYw2n5YqweUX/view?usp=sharing

## What it does

- Create capsules with a title, message, and optional photos
- Choose whether a capsule unlocks on a specific date or later the same day
- Keep capsules private or share them publicly within the app
- Protect private capsules with a password that is required again when opened
- View unlocked content in a modal and delete capsules when needed

## Features

- No build step, no installation, and no dependencies required
- Responsive interface that works well on desktop and mobile
- Images are automatically compressed before being saved
- Live countdown rings and timer text update every second
- Keyboard-friendly interactions and reduced-motion support

## How to use

1. Open [index.html](index.html) in your browser.
2. Fill in the capsule title and message.
3. Add optional photos, choose an unlock time, and set visibility.
4. Save the capsule and it will appear in your collection.
5. When the countdown finishes, the capsule becomes available to open.

## Storage behavior

The app detects its environment and uses the best available storage option:

- In Claude's artifact environment, it uses Claude's built-in storage
- Otherwise, it falls back to browser local storage

This means public capsules are only truly shared in environments that support shared storage; outside of that, they behave more like a personal list in the current browser.

## Project structure

- [index.html](index.html) — the full app, including HTML, styling, and JavaScript

## Tech stack

- HTML
- CSS
- Vanilla JavaScript

## Notes

The app is intentionally self-contained and easy to customize. If you want to extend it later, the storage layer and the visual styling are already separated enough to make future upgrades straightforward.
