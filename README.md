# Destination Search

An accessible autocomplete search for travel destinations, built with React, TypeScript, Tailwind CSS and shadcn-style components. Type a place, pick it from the suggestions, and see its details along with the 5 nearest destinations, which you can click to jump straight to them.

**Live demo:** [search-destinations.vercel.app](https://search-destinations.vercel.app)

## Features

- **Autocomplete combobox:** search by destination name, case-insensitive
- **Debounced input:** requests wait for a 300 ms pause in typing, so the app doesn't fetch on every keystroke
- **Keyboard navigation:** ↑ / ↓ to move through suggestions, Enter to select, Esc to close. The active option scrolls into view, and the input has `aria-expanded`, `aria-autocomplete` and `aria-controls` attributes
- **Loading, empty and error states:** a loading indicator during the simulated 2-second request, "Destination not found" when nothing matches, and a forced error when you type `fail`, to show error handling
- **Destination details:** description, country, climate and currency
- **Nearest destinations:** the 5 closest places by real distance in km, calculated with the Haversine formula. Each one is clickable
- **Performance:** components wrapped in `React.memo` to avoid needless re-renders

## How it works

```
User types ─► useDebounce (300 ms) ─► fake API (/Data.json, 2 s simulated delay)
                                          │
                     ┌────────────────────┴───────────────────┐
                 matches                                 no match / "fail"
                     │                                         │
           DestinationList (keyboard nav)               error message
                     │ select
           DestinationDetails ─► findTop5NearestDestinations (Haversine)
```

## Tech stack

| Area | Choice |
| --- | --- |
| UI library | React 18 |
| Language | TypeScript |
| Styling | Tailwind CSS, `tailwind-merge`, `class-variance-authority` |
| UI primitives | Radix UI (Label, Slot) in shadcn-style components |
| Icons | Lucide |
| Tooling | Create React App (`react-scripts`) |
| Hosting | Vercel |

## Project structure

```
public/
  Data.json                    # Destination dataset (name, country, climate, currency, coordinates)
src/
  api/fake-api.ts              # Fetches and filters destinations, simulates errors
  components/
    Combobox/                  # Search input, debounce, keyboard handling
    DestinationList/           # Suggestions dropdown
    DestinationDetails/        # Selected destination panel
    DestinationInfo/           # Details and the nearest-destinations list
    ui/                        # Input, Label, and other primitives
  utils/
    findNearestDestinations.ts # Haversine distance and top-5 sort
    cn.ts                      # Tailwind class merge helper
  types/                       # Destination and component prop types
  App.tsx
```

## Getting started

Requirements: Node.js 18 or newer.

```bash
npm install
npm start        # http://localhost:3000
```

| Script | What it does |
| --- | --- |
| `npm start` | Starts the dev server |
| `npm run build` | Builds for production into `build/` |
| `npm test` | Runs tests in watch mode |

## Roadmap

- [ ] Replace the local JSON file with a real places API
- [ ] Show destinations and their nearest neighbours on a map
- [ ] Unit tests for the Haversine helper and keyboard navigation
- [ ] Migrate from Create React App to Vite
