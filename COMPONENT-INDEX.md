# shadcn/ui v4 Component Index

> **Quick lookup table** for all components with file paths and usage

## Base UI Components (56)

| Component | File Path | Primary Use | Key Variants |
|-----------|-----------|-------------|--------------|
| **Accordion** | `ui/accordion.tsx` | Collapsible content sections | - |
| **Alert** | `ui/alert.tsx` | Notifications and messages | default, destructive |
| **Alert Dialog** | `ui/alert-dialog.tsx` | Confirmation dialogs | - |
| **Aspect Ratio** | `ui/aspect-ratio.tsx` | Maintain aspect ratio | - |
| **Avatar** | `ui/avatar.tsx` | User profile images | - |
| **Badge** | `ui/badge.tsx` | Status indicators, labels | default, secondary, destructive, outline |
| **Breadcrumb** | `ui/breadcrumb.tsx` | Navigation hierarchy | - |
| **Button** | `ui/button.tsx` | Actions and interactions | default, destructive, outline, secondary, ghost, link |
| **Button Group** | `ui/button-group.tsx` | Grouped buttons | - |
| **Calendar** | `ui/calendar.tsx` | Date selection | - |
| **Card** | `ui/card.tsx` | Content containers | - |
| **Carousel** | `ui/carousel.tsx` | Image/content sliders | - |
| **Chart** | `ui/chart.tsx` | Chart container | - |
| **Checkbox** | `ui/checkbox.tsx` | Boolean input | - |
| **Collapsible** | `ui/collapsible.tsx` | Expandable content | - |
| **Combobox** | `ui/combobox.tsx` | Searchable select | - |
| **Command** | `ui/command.tsx` | Command palette | - |
| **Context Menu** | `ui/context-menu.tsx` | Right-click menus | - |
| **Dialog** | `ui/dialog.tsx` | Modal dialogs | - |
| **Direction** | `ui/direction.tsx` | RTL/LTR support | - |
| **Drawer** | `ui/drawer.tsx` | Slide-out panels | - |
| **Dropdown Menu** | `ui/dropdown-menu.tsx` | Dropdown menus | - |
| **Empty** | `ui/empty.tsx` | Empty states | default, outline |
| **Field** | `ui/field.tsx` | Form field layout | vertical, horizontal, responsive |
| **Form** | `ui/form.tsx` | Form wrapper | - |
| **Hover Card** | `ui/hover-card.tsx` | Hover tooltips | - |
| **Input** | `ui/input.tsx` | Text input | - |
| **Input Group** | `ui/input-group.tsx` | Grouped inputs | inline-start, inline-end, block-start, block-end |
| **Input OTP** | `ui/input-otp.tsx` | OTP code input | - |
| **Item** | `ui/item.tsx` | List items | - |
| **Kbd** | `ui/kbd.tsx` | Keyboard shortcuts | - |
| **Label** | `ui/label.tsx` | Form labels | - |
| **Menubar** | `ui/menubar.tsx` | Menu bar | - |
| **Native Select** | `ui/native-select.tsx` | Native select | - |
| **Navigation Menu** | `ui/navigation-menu.tsx` | Site navigation | - |
| **Pagination** | `ui/pagination.tsx` | Page navigation | - |
| **Popover** | `ui/popover.tsx` | Floating content | - |
| **Progress** | `ui/progress.tsx` | Progress bars | - |
| **Radio Group** | `ui/radio-group.tsx` | Radio button groups | - |
| **Resizable** | `ui/resizable.tsx` | Resizable panels | - |
| **Scroll Area** | `ui/scroll-area.tsx` | Custom scrollbars | - |
| **Select** | `ui/select.tsx` | Select dropdown | - |
| **Separator** | `ui/separator.tsx` | Visual dividers | horizontal, vertical |
| **Sheet** | `ui/sheet.tsx` | Slide-over panels | - |
| **Sidebar** | `ui/sidebar.tsx` | Application sidebar | sidebar, inset, floating |
| **Skeleton** | `ui/skeleton.tsx` | Loading placeholders | - |
| **Slider** | `ui/slider.tsx` | Range input | - |
| **Sonner** | `ui/sonner.tsx` | Toast notifications | - |
| **Spinner** | `ui/spinner.tsx` | Loading spinner | - |
| **Switch** | `ui/switch.tsx` | Toggle switch | - |
| **Table** | `ui/table.tsx` | Data tables | - |
| **Tabs** | `ui/tabs.tsx` | Tabbed content | - |
| **Textarea** | `ui/textarea.tsx` | Multi-line text input | - |
| **Toggle** | `ui/toggle.tsx` | Toggle button | - |
| **Toggle Group** | `ui/toggle-group.tsx` | Toggle button groups | - |
| **Tooltip** | `ui/tooltip.tsx` | Hover tooltips | - |

