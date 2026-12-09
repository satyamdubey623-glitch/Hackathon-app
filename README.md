# Hackathon App

College hackathon ke liye banaya gaya React + Vite frontend project.

## Overview

**Hackathon App** ek responsive web application foundation hai. Current repository mein React 19-based frontend configured hai, with Vite 8 for development and production builds. UI mein starter content, interactive counter, documentation links, aur automatic light/dark theme support available hai.

## Tech Stack

- React 19
- Vite 8
- JavaScript / JSX
- CSS
- Lucide React
- Oxlint
- npm

## Current Features

- React application with Vite HMR
- Responsive layout for desktop and mobile screens
- Light and dark theme support
- Interactive state demo using React `useState`
- Vite and React documentation/social links
- Optimized production build configuration
- Oxlint configuration for code quality

## Project Structure

```text
Hackathon-app/
|-- README.md
`-- frontend/
    |-- public/
    |   |-- favicon.svg
    |   `-- icons.svg
    |-- src/
    |   |-- assets/
    |   |   |-- hero.png
    |   |   |-- react.svg
    |   |   `-- vite.svg
    |   |-- App.css
    |   |-- App.jsx
    |   |-- index.css
    |   `-- main.jsx
    |-- index.html
    |-- package.json
    |-- package-lock.json
    `-- vite.config.js
```

## Prerequisites

- Node.js 20.19+ or 22.12+
- npm 10+
- Git

Check your installed versions:

```powershell
node --version
npm --version
```

## Getting Started

### 1. Clone the repository

```powershell
git clone https://github.com/satyamdubey623-glitch/Hackathon-app.git
cd Hackathon-app
```

### 2. Install frontend dependencies

```powershell
cd frontend
npm install
```

### 3. Start the development server

```powershell
npm run dev
```

Vite will print the local URL in the terminal, usually `http://localhost:5173`.

## Available Scripts

Run these commands inside the `frontend` directory:

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server with HMR |
| `npm run build` | Create the production build in `frontend/dist` |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run Oxlint across the frontend |

Windows users who cannot execute npm scripts through PowerShell can use:

```powershell
npm.cmd run dev
npm.cmd run build
npm.cmd run lint
```

## Development

Main application code lives in `frontend/src`.

- Update the page in `frontend/src/App.jsx`
- Add component styles in `frontend/src/App.css`
- Add global styles and theme variables in `frontend/src/index.css`
- Add images or static assets in `frontend/src/assets`
- Register public assets in `frontend/public`
- Configure Vite plugins and devtools in `frontend/vite.config.js`

Hot Module Replacement (HMR) is enabled, so saved frontend changes appear immediately in the browser.

## Production Build

```powershell
cd frontend
npm run build
npm run preview
```

The generated `frontend/dist` directory can be deployed to a static hosting platform such as Vercel, Netlify, GitHub Pages, or Cloudflare Pages.

## Deployment

For a standard Vite deployment:

1. Set the build command to `npm run build`
2. Set the output directory to `dist`
3. Set the root directory to `frontend`
4. Provide Node.js 20.19+ or 22.12+

## Repository

- [GitHub Repository](https://github.com/satyamdubey623-glitch/Hackathon-app)
- Branch: `main`
