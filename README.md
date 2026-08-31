# Tenzies

A dice-rolling game built with React where players roll and hold dice until all ten show the same number.

## Table of Contents

- [Overview](#overview)
- [Demo](#demo)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
  - [Prerequisites](#prerequisites)
  - [Installation](#installation)
  - [Running Locally](#running-locally)
  - [Building for Production](#building-for-production)
- [How to Play](#how-to-play)
- [Project Structure](#project-structure)
- [Dependencies](#dependencies)
- [Author](#author)
- [Acknowledgments](#acknowledgments)

## Overview

Tenzies is a web-based dice game where the objective is to get all 10 dice to display the same number. Players roll the dice and selectively hold individual dice between rolls. The game tracks held dice, provides visual feedback, and celebrates victories with a confetti animation. This project was developed as part of Scrimba's Learn React course.

## Demo

[Live Demo](https://your-deployed-link.vercel.app)

> Replace the link above with your actual deployed URL (Vercel, Netlify, etc.).

## Features

- Roll 10 dice simultaneously with random values (1-6)
- Hold individual dice to preserve their values across rolls
- Visual distinction between held and unheld dice
- Win detection with congratulatory message
- Confetti celebration animation on victory
- New Game reset functionality
- Keyboard accessible (auto-focused button)
- Screen reader support with ARIA live regions
- Responsive layout with CSS Grid

## Tech Stack

| Technology | Version | Purpose |
|---|---|---|
| React | 18.3.1 | UI framework |
| ReactDOM | 18.3.1 | DOM rendering |
| Vite | Latest | Build tool and dev server |
| JavaScript (JSX) | ES2015+ | Application language |
| CSS3 | -- | Styling |

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (version 16 or higher recommended)
- npm (included with Node.js)

### Installation

1. Clone the repository:

```bash
git clone https://github.com/your-username/Tenzies.git
cd Tenzies
```

2. Install dependencies:

```bash
npm install
```

### Running Locally

Start the development server:

```bash
npm run dev
```

The application will be available at `http://localhost:5173` (default Vite port).

### Building for Production

Generate a production build:

```bash
npm run build
```

Preview the production build locally:

```bash
npm run preview
```

## How to Play

1. **Roll** - Click the "Roll" button to generate random values on all unheld dice.
2. **Hold** - Click any die to freeze its current value. Held dice turn green.
3. **Repeat** - Continue rolling until all 10 dice show the same number.
4. **Win** - When all dice match, a confetti animation plays and the button changes to "New Game".
5. **New Game** - Click to reset all dice and start over.

## Project Structure

```
Tenzies/
├── index.html          # HTML entry point
├── index.jsx           # React DOM root (renders App component)
├── App.jsx             # Main application component and game logic
├── Die.jsx             # Individual die component
├── index.css           # Global and component styles
├── package.json        # Project metadata and dependencies
├── vite.config.js      # Vite configuration
└── README.md           # Project documentation
```

## Dependencies

### Production

- `react` - A JavaScript library for building user interfaces
- `react-dom` - React package for working with the DOM
- `nanoid` - Tiny, secure, URL-friendly unique string ID generator
- `react-confetti` - React component for confetti animation

### Development

- `@vitejs/plugin-react` - Vite plugin for React support (JSX, fast refresh)

## License

This project does not currently include a license.

## Acknowledgments

- [Scrimba](https://scrimba.com/) - Interactive coding platform where this project originated from the Learn React course
- [Vite](https://vitejs.dev/) - Fast frontend build tool
- [React](https://react.dev/) - The library for web and native user interfaces