## Chart Components (70)

### Area Charts (10)
- `charts/chart-area-axes.tsx` - With custom axes
- `charts/chart-area-default.tsx` - Basic area chart
- `charts/chart-area-gradient.tsx` - With gradient fill
- `charts/chart-area-icons.tsx` - With icons
- `charts/chart-area-interactive.tsx` - Interactive area chart
- `charts/chart-area-legend.tsx` - With legend
- `charts/chart-area-linear.tsx` - Linear interpolation
- `charts/chart-area-stacked.tsx` - Stacked areas
- `charts/chart-area-stacked-expand.tsx` - Expanded stacked
- `charts/chart-area-step.tsx` - Step area chart

### Bar Charts (10)
- `charts/chart-bar-active.tsx` - With active state
- `charts/chart-bar-default.tsx` - Basic bar chart
- `charts/chart-bar-horizontal.tsx` - Horizontal bars
- `charts/chart-bar-interactive.tsx` - Interactive bars
- `charts/chart-bar-label.tsx` - With labels
- `charts/chart-bar-label-custom.tsx` - Custom labels
- `charts/chart-bar-mixed.tsx` - Mixed bar types
- `charts/chart-bar-multiple.tsx` - Multiple series
- `charts/chart-bar-negative.tsx` - Negative values
- `charts/chart-bar-stacked.tsx` - Stacked bars

### Line Charts (10)
- `charts/chart-line-default.tsx` - Basic line chart
- `charts/chart-line-dots.tsx` - With dots
- `charts/chart-line-dots-colors.tsx` - Colored dots
- `charts/chart-line-dots-custom.tsx` - Custom dots
- `charts/chart-line-interactive.tsx` - Interactive line
- `charts/chart-line-label.tsx` - With labels
- `charts/chart-line-label-custom.tsx` - Custom labels
- `charts/chart-line-linear.tsx` - Linear interpolation
- `charts/chart-line-multiple.tsx` - Multiple lines
- `charts/chart-line-step.tsx` - Step line chart

### Pie Charts (11)
- `charts/chart-pie-donut.tsx` - Donut chart
- `charts/chart-pie-donut-active.tsx` - Active donut
- `charts/chart-pie-donut-text.tsx` - With center text
- `charts/chart-pie-interactive.tsx` - Interactive pie
- `charts/chart-pie-label.tsx` - With labels
- `charts/chart-pie-label-custom.tsx` - Custom labels
- `charts/chart-pie-label-list.tsx` - Label list
- `charts/chart-pie-legend.tsx` - With legend
- `charts/chart-pie-separator-none.tsx` - No separators
- `charts/chart-pie-simple.tsx` - Simple pie
- `charts/chart-pie-stacked.tsx` - Stacked pie

### Radar Charts (14)
- `charts/chart-radar-default.tsx` - Basic radar
- `charts/chart-radar-dots.tsx` - With dots
- `charts/chart-radar-grid-circle.tsx` - Circular grid
- `charts/chart-radar-grid-circle-fill.tsx` - Filled circular
- `charts/chart-radar-grid-circle-no-lines.tsx` - No lines
- `charts/chart-radar-grid-custom.tsx` - Custom grid
- `charts/chart-radar-grid-fill.tsx` - Filled grid
- `charts/chart-radar-grid-none.tsx` - No grid
- `charts/chart-radar-icons.tsx` - With icons
- `charts/chart-radar-label-custom.tsx` - Custom labels
- `charts/chart-radar-legend.tsx` - With legend
- `charts/chart-radar-lines-only.tsx` - Lines only
- `charts/chart-radar-multiple.tsx` - Multiple series
- `charts/chart-radar-radius.tsx` - Custom radius

