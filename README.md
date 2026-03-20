# Saveur — Smart Recipe Generator & Meal Planner

A mobile-first PWA that uses the Claude AI API to generate recipes, plan meals, and track nutrition.

## Features
- **AI Recipe Generator** — describe ingredients and Claude crafts a full recipe
- **Ingredient Scanner** — camera scan + manual entry
- **Meal Planner** — weekly drag-and-assign meal plan with AI auto-fill
- **Shopping List** — auto-generated from meal plan, grouped by category
- **Nutrition Tracker** — macro tracking with USDA food database search

## Stack
- Vanilla HTML / CSS / JavaScript — no frameworks
- Claude API (`claude-opus-4-6`) for recipe generation
- USDA FoodData Central API for nutrition lookup
- Capacitor-ready for Android packaging

## Setup
1. Open `index.html` in a browser or deploy to GitHub Pages
2. Tap ⚙️ and enter your Claude API key (get one at console.anthropic.com)
3. Start generating recipes!

## Android (Capacitor)
```bash
npm install -g @capacitor/cli
npx cap init Saveur com.saveur.app
npx cap add android
npx cap open android
```

## Live Demo
https://skippy935.github.io/saveur
