# Sitelen Pona Converter

## Overview

This is a web-based converter application that translates text written in Toki Pona (a constructed language) into its visual representation using the sitelen pona writing system.

## Purpose

The application provides a simple, interactive interface for converting Toki Pona text into sitelen pona glyphs - the logographic writing system used for the constructed language Toki Pona.

## Technology Stack

- **Framework:** Svelte 5.43.5 with TypeScript
- **Build Tool:** Vite 7.2.2
- **Type Checking:** TypeScript 5.9.3
- **Development:** Hot Module Replacement (HMR) for fast development iteration

## Key Features

1. **Text Input Interface**
   - Users can type Toki Pona language in a text input field
   - Placeholder text: "toki"

2. **Real-time Conversion**
   - As the user types, the application displays the converted text in sitelen pona
   - Live preview of the logographic writing system

3. **Interactive UI**
   - Input section with a labeled text field
   - Output section that appears dynamically when text is entered
   - Clean, centered layout with responsive design (max-width 800px)

4. **Visual Styling**
   - Custom 'sitelen pona' font family for rendering the converted text
   - Large 4rem font size for clear glyph display
   - Blue accent color (#646cff) for borders and interactive elements
   - Focus states with subtle box shadows

## Project Structure

- `/src/main.ts` - Entry point that mounts the Svelte app
- `/src/App.svelte` - Main component containing the converter interface
- `/src/lib/Counter.svelte` - Utility component
- `/src/app.css` - Global styles
- TypeScript configuration files for strict type checking
- Svelte configuration for Vite integration

## Current State

The project is in early development (version 0.0.0). The core UI is implemented, with the foundation for converting Toki Pona text to sitelen pona glyphs.