### Radial Charts (6)
- `charts/chart-radial-grid.tsx` - With grid
- `charts/chart-radial-label.tsx` - With label
- `charts/chart-radial-shape.tsx` - Custom shape
- `charts/chart-radial-simple.tsx` - Simple radial
- `charts/chart-radial-stacked.tsx` - Stacked radial
- `charts/chart-radial-text.tsx` - With text

### Tooltip Patterns (9)
- `charts/chart-tooltip-advanced.tsx` - Advanced tooltip
- `charts/chart-tooltip-default.tsx` - Default tooltip
- `charts/chart-tooltip-formatter.tsx` - Custom formatter
- `charts/chart-tooltip-icons.tsx` - With icons
- `charts/chart-tooltip-indicator-line.tsx` - Line indicator
- `charts/chart-tooltip-indicator-none.tsx` - No indicator
- `charts/chart-tooltip-label-custom.tsx` - Custom label
- `charts/chart-tooltip-label-formatter.tsx` - Label formatter
- `charts/chart-tooltip-label-none.tsx` - No label

## Block Components (25 Blocks, 102 Files)

### Dashboard Blocks (1)
- **dashboard-01** - Full dashboard with sidebar, charts, data table
  - `blocks/dashboard-01/page.tsx`
  - `blocks/dashboard-01/components/app-sidebar.tsx`
  - `blocks/dashboard-01/components/chart-area-interactive.tsx`
  - `blocks/dashboard-01/components/data-table.tsx`
  - `blocks/dashboard-01/components/section-cards.tsx`
  - `blocks/dashboard-01/components/site-header.tsx`

### Login Blocks (5)
- **login-01** - Centered login form
- **login-02** - Split screen login
- **login-03** - Card-based login
- **login-04** - Minimal login
- **login-05** - Full-screen login

Each contains:
- `blocks/login-XX/page.tsx`
- `blocks/login-XX/components/login-form.tsx`

### Signup Blocks (5)
- **signup-01** - Centered signup form
- **signup-02** - Split screen signup
- **signup-03** - Card-based signup
- **signup-04** - Minimal signup
- **signup-05** - Full-screen signup

Each contains:
- `blocks/signup-XX/page.tsx`
- `blocks/signup-XX/components/signup-form.tsx`

### Sidebar Blocks (16)
- **sidebar-01** - Basic sidebar with search
- **sidebar-02** - Sidebar with version switcher
- **sidebar-03** - Minimal sidebar
- **sidebar-04** - Compact sidebar
- **sidebar-05** - Sidebar with search form
- **sidebar-06** - Sidebar with opt-in form
- **sidebar-07** - Full-featured sidebar (team switcher, projects, user menu)
- **sidebar-08** - Sidebar with secondary nav
- **sidebar-09** - Sidebar with user menu
- **sidebar-10** - Complex sidebar (workspaces, favorites, actions)
- **sidebar-11** - Minimal sidebar variant
- **sidebar-12** - Sidebar with calendar
- **sidebar-13** - Settings dialog sidebar
- **sidebar-14** - Simple sidebar
- **sidebar-15** - Dual sidebar (left + right)
- **sidebar-16** - Sidebar with header

## Usage Examples (230+)

### Button Examples (15)
- `examples/button-default.tsx`
- `examples/button-destructive.tsx`
- `examples/button-outline.tsx`
- `examples/button-secondary.tsx`
- `examples/button-ghost.tsx`
- `examples/button-link.tsx`
- `examples/button-icon.tsx`
- `examples/button-with-icon.tsx`
- `examples/button-loading.tsx`
- `examples/button-size.tsx`
- `examples/button-rounded.tsx`
- `examples/button-group-demo.tsx`
- `examples/button-group-dropdown.tsx`
- `examples/button-group-size.tsx`
- ... and more

