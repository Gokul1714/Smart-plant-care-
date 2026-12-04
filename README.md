# Smart Plant Care & Watering Assistant

A beginner-friendly indoor plant care dashboard built with **React**, **Vite**, **JavaScript**, and **CSS**.

## Object-Oriented Plant Model

`src/models/Plant.js` defines the base `Plant` class with two overridable methods:

- `getWateringFrequency()`
- `getSunlightAlert()`

Three subclasses — `Succulent`, `Fern`, and `FloweringPlant` — override both methods to provide plant-specific soil-check reminders and sunlight placement advice. When loading saved plants from `localStorage`, `rehydratePlant()` reconstructs the proper subclass instance so overridden methods continue to work across page refreshes.

## Run Locally

```bash
npm install
npm run dev
```

Open the local URL printed by Vite (typically `http://localhost:5173`).

## Build for Production

```bash
npm run build
npm run preview
```
