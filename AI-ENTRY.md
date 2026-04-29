# AI-ENTRY.md

> **Token-optimized project map for AI agents**

## Project Type
shadcn/ui v4 reference guide + official source code (89MB)

## Quick Resource Locator

### Documentation (Root Level)
- `START-HERE.md` - Navigation guide
- `GUIDE.md` - Complete best practices (17KB, 700 lines)
- `CODE-EXAMPLES.md` - Copy-paste patterns (17KB, 780 lines)
- `QUICK-REFERENCE.md` - Cheat sheet (9KB, 366 lines)
- `COMPONENT-INDEX.md` - Component catalog (14KB, 360 lines)
- `PROJECT-STRUCTURE.md` - Directory tree

### Source Code (shadcn-ui-v4/apps/v4/)
```
registry/new-york-v4/
├── ui/              56 base components (button, card, input, form, field, etc.)
├── charts/          70 chart variants (area, bar, line, pie, radar, radial)
├── examples/        230+ usage examples (all component variants)
├── blocks/          25 blocks, 102 files (dashboard, login, signup, sidebar)
├── hooks/           Custom hooks (use-mobile, etc.)
└── lib/             utils.ts (cn() function)

app/
├── (app)/examples/  Full page examples (dashboard, tasks, playground)
└── components/      Custom components (site-header, cards, etc.)

lib/                 Utilities (registry, themes, colors, etc.)
```

## Component Quick Reference

### Base (56) - `registry/new-york-v4/ui/`
**Forms**: button, input, textarea, checkbox, radio-group, select, switch, slider, label, form, field  
**Layout**: card, separator, sidebar, resizable, scroll-area  
**Navigation**: navigation-menu, breadcrumb, pagination, tabs, menubar  
**Overlays**: dialog, sheet, drawer, popover, tooltip, hover-card, alert-dialog, context-menu  
**Feedback**: alert, badge, progress, skeleton, sonner, spinner  
**Data**: table, avatar, aspect-ratio, kbd  
**Advanced**: command, combobox, calendar, carousel, input-otp  
**Composition**: button-group, input-group, field, item, empty

### Charts (70) - `registry/new-york-v4/charts/`
Area (10), Bar (10), Line (10), Pie (11), Radar (14), Radial (6), Tooltip (9)

### Blocks (25) - `registry/new-york-v4/blocks/`
dashboard-01, login-01 to 05, signup-01 to 05, sidebar-01 to 16

## Core Patterns

### Composition (NOT props)
```tsx
<Card>
  <CardHeader>
    <CardTitle>Title</CardTitle>
    <CardDescription>Desc</CardDescription>
  </CardHeader>
  <CardContent>Content</CardContent>
</Card>
```

### Variants (CVA)
```tsx
<Button variant="outline" size="lg">Click</Button>
<Badge variant="secondary">New</Badge>
```

### Class Merging
```tsx
import { cn } from "@/lib/utils"
<div className={cn("base", condition && "extra", className)} />
```

### Data-Driven
```tsx
{items.map(item => <Card key={item.id}>...</Card>)}
```

### Responsive
```tsx
<div className="@container grid @xl:grid-cols-2">
```

## Import Patterns

```tsx
// Base component
import { Button } from "@/registry/new-york-v4/ui/button"

// Composition
import { Card, CardHeader, CardTitle, CardContent } from "@/registry/new-york-v4/ui/card"

// Multiple components
import { Input } from "@/registry/new-york-v4/ui/input"
import { Label } from "@/registry/new-york-v4/ui/label"
import { Field, FieldLabel, FieldControl } from "@/registry/new-york-v4/ui/field"

// Utility
import { cn } from "@/lib/utils"
```

## Finding Resources

### Need component details?
→ `COMPONENT-INDEX.md` (all 56 base + 70 charts + file paths)

### Need code example?
→ `CODE-EXAMPLES.md` (stats cards, forms, navigation, layouts)

### Need pattern explanation?
→ `GUIDE.md` (composition, variants, CVA, layout patterns)

### Need quick lookup?
→ `QUICK-REFERENCE.md` (imports, variants, class patterns)

### Need source code?
→ `shadcn-ui-v4/apps/v4/registry/new-york-v4/[ui|examples|blocks]/`

### Need full page example?
→ `shadcn-ui-v4/apps/v4/app/(app)/examples/[dashboard|tasks|playground]/`

## Common Tasks

**Build form**: `CODE-EXAMPLES.md` → "Form Patterns" + `registry/new-york-v4/ui/field.tsx`  
**Build dashboard**: `registry/new-york-v4/blocks/dashboard-01/` + `CODE-EXAMPLES.md` → "Stats Cards"  
**Build navigation**: `CODE-EXAMPLES.md` → "Navigation" + `registry/new-york-v4/blocks/sidebar-*/`  
**Add charts**: `registry/new-york-v4/charts/chart-[type]-*.tsx`  
**Responsive layout**: `GUIDE.md` → "Layout Patterns" + container queries

## Anti-Patterns (Avoid)

❌ Props instead of composition: `<Card title="..." />`  
❌ Custom styles instead of variants: `<Button className="bg-red-500" />`  
❌ Hardcoding instead of mapping: `<Card>...</Card><Card>...</Card>`  
❌ Direct className without cn(): `<div className="base" />`  
❌ Basic HTML: `<button>`, `<input>` (use shadcn components)

## Tech Stack
- React 19
- Tailwind CSS v4
- TypeScript
- Radix UI primitives
- CVA (class-variance-authority)
- Recharts (for charts)

## License
MIT
