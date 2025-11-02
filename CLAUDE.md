# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Vue 3 + TypeScript + Vite application implementing a calculator and visualization tool for the **Laws of Form** (by George Spencer Brown). The project interprets and visualizes formal mathematical logic using distinctions, spaces, and transformations.

## Development Commands

The main application is located in the `lof/` directory. All commands should be run from within that directory:

```bash
cd lof
npm run dev      # Start development server (http://localhost:5173)
npm run build    # Build for production (runs vue-tsc -b && vite build)
npm run preview  # Preview production build
```

## Architecture

### Core Concepts

The application is built around the Laws of Form mathematical system with these fundamental concepts:

- **Distinction**: The basic unit representing a form with perfect continence. Has a `space` property (which can be another distinction, array of distinctions, or empty) and optional `name` and `selected` properties
- **Space**: Can be a Distinction, array of Distinctions, or empty array
- **Step**: Represents a calculation operation, containing an expression, an operation function, and the result

### Core Logic (`src/utils/lof.ts`)

All Laws of Form operations are implemented in `src/utils/lof.ts`:

**Fundamental Axioms:**
- `calling(m, n)`: Law of calling - returns m if m equals n, else empty
- `crossing(m, n)`: Law of crossing - returns empty if m equals n, else m

**Construction Operations:**
- `mark(name)`: Creates a new distinction
- `cross(form, cross)`: Crosses one form with another

**Transformation Operations:**
- `condensation(expression)`: Form of Condensation - [][] = []
- `confirmation(expression)`: Form of Confirmation - [] = [][]
- `cancelation(expression)`: Form of Cancelation - [[]] = (empty)
- `compensation(expression, form)`: Form of Compensation - (empty) = [[]]
- `depth(expression)`: Calculates the depth/nesting level of a form

### Component Architecture

**App.vue** (`src/App.vue`)
- Root component with two-column layout: state display (left) and calculator (right)
- Uses Pug templating

**Calculator Component** (`src/components/Calculator.vue`)
- Manages an array of Steps
- Provides operation buttons (Mark, Cross, Condensate, Confirm, Cancel, Compensate)
- Clicking an operation sets it on the current (last) step
- Tracks the sequence of transformations

**Step Component** (`src/components/Step.vue`)
- Displays a single calculation step with expression → result
- Handles distinction selection for targeting operations
- Execute button applies the operation to selected distinction
- Next button propagates result to a new step
- Shows the operation name and selected expression for debugging

**Distinction Component** (`src/components/Distinction.vue`)
- Recursively renders the nested form structure
- Visual representation: horizontal border on top and right edges
- Displays distinction name and recursively renders space contents
- Supports selection (highlighted border) for targeting operations
- Selection events bubble up to parent Step

### Key Technical Details

- **Path Alias**: `@` is aliased to `/src` in vite.config.ts
- **Template Language**: Components use Pug (not standard HTML)
- **Vue Style**: Uses Composition API with `<script setup>`
- **TypeScript**: Strictly typed with custom types exported from lof.ts
- **Styling**: Scoped CSS with flexbox layouts

## Working with Forms

When working with the Laws of Form logic:

1. Operations are applied to **selected** distinctions within a step
2. The `selected` property is toggled by clicking on a distinction
3. Each operation has specific requirements for what can be selected
4. Results can be propagated to new steps using the Next button
5. Forms are represented visually using borders (top and right) rather than traditional bracket notation

## Known Architecture Patterns

- **Recursive Components**: Distinction component calls itself to render nested structures
- **Event Propagation**: Selection events flow from Distinction → Step → Calculator
- **Step Chain**: Each step can produce a result that becomes the expression of a new step
- **Operation Pipeline**: Select distinction → Choose operation → Execute → View result → Create next step
