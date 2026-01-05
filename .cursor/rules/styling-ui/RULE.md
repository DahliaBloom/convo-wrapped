---
description: "TailwindCSS v4, shadcn-svelte, and UI styling patterns for ConvoWrapped"
globs: "**/*.svelte,**/*.css"
alwaysApply: false
---

# Styling & UI Patterns

## TailwindCSS v4 Configuration

This project uses TailwindCSS v4 with the Vite plugin. CSS configuration is in `src/routes/layout.css`.

### Theme Extension
```css
/* src/routes/layout.css */
@import "tailwindcss";
@plugin "tw-animate-css";

@custom-variant dark (&:is(.dark *));

:root {
  /* Brand Colors - ConvoWrapped */
  --color-brand-50: oklch(0.97 0.02 280);
  --color-brand-500: oklch(0.55 0.25 280);
  --color-brand-600: oklch(0.45 0.25 280);
  
  /* Semantic Colors */
  --color-success: oklch(0.72 0.19 142);
  --color-warning: oklch(0.80 0.15 85);
  --color-error: oklch(0.65 0.25 27);
  
  /* Platform Colors */
  --color-whatsapp: oklch(0.65 0.18 145);
  --color-instagram: oklch(0.60 0.25 330);
}

/* shadcn-svelte theme variables are auto-configured */
```

## shadcn-svelte Usage

### Component Installation
```bash
# Install components as needed
bunx shadcn-svelte@latest add button
bunx shadcn-svelte@latest add card
bunx shadcn-svelte@latest add dialog
```

### Component Import Pattern
```svelte
<script lang="ts">
  // Import from $lib/components/ui
  import { Button } from '$lib/components/ui/button';
  import { Card, CardContent, CardHeader, CardTitle } from '$lib/components/ui/card';
  import * as Dialog from '$lib/components/ui/dialog';
</script>

<!-- Dialog usage with namespace import -->
<Dialog.Root>
  <Dialog.Trigger asChild let:builder>
    <Button builders={[builder]}>Open Dialog</Button>
  </Dialog.Trigger>
  <Dialog.Content>
    <Dialog.Header>
      <Dialog.Title>Dialog Title</Dialog.Title>
    </Dialog.Header>
  </Dialog.Content>
</Dialog.Root>
```

### Extending shadcn Components
```svelte
<!-- src/lib/components/ui/insight-card/InsightCard.svelte -->
<script lang="ts">
  import { cn } from '$lib/utils';
  import { Card, CardContent, CardHeader, CardTitle } from '$lib/components/ui/card';
  import type { InsightType } from '$lib/types';

  interface Props {
    type: InsightType;
    title: string;
    value: string | number;
    trend?: 'up' | 'down' | 'neutral';
    class?: string;
  }

  let { type, title, value, trend, class: className }: Props = $props();

  const trendColors = {
    up: 'text-success',
    down: 'text-error',
    neutral: 'text-muted-foreground',
  };
</script>

<Card class={cn('relative overflow-hidden', className)}>
  <CardHeader class="pb-2">
    <CardTitle class="text-sm font-medium text-muted-foreground">
      {title}
    </CardTitle>
  </CardHeader>
  <CardContent>
    <div class="text-2xl font-bold">{value}</div>
    {#if trend}
      <span class={cn('text-xs', trendColors[trend])}>
        {trend === 'up' ? '↑' : trend === 'down' ? '↓' : '→'}
      </span>
    {/if}
  </CardContent>
</Card>
```

## Utility Class Patterns

### The `cn()` Utility
Always use `cn()` for conditional and merged classes:

```svelte
<script lang="ts">
  import { cn } from '$lib/utils';

  interface Props {
    variant?: 'default' | 'success' | 'error';
    class?: string;
  }

  let { variant = 'default', class: className }: Props = $props();
</script>

<div
  class={cn(
    'rounded-lg p-4 transition-colors',
    {
      'bg-card text-card-foreground': variant === 'default',
      'bg-success/10 text-success': variant === 'success',
      'bg-destructive/10 text-destructive': variant === 'error',
    },
    className
  )}
>
  <slot />
</div>
```

### Responsive Design
```svelte
<!-- Mobile-first responsive patterns -->
<div class="
  grid gap-4
  grid-cols-1
  sm:grid-cols-2
  lg:grid-cols-3
  xl:grid-cols-4
">
  {#each insights as insight}
    <InsightCard {...insight} />
  {/each}
</div>

<!-- Container pattern -->
<main class="container mx-auto px-4 py-8 max-w-7xl">
  <slot />
</main>
```

