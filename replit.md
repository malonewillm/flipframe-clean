# Workspace

## Overview

pnpm workspace monorepo using TypeScript. Contains FlipFrame, a native mobile animation app built with Expo and React Native.

## Stack

- **Monorepo tool**: pnpm workspaces
- **Node.js version**: 24
- **Package manager**: pnpm
- **TypeScript version**: 5.9
- **API framework**: Express 5
- **Database**: PostgreSQL + Drizzle ORM
- **Validation**: Zod (`zod/v4`), `drizzle-zod`
- **API codegen**: Orval (from OpenAPI spec)
- **Build**: esbuild (CJS bundle)

## Structure

```text
artifacts-monorepo/
├── artifacts/              # Deployable applications
│   ├── api-server/         # Express API server
│   └── flipframe/          # FlipFrame Expo mobile app
├── lib/                    # Shared libraries
│   ├── api-spec/           # OpenAPI spec + Orval codegen config
│   ├── api-client-react/   # Generated React Query hooks
│   ├── api-zod/            # Generated Zod schemas from OpenAPI
│   └── db/                 # Drizzle ORM schema + DB connection
├── scripts/                # Utility scripts (single workspace package)
├── pnpm-workspace.yaml     # pnpm workspace
├── tsconfig.base.json      # Shared TS options
├── tsconfig.json           # Root TS project references
└── package.json            # Root package with hoisted devDeps
```

## FlipFrame App (`artifacts/flipframe`)

A frame-by-frame animation app (digital flipbook) built with Expo + React Native.

### Features
- Home screen with recent projects list
- New Project screen (name, canvas size, background, FPS)
- Editor screen with Skia-powered drawing canvas
  - Brush and eraser tools with adjustable sizes
  - Color palette picker
  - Onion skin overlay (previous frame ghost at adjustable opacity)
  - Undo/redo
  - Frame management: add, duplicate, delete, clear
  - Thumbnail strip at the bottom
  - Frame navigation
- Preview screen with play/pause, loop, FPS slider, and scrub strip

### Key Files
- `app/_layout.tsx` — Root layout with providers (ProjectProvider, QueryClient, etc.)
- `app/index.tsx` — Home screen
- `app/new-project.tsx` — New project creation
- `app/editor/[id].tsx` — Main drawing editor
- `app/preview/[id].tsx` — Animation preview player
- `context/ProjectContext.tsx` — Project CRUD with AsyncStorage persistence
- `context/EditorContext.tsx` — Editor state (frames, undo/redo, tools)
- `components/DrawingCanvas.tsx` — Skia-powered drawing canvas
- `components/FrameThumbnail.tsx` — Frame strip thumbnails (also Skia)
- `components/ColorPicker.tsx` — Color palette
- `components/ProjectCard.tsx` — Project list card
- `types/index.ts` — Project, Frame, DrawPath interfaces
- `constants/colors.ts` — Dark theme: charcoal/navy/orange accent

### Data Storage
- All project data stored locally with AsyncStorage
- No backend required — fully offline
- TODO: GIF/video export (marked with TODO comments in preview screen)

### Drawing
- Uses `@shopify/react-native-skia` for high-performance canvas rendering
- Gesture-based drawing via `react-native-gesture-handler`
- Smooth quadratic bezier stroke rendering
- Eraser uses blend mode clear on canvas background color
