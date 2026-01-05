---
description: "Svelte 5 component patterns and best practices for ConvoWrapped"
globs: "**/*.svelte"
alwaysApply: false
---

# Svelte 5 Component Standards

## Svelte 5 Runes (Required)

Always use Svelte 5 runes syntax. Never use legacy Svelte 4 patterns.

```svelte
<script lang="ts">
  // ✅ Correct: Svelte 5 runes
  let { title, onSubmit }: Props = $props();
  let count = $state(0);
  let doubled = $derived(count * 2);

  $effect(() => {
    console.log('Count changed:', count);
  });

  // ❌ Wrong: Svelte 4 patterns
  // export let title;
  // $: doubled = count * 2;
</script>
```

## Component Structure Template

```svelte
<script lang="ts">
  // 1. Imports (grouped by type)
  import { cn } from '$lib/utils';
  import { Button } from '$lib/components/ui/button';
  import type { ComponentProps } from './types';

  // 2. Props interface (inline or imported)
  interface Props {
    /** Description of the prop */
    title: string;
    /** Optional prop with default */
    variant?: 'default' | 'destructive';
    /** Event callback */
    onAction?: (data: ActionData) => void;
    /** Allow class passthrough */
    class?: string;
  }

  // 3. Props destructuring with defaults
  let {
    title,
    variant = 'default',
    onAction,
    class: className,
  }: Props = $props();

  // 4. State declarations
  let isLoading = $state(false);
  let errorMessage = $state<string | null>(null);

  // 5. Derived values
  let isDisabled = $derived(isLoading || !title);

  // 6. Effects (minimal, prefer derived)
  $effect(() => {
    // Side effects only
  });

  // 7. Event handlers and functions
  async function handleSubmit() {
    isLoading = true;
    try {
      await onAction?.({ title });
    } finally {
      isLoading = false;
    }
  }
</script>

<!-- 8. Template -->
<div class={cn('base-styles', className)}>
  <slot name="header" />
  {#if isLoading}
    <LoadingSpinner />
  {:else}
    <slot />
  {/if}
</div>

<!-- 9. Styles (only if needed, prefer Tailwind) -->
<style>
  /* Scoped styles for complex cases only */
</style>
```

## Props Patterns

### Required vs Optional Props
```typescript
interface Props {
  // Required - must be provided
  id: string;
  
  // Optional with undefined default
  description?: string;
  
  // Optional with explicit default (set in destructuring)
  size?: 'sm' | 'md' | 'lg';
}

let { id, description, size = 'md' }: Props = $props();
```

### Event Callbacks
```typescript
interface Props {
  // Use 'on' prefix for event callbacks
  onSelect?: (item: Item) => void;
  onClose?: () => void;
  
  // Async callbacks
  onSubmit?: (data: FormData) => Promise<void>;
}
```

### Children/Slots with Snippets
```svelte
<script lang="ts">
  import type { Snippet } from 'svelte';

  interface Props {
    children: Snippet;
    header?: Snippet<[{ title: string }]>;
  }

  let { children, header }: Props = $props();
</script>

{#if header}
  {@render header({ title: 'Hello' })}
{/if}
{@render children()}
```

## State Management

### Local State
```svelte
<script lang="ts">
  // Simple state
  let count = $state(0);
  
  // Object state (deeply reactive)
  let user = $state<User | null>(null);
  
  // Array state
  let items = $state<Item[]>([]);
</script>
```

### Derived State
```svelte
<script lang="ts">
  let items = $state<Item[]>([]);
  
  // Simple derived
  let count = $derived(items.length);
  
  // Complex derived with .by()
  let sortedItems = $derived.by(() => {
    return [...items].sort((a, b) => a.name.localeCompare(b.name));
  });
</script>
```

### Shared State (Stores)
```typescript
// src/lib/stores/userStore.ts
import { writable, derived } from 'svelte/store';

function createUserStore() {
  const { subscribe, set, update } = writable<User | null>(null);

  return {
    subscribe,
    login: (user: User) => set(user),
    logout: () => set(null),
    updateProfile: (profile: Partial<User>) => 
      update(u => u ? { ...u, ...profile } : null),
  };
}

export const userStore = createUserStore();
```

## Component Composition

### Feature Components (Smart)
```svelte
<!-- src/lib/components/features/wrapped/WrappedGenerator.svelte -->
<script lang="ts">
  import { wrappedService } from '$lib/services/wrapped';
  import { chatStore } from '$lib/stores/chatStore';
  import WrappedPreview from './WrappedPreview.svelte';

  let isGenerating = $state(false);
  let wrapped = $state<Wrapped | null>(null);

  async function generate() {
    isGenerating = true;
    wrapped = await wrappedService.generate($chatStore.currentChat);
    isGenerating = false;
  }
</script>
```

### UI Components (Dumb)
```svelte
<!-- src/lib/components/ui/insight-card/InsightCard.svelte -->
<script lang="ts">
  import { cn } from '$lib/utils';
  import { Card } from '$lib/components/ui/card';

  interface Props {
    title: string;
    value: string | number;
    icon?: string;
    trend?: 'up' | 'down' | 'neutral';
    class?: string;
  }

  let { title, value, icon, trend, class: className }: Props = $props();
</script>

<Card class={cn('p-4', className)}>
  <!-- Pure presentation, no business logic -->
</Card>
```

## Conditional Rendering

```svelte
<!-- Prefer early returns for cleaner templates -->
{#if isLoading}
  <LoadingState />
{:else if error}
  <ErrorState {error} />
{:else if !data}
  <EmptyState />
{:else}
  <DataDisplay {data} />
{/if}

<!-- Use {#key} for resetting component state -->
{#key selectedChatId}
  <ChatAnalyzer chatId={selectedChatId} />
{/key}
```

## Accessibility Requirements

1. All interactive elements must be keyboard accessible
2. Use semantic HTML elements (`<button>`, `<nav>`, `<main>`)
3. Provide aria-labels for icon-only buttons
4. Ensure color contrast meets WCAG AA standards
5. Support reduced motion preferences

```svelte
<button
  onclick={handleClick}
  disabled={isDisabled}
  aria-busy={isLoading}
  aria-label="Generate your wrapped summary"
  class="motion-safe:animate-pulse"
>
  {#if isLoading}
    <span class="sr-only">Loading...</span>
    <Spinner />
  {:else}
    Generate Wrapped
  {/if}
</button>
```