### Form Examples (30+)
- `examples/form-rhf-demo.tsx` - React Hook Form basic
- `examples/form-rhf-complex.tsx` - React Hook Form complex
- `examples/form-rhf-input.tsx` - Input field
- `examples/form-rhf-checkbox.tsx` - Checkbox field
- `examples/form-rhf-radiogroup.tsx` - Radio group
- `examples/form-rhf-select.tsx` - Select field
- `examples/form-rhf-switch.tsx` - Switch field
- `examples/form-rhf-textarea.tsx` - Textarea field
- `examples/form-rhf-array.tsx` - Array fields
- `examples/form-tanstack-demo.tsx` - TanStack Form basic
- `examples/form-tanstack-complex.tsx` - TanStack Form complex
- ... and more

### Card Examples (5)
- `examples/card-demo.tsx` - Basic card
- `examples/card-with-form.tsx` - Card with form

### Input Examples (20+)
- `examples/input-demo.tsx` - Basic input
- `examples/input-group-demo.tsx` - Input group
- `examples/input-otp-demo.tsx` - OTP input
- ... and more

### Field Examples (10+)
- `examples/field-demo.tsx` - Basic field
- `examples/field-input.tsx` - Input field
- `examples/field-checkbox.tsx` - Checkbox field
- `examples/field-radio.tsx` - Radio field
- `examples/field-select.tsx` - Select field
- `examples/field-switch.tsx` - Switch field
- `examples/field-slider.tsx` - Slider field
- `examples/field-textarea.tsx` - Textarea field
- `examples/field-group.tsx` - Field group
- `examples/field-responsive.tsx` - Responsive field

## Quick Component Selection Guide

### Need to show data?
- **Card** - Content containers
- **Table** - Tabular data
- **Badge** - Status/labels
- **Avatar** - User images
- **Empty** - Empty states

### Need user input?
- **Button** - Actions
- **Input** - Text input
- **Textarea** - Multi-line text
- **Select** - Dropdown selection
- **Checkbox** - Boolean choice
- **Radio Group** - Single choice from options
- **Switch** - Toggle on/off
- **Slider** - Range selection
- **Calendar** - Date selection
- **Combobox** - Searchable select

### Need navigation?
- **Breadcrumb** - Hierarchy
- **Tabs** - Content sections
- **Navigation Menu** - Site nav
- **Pagination** - Page nav
- **Sidebar** - App navigation

### Need feedback?
- **Alert** - Messages
- **Toast (Sonner)** - Notifications
- **Progress** - Loading progress
- **Spinner** - Loading indicator
- **Skeleton** - Loading placeholder

### Need overlays?
- **Dialog** - Modal dialogs
- **Alert Dialog** - Confirmations
- **Sheet** - Slide-over panels
- **Drawer** - Bottom drawer
- **Dropdown Menu** - Menus
- **Popover** - Floating content
- **Tooltip** - Hover info
- **Hover Card** - Rich hover content

### Need layout?
- **Card** - Content sections
- **Separator** - Visual dividers
- **Resizable** - Resizable panels
- **Scroll Area** - Custom scrolling
- **Sidebar** - App layout

### Need composition?
- **Button Group** - Grouped buttons
- **Input Group** - Grouped inputs
- **Field** - Form field layout
- **Toggle Group** - Toggle groups

## File Path Patterns

All components follow this structure:

```
registry/new-york-v4/
├── ui/                          # Base components
│   └── [component].tsx
├── charts/                      # Chart components
│   └── chart-[type]-[variant].tsx
├── examples/                    # Usage examples
│   └── [component]-[variant].tsx
└── blocks/                      # Complete sections
    └── [block-name]/
        ├── page.tsx
        └── components/
            └── [component].tsx
```

## Import Patterns

### Base Component
```tsx
import { Button } from "@/registry/new-york-v4/ui/button"
```

### Chart Component
```tsx
import { ChartContainer } from "@/registry/new-york-v4/ui/chart"
```

### Composition Component
```tsx
import { ButtonGroup } from "@/registry/new-york-v4/ui/button-group"
import { InputGroup, InputGroupAddon } from "@/registry/new-york-v4/ui/input-group"
```

### Utility
```tsx
import { cn } from "@/lib/utils"
```

---

**Pro Tip**: When unsure which component to use, check the examples directory for that component to see all available variants and usage patterns!
