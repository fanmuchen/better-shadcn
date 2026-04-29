# 🚀 Start Here - shadcn/ui v4 Guide Navigation

> **New to this guide?** Start here to find what you need quickly.

## 📖 What is This?

This is a comprehensive reference guide for building polished UIs with shadcn/ui v4, specifically designed for AI-assisted development. It solves the problem of AI-generated shadcn code looking basic by teaching the official patterns used in the shadcn/ui website.

## 🎯 Quick Navigation

### I want to...

#### 📚 **Learn the fundamentals**
→ Read **[GUIDE.md](GUIDE.md)**
- Core principles (composition, variants, cn utility)
- Component composition patterns
- Variant system with CVA
- Layout patterns
- Complete working examples

#### 📋 **Copy code examples**
→ Use **[CODE-EXAMPLES.md](CODE-EXAMPLES.md)**
- Stats cards
- Form patterns
- Navigation components
- Data display
- Modals & overlays
- Button patterns
- Input patterns
- Layout templates

#### ⚡ **Quick lookup**
→ Check **[QUICK-REFERENCE.md](QUICK-REFERENCE.md)**
- Essential imports
- Button & badge variants
- Common patterns
- Class patterns (spacing, sizing, text)
- CVA pattern template
- Do's and don'ts checklist

#### 🔍 **Find a specific component**
→ Browse **[COMPONENT-INDEX.md](COMPONENT-INDEX.md)**
- All 56 base components with file paths
- All 70 chart components
- All 25 blocks (102 files)
- 230+ usage examples
- Component selection guide

#### 📦 **Understand the project structure**
→ Read **[README.md](README.md)**
- Documentation overview
- Repository structure
- Key principles summary
- Learning path
- Development workflow

## 🎓 Learning Paths

### Path 1: Complete Beginner (30 minutes)
1. Read [README.md](README.md) - Overview (5 min)
2. Read [GUIDE.md](GUIDE.md) - "Core Principles" section (10 min)
3. Study [CODE-EXAMPLES.md](CODE-EXAMPLES.md) - "Stats Cards" and "Form Patterns" (15 min)
4. Try building a simple card with a form

### Path 2: Quick Start (10 minutes)
1. Read [QUICK-REFERENCE.md](QUICK-REFERENCE.md) - Full document (5 min)
2. Copy a template from [CODE-EXAMPLES.md](CODE-EXAMPLES.md) (5 min)
3. Start building

### Path 3: Deep Dive (2 hours)
1. Read [GUIDE.md](GUIDE.md) - Complete guide (45 min)
2. Study [CODE-EXAMPLES.md](CODE-EXAMPLES.md) - All sections (30 min)
3. Browse [COMPONENT-INDEX.md](COMPONENT-INDEX.md) (15 min)
4. Explore official source code in `shadcn-ui-v4/apps/v4/registry/` (30 min)

## 🎯 Use Case Guide

### Building a Dashboard
1. Check [COMPONENT-INDEX.md](COMPONENT-INDEX.md) → "Dashboard Blocks"
2. Reference `shadcn-ui-v4/apps/v4/registry/new-york-v4/blocks/dashboard-01/`
3. Copy patterns from [CODE-EXAMPLES.md](CODE-EXAMPLES.md) → "Stats Cards"
4. Use [QUICK-REFERENCE.md](QUICK-REFERENCE.md) for layout patterns

### Creating a Form
1. Read [GUIDE.md](GUIDE.md) → "Component Composition Patterns" → "Field Components"
2. Copy from [CODE-EXAMPLES.md](CODE-EXAMPLES.md) → "Form Patterns"
3. Reference [COMPONENT-INDEX.md](COMPONENT-INDEX.md) → "Form Examples"
4. Use [QUICK-REFERENCE.md](QUICK-REFERENCE.md) for field structure

### Building Navigation
1. Check [CODE-EXAMPLES.md](CODE-EXAMPLES.md) → "Navigation"
2. Reference [COMPONENT-INDEX.md](COMPONENT-INDEX.md) → "Sidebar Blocks"
3. Use [QUICK-REFERENCE.md](QUICK-REFERENCE.md) for button variants

### Responsive Layout
1. Read [GUIDE.md](GUIDE.md) → "Layout Patterns"
2. Use [QUICK-REFERENCE.md](QUICK-REFERENCE.md) → "Container Queries"
3. Copy from [CODE-EXAMPLES.md](CODE-EXAMPLES.md) → "Layout Templates"

## 📊 Document Overview

| Document | Size | Lines | Purpose | When to Use |
|----------|------|-------|---------|-------------|
| **README.md** | 10KB | 331 | Project overview | First time, understanding structure |
| **GUIDE.md** | 17KB | 700 | Complete guide | Learning fundamentals, best practices |
| **CODE-EXAMPLES.md** | 17KB | 780 | Copy-paste examples | Building specific features |
| **QUICK-REFERENCE.md** | 9KB | 366 | Cheat sheet | Quick lookups during development |
| **COMPONENT-INDEX.md** | 13KB | 500+ | Component catalog | Finding specific components |
| **START-HERE.md** | This file | Navigation guide | Finding what you need |

