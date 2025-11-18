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
1. **Claude API Integration**: Translate text from any language to Toki Pona using Claude AI
   - API key management with localStorage persistence
   - Secure key input with show/hide toggle
   - Real-time streaming translation
2. **Translation Interface**: Input field for text in any language with translate button
3. **Sitelen Pona Display**: Real-time display of Toki Pona text using sitelen pona font
4. **Error Handling**: User-friendly error messages for API and validation issues
5. Responsive, clean UI with blue accent colors (#646cff)

## Development Notes

- The sitelen pona font must be available for proper glyph rendering
- API key is stored in browser localStorage for persistence across sessions
- Uses Anthropic SDK with `dangerouslyAllowBrowser: true` for client-side API calls
- Streaming API responses provide real-time translation output
- The app uses Svelte 5's reactive state management (`let` bindings)
- Translation model: `claude-sonnet-4-5-20250929` (Claude Sonnet 4.5 - latest)

### Security Considerations
- API keys are stored in localStorage (client-side only)
- Keys are never sent to any server except Anthropic's API
- Users should be cautious when using API keys on shared computers
- For production, consider implementing a backend proxy to avoid exposing API keys

## Future Enhancements

Potential features to add:
- Support for compound glyphs (cartouches)
- Export functionality (PNG, SVG)
- Dictionary/word lookup
- Sentence structure validation
- Translation history
- Backend API proxy for better security
- Multiple translation model options
