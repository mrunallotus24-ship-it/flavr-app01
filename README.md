# Flavr 🍳

A mobile-first food recipe discovery app built with React, Vite, and React Router.

## Features

- 📱 **Mobile-First Design** - Optimized for phones with 430px max-width
- 🍽️ **12 Mock Recipes** - Full recipe details with ingredients, steps, nutrition
- 🎨 **Beautiful UI** - Warm cream/brown palette with food-inspired colors
- 🔍 **Recipe Discovery** - Browse, search, and filter recipes by cuisine, time, difficulty
- 📋 **Onboarding** - 10-step personalization flow (dietary prefs, allergies, cuisines, spice level, goals, etc.)
- 👤 **Personal & Group Modes** - Cook for 1 or scale recipes for any group size
- 💾 **Saved Recipes** - Bookmark and manage favorites
- 🎯 **13 Fully Connected Screens**

## Screens

1. **Login & Signup** - Authentication flow
2. **Onboarding** - 10-step preference collection
3. **Home** - Featured banners, trending, personalized picks
4. **Discover** - Search and filter recipes
5. **Filters** - Advanced filtering (cuisine, difficulty, time, calories, rating, servings)
6. **Results** - Filtered recipe list with sorting
7. **Recipe Detail** - Full recipe with ingredients, steps, nutrition, reviews
8. **Cook Hub** - Choose personal or group mode
9. **Personal Mode** - Step-by-step cooking with timer
10. **Group Mode** - Scale ingredients for any group size
11. **Saved** - Bookmarked recipes
12. **Profile** - User preferences and settings

## Tech Stack

- **React 18** - UI library
- **Vite 5** - Build tool & dev server
- **React Router 6** - Client-side routing
- **CSS Variables** - Design tokens for theming
- **Mock Data** - 12 recipes with real Unsplash images

## Design

- **Colors**: Cream (#FAF7F2), Brown (#5C3D2E), Terracotta (#C4622D), Sage (#6B7F5E), Gold (#D4A853)
- **Typography**: Playfair Display (headings), Inter (body)
- **Components**: Rounded cards, smooth shadows, generous whitespace
- **Accessibility**: Semantic HTML, ARIA labels, keyboard navigation

## Local Development

```bash
npm install
npm run dev
```

Then open http://localhost:5173

## Build

```bash
npm run build
```

Creates optimized production build in `dist/` folder.

## Deployment

Deployed on Vercel. See live link in deployment section.

## Mock Data

- 12 recipes with full details
- 8 cuisines
- 4 categories
- Dietary options (vegetarian, vegan, pescatarian, gluten-free, dairy-free, keto, paleo)
- Allergies (nuts, peanuts, shellfish, fish, dairy, eggs, soy, wheat)
- Activity levels, cooking goals, skill levels, cooking times, equipment options

## Future Enhancements

- Backend API integration
- Real user authentication
- Database for saving recipes & preferences
- AI-powered recommendations
- Shopping list integration (Blinkit, Zepto, Instamart)
- Social features (share, reviews, ratings)

---

Built with ❤️ by [Your Name]
