# Project Structure Overview

## 📁 Complete Directory Tree

```
better-shadcn/
│
├── 📄 START-HERE.md              (8.7KB)  ← Start here for navigation
├── 📄 README.md                  (10KB)   ← Project overview
├── 📄 GUIDE.md                   (17KB)   ← Complete best practices guide
├── 📄 CODE-EXAMPLES.md           (17KB)   ← Copy-paste code examples
├── 📄 QUICK-REFERENCE.md         (9.1KB)  ← One-page cheat sheet
├── 📄 COMPONENT-INDEX.md         (14KB)   ← Component catalog
├── 📄 PROJECT-STRUCTURE.md       (This file)
│
└── 📂 shadcn-ui-v4/              (Official source code - 110MB)
    └── apps/
        └── v4/
            ├── 📂 registry/
            │   └── new-york-v4/
            │       ├── 📂 ui/              (56 base components)
            │       │   ├── button.tsx
            │       │   ├── card.tsx
            │       │   ├── input.tsx
            │       │   ├── form.tsx
            │       │   ├── field.tsx
            │       │   ├── sidebar.tsx
            │       │   ├── button-group.tsx
            │       │   ├── input-group.tsx
            │       │   └── ... (48 more)
            │       │
            │       ├── 📂 charts/          (70 chart components)
            │       │   ├── chart-area-*.tsx (10 variants)
            │       │   ├── chart-bar-*.tsx  (10 variants)
            │       │   ├── chart-line-*.tsx (10 variants)
            │       │   ├── chart-pie-*.tsx  (11 variants)
            │       │   ├── chart-radar-*.tsx (14 variants)
            │       │   ├── chart-radial-*.tsx (6 variants)
            │       │   └── chart-tooltip-*.tsx (9 variants)
            │       │
            │       ├── 📂 examples/        (230+ usage examples)
            │       │   ├── button-*.tsx (15 examples)
            │       │   ├── form-*.tsx (30+ examples)
            │       │   ├── card-*.tsx (5 examples)
            │       │   ├── input-*.tsx (20+ examples)
            │       │   ├── field-*.tsx (10+ examples)
            │       │   └── ... (150+ more)
            │       │
            │       └── 📂 blocks/          (25 blocks, 102 files)
            │           ├── 📂 dashboard-01/
            │           │   ├── page.tsx
            │           │   ├── data.json
            │           │   └── components/
            │           │       ├── app-sidebar.tsx
            │           │       ├── chart-area-interactive.tsx
            │           │       ├── data-table.tsx
            │           │       ├── section-cards.tsx
            │           │       └── site-header.tsx
            │           │
            │           ├── 📂 login-01/ to login-05/
            │           │   ├── page.tsx
            │           │   └── components/
            │           │       └── login-form.tsx
            │           │
            │           ├── 📂 signup-01/ to signup-05/
            │           │   ├── page.tsx
            │           │   └── components/
            │           │       └── signup-form.tsx
            │           │
            │           └── 📂 sidebar-01/ to sidebar-16/
            │               ├── page.tsx
            │               └── components/
            │                   ├── app-sidebar.tsx
            │                   └── ... (various nav components)
            │
            ├── 📂 app/                     (Full page examples)
            │   ├── (app)/
            │   │   ├── examples/
            │   │   │   ├── dashboard/
            │   │   │   ├── authentication/
            │   │   │   ├── playground/
            │   │   │   └── tasks/
            │   │   ├── docs/
            │   │   ├── blocks/
            │   │   └── charts/
            │   └── layout.tsx
            │
            ├── 📂 components/              (Custom components)
            │   ├── cards/
            │   │   ├── stats.tsx
            │   │   ├── payments.tsx
            │   │   ├── activity-goal.tsx
            │   │   └── ... (more card variants)
            │   ├── site-header.tsx
            │   ├── block-viewer.tsx
            │   └── ... (more custom components)
            │
            ├── 📂 lib/                     (Utilities)
            │   ├── utils.ts               (cn() function)
            │   └── ... (other utilities)
            │
            ├── 📂 hooks/                   (Custom hooks)
            ├── 📂 styles/                  (Global styles)
            ├── 📂 public/                  (Static assets)
            └── 📄 package.json
```

