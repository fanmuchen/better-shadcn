# shadcn/ui v4 Code Examples & Templates

> **Quick copy-paste examples** for common UI patterns

## Table of Contents

1. [Stats Cards](#stats-cards)
2. [Form Patterns](#form-patterns)
3. [Navigation](#navigation)
4. [Data Display](#data-display)
5. [Modal & Overlays](#modal--overlays)
6. [Button Patterns](#button-patterns)

---

## Stats Cards

### Basic Stat Card

```tsx
<Card>
  <CardHeader>
    <CardDescription>Total Revenue</CardDescription>
    <CardTitle className="text-3xl">$15,231.89</CardTitle>
  </CardHeader>
  <CardContent>
    <p className="text-sm text-muted-foreground">
      +20.1% from last month
    </p>
  </CardContent>
</Card>
```

### Stat Card with Badge

```tsx
<Card className="@container/card">
  <CardHeader>
    <CardDescription>Total Revenue</CardDescription>
    <CardTitle className="text-2xl font-semibold tabular-nums @[250px]/card:text-3xl">
      $1,250.00
    </CardTitle>
    <CardAction>
      <Badge variant="outline">
        <TrendingUpIcon className="size-3" />
        +12.5%
      </Badge>
    </CardAction>
  </CardHeader>
  <CardFooter className="flex-col items-start gap-1.5 text-sm">
    <div className="flex gap-2 font-medium">
      Trending up this month
    </div>
    <div className="text-muted-foreground">
      Visitors for the last 6 months
    </div>
  </CardFooter>
</Card>
```

### Stats Grid (Responsive)

```tsx
<div className="grid grid-cols-1 gap-4 sm:grid-cols-2 lg:grid-cols-4">
  {stats.map((stat) => (
    <Card key={stat.id}>
      <CardHeader>
        <CardDescription>{stat.label}</CardDescription>
        <CardTitle className="text-2xl">{stat.value}</CardTitle>
      </CardHeader>
      <CardContent>
        <div className="flex items-center gap-2 text-sm">
          {stat.trend === 'up' ? (
            <TrendingUpIcon className="size-4 text-green-500" />
          ) : (
            <TrendingDownIcon className="size-4 text-red-500" />
          )}
          <span>{stat.change}</span>
        </div>
      </CardContent>
    </Card>
  ))}
</div>
```

---

## Form Patterns

### Simple Form with Field Components

```tsx
<form onSubmit={handleSubmit}>
  <FieldGroup>
    <Field>
      <FieldLabel htmlFor="email">Email</FieldLabel>
      <Input
        id="email"
        type="email"
        placeholder="you@example.com"
      />
      <FieldDescription>
        We'll never share your email.
      </FieldDescription>
    </Field>

    <Field>
      <FieldLabel htmlFor="password">Password</FieldLabel>
      <Input
        id="password"
        type="password"
      />
      <FieldError>{errors.password}</FieldError>
    </Field>

    <Button type="submit" className="w-full">
      Sign In
    </Button>
  </FieldGroup>
</form>
```

### Form with React Hook Form

```tsx
import { useForm } from "react-hook-form"
import { zodResolver } from "@hookform/resolvers/zod"
import * as z from "zod"

const formSchema = z.object({
  email: z.string().email("Invalid email address"),
  password: z.string().min(8, "Password must be at least 8 characters"),
})

export function LoginForm() {
  const form = useForm<z.infer<typeof formSchema>>({
    resolver: zodResolver(formSchema),
    defaultValues: {
      email: "",
      password: "",
    },
  })

  function onSubmit(data: z.infer<typeof formSchema>) {
    console.log(data)
  }

  return (
    <form onSubmit={form.handleSubmit(onSubmit)}>
      <FieldGroup>
        <Field>
          <FieldLabel htmlFor="email">Email</FieldLabel>
          <Input
            id="email"
            {...form.register("email")}
            aria-invalid={!!form.formState.errors.email}
          />
          <FieldError>
            {form.formState.errors.email?.message}
          </FieldError>
        </Field>

        <Field>
          <FieldLabel htmlFor="password">Password</FieldLabel>
          <Input
            id="password"
            type="password"
            {...form.register("password")}
            aria-invalid={!!form.formState.errors.password}
          />
          <FieldError>
            {form.formState.errors.password?.message}
          </FieldError>
        </Field>

        <Button type="submit" className="w-full">
          Sign In
        </Button>
      </FieldGroup>
    </form>
  )
}
```

### Radio Group with Field Components

```tsx
<FieldSet>
  <FieldLegend variant="label">Subscription Plan</FieldLegend>
  <FieldDescription>Choose your plan.</FieldDescription>
  
  <RadioGroup value={plan} onValueChange={setPlan}>
    <Field orientation="horizontal">
      <RadioGroupItem id="basic" value="basic" />
      <FieldLabel htmlFor="basic">
        <FieldContent>
          <FieldTitle>Basic</FieldTitle>
          <FieldDescription>
            $10/month - For individuals
          </FieldDescription>
        </FieldContent>
      </FieldLabel>
    </Field>

    <Field orientation="horizontal">
      <RadioGroupItem id="pro" value="pro" />
      <FieldLabel htmlFor="pro">
        <FieldContent>
          <FieldTitle>Pro</FieldTitle>
          <FieldDescription>
            $20/month - For teams
          </FieldDescription>
        </FieldContent>
      </FieldLabel>
    </Field>
  </RadioGroup>
</FieldSet>
```

### Checkbox Group

```tsx
<FieldSet>
  <FieldLegend variant="label">Add-ons</FieldLegend>
  <FieldDescription>Select additional features.</FieldDescription>
  
  <div className="space-y-3">
    {addons.map((addon) => (
      <Field key={addon.id} orientation="horizontal">
        <Checkbox
          id={addon.id}
          checked={selectedAddons.includes(addon.id)}
          onCheckedChange={(checked) => {
            if (checked) {
              setSelectedAddons([...selectedAddons, addon.id])
            } else {
              setSelectedAddons(selectedAddons.filter(id => id !== addon.id))
            }
          }}
        />
        <FieldLabel htmlFor={addon.id}>
          <FieldContent>
            <FieldTitle>{addon.title}</FieldTitle>
            <FieldDescription>{addon.description}</FieldDescription>
          </FieldContent>
        </FieldLabel>
      </Field>
    ))}
  </div>
</FieldSet>
```

---

## Navigation

### Button Group Toolbar

```tsx
<ButtonGroup>
  <Button variant="outline" size="icon">
    <BoldIcon />
  </Button>
  <Button variant="outline" size="icon">
    <ItalicIcon />
  </Button>
  <Button variant="outline" size="icon">
    <UnderlineIcon />
  </Button>
  
  <Separator orientation="vertical" className="h-6" />
  
  <Button variant="outline" size="icon">
    <AlignLeftIcon />
  </Button>
  <Button variant="outline" size="icon">
    <AlignCenterIcon />
  </Button>
  <Button variant="outline" size="icon">
    <AlignRightIcon />
  </Button>
</ButtonGroup>
```

### Breadcrumb Navigation

```tsx
<Breadcrumb>
  <BreadcrumbList>
    <BreadcrumbItem>
      <BreadcrumbLink href="/">Home</BreadcrumbLink>
    </BreadcrumbItem>
    <BreadcrumbSeparator />
    <BreadcrumbItem>
      <BreadcrumbLink href="/docs">Docs</BreadcrumbLink>
    </BreadcrumbItem>
    <BreadcrumbSeparator />
    <BreadcrumbItem>
      <BreadcrumbPage>Components</BreadcrumbPage>
    </BreadcrumbItem>
  </BreadcrumbList>
</Breadcrumb>
```

### Tabs Navigation

```tsx
<Tabs defaultValue="overview">
  <TabsList>
    <TabsTrigger value="overview">Overview</TabsTrigger>
    <TabsTrigger value="analytics">Analytics</TabsTrigger>
    <TabsTrigger value="reports">Reports</TabsTrigger>
    <TabsTrigger value="settings">Settings</TabsTrigger>
  </TabsList>
  
  <TabsContent value="overview">
    <Card>
      <CardHeader>
        <CardTitle>Overview</CardTitle>
        <CardDescription>
          View your account overview and recent activity.
        </CardDescription>
      </CardHeader>
      <CardContent>
        {/* Overview content */}
      </CardContent>
    </Card>
  </TabsContent>
  
  <TabsContent value="analytics">
    {/* Analytics content */}
  </TabsContent>
</Tabs>
```

---

## Data Display

### Simple Table

```tsx
<Table>
  <TableHeader>
    <TableRow>
      <TableHead>Name</TableHead>
      <TableHead>Email</TableHead>
      <TableHead>Role</TableHead>
      <TableHead className="text-right">Actions</TableHead>
    </TableRow>
  </TableHeader>
  <TableBody>
    {users.map((user) => (
      <TableRow key={user.id}>
        <TableCell className="font-medium">{user.name}</TableCell>
        <TableCell>{user.email}</TableCell>
        <TableCell>
          <Badge variant="outline">{user.role}</Badge>
        </TableCell>
        <TableCell className="text-right">
          <ButtonGroup>
            <Button variant="ghost" size="icon-sm">
              <EditIcon />
            </Button>
            <Button variant="ghost" size="icon-sm">
              <TrashIcon />
            </Button>
          </ButtonGroup>
        </TableCell>
      </TableRow>
    ))}
  </TableBody>
</Table>
```

### Card List

```tsx
<div className="space-y-4">
  {items.map((item) => (
    <Card key={item.id}>
      <CardHeader>
        <div className="flex items-start justify-between">
          <div className="space-y-1">
            <CardTitle>{item.title}</CardTitle>
            <CardDescription>{item.description}</CardDescription>
          </div>
          <Badge variant={item.status === 'active' ? 'default' : 'secondary'}>
            {item.status}
          </Badge>
        </div>
      </CardHeader>
      <CardContent>
        <p className="text-sm text-muted-foreground">
          {item.content}
        </p>
      </CardContent>
      <CardFooter className="justify-between">
        <div className="flex items-center gap-2 text-sm text-muted-foreground">
          <CalendarIcon className="size-4" />
          {item.date}
        </div>
        <ButtonGroup>
          <Button variant="outline" size="sm">View</Button>
          <Button variant="outline" size="sm">Edit</Button>
        </ButtonGroup>
      </CardFooter>
    </Card>
  ))}
</div>
```

### Empty State

```tsx
<Empty>
  <EmptyIcon>
    <InboxIcon className="size-12" />
  </EmptyIcon>
  <EmptyTitle>No messages</EmptyTitle>
  <EmptyDescription>
    You don't have any messages yet. Start a conversation to see them here.
  </EmptyDescription>
  <EmptyAction>
    <Button>
      <PlusIcon />
      New Message
    </Button>
  </EmptyAction>
</Empty>
```

---

## Modal & Overlays

### Dialog (Modal)

```tsx
<Dialog>
  <DialogTrigger asChild>
    <Button>Open Dialog</Button>
  </DialogTrigger>
  <DialogContent>
    <DialogHeader>
      <DialogTitle>Are you sure?</DialogTitle>
      <DialogDescription>
        This action cannot be undone. This will permanently delete your account.
      </DialogDescription>
    </DialogHeader>
    <DialogFooter>
      <Button variant="outline">Cancel</Button>
      <Button variant="destructive">Delete Account</Button>
    </DialogFooter>
  </DialogContent>
</Dialog>
```

### Alert Dialog (Confirmation)

```tsx
<AlertDialog>
  <AlertDialogTrigger asChild>
    <Button variant="destructive">Delete</Button>
  </AlertDialogTrigger>
  <AlertDialogContent>
    <AlertDialogHeader>
      <AlertDialogTitle>Are you absolutely sure?</AlertDialogTitle>
      <AlertDialogDescription>
        This action cannot be undone. This will permanently delete your
        account and remove your data from our servers.
      </AlertDialogDescription>
    </AlertDialogHeader>
    <AlertDialogFooter>
      <AlertDialogCancel>Cancel</AlertDialogCancel>
      <AlertDialogAction>Continue</AlertDialogAction>
    </AlertDialogFooter>
  </AlertDialogContent>
</AlertDialog>
```

### Dropdown Menu

```tsx
<DropdownMenu>
  <DropdownMenuTrigger asChild>
    <Button variant="outline">
      Options
      <ChevronDownIcon />
    </Button>
  </DropdownMenuTrigger>
  <DropdownMenuContent align="end" className="w-56">
    <DropdownMenuLabel>My Account</DropdownMenuLabel>
    <DropdownMenuSeparator />
    <DropdownMenuGroup>
      <DropdownMenuItem>
        <UserIcon />
        Profile
      </DropdownMenuItem>
      <DropdownMenuItem>
        <SettingsIcon />
        Settings
      </DropdownMenuItem>
    </DropdownMenuGroup>
    <DropdownMenuSeparator />
    <DropdownMenuItem variant="destructive">
      <LogOutIcon />
      Log out
    </DropdownMenuItem>
  </DropdownMenuContent>
</DropdownMenu>
```

### Sheet (Slide-over)

```tsx
<Sheet>
  <SheetTrigger asChild>
    <Button variant="outline">Open</Button>
  </SheetTrigger>
  <SheetContent>
    <SheetHeader>
      <SheetTitle>Edit profile</SheetTitle>
      <SheetDescription>
        Make changes to your profile here. Click save when you're done.
      </SheetDescription>
    </SheetHeader>
    <div className="grid gap-4 py-4">
      <Field>
        <FieldLabel htmlFor="name">Name</FieldLabel>
        <Input id="name" defaultValue="Pedro Duarte" />
      </Field>
      <Field>
        <FieldLabel htmlFor="username">Username</FieldLabel>
        <Input id="username" defaultValue="@peduarte" />
      </Field>
    </div>
    <SheetFooter>
      <Button type="submit">Save changes</Button>
    </SheetFooter>
  </SheetContent>
</Sheet>
```

---

## Button Patterns

### Button with Icon

```tsx
<Button>
  <PlusIcon />
  Add Item
</Button>
```

### Icon-only Button

```tsx
<Button variant="outline" size="icon">
  <SearchIcon />
</Button>
```

### Loading Button

```tsx
<Button disabled={isLoading}>
  {isLoading && <Spinner className="size-4" />}
  {isLoading ? 'Loading...' : 'Submit'}
</Button>
```

### Button Group with Dropdown

```tsx
<ButtonGroup>
  <Button>Save</Button>
  <DropdownMenu>
    <DropdownMenuTrigger asChild>
      <Button variant="outline" size="icon">
        <ChevronDownIcon />
      </Button>
    </DropdownMenuTrigger>
    <DropdownMenuContent align="end">
      <DropdownMenuItem>Save and Close</DropdownMenuItem>
      <DropdownMenuItem>Save as Draft</DropdownMenuItem>
      <DropdownMenuItem>Save as Template</DropdownMenuItem>
    </DropdownMenuContent>
  </DropdownMenu>
</ButtonGroup>
```

### Split Button

```tsx
<ButtonGroup>
  <Button onClick={handlePrimaryAction}>
    Primary Action
  </Button>
  <Separator orientation="vertical" className="h-9" />
  <DropdownMenu>
    <DropdownMenuTrigger asChild>
      <Button size="icon">
        <ChevronDownIcon />
      </Button>
    </DropdownMenuTrigger>
    <DropdownMenuContent align="end">
      <DropdownMenuItem>Option 1</DropdownMenuItem>
      <DropdownMenuItem>Option 2</DropdownMenuItem>
    </DropdownMenuContent>
  </DropdownMenu>
</ButtonGroup>
```

---

## Input Patterns

### Search Input

```tsx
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

### Input with Button

```tsx
<InputGroup>
  <Input placeholder="Enter your email" />
  <InputGroupAddon align="inline-end">
    <InputGroupButton>
      Subscribe
    </InputGroupButton>
  </InputGroupAddon>
</InputGroup>
```

### Input with Select

```tsx
<InputGroup>
  <InputGroupAddon align="inline-start">
    <Select defaultValue="usd">
      <SelectTrigger className="w-20 border-0">
        <SelectValue />
      </SelectTrigger>
      <SelectContent>
        <SelectItem value="usd">USD</SelectItem>
        <SelectItem value="eur">EUR</SelectItem>
        <SelectItem value="gbp">GBP</SelectItem>
      </SelectContent>
    </Select>
  </InputGroupAddon>
  <Input type="number" placeholder="0.00" />
</InputGroup>
```

---

## Layout Templates

### Dashboard Layout

```tsx
<SidebarProvider>
  <AppSidebar />
  <SidebarInset>
    <header className="flex h-16 items-center gap-4 border-b px-6">
      <SidebarTrigger />
      <Separator orientation="vertical" className="h-6" />
      <Breadcrumb>
        <BreadcrumbList>
          <BreadcrumbItem>
            <BreadcrumbLink href="/">Dashboard</BreadcrumbLink>
          </BreadcrumbItem>
        </BreadcrumbList>
      </Breadcrumb>
    </header>
    <main className="flex flex-1 flex-col gap-4 p-4 lg:gap-6 lg:p-6">
      {/* Main content */}
    </main>
  </SidebarInset>
</SidebarProvider>
```

### Two-Column Layout

```tsx
<div className="grid gap-6 lg:grid-cols-[1fr_300px]">
  <div className="space-y-6">
    {/* Main content */}
  </div>
  <div className="space-y-6">
    {/* Sidebar content */}
  </div>
</div>
```

### Card Grid

```tsx
<div className="grid gap-4 md:grid-cols-2 lg:grid-cols-3">
  {items.map((item) => (
    <Card key={item.id}>
      <CardHeader>
        <CardTitle>{item.title}</CardTitle>
      </CardHeader>
      <CardContent>
        {item.content}
      </CardContent>
    </Card>
  ))}
</div>
```

---

## Tips for AI Development

### 1. Always Start with Composition

```tsx
// Start with the structure
<Card>
  <CardHeader>
    <CardTitle></CardTitle>
  </CardHeader>
  <CardContent></CardContent>
</Card>

// Then fill in the content
```

### 2. Use Variants, Not Custom Classes

```tsx
// ❌ Don't do this
<Button className="bg-red-500">Delete</Button>

// ✅ Do this
<Button variant="destructive">Delete</Button>
```

### 3. Map Over Data

```tsx
// ❌ Don't hardcode
<Card>...</Card>
<Card>...</Card>

// ✅ Map over data
{items.map(item => <Card key={item.id}>...</Card>)}
```

### 4. Use Container Queries for Responsive Components

```tsx
<div className="@container">
  <div className="text-sm @md:text-base @lg:text-lg">
    Responsive text
  </div>
</div>
```

### 5. Reference Official Examples

When unsure, check:
- `registry/new-york-v4/examples/` for component usage
- `registry/new-york-v4/blocks/` for complete page layouts
- `registry/new-york-v4/ui/` for component source code
