# shadcn/ui v4 Reference Guide for AI Development

> **Complete reference** for building polished UIs with shadcn/ui v4 using AI assistance

## 📚 Documentation Structure

This repository contains comprehensive guides extracted from the official shadcn/ui v4 source code:

### 1. **GUIDE.md** - Complete Best Practices Guide
The main reference document covering:
- Complete component inventory (56 base + 70 charts + 230+ examples + 102 blocks)
- Core principles (composition, variants, cn() utility)
- Component composition patterns
- Variant system with CVA
- Layout patterns (grid, flex, container queries)
- Common mistakes to avoid
- Complete working examples

**Start here** for comprehensive understanding.

### 2. **CODE-EXAMPLES.md** - Copy-Paste Examples
Ready-to-use code snippets for:
- Stats cards (basic, with badges, responsive grids)
- Form patterns (simple, React Hook Form, radio groups, checkboxes)
- Navigation (button groups, breadcrumbs, tabs)
- Data display (tables, card lists, empty states)
- Modals & overlays (dialogs, alerts, dropdowns, sheets)
- Button patterns (with icons, loading states, split buttons)
- Input patterns (search, with buttons, with selects)
- Layout templates (dashboard, two-column, card grids)

**Use this** when you need quick examples to copy.

### 3. **QUICK-REFERENCE.md** - One-Page Cheat Sheet
Quick lookup for:
- Essential imports
- Button & badge variants
- Common patterns (cards, forms, layouts)
- Class patterns (spacing, sizing, text, responsive)
- CVA pattern template
- Data attributes
- Do's and don'ts checklist
- File path reference
- Debugging tips

**Use this** for quick lookups during development.

## 🎯 Why This Guide Exists

The problem: shadcn/ui official website looks polished, but AI-generated code using shadcn components often looks basic and unpolished.

**The reason**: The official website uses:
- Component variants in different contexts
- Sophisticated composition patterns
- Container queries for responsive design
- Data-driven UI generation
- Layered abstractions (atomic → complex)

AI typically only uses basic components without these patterns.

**The solution**: This guide teaches AI to follow official patterns by:
1. Providing complete component inventory with file paths
2. Extracting composition patterns from source code
3. Documenting variant systems and best practices
4. Showing complete working examples from official blocks

## 🚀 Quick Start

### For AI Assistants

When building UIs with shadcn/ui v4:

1. **Read GUIDE.md first** to understand principles
2. **Reference CODE-EXAMPLES.md** for specific patterns
3. **Use QUICK-REFERENCE.md** for quick lookups
4. **Check official source** in `shadcn-ui-v4/apps/v4/registry/` when unsure

### For Developers

1. Clone this repository
2. Review the guides to understand shadcn/ui patterns
3. Reference the official source code in `shadcn-ui-v4/` directory
4. Copy examples and adapt to your needs

## 📂 Repository Structure

```
better-shadcn/
├── README.md                    # This file
├── GUIDE.md                     # Complete best practices guide
├── CODE-EXAMPLES.md             # Copy-paste code examples
├── QUICK-REFERENCE.md           # One-page cheat sheet
└── shadcn-ui-v4/               # Official shadcn/ui v4 source
    └── apps/v4/
        ├── registry/
        │   └── new-york-v4/
        │       ├── ui/              # 56 base components
        │       ├── charts/          # 70 chart components
        │       ├── examples/        # 230+ usage examples
        │       └── blocks/          # 102 complete page sections
        ├── app/                     # Full page examples
        ├── components/              # Custom components
        └── lib/                     # Utilities (cn, etc.)
```

## 🎨 Key Principles

### 1. Composition Over Configuration
Build complex UIs from small, composable pieces:
```tsx
<Card>
  <CardHeader>
    <CardTitle>Title</CardTitle>
  </CardHeader>
  <CardContent>Content</CardContent>
</Card>
```

### 2. Systematic Variants
Use CVA for consistent styling:
```tsx
<Button variant="outline" size="lg">Click me</Button>
```

### 3. Proper Class Merging
Always use `cn()` utility:
```tsx
<div className={cn("base-class", condition && "conditional", className)} />
```

### 4. Data-Driven UI
Map over data, don't hardcode:
```tsx
{items.map(item => <Card key={item.id}>...</Card>)}
```

### 5. Responsive Design
Use container queries + breakpoints:
```tsx
<div className="@container grid grid-cols-1 @xl:grid-cols-2">
```

## 📖 Component Inventory

### Base UI Components (56)
Located in `registry/new-york-v4/ui/`

**Form Controls**: button, input, textarea, checkbox, radio-group, select, switch, slider

**Layout**: card, separator, sidebar, resizable, scroll-area

**Navigation**: navigation-menu, breadcrumb, pagination, tabs

**Overlays**: dialog, sheet, drawer, popover, tooltip, hover-card

**Feedback**: alert, badge, progress, skeleton, sonner, spinner

**Data Display**: table, avatar, aspect-ratio, kbd

**Advanced**: command, combobox, calendar, carousel, input-otp

**Composition**: button-group, input-group, field, form, item, empty

### Chart Components (70)
Located in `registry/new-york-v4/charts/`

Pre-built Recharts patterns: area, bar, line, pie, radar, radial charts with multiple variants

### Example Components (230+)
Located in `registry/new-york-v4/examples/`

Every base component has 3-10 usage examples showing variants, sizes, and composition