### Animation Patterns
```svelte
<!-- Use tw-animate-css for animations -->
<div class="animate-in fade-in slide-in-from-bottom-4 duration-500">
  Content that animates in
</div>

<!-- Staggered animations -->
{#each items as item, i}
  <div
    class="animate-in fade-in slide-in-from-bottom-2"
    style="animation-delay: {i * 100}ms"
  >
    {item.name}
  </div>
{/each}

<!-- Respect reduced motion -->
<div class="motion-safe:animate-pulse motion-reduce:animate-none">
  Loading indicator
</div>
```

## Component Styling Guidelines

### Spacing System
```
Space scale (use consistently):
- 0.5 (2px)  - Tight spacing, icons
- 1   (4px)  - Compact elements
- 2   (8px)  - Default small gap
- 3   (12px) - Medium gap
- 4   (16px) - Default gap, padding
- 6   (24px) - Section spacing
- 8   (32px) - Large section gaps
- 12  (48px) - Major sections
- 16  (64px) - Page sections
```

### Typography Scale
```svelte
<!-- Headings -->
<h1 class="text-4xl font-bold tracking-tight">Page Title</h1>
<h2 class="text-2xl font-semibold">Section Title</h2>
<h3 class="text-xl font-medium">Subsection</h3>

<!-- Body text -->
<p class="text-base text-foreground">Primary content</p>
<p class="text-sm text-muted-foreground">Secondary content</p>
<span class="text-xs">Caption or label</span>
```

### Color Usage
```svelte
<!-- Semantic colors -->
<div class="bg-background text-foreground">Default surface</div>
<div class="bg-card text-card-foreground">Card surface</div>
<div class="bg-primary text-primary-foreground">Primary action</div>
<div class="bg-secondary text-secondary-foreground">Secondary surface</div>
<div class="bg-muted text-muted-foreground">Muted/disabled</div>
<div class="bg-destructive text-destructive-foreground">Destructive</div>

<!-- Platform-specific colors -->
<div class="bg-[--color-whatsapp]">WhatsApp branded</div>
<div class="bg-[--color-instagram]">Instagram branded</div>
```

### Dark Mode
```svelte
<!-- Uses class-based dark mode -->
<div class="bg-white dark:bg-slate-900">
  Auto dark mode support
</div>

<!-- Toggle implementation -->
<script lang="ts">
  let isDark = $state(false);
  
  $effect(() => {
    document.documentElement.classList.toggle('dark', isDark);
  });
</script>
```

## Layout Patterns

### Page Layout
```svelte
<!-- src/routes/(app)/+layout.svelte -->
<script lang="ts">
  import Header from '$lib/components/layout/Header.svelte';
  import Sidebar from '$lib/components/layout/Sidebar.svelte';
  
  let { children } = $props();
</script>

<div class="min-h-screen bg-background">
  <Header />
  <div class="flex">
    <Sidebar class="hidden lg:block w-64 shrink-0" />
    <main class="flex-1 p-6">
      {@render children()}
    </main>
  </div>
</div>
```

### Dashboard Grid
```svelte
<div class="space-y-6">
  <!-- Stats row -->
  <div class="grid gap-4 md:grid-cols-2 lg:grid-cols-4">
    <StatCard title="Total Chats" value={stats.totalChats} />
    <StatCard title="Messages Analyzed" value={stats.messagesAnalyzed} />
    <StatCard title="Wrappeds Created" value={stats.wrappedsCreated} />
    <StatCard title="Insights Generated" value={stats.insights} />
  </div>
  
  <!-- Main content -->
  <div class="grid gap-6 lg:grid-cols-3">
    <div class="lg:col-span-2">
      <RecentWrappeds />
    </div>
    <div>
      <QuickActions />
    </div>
  </div>
</div>
```

## Icon Usage

```svelte
<script lang="ts">
  // Use Lucide icons via @lucide/svelte
  import { Upload, Sparkles, Share2, Settings } from '@lucide/svelte';
</script>

<Button>
  <Upload class="mr-2 h-4 w-4" />
  Upload Chat
</Button>

<!-- Icon sizes -->
<Settings class="h-4 w-4" />  <!-- Small: buttons, inline -->
<Settings class="h-5 w-5" />  <!-- Default: navigation -->
<Settings class="h-6 w-6" />  <!-- Large: feature icons -->
<Settings class="h-8 w-8" />  <!-- XL: empty states, heroes -->
```