## 📊 Component Distribution

### Base UI Components (56)
```
registry/new-york-v4/ui/
├── Form Controls (8)
│   ├── button.tsx
│   ├── input.tsx
│   ├── textarea.tsx
│   ├── checkbox.tsx
│   ├── radio-group.tsx
│   ├── select.tsx
│   ├── switch.tsx
│   └── slider.tsx
│
├── Layout (5)
│   ├── card.tsx
│   ├── separator.tsx
│   ├── sidebar.tsx
│   ├── resizable.tsx
│   └── scroll-area.tsx
│
├── Navigation (5)
│   ├── navigation-menu.tsx
│   ├── breadcrumb.tsx
│   ├── pagination.tsx
│   ├── tabs.tsx
│   └── menubar.tsx
│
├── Overlays (9)
│   ├── dialog.tsx
│   ├── sheet.tsx
│   ├── drawer.tsx
│   ├── popover.tsx
│   ├── tooltip.tsx
│   ├── hover-card.tsx
│   ├── dropdown-menu.tsx
│   ├── context-menu.tsx
│   └── alert-dialog.tsx
│
├── Feedback (7)
│   ├── alert.tsx
│   ├── badge.tsx
│   ├── progress.tsx
│   ├── skeleton.tsx
│   ├── sonner.tsx
│   ├── spinner.tsx
│   └── empty.tsx
│
├── Data Display (5)
│   ├── table.tsx
│   ├── avatar.tsx
│   ├── aspect-ratio.tsx
│   ├── kbd.tsx
│   └── item.tsx
│
├── Advanced (9)
│   ├── command.tsx
│   ├── combobox.tsx
│   ├── calendar.tsx
│   ├── carousel.tsx
│   ├── input-otp.tsx
│   ├── collapsible.tsx
│   ├── accordion.tsx
│   ├── toggle.tsx
│   └── toggle-group.tsx
│
└── Composition (8)
    ├── button-group.tsx
    ├── input-group.tsx
    ├── field.tsx
    ├── form.tsx
    ├── label.tsx
    ├── native-select.tsx
    ├── direction.tsx
    └── chart.tsx
```

### Chart Components (70)
```
registry/new-york-v4/charts/
├── Area Charts (10)
├── Bar Charts (10)
├── Line Charts (10)
├── Pie Charts (11)
├── Radar Charts (14)
├── Radial Charts (6)
└── Tooltip Patterns (9)
```

### Example Components (230+)
```
registry/new-york-v4/examples/
├── Button Examples (15)
├── Form Examples (30+)
├── Card Examples (5)
├── Input Examples (20+)
├── Field Examples (10+)
├── Chart Examples (20+)
├── Dialog Examples (10+)
├── Navigation Examples (15+)
├── Table Examples (10+)
└── ... (100+ more)
```

### Block Components (25 blocks, 102 files)
```
registry/new-york-v4/blocks/
├── dashboard-01/ (6 files)
├── login-01/ to login-05/ (10 files)
├── signup-01/ to signup-05/ (10 files)
└── sidebar-01/ to sidebar-16/ (76 files)
```

## 🗺️ Navigation Map

### For Learning
```
START-HERE.md
    ↓
README.md (Overview)
    ↓
GUIDE.md (Deep dive)
    ↓
CODE-EXAMPLES.md (Practice)
```

### For Building
```
COMPONENT-INDEX.md (Find component)
    ↓
CODE-EXAMPLES.md (Copy pattern)
    ↓
QUICK-REFERENCE.md (Syntax lookup)
    ↓
shadcn-ui-v4/registry/ (Official source)
```

### For Reference
```
QUICK-REFERENCE.md (Quick lookup)
    ↕
COMPONENT-INDEX.md (Component catalog)
    ↕
CODE-EXAMPLES.md (Code snippets)
```

## 📈 Size Breakdown