### Block Components (102)
Located in `registry/new-york-v4/blocks/`

Complete page sections:
- **dashboard-01**: Full dashboard with sidebar, charts, data table
- **login-01 to login-05**: 5 login page layouts
- **signup-01 to signup-05**: 5 signup page layouts
- **sidebar-01 to sidebar-16**: 16 sidebar variations

## 🔍 How to Use This Guide

### Scenario 1: Building a Dashboard
1. Check `GUIDE.md` → "Complete Examples" → Dashboard Stats Section
2. Reference `shadcn-ui-v4/apps/v4/registry/new-york-v4/blocks/dashboard-01/`
3. Copy patterns from `CODE-EXAMPLES.md` → "Stats Cards"

### Scenario 2: Creating a Form
1. Check `GUIDE.md` → "Component Composition Patterns" → Field Components
2. Reference `CODE-EXAMPLES.md` → "Form Patterns"
3. Use `QUICK-REFERENCE.md` for field component structure

### Scenario 3: Building Navigation
1. Check `CODE-EXAMPLES.md` → "Navigation"
2. Reference `shadcn-ui-v4/apps/v4/registry/new-york-v4/examples/button-group-demo.tsx`
3. Use `QUICK-REFERENCE.md` for button variants

### Scenario 4: Responsive Layout
1. Check `GUIDE.md` → "Layout Patterns"
2. Use container queries from `QUICK-REFERENCE.md`
3. Reference `CODE-EXAMPLES.md` → "Layout Templates"

## ⚠️ Common Mistakes to Avoid

### ❌ Using Basic Components Only
```tsx
// Wrong
<button>Click me</button>

// Correct
<Button variant="outline" size="lg">
  <Icon />
  Click me
</Button>
```

### ❌ Not Using Composition
```tsx
// Wrong
<div className="card">
  <h3>Title</h3>
  <p>Content</p>
</div>

// Correct
<Card>
  <CardHeader>
    <CardTitle>Title</CardTitle>
  </CardHeader>
  <CardContent>Content</CardContent>
</Card>
```

### ❌ Hardcoding Instead of Mapping
```tsx
// Wrong
<Card>...</Card>
<Card>...</Card>
<Card>...</Card>

// Correct
{items.map(item => <Card key={item.id}>...</Card>)}
```

## 🛠️ Development Workflow

### For AI-Assisted Development

1. **Understand the request** - What UI component/pattern is needed?
2. **Check the guides** - Find relevant patterns in GUIDE.md or CODE-EXAMPLES.md
3. **Reference official source** - Look at actual implementation in `registry/`
4. **Compose, don't configure** - Build from small pieces
5. **Use variants** - Don't create custom styles
6. **Make it responsive** - Use container queries + breakpoints
7. **Verify** - Check against official examples

### For Manual Development

1. Browse `shadcn-ui-v4/apps/v4/registry/new-york-v4/blocks/` for inspiration
2. Copy relevant patterns from `CODE-EXAMPLES.md`
3. Adapt to your specific needs
4. Reference `QUICK-REFERENCE.md` for syntax
5. Check `GUIDE.md` for best practices

## 📝 File Path Reference

### Most Important Files

**Base Components**:
- `registry/new-york-v4/ui/button.tsx` - Button with variants
- `registry/new-york-v4/ui/card.tsx` - Card composition
- `registry/new-york-v4/ui/field.tsx` - Form field layout
- `registry/new-york-v4/ui/sidebar.tsx` - Sidebar system

**Complete Examples**:
- `registry/new-york-v4/blocks/dashboard-01/page.tsx` - Full dashboard
- `registry/new-york-v4/blocks/login-01/page.tsx` - Login page
- `registry/new-york-v4/blocks/sidebar-07/page.tsx` - Sidebar layout

**Usage Examples**:
- `registry/new-york-v4/examples/button-group-demo.tsx` - Button groups
- `registry/new-york-v4/examples/form-rhf-complex.tsx` - Complex forms
- `registry/new-york-v4/examples/card-demo.tsx` - Card usage

**Utilities**:
- `lib/utils.ts` - cn() utility function

## 🎓 Learning Path

### Beginner
1. Read "Core Principles" in GUIDE.md
2. Study "Component Composition Patterns" in GUIDE.md
3. Copy examples from CODE-EXAMPLES.md
4. Practice with simple forms and cards

### Intermediate
1. Study "Variant System (CVA)" in GUIDE.md
2. Learn container queries and responsive patterns
3. Build complete page sections using blocks as reference
4. Create custom compositions

### Advanced
1. Study official source code in `registry/new-york-v4/ui/`
2. Create custom variants with CVA
3. Build reusable composition patterns
4. Contribute patterns back to the community

## 🔗 Official Resources

- **shadcn/ui Website**: https://ui.shadcn.com
- **GitHub Repository**: https://github.com/shadcn-ui/ui
- **Documentation**: https://ui.shadcn.com/docs

## 📄 License

This guide is based on the official shadcn/ui v4 source code, which is MIT licensed.

## 🤝 Contributing

Found a pattern not covered? Have suggestions for improvements?

1. Study the official source code
2. Extract the pattern
3. Document it clearly with examples
4. Share with the community

---

**Remember**: The key to polished shadcn/ui UIs is composition, variants, and following official patterns. When in doubt, check the official examples in `registry/`!