## 🔑 Key Concepts (Must Know)

### 1. Composition Over Configuration
Build complex UIs from small pieces:
```tsx
<Card>
  <CardHeader>
    <CardTitle>Title</CardTitle>
  </CardHeader>
  <CardContent>Content</CardContent>
</Card>
```

### 2. Use Variants, Not Custom Styles
```tsx
<Button variant="outline" size="lg">Click me</Button>
```

### 3. Always Use cn() for Classes
```tsx
<div className={cn("base-class", condition && "conditional", className)} />
```

### 4. Map Over Data
```tsx
{items.map(item => <Card key={item.id}>...</Card>)}
```

### 5. Reference Official Examples
Check `shadcn-ui-v4/apps/v4/registry/` when unsure

## ⚠️ Common Mistakes

### ❌ Don't Do This
```tsx
// Using basic HTML
<button>Click me</button>

// Hardcoding components
<Card>...</Card>
<Card>...</Card>
<Card>...</Card>

// Custom styles instead of variants
<Button className="bg-red-500">Delete</Button>
```

### ✅ Do This
```tsx
// Use shadcn components with variants
<Button variant="outline" size="lg">Click me</Button>

// Map over data
{items.map(item => <Card key={item.id}>...</Card>)}

// Use built-in variants
<Button variant="destructive">Delete</Button>
```

## 🛠️ Development Workflow

### For AI Assistants
1. Understand the request
2. Check the guides for relevant patterns
3. Reference official source in `registry/`
4. Compose from small pieces
5. Use variants, not custom styles
6. Make it responsive
7. Verify against official examples

### For Developers
1. Browse `blocks/` for inspiration
2. Copy patterns from `CODE-EXAMPLES.md`
3. Adapt to your needs
4. Reference `QUICK-REFERENCE.md` for syntax
5. Check `GUIDE.md` for best practices

## 📂 File Structure

```
better-shadcn/
├── START-HERE.md           ← You are here
├── README.md               ← Project overview
├── GUIDE.md                ← Complete best practices guide
├── CODE-EXAMPLES.md        ← Copy-paste examples
├── QUICK-REFERENCE.md      ← One-page cheat sheet
├── COMPONENT-INDEX.md      ← Component catalog
└── shadcn-ui-v4/          ← Official source code
    └── apps/v4/
        └── registry/
            └── new-york-v4/
                ├── ui/              # 56 base components
                ├── charts/          # 70 chart components
                ├── examples/        # 230+ usage examples
                └── blocks/          # 25 blocks (102 files)
```

## 🎯 Next Steps

### Right Now
1. Choose your learning path above
2. Open the recommended document
3. Start reading or copying examples

### After Reading
1. Try building a simple component
2. Reference the guides when stuck
3. Check official source code for patterns
4. Build more complex compositions

### When Building
1. Start with composition structure
2. Use variants for styling
3. Make it responsive
4. Map over data
5. Verify against official examples

## 💡 Pro Tips

1. **Always check examples first** - The `examples/` directory has 230+ real usage examples
2. **Use blocks as templates** - The `blocks/` directory has complete page sections
3. **Reference, don't memorize** - Keep `QUICK-REFERENCE.md` open while coding
4. **Composition is key** - Build complex UIs from small, reusable pieces
5. **Variants over custom styles** - Use built-in variants instead of custom Tailwind classes

## 🔗 External Resources

- **shadcn/ui Website**: https://ui.shadcn.com
- **GitHub Repository**: https://github.com/shadcn-ui/ui
- **Documentation**: https://ui.shadcn.com/docs

## ❓ FAQ

**Q: Which document should I read first?**
A: If you're new, start with [README.md](README.md) for overview, then [GUIDE.md](GUIDE.md) for fundamentals.

**Q: I need to build something quickly, what do I do?**
A: Go straight to [CODE-EXAMPLES.md](CODE-EXAMPLES.md) and copy the relevant pattern.

**Q: How do I find a specific component?**
A: Check [COMPONENT-INDEX.md](COMPONENT-INDEX.md) for a complete catalog with file paths.

**Q: What's the difference between ui/, examples/, and blocks/?**
A: `ui/` = base components, `examples/` = usage examples, `blocks/` = complete page sections.

**Q: Can I use these patterns in my project?**
A: Yes! shadcn/ui is MIT licensed. Copy and adapt as needed.

**Q: The AI is still generating basic code, what's wrong?**
A: Make sure to reference specific patterns from the guides and provide file paths from `registry/`.

## 🎉 Ready to Start?

Pick your path:
- **Learn**: → [GUIDE.md](GUIDE.md)
- **Copy**: → [CODE-EXAMPLES.md](CODE-EXAMPLES.md)
- **Lookup**: → [QUICK-REFERENCE.md](QUICK-REFERENCE.md)
- **Find**: → [COMPONENT-INDEX.md](COMPONENT-INDEX.md)

---

**Remember**: The key to polished shadcn/ui UIs is composition, variants, and following official patterns!
