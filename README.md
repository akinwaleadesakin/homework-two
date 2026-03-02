# Claire's Cakes

A responsive website for Claire's Cakes bakery business.

## Project Structure

- `index.html` - Main HTML file
- `css/` - Compiled CSS styles
- `scss/` - SCSS source files for styling
  - `styles.scss` - Main styles file
  - `variables.scss` - SCSS variables (colors, fonts, etc.)
  - `nav.scss` - Navigation styling
  - `hero.scss` - Hero section styling
  - `structure.scss` - General layout and structure

## Setup

1. Install dependencies:
   ```bash
   npm install
   ```

2. Compile SCSS to CSS:
   ```bash
   npm run compile:sass
   ```

3. Start the development server:
   ```bash
   npm run serve
   ```

## Features

- Responsive navigation menu
- Hero section with overlay and branding
- SCSS-based styling for maintainable CSS

## Development

The project uses Sass for CSS preprocessing. Run `npm run compile:sass` in watch mode to automatically compile SCSS changes to CSS during development.