| Category | Files | Size | Purpose |
|----------|-------|------|---------|
| **Documentation** | 7 | ~76KB | Guides and references |
| **Base Components** | 56 | ~200KB | Core UI building blocks |
| **Chart Components** | 70 | ~300KB | Pre-built chart patterns |
| **Example Components** | 230+ | ~800KB | Usage demonstrations |
| **Block Components** | 102 | ~400KB | Complete page sections |
| **Source Code** | ~500 | ~110MB | Full shadcn/ui v4 repo |

## 🎯 Key Files Reference

### Documentation Files
- **START-HERE.md** - Navigation guide (start here!)
- **README.md** - Project overview and structure
- **GUIDE.md** - Complete best practices guide
- **CODE-EXAMPLES.md** - Copy-paste code examples
- **QUICK-REFERENCE.md** - One-page cheat sheet
- **COMPONENT-INDEX.md** - Component catalog with paths
- **PROJECT-STRUCTURE.md** - This file

### Essential Source Files
- **registry/new-york-v4/ui/button.tsx** - Button component with variants
- **registry/new-york-v4/ui/card.tsx** - Card composition pattern
- **registry/new-york-v4/ui/field.tsx** - Form field layout system
- **registry/new-york-v4/ui/sidebar.tsx** - Sidebar system
- **lib/utils.ts** - cn() utility function
- **registry/new-york-v4/blocks/dashboard-01/page.tsx** - Complete dashboard example

## 🔍 Finding What You Need

### I need to...

**Learn the basics**
→ `START-HERE.md` → `GUIDE.md`

**Copy a pattern**
→ `CODE-EXAMPLES.md` or `registry/new-york-v4/examples/`

**Find a component**
→ `COMPONENT-INDEX.md` or `registry/new-york-v4/ui/`

**Quick syntax lookup**
→ `QUICK-REFERENCE.md`

**See complete examples**
→ `registry/new-york-v4/blocks/`

**Understand the project**
→ `README.md` or `PROJECT-STRUCTURE.md` (this file)

## 📦 Import Path Patterns

### Base Components
```tsx
import { Button } from "@/registry/new-york-v4/ui/button"
import { Card, CardHeader, CardTitle } from "@/registry/new-york-v4/ui/card"
```

### Utilities
```tsx
import { cn } from "@/lib/utils"
```

### Hooks
```tsx
import { useMobile } from "@/registry/new-york-v4/hooks/use-mobile"
```

### Custom Components
```tsx
import { SiteHeader } from "@/components/site-header"
```

## 🎨 Component Hierarchy

```
Atomic Level (Base Components)
    ↓
Molecular Level (Composition Components)
    ↓
Organism Level (Block Components)
    ↓
Template Level (Page Layouts)
    ↓
Page Level (Complete Pages)
```

### Example Flow
```
Button (atomic)
    ↓
ButtonGroup (molecular)
    ↓
Toolbar (organism)
    ↓
Dashboard Header (template)
    ↓
Dashboard Page (page)
```

## 🚀 Quick Start Paths

### Path 1: Documentation Only
```
better-shadcn/
├── START-HERE.md
├── README.md
├── GUIDE.md
├── CODE-EXAMPLES.md
├── QUICK-REFERENCE.md
└── COMPONENT-INDEX.md
```

### Path 2: With Source Code
```
better-shadcn/
├── [All documentation files]
└── shadcn-ui-v4/
    └── apps/v4/registry/new-york-v4/
        ├── ui/
        ├── examples/
        └── blocks/
```

## 📝 File Naming Conventions

### Documentation
- `UPPERCASE-WITH-DASHES.md` - Main documentation files
- Clear, descriptive names

### Source Code
- `kebab-case.tsx` - Component files
- `[component]-[variant].tsx` - Example files
- `[block-name]/` - Block directories

## 🎯 Next Steps

1. **Start**: Open `START-HERE.md`
2. **Learn**: Read `GUIDE.md`
3. **Practice**: Copy from `CODE-EXAMPLES.md`
4. **Reference**: Use `QUICK-REFERENCE.md`
5. **Explore**: Browse `shadcn-ui-v4/registry/`

---

**Pro Tip**: Bookmark this file for quick navigation of the entire project structure!
