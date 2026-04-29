# shadcn/ui v4 Best Practices Guide for AI-Assisted Development

> **Purpose**: This guide helps AI understand how to build polished UIs using shadcn/ui v4 by following official patterns from the source code.

## Table of Contents

1. [Component Inventory](#component-inventory)
2. [Core Principles](#core-principles)
3. [Component Composition Patterns](#component-composition-patterns)
4. [Variant System (CVA)](#variant-system-cva)
5. [Layout Patterns](#layout-patterns)
6. [Common Mistakes to Avoid](#common-mistakes-to-avoid)
7. [Complete Examples](#complete-examples)

---

## Component Inventory

### 🧱 Base UI Components (56 components)
**Location**: `registry/new-york-v4/ui/`

Core building blocks - ALWAYS use these as foundation:

- **Form Controls**: `button.tsx`, `input.tsx`, `textarea.tsx`, `checkbox.tsx`, `radio-group.tsx`, `select.tsx`, `switch.tsx`, `slider.tsx`
- **Layout**: `card.tsx`, `separator.tsx`, `sidebar.tsx`, `resizable.tsx`, `scroll-area.tsx`
- **Navigation**: `navigation-menu.tsx`, `breadcrumb.tsx`, `pagination.tsx`, `tabs.tsx`
- **Overlays**: `dialog.tsx`, `sheet.tsx`, `drawer.tsx`, `popover.tsx`, `tooltip.tsx`, `hover-card.tsx`
- **Feedback**: `alert.tsx`, `badge.tsx`, `progress.tsx`, `skeleton.tsx`, `sonner.tsx`, `spinner.tsx`
- **Data Display**: `table.tsx`, `avatar.tsx`, `aspect-ratio.tsx`, `kbd.tsx`
- **Advanced**: `command.tsx`, `combobox.tsx`, `calendar.tsx`, `carousel.tsx`, `input-otp.tsx`
- **Composition Helpers**: `button-group.tsx`, `input-group.tsx`, `field.tsx`, `form.tsx`, `item.tsx`, `empty.tsx`

### 📊 Chart Components (70 components)
**Location**: `registry/new-york-v4/charts/`

Pre-built chart patterns using Recharts:
- Area charts (10 variants)
- Bar charts (10 variants)
- Line charts (10 variants)
- Pie charts (11 variants)
- Radar charts (14 variants)
- Radial charts (6 variants)
- Tooltip patterns (9 variants)

### 🎨 Example Components (230+ examples)
**Location**: `registry/new-york-v4/examples/`

Every base component has 3-10 usage examples showing:
- Basic usage
- All variants
- Size options
- Composition patterns
- Form integration
- Responsive behavior

### 🏗️ Block Components (102 files in 25 blocks)
**Location**: `registry/new-york-v4/blocks/`

Complete page sections ready to use:
- **Dashboard**: `dashboard-01/` - Full dashboard with sidebar, charts, data table
- **Login**: `login-01/` through `login-05/` - 5 different login page layouts
- **Signup**: `signup-01/` through `signup-05/` - 5 different signup page layouts
- **Sidebar**: `sidebar-01/` through `sidebar-16/` - 16 sidebar layout variations

---

## Core Principles

### 1. **Composition Over Configuration**

shadcn/ui uses **compound components** - small pieces that work together:

```tsx
// ❌ WRONG: Monolithic component with props
<Card title="Revenue" description="Total" value="$1,250" />

// ✅ CORRECT: Composition pattern
<Card>
  <CardHeader>
    <CardDescription>Total Revenue</CardDescription>
    <CardTitle>$1,250.00</CardTitle>
  </CardHeader>
  <CardContent>
    {/* content */}
  </CardContent>
</Card>
```

**Why**: Flexibility. Each piece can be styled, reordered, or conditionally rendered independently.

### 2. **Variant System with CVA**

Use `class-variance-authority` for systematic variants:

```tsx
// From button.tsx
const buttonVariants = cva(
  "inline-flex items-center justify-center gap-2 rounded-md...", // base styles
  {
    variants: {
      variant: {
        default: "bg-primary text-primary-foreground hover:bg-primary/90",
        destructive: "bg-destructive text-white hover:bg-destructive/90",
        outline: "border bg-background hover:bg-accent",
        secondary: "bg-secondary text-secondary-foreground",
        ghost: "hover:bg-accent hover:text-accent-foreground",
        link: "text-primary underline-offset-4 hover:underline",
      },
      size: {
        default: "h-9 px-4 py-2",
        sm: "h-8 px-3",
        lg: "h-10 px-6",
        icon: "size-9",
      },
    },
    defaultVariants: {
      variant: "default",
      size: "default",
    },
  }
)
```

**Pattern**: Base styles + variant combinations + defaults

### 3. **The `cn()` Utility**

ALWAYS use `cn()` from `lib/utils.ts` for className merging:

```tsx
import { cn } from "@/lib/utils"

// Combines clsx + tailwind-merge
export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs))
}

// Usage
<div className={cn("base-class", condition && "conditional-class", className)} />
```

**Why**: Properly merges Tailwind classes, handles conflicts (e.g., `p-4` + `p-2` = `p-2`)

### 4. **Data Attributes for Styling**

Use `data-*` attributes for state-based styling:

```tsx
// From card.tsx
<div
  data-slot="card"
  className={cn(
    "rounded-xl border bg-card",
    "[.border-b]:pb-6", // Style based on child presence
    className
  )}
/>

// From button.tsx
<button
  data-variant={variant}
  data-size={size}
  className={cn(buttonVariants({ variant, size }))}
/>
```

**Pattern**: `data-slot` for component identity, `data-variant` for state

### 5. **Container Queries with @container**

Modern responsive design using container queries:

```tsx
// From section-cards.tsx
<div className="grid grid-cols-1 @xl/main:grid-cols-2 @5xl/main:grid-cols-4">
  <Card className="@container/card">
    <CardTitle className="text-2xl @[250px]/card:text-3xl">
      $1,250.00
    </CardTitle>
  </Card>
</div>
```

**Pattern**: Name containers with `@container/name`, query with `@[size]/name:class`

---

## Component Composition Patterns

### Pattern 1: Card with Action Header

```tsx
// From section-cards.tsx
<Card>
  <CardHeader>
    <CardDescription>Total Revenue</CardDescription>
    <CardTitle className="text-2xl font-semibold tabular-nums">
      $1,250.00
    </CardTitle>
    <CardAction>
      <Badge variant="outline">
        <IconTrendingUp />
        +12.5%
      </Badge>
    </CardAction>
  </CardHeader>
  <CardFooter className="flex-col items-start gap-1.5 text-sm">
    <div className="flex gap-2 font-medium">
      Trending up this month <IconTrendingUp className="size-4" />
    </div>
    <div className="text-muted-foreground">
      Visitors for the last 6 months
    </div>
  </CardFooter>
</Card>
```

**Key Points**:
- `CardAction` auto-positions in top-right via CSS Grid
- `tabular-nums` for consistent number width
- Icons sized with `size-4` utility
- Muted text for secondary info

### Pattern 2: Button Groups

```tsx
// From button-group-demo.tsx
<ButtonGroup>
  <ButtonGroup className="hidden sm:flex">
    <Button variant="outline" size="icon">
      <ArrowLeftIcon />
    </Button>
  </ButtonGroup>
  <ButtonGroup>
    <Button variant="outline">Archive</Button>
    <Button variant="outline">Report</Button>
  </ButtonGroup>
  <ButtonGroup>
    <Button variant="outline">Snooze</Button>
    <DropdownMenu>
      <DropdownMenuTrigger asChild>
        <Button variant="outline" size="icon">
          <MoreHorizontalIcon />
        </Button>
      </DropdownMenuTrigger>
      <DropdownMenuContent align="end">
        {/* menu items */}
      </DropdownMenuContent>
    </DropdownMenu>
  </ButtonGroup>
</ButtonGroup>
```

**Key Points**:
- Nest `ButtonGroup` for logical grouping
- Use `asChild` to merge DropdownMenuTrigger with Button
- Responsive visibility with `hidden sm:flex`

### Pattern 3: Input Groups

```tsx
// From input-group.tsx usage
<InputGroup>
  <InputGroupAddon align="inline-start">
    <SearchIcon />
  </InputGroupAddon>
  <Input placeholder="Search..." />
  <InputGroupAddon align="inline-end">
    <Kbd>⌘K</Kbd>
  </InputGroupAddon>
</InputGroup>
```

**Variants**:
- `align="inline-start"` - Left side
- `align="inline-end"` - Right side
- `align="block-start"` - Top
- `align="block-end"` - Bottom

### Pattern 4: Field Components (Form Layout)

```tsx
// From form-rhf-complex.tsx
<FieldGroup>
  <FieldSet>
    <FieldLegend variant="label">Subscription Plan</FieldLegend>
    <FieldDescription>Choose your plan.</FieldDescription>
    <RadioGroup>
      <Field orientation="horizontal">
        <RadioGroupItem id="basic" value="basic" />
        <FieldLabel htmlFor="basic">
          <FieldContent>
            <FieldTitle>Basic</FieldTitle>
            <FieldDescription>For individuals</FieldDescription>
          </FieldContent>
        </FieldLabel>
      </Field>
    </RadioGroup>
    <FieldError>{errors.plan?.message}</FieldError>
  </FieldSet>
</FieldGroup>
```

**Hierarchy**:
- `FieldGroup` - Container for multiple fields
- `FieldSet` - Single field with legend
- `Field` - Individual input wrapper
- `FieldContent` - Title + description combo

### Pattern 5: Sidebar Layout

```tsx
// From dashboard-01/page.tsx
<SidebarProvider
  style={{
    "--sidebar-width": "calc(var(--spacing) * 72)",
  } as React.CSSProperties}
>
  <AppSidebar variant="inset" />
  <SidebarInset>
    <SiteHeader />
    <div className="flex flex-1 flex-col">
      {/* main content */}
    </div>
  </SidebarInset>
</SidebarProvider>
```

**Key Points**:
- CSS variables for dynamic sizing
- `SidebarProvider` manages state
- `SidebarInset` for main content area

---

## Variant System (CVA)

### Creating Variants

```tsx
import { cva, type VariantProps } from "class-variance-authority"

const componentVariants = cva(
  "base classes here", // Always applied
  {
    variants: {
      variant: {
        default: "variant-specific classes",
        secondary: "other variant classes",
      },
      size: {
        sm: "size-specific classes",
        lg: "other size classes",
      },
    },
    defaultVariants: {
      variant: "default",
      size: "sm",
    },
  }
)

// Component
function Component({
  variant,
  size,
  className,
  ...props
}: React.ComponentProps<"div"> & VariantProps<typeof componentVariants>) {
  return (
    <div
      className={cn(componentVariants({ variant, size }), className)}
      {...props}
    />
  )
}
```

### Common Variant Patterns

**Button Variants**:
- `default` - Primary action
- `destructive` - Dangerous action
- `outline` - Secondary action
- `secondary` - Tertiary action
- `ghost` - Minimal action
- `link` - Text link style

**Badge Variants**:
- `default` - Primary badge
- `secondary` - Secondary badge
- `destructive` - Error/warning badge
- `outline` - Bordered badge

**Size Variants**:
- `xs` - Extra small (h-6)
- `sm` - Small (h-8)
- `default` - Default (h-9)
- `lg` - Large (h-10)
- `icon` - Square icon button (size-9)

---

## Layout Patterns

### Grid with Container Queries

```tsx
<div className="grid grid-cols-1 gap-4 @xl/main:grid-cols-2 @5xl/main:grid-cols-4">
  {items.map(item => <Card key={item.id}>{item.content}</Card>)}
</div>
```

### Responsive Spacing

```tsx
<div className="flex flex-col gap-4 py-4 md:gap-6 md:py-6">
  {/* content */}
</div>
```

### Flex Layouts

```tsx
// Horizontal with gap
<div className="flex items-center gap-2">
  <Icon />
  <span>Text</span>
</div>

// Vertical with gap
<div className="flex flex-col gap-1.5">
  <div>Title</div>
  <div>Description</div>
</div>
```

### Container Padding

```tsx
// Responsive horizontal padding
<div className="px-4 lg:px-6">
  {/* content */}
</div>
```

---

## Common Mistakes to Avoid

### ❌ Mistake 1: Using Basic Components Only

```tsx
// ❌ WRONG: Just using Button
<button className="...">Click me</button>

// ✅ CORRECT: Using Button with variants
<Button variant="outline" size="lg">
  <Icon />
  Click me
</Button>
```

### ❌ Mistake 2: Not Using Composition

```tsx
// ❌ WRONG: Flat structure
<div className="card">
  <h3>Title</h3>
  <p>Description</p>
  <div>Content</div>
</div>

// ✅ CORRECT: Compound components
<Card>
  <CardHeader>
    <CardTitle>Title</CardTitle>
    <CardDescription>Description</CardDescription>
  </CardHeader>
  <CardContent>Content</CardContent>
</Card>
```

### ❌ Mistake 3: Hardcoding Styles Instead of Variants

```tsx
// ❌ WRONG: Custom classes
<Button className="bg-red-500 text-white hover:bg-red-600">
  Delete
</Button>

// ✅ CORRECT: Use destructive variant
<Button variant="destructive">
  Delete
</Button>
```

### ❌ Mistake 4: Not Using cn() for Class Merging

```tsx
// ❌ WRONG: String concatenation
<div className={`base-class ${className}`} />

// ✅ CORRECT: Using cn()
<div className={cn("base-class", className)} />
```

### ❌ Mistake 5: Ignoring Responsive Patterns

```tsx
// ❌ WRONG: Fixed layout
<div className="grid grid-cols-4 gap-4">

// ✅ CORRECT: Responsive grid
<div className="grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-4">
```

### ❌ Mistake 6: Not Using Data-Driven UI

```tsx
// ❌ WRONG: Hardcoded cards
<Card>...</Card>
<Card>...</Card>
<Card>...</Card>

// ✅ CORRECT: Map over data
{stats.map(stat => (
  <Card key={stat.id}>
    <CardHeader>
      <CardDescription>{stat.label}</CardDescription>
      <CardTitle>{stat.value}</CardTitle>
    </CardHeader>
  </Card>
))}
```

---

## Complete Examples

### Example 1: Dashboard Stats Section

**File**: `registry/new-york-v4/blocks/dashboard-01/components/section-cards.tsx`

```tsx
export function SectionCards() {
  return (
    <div className="grid grid-cols-1 gap-4 px-4 lg:px-6 @xl/main:grid-cols-2 @5xl/main:grid-cols-4">
      <Card className="@container/card">
        <CardHeader>
          <CardDescription>Total Revenue</CardDescription>
          <CardTitle className="text-2xl font-semibold tabular-nums @[250px]/card:text-3xl">
            $1,250.00
          </CardTitle>
          <CardAction>
            <Badge variant="outline">
              <IconTrendingUp />
              +12.5%
            </Badge>
          </CardAction>
        </CardHeader>
        <CardFooter className="flex-col items-start gap-1.5 text-sm">
          <div className="flex gap-2 font-medium">
            Trending up this month <IconTrendingUp className="size-4" />
          </div>
          <div className="text-muted-foreground">
            Visitors for the last 6 months
          </div>
        </CardFooter>
      </Card>
      {/* Repeat for other stats */}
    </div>
  )
}
```

### Example 2: Complex Form with React Hook Form

**File**: `registry/new-york-v4/examples/form-rhf-complex.tsx`

```tsx
export default function FormRhfComplex() {
  const form = useForm<z.infer<typeof formSchema>>({
    resolver: zodResolver(formSchema),
    defaultValues: {
      plan: "basic",
      addons: [],
    },
  })

  return (
    <Card className="w-full max-w-sm">
      <CardHeader className="border-b">
        <CardTitle>Choose your plan</CardTitle>
        <CardDescription>Select subscription and billing.</CardDescription>
      </CardHeader>
      <CardContent>
        <form onSubmit={form.handleSubmit(onSubmit)}>
          <FieldGroup>
            <Controller
              name="plan"
              control={form.control}
              render={({ field, fieldState }) => (
                <FieldSet data-invalid={fieldState.invalid}>
                  <FieldLegend variant="label">Plan</FieldLegend>
                  <RadioGroup
                    value={field.value}
                    onValueChange={field.onChange}
                  >
                    <Field orientation="horizontal">
                      <RadioGroupItem value="basic" />
                      <FieldLabel>
                        <FieldContent>
                          <FieldTitle>Basic</FieldTitle>
                          <FieldDescription>
                            For individuals
                          </FieldDescription>
                        </FieldContent>
                      </FieldLabel>
                    </Field>
                  </RadioGroup>
                  <FieldError>{fieldState.error?.message}</FieldError>
                </FieldSet>
              )}
            />
          </FieldGroup>
        </form>
      </CardContent>
    </Card>
  )
}
```

### Example 3: Sidebar with Navigation

**File**: `registry/new-york-v4/blocks/sidebar-07/components/app-sidebar.tsx`

```tsx
export function AppSidebar() {
  return (
    <Sidebar>
      <SidebarHeader>
        <TeamSwitcher teams={data.teams} />
      </SidebarHeader>
      <SidebarContent>
        <NavMain items={data.navMain} />
        <NavProjects projects={data.projects} />
      </SidebarContent>
      <SidebarFooter>
        <NavUser user={data.user} />
      </SidebarFooter>
      <SidebarRail />
    </Sidebar>
  )
}
```

---

## Quick Reference: File Paths

### Base Components
```
registry/new-york-v4/ui/button.tsx
registry/new-york-v4/ui/card.tsx
registry/new-york-v4/ui/input.tsx
registry/new-york-v4/ui/form.tsx
registry/new-york-v4/ui/field.tsx
registry/new-york-v4/ui/sidebar.tsx
registry/new-york-v4/ui/button-group.tsx
registry/new-york-v4/ui/input-group.tsx
```

### Complete Examples
```
registry/new-york-v4/blocks/dashboard-01/page.tsx
registry/new-york-v4/blocks/login-01/page.tsx
registry/new-york-v4/blocks/sidebar-07/page.tsx
```

### Usage Examples
```
registry/new-york-v4/examples/button-demo.tsx
registry/new-york-v4/examples/form-rhf-complex.tsx
registry/new-york-v4/examples/button-group-demo.tsx
```

---

## Summary: The shadcn/ui Way

1. **Compose, don't configure** - Build complex UIs from small pieces
2. **Use variants systematically** - CVA for consistent styling
3. **Merge classes properly** - Always use `cn()`
4. **Style with data attributes** - `data-slot`, `data-variant`
5. **Think responsive** - Container queries + breakpoints
6. **Data-driven UI** - Map over arrays, don't hardcode
7. **Reference official examples** - Check `registry/` for patterns

**When building with AI**: Always reference the actual component files in `registry/new-york-v4/` for the most accurate patterns.
