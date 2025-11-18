# Sitelen Pona Converter - Claude Code Configuration

## Project Overview

This is a web-based converter application that translates Toki Pona text into sitelen pona glyphs (the logographic writing system for the constructed language Toki Pona).

### Tech Stack
- **Framework:** Svelte 5.43.5 with TypeScript
- **Build Tool:** Vite 7.2.2
- **Type Checking:** TypeScript 5.9.3

### Key Concepts

**Toki Pona**: A philosophical constructed language with only ~120 words, designed for simplicity and expressing complex ideas through simple concepts.

**Sitelen Pona**: The logographic writing system for Toki Pona where each word is represented by a unique glyph/symbol.

## Project Structure

```
/src
  /lib          - Reusable Svelte components
  App.svelte    - Main converter interface component
  main.ts       - Application entry point
  app.css       - Global styles
/public         - Static assets (fonts, etc.)
```

## Development Workflow

### Available Commands
- `npm run dev` - Start development server with HMR
- `npm run build` - Build for production
- `npm run preview` - Preview production build
- `npm run check` - Run TypeScript and Svelte type checking

### Custom Slash Commands
Use these slash commands for quick access to common tasks:
- `/dev` - Start the development server
- `/build` - Build the project for production
- `/check` - Run type checking
- `/preview` - Preview the production build

## Current Implementation

The app currently provides:
1. Text input field for Toki Pona text
2. Real-time display using sitelen pona font
3. Responsive, clean UI with blue accent colors (#646cff)

## Development Notes

- The sitelen pona font must be available for proper glyph rendering
- Input text is directly rendered using the 'sitelen pona' font-family
- The app uses Svelte 5's reactive state management (`let` bindings)
- Future enhancements could include:
  - Actual text-to-glyph conversion logic
  - Support for compound glyphs (cartouches)
  - Export functionality (PNG, SVG)
  - Dictionary/word lookup
  - Sentence structure validation
