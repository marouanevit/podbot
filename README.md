# Onarchy POD Studio AI

A complete Print-on-Demand design studio application with AI generation, metadata management, and export tools.

## Features

### Module 1: AI Design Generator
- Prompt input with negative prompts
- 13 design styles (Streetwear, Vintage, Y2K, Graffiti, Tattoo, Anime, Minimalist, Luxury, Gothic, Cyberpunk, Psychedelic, Vector, POD Bestseller)
- Multiple AI models (Flux Schnell, Flux Dev, SDXL, SD 3.5)
- Aspect ratio and resolution selectors
- Batch generation support
- ComfyUI integration

### Module 2: POD Research
- Keyword and niche research
- Competition and trend scoring
- Search volume estimation
- Related and long-tail keywords
- Popular niches discovery

### Module 3: Design Library
- Drag and drop upload
- Grid and list view modes
- Search and filter
- Folder organization
- Favorites system

### Module 4: AI Metadata Generator
- Multi-platform metadata (Etsy, Redbubble, Amazon)
- SEO-optimized titles and descriptions
- Tag generation
- Copy to clipboard

### Module 5: Bulk Processing
- Process multiple designs at once
- Generate metadata, titles, descriptions, tags
- Export data in bulk

### Module 6: Export System
- CSV, XLSX, JSON export formats
- Design filename, title, description, tags, keywords, category, niche, audience

### Module 7: Prompt Engine
- Topic, style, audience inputs
- Optimized prompts for Flux, SDXL, Midjourney
- 10 categories (Streetwear, Motivation, Fitness, Anime, Cats, Dogs, Gaming, Business, Luxury, Minimalist)

### Module 8: Onarchy Brand Mode
- Logo concepts
- Brand slogans
- Collection ideas
- Instagram post concepts

## Tech Stack

- **Frontend**: React, TypeScript, TailwindCSS
- **Desktop**: Electron
- **Database**: SQLite (better-sqlite3)
- **State Management**: Zustand
- **Icons**: Lucide React
- **Animations**: Framer Motion

## Quick Start

### Option 1: Open directly in browser
Simply open `index.html` in any modern web browser. No server required.

### Option 2: Run with Electron (full desktop app)
```bash
# Install dependencies
npm install

# Run in development mode
npm run dev

# Build for production
npm run build:win
```

### Option 3: Run with Vite (web development)
```bash
npm install
npm run dev
```

## Project Structure

```
onarchy-pod-studio/
├── index.html          # Single-file application (works without build)
├── package.json        # Dependencies and scripts
├── vite.config.ts      # Vite configuration
├── tsconfig.json       # TypeScript configuration
├── tailwind.config.js  # TailwindCSS configuration
├── postcss.config.js   # PostCSS configuration
├── electron/
│   └── main.js         # Electron main process
├── app/                # React source files (for Vite build)
│   ├── main.tsx
│   ├── App.tsx
│   ├── index.css
│   ├── stores/
│   │   └── appStore.ts
│   ├── components/
│   │   ├── Sidebar.tsx
│   │   ├── TitleBar.tsx
│   │   └── Notifications.tsx
│   └── pages/
│       ├── Dashboard.tsx
│       ├── AIGenerator.tsx
│       ├── DesignLibrary.tsx
│       ├── MetadataPage.tsx
│       ├── Research.tsx
│       ├── BulkProcessing.tsx
│       ├── ExportPage.tsx
│       ├── PromptEngine.tsx
│       ├── BrandMode.tsx
│       └── Settings.tsx
└── src/
    └── database/
        └── schema.ts   # SQLite database schema
```

## AI Integration

The application connects to:
- **ComfyUI** (port 8188) for AI image generation
- **Ollama** for local LLM integration
- **Local Stable Diffusion** installations

When no AI backend is available, the app runs in demo mode with placeholder images.

## License

MIT