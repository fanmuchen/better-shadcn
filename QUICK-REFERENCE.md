# shadcn/ui v4 Quick Reference Cheat Sheet

> **One-page reference** for the most common patterns

## Component Inventory Summary

| Category | Count | Location |
|----------|-------|----------|
| Base UI Components | 56 | `registry/new-york-v4/ui/` |
| Chart Components | 70 | `registry/new-york-v4/charts/` |
| Example Components | 230+ | `registry/new-york-v4/examples/` |
| Block Components | 102 | `registry/new-york-v4/blocks/` |

## Essential Imports

```tsx
// Utils
import { cn } from "@/lib/utils"

// Layout
import { Card, CardHeader, CardTitle, CardDescription, CardContent, CardFooter, CardAction } from "@/registry/new-york-v4/ui/card"
import { Sidebar, SidebarProvider, SidebarInset } from "@/registry/new-york-v4/ui/sidebar"

// Forms
import { Button } from "@/registry/new-york-v4/ui/button"
import { Input } from "@/registry/new-york-v4/ui/input"
import { Field, FieldLabel, FieldDescription, FieldError } from "@/registry/new-york-v4/ui/field"
import { Select, SelectTrigger, SelectValue, SelectContent, SelectItem } from "@/registry/new-york-v4/ui/select"

// Composition
import { ButtonGroup } from "@/registry/new-york-v4/ui/button-group"
import { InputGroup, InputGroupAddon } from "@/registry/new-york-v4/ui/input-group"

// Overlays
import { Dialog, DialogTrigger, DialogContent, DialogHeader, DialogTitle, DialogDescription, DialogFooter } from "@/registry/new-york-v4/ui/dialog"
import { DropdownMenu, DropdownMenuTrigger, DropdownMenuContent, DropdownMenuItem } from "@/registry/new-york-v4/ui/dropdown-menu"

// Feedback
import { Badge } from "@/registry/new-york-v4/ui/badge"
import { Alert, AlertTitle, AlertDescription } from "@/registry/new-york-v4/ui/alert"
import { toast } from "sonner"
```

## Button Variants

```tsx
<Button variant="default">Default</Button>
<Button variant="destructive">Destructive</Button>
<Button variant="outline">Outline</Button>
<Button variant="secondary">Secondary</Button>
<Button variant="ghost">Ghost</Button>
<Button variant="link">Link</Button>

// Sizes
<Button size="xs">Extra Small</Button>
<Button size="sm">Small</Button>
<Button size="default">Default</Button>
<Button size="lg">Large</Button>
<Button size="icon"><Icon /></Button>
```

## Badge Variants

```tsx
<Badge variant="default">Default</Badge>
<Badge variant="secondary">Secondary</Badge>
<Badge variant="destructive">Destructive</Badge>
<Badge variant="outline">Outline</Badge>
```

## Card Patterns

### Basic Card
```tsx
<Card>
  <CardHeader>
    <CardTitle>Title</CardTitle>
    <CardDescription>Description</CardDescription>
  </CardHeader>
  <CardContent>Content</CardContent>
  <CardFooter>Footer</CardFooter>
</Card>
```

### Card with Action
```tsx
<Card>
  <CardHeader>
    <CardTitle>Title</CardTitle>
    <CardAction>
      <Button size="sm">Action</Button>
    </CardAction>
  </CardHeader>
  <CardContent>Content</CardContent>
</Card>
```

## Form Patterns

### Basic Field
```tsx
<Field>
  <FieldLabel htmlFor="email">Email</FieldLabel>
  <Input id="email" type="email" />
  <FieldDescription>Helper text</FieldDescription>
  <FieldError>{error}</FieldError>
</Field>
```

### Field Group
```tsx
<FieldGroup>
  <Field>...</Field>
  <Field>...</Field>
  <Button type="submit">Submit</Button>
</FieldGroup>
```

## Layout Patterns

### Responsive Grid
```tsx
<div className="grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-4">
  {items.map(item => <Card key={item.id}>...</Card>)}
</div>
```

### Container Query Grid
```tsx
<div className="@container grid grid-cols-1 gap-4 @xl:grid-cols-2 @5xl:grid-cols-4">
  {items.map(item => <Card key={item.id}>...</Card>)}
</div>
```

### Flex Layout
```tsx
<div className="flex items-center gap-2">
  <Icon />
  <span>Text</span>
</div>
```

## Composition Patterns

### Button Group
```tsx
<ButtonGroup>
  <Button variant="outline">Left</Button>
  <Button variant="outline">Middle</Button>
  <Button variant="outline">Right</Button>
</ButtonGroup>
```

### Input Group
```tsx
<InputGroup>
  <InputGroupAddon align="inline-start">
    <SearchIcon />
  </InputGroupAddon>
  <Input placeholder="Search..." />
</InputGroup>
```

## Common Class Patterns

### Spacing
```tsx
gap-2      // 0.5rem (8px)
gap-4      // 1rem (16px)
gap-6      // 1.5rem (24px)

p-4        // padding: 1rem
px-4       // padding-left/right: 1rem
py-4       // padding-top/bottom: 1rem

space-y-4  // vertical spacing between children
```

