# Active Context: Next.js Starter Template

## Current State

**Template Status**: ✅ Ready for development

The template is a clean Next.js 16 starter with TypeScript and Tailwind CSS 4. It's ready for AI-assisted expansion to build any type of application.

## Recently Completed

- [x] Base Next.js 16 setup with App Router
- [x] TypeScript configuration with strict mode
- [x] Tailwind CSS 4 integration
- [x] ESLint configuration
- [x] Memory bank documentation
- [x] Recipe system for common features

## Current Structure

| File/Directory | Purpose | Status |
|----------------|---------|--------|
| `src/app/page.tsx` | Home page | ✅ Ready |
| `src/app/layout.tsx` | Root layout | ✅ Ready |
| `src/app/globals.css` | Global styles | ✅ Ready |
| `.kilocode/` | AI context & recipes | ✅ Ready |

## Current Focus

The template is ready. Next steps depend on user requirements:

1. What type of application to build
2. What features are needed
3. Design/branding preferences

## Quick Start Guide

### To add a new page:

Create a file at `src/app/[route]/page.tsx`:
```tsx
export default function NewPage() {
  return <div>New page content</div>;
}
```

### To add components:

Create `src/components/` directory and add components:
```tsx
// src/components/ui/Button.tsx
export function Button({ children }: { children: React.ReactNode }) {
  return <button className="px-4 py-2 bg-blue-600 text-white rounded">{children}</button>;
}
```

### To add a database:

Follow `.kilocode/recipes/add-database.md`

### To add API routes:

Create `src/app/api/[route]/route.ts`:
```tsx
import { NextResponse } from "next/server";

export async function GET() {
  return NextResponse.json({ message: "Hello" });
}
```

## Available Recipes

| Recipe | File | Use Case |
|--------|------|----------|
| Add Database | `.kilocode/recipes/add-database.md` | Data persistence with Drizzle + SQLite |

## Pending Improvements

- [ ] Add more recipes (auth, email, etc.)
- [ ] Add example components
- [ ] Add testing setup recipe

## Session History

| Date | Changes |
|------|---------|
| Initial | Template created with base setup |
| 2026-02-28 | Added gravitational simulation (`public/sim.html`) with black hole feature: radius sliders per body, Schwarzschild radius formula, black hole visual (accretion disk, photon sphere, event horizon, Hawking sparkles), panel style changes when BH active |
| 2026-02-28 | Added BH absorption: when BH collides with planet, absorbs it (momentum conservation, radius/mass growth, energy burst + relativistic jets). After absorption, solo BH mode: BH grows alone, drifts to screen center, accelerating growth until it fills the screen, then black flash + auto-reset. |
| 2026-02-28 | Fixed slider label alignment (flex row lbl-name/lbl-val for all panels including yellow). Added "+ AGGIUNGI PIANETI" button with modal to add N planets (color, mass, radius, vx, vy). Full N-body gravitational physics. Dynamic side panels per extra planet with remove button. Extra bodies absorbed by BH are removed from simulation. |
| 2026-02-28 | Corrected sim.html: restored original visual style (drawNormalBody as simple circle, justify-content: space-evenly on controls panel) from de5a4d3 base, while keeping all N-body additions. Fixed N-body collision: extra bodies merge instead of exploding. |