### Sizing
```tsx
h-9        // height: 2.25rem (36px) - default button height
h-10       // height: 2.5rem (40px)
size-4     // width & height: 1rem (16px) - default icon size
size-9     // width & height: 2.25rem (36px) - icon button size
```

### Text
```tsx
text-sm              // 0.875rem (14px)
text-base            // 1rem (16px)
text-lg              // 1.125rem (18px)
text-2xl             // 1.5rem (24px)
text-3xl             // 1.875rem (30px)

font-medium          // font-weight: 500
font-semibold        // font-weight: 600

text-muted-foreground // secondary text color
text-destructive      // error text color
```

### Responsive Breakpoints
```tsx
sm:   // 640px
md:   // 768px
lg:   // 1024px
xl:   // 1280px
2xl:  // 1536px

// Example
<div className="grid-cols-1 md:grid-cols-2 lg:grid-cols-4">
```

### Container Queries
```tsx
@container           // Define container
@md:                 // 768px container width
@lg:                 // 1024px container width
@xl:                 // 1280px container width

// Example
<div className="@container">
  <div className="text-sm @md:text-base @lg:text-lg">
```

## CVA Pattern

```tsx
import { cva, type VariantProps } from "class-variance-authority"

const variants = cva(
  "base-classes",
  {
    variants: {
      variant: {
        default: "variant-classes",
        secondary: "other-classes",
      },
      size: {
        sm: "size-classes",
        lg: "other-size-classes",
      },
    },
    defaultVariants: {
      variant: "default",
      size: "sm",
    },
  }
)

function Component({ variant, size, className, ...props }: 
  React.ComponentProps<"div"> & VariantProps<typeof variants>) {
  return (
    <div className={cn(variants({ variant, size }), className)} {...props} />
  )
}
```

## Data Attributes

```tsx
// Component identification
data-slot="card"
data-slot="button"

// State
data-variant="outline"
data-size="lg"
data-invalid={isInvalid}

// Styling based on data attributes
className="data-[variant=outline]:border"
className="data-[invalid=true]:text-destructive"
```

## Common Patterns Checklist

### ✅ Do This
- Use compound components (Card + CardHeader + CardTitle)
- Use variants (variant="outline")
- Use cn() for className merging
- Map over data arrays
- Use container queries for responsive components
- Reference official examples in registry/

### ❌ Don't Do This
- Hardcode multiple similar components
- Use custom colors instead of variants
- Concatenate classNames with strings
- Use fixed layouts without responsive breakpoints
- Skip composition helpers (ButtonGroup, InputGroup)

## File Path Quick Reference

```
Base Components:
  registry/new-york-v4/ui/button.tsx
  registry/new-york-v4/ui/card.tsx
  registry/new-york-v4/ui/input.tsx
  registry/new-york-v4/ui/form.tsx
  registry/new-york-v4/ui/field.tsx

Complete Examples:
  registry/new-york-v4/blocks/dashboard-01/page.tsx
  registry/new-york-v4/blocks/login-01/page.tsx
  registry/new-york-v4/blocks/sidebar-07/page.tsx

Usage Examples:
  registry/new-york-v4/examples/button-demo.tsx
  registry/new-york-v4/examples/form-rhf-complex.tsx
  registry/new-york-v4/examples/card-demo.tsx
```

## Debugging Tips

### Component Not Styling Correctly?
1. Check if you're using `cn()` for className merging
2. Verify variant props are being passed
3. Check if parent has required data attributes
4. Inspect if Tailwind classes are conflicting

### Layout Not Responsive?
1. Add responsive breakpoints (sm:, md:, lg:)
2. Use container queries (@container, @md:)
3. Check grid/flex direction on mobile
4. Verify gap/spacing scales properly

### Form Validation Not Working?
1. Check aria-invalid attribute is set
2. Verify FieldError is rendered conditionally
3. Ensure form state is properly managed
4. Check if Field components are properly nested

## Quick Start Template

```tsx
import { Card, CardHeader, CardTitle, CardContent } from "@/registry/new-york-v4/ui/card"
import { Button } from "@/registry/new-york-v4/ui/button"
import { Input } from "@/registry/new-york-v4/ui/input"
import { Field, FieldLabel } from "@/registry/new-york-v4/ui/field"

export default function MyComponent() {
  return (
    <div className="container mx-auto p-4">
      <div className="grid gap-4 md:grid-cols-2 lg:grid-cols-3">
        <Card>
          <CardHeader>
            <CardTitle>Card Title</CardTitle>
          </CardHeader>
          <CardContent>
            <Field>
              <FieldLabel htmlFor="input">Label</FieldLabel>
              <Input id="input" placeholder="Enter text..." />
            </Field>
            <Button className="mt-4 w-full">Submit</Button>
          </CardContent>
        </Card>
      </div>
    </div>
  )
}
```

---

**Remember**: When in doubt, check the official examples in `registry/new-york-v4/examples/` and `registry/new-york-v4/blocks/`!
