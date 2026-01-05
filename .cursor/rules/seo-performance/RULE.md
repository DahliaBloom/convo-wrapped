---
description: "SEO, performance optimization, and AdSense integration for ConvoWrapped"
globs: "**/routes/**,**/+page.svelte,**/+layout.svelte"
alwaysApply: false
---

# SEO, Performance & Monetization

## SEO Best Practices

### Meta Tags Setup
```svelte
<!-- src/routes/+layout.svelte -->
<script lang="ts">
  import { page } from '$app/stores';
  
  const defaultMeta = {
    title: 'ConvoWrapped - Your Chat Year in Review',
    description: 'Generate beautiful insights from your WhatsApp and Instagram chats. Discover your messaging patterns, top contacts, and more!',
    image: '/og-image.png',
  };
</script>

<svelte:head>
  <title>{$page.data.meta?.title ?? defaultMeta.title}</title>
  <meta name="description" content={$page.data.meta?.description ?? defaultMeta.description} />
  
  <!-- Open Graph -->
  <meta property="og:type" content="website" />
  <meta property="og:title" content={$page.data.meta?.title ?? defaultMeta.title} />
  <meta property="og:description" content={$page.data.meta?.description ?? defaultMeta.description} />
  <meta property="og:image" content={$page.data.meta?.image ?? defaultMeta.image} />
  <meta property="og:url" content={$page.url.href} />
  
  <!-- Twitter -->
  <meta name="twitter:card" content="summary_large_image" />
  <meta name="twitter:title" content={$page.data.meta?.title ?? defaultMeta.title} />
  <meta name="twitter:description" content={$page.data.meta?.description ?? defaultMeta.description} />
  <meta name="twitter:image" content={$page.data.meta?.image ?? defaultMeta.image} />
  
  <!-- Canonical -->
  <link rel="canonical" href={$page.url.href} />
</svelte:head>
```

### Page-Specific Meta
```typescript
// src/routes/(marketing)/features/+page.server.ts
import type { PageServerLoad } from './$types';

export const load: PageServerLoad = async () => {
  return {
    meta: {
      title: 'Features - ConvoWrapped | Chat Analytics & Insights',
      description: 'Explore all ConvoWrapped features: message analytics, conversation insights, activity patterns, and shareable wrapped summaries.',
      image: '/og-features.png',
    },
  };
};
```

### Structured Data
```svelte
<!-- src/routes/+page.svelte (homepage) -->
<script lang="ts">
  const structuredData = {
    '@context': 'https://schema.org',
    '@type': 'WebApplication',
    name: 'ConvoWrapped',
    description: 'Generate beautiful insights from your chat conversations',
    applicationCategory: 'UtilitiesApplication',
    operatingSystem: 'Web',
    offers: {
      '@type': 'Offer',
      price: '0',
      priceCurrency: 'USD',
    },
  };
</script>

<svelte:head>
  {@html `<script type="application/ld+json">${JSON.stringify(structuredData)}</script>`}
</svelte:head>
```

### Sitemap Generation
```typescript
// src/routes/sitemap.xml/+server.ts
import type { RequestHandler } from './$types';

export const GET: RequestHandler = async ({ url }) => {
  const staticPages = [
    '',
    '/features',
    '/pricing',
    '/about',
    '/privacy',
    '/terms',
  ];

  const sitemap = `<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  ${staticPages
    .map(
      (page) => `
  <url>
    <loc>${url.origin}${page}</loc>
    <changefreq>weekly</changefreq>
    <priority>${page === '' ? '1.0' : '0.8'}</priority>
  </url>`
    )
    .join('')}
</urlset>`;

  return new Response(sitemap, {
    headers: {
      'Content-Type': 'application/xml',
      'Cache-Control': 'max-age=3600',
    },
  });
};
```

## Performance Optimization

### Code Splitting
```typescript
// svelte.config.js - Routes are automatically code-split
// For components, use dynamic imports:

// src/lib/components/features/wrapped/index.ts
export { default as WrappedCard } from './WrappedCard.svelte';

// Lazy load heavy components
export const WrappedViewer = async () => {
  const module = await import('./WrappedViewer.svelte');
  return module.default;
};
```

### Image Optimization
```svelte
<!-- Use enhanced:img for automatic optimization -->
<script>
  import heroImage from '$lib/assets/hero.png?enhanced';
</script>

<enhanced:img
  src={heroImage}
  alt="ConvoWrapped Hero"
  sizes="(max-width: 768px) 100vw, 50vw"
/>

<!-- For dynamic images, use srcset -->
<img
  src="/images/feature-{size}.webp"
  srcset="/images/feature-sm.webp 640w,
          /images/feature-md.webp 1024w,
          /images/feature-lg.webp 1920w"
  sizes="(max-width: 640px) 100vw, (max-width: 1024px) 50vw, 33vw"
  alt="Feature illustration"
  loading="lazy"
  decoding="async"
/>
```

### Data Loading Patterns
```typescript
// Parallel data loading
export const load: PageServerLoad = async ({ params, locals }) => {
  // Load in parallel, not sequentially
  const [chat, insights, recommendations] = await Promise.all([
    chatService.getById(params.id, locals.user.id),
    insightService.getForChat(params.id),
    recommendationService.getForUser(locals.user.id),
  ]);

  return { chat, insights, recommendations };
};

// Streaming with deferred data
export const load: PageServerLoad = async ({ params }) => {
  return {
    // Critical data - blocks render
    chat: await chatService.getById(params.id),
    
    // Non-critical - streams in
    relatedChats: chatService.getRelated(params.id),
  };
};
```

```svelte
<!-- Handle streamed data -->
<script lang="ts">
  let { data } = $props();
</script>

<ChatView chat={data.chat} />

{#await data.relatedChats}
  <Skeleton />
{:then relatedChats}
  <RelatedChats chats={relatedChats} />
{/await}
```

### Caching Strategies
```typescript
// src/routes/api/insights/[chatId]/+server.ts
export const GET: RequestHandler = async ({ params, setHeaders }) => {
  const insights = await insightService.getForChat(params.chatId);
  
  // Cache for 5 minutes
  setHeaders({
    'Cache-Control': 'private, max-age=300',
    'ETag': generateETag(insights),
  });

  return json(insights);
};

// Static page caching
// src/routes/(marketing)/features/+page.server.ts
export const config = {
  isr: {
    expiration: 3600, // Revalidate every hour
  },
};
```

## Google AdSense Integration

### AdSense Setup
```svelte
<!-- src/lib/components/ads/AdUnit.svelte -->
<script lang="ts">
  import { onMount } from 'svelte';
  import { browser } from '$app/environment';
  import { PUBLIC_ADSENSE_CLIENT_ID } from '$env/static/public';

  interface Props {
    slot: string;
    format?: 'auto' | 'fluid' | 'rectangle' | 'vertical' | 'horizontal';
    responsive?: boolean;
    class?: string;
  }

  let { slot, format = 'auto', responsive = true, class: className }: Props = $props();
  let adLoaded = $state(false);

  onMount(() => {
    if (browser && window.adsbygoogle) {
      try {
        (window.adsbygoogle = window.adsbygoogle || []).push({});
        adLoaded = true;
      } catch (e) {
        console.error('AdSense error:', e);
      }
    }
  });
</script>

{#if PUBLIC_ADSENSE_CLIENT_ID}
  <ins
    class="adsbygoogle {className}"
    style="display:block"
    data-ad-client={PUBLIC_ADSENSE_CLIENT_ID}
    data-ad-slot={slot}
    data-ad-format={format}
    data-full-width-responsive={responsive}
  ></ins>
{/if}
```

### AdSense Script Loading
```svelte
<!-- src/app.html -->
<!doctype html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    %sveltekit.head%
    
    <!-- AdSense - load asynchronously -->
    <script
      async
      src="https://pagead2.googlesyndication.com/pagead/js/adsbygoogle.js?client=ca-pub-XXXXXXXXXXXXXXXX"
      crossorigin="anonymous"
    ></script>
  </head>
  <body data-sveltekit-preload-data="hover">
    <div style="display: contents">%sveltekit.body%</div>
  </body>
</html>
```

### Ad Placement Strategy
```svelte
<!-- src/routes/(app)/dashboard/+page.svelte -->
<script lang="ts">
  import AdUnit from '$lib/components/ads/AdUnit.svelte';
  import { page } from '$app/stores';
  
  // Only show ads for free tier users
  let showAds = $derived($page.data.user?.subscription === 'free');
</script>

<main class="container py-8">
  <!-- Primary content first for SEO -->
  <h1>Your Dashboard</h1>
  
  <DashboardContent />
  
  <!-- Ad placement after main content -->
  {#if showAds}
    <AdUnit 
      slot="1234567890" 
      format="horizontal"
      class="my-8"
    />
  {/if}
  
  <SecondaryContent />
  
  <!-- Sidebar ad -->
  {#if showAds}
    <aside class="hidden lg:block">
      <AdUnit 
        slot="0987654321" 
        format="vertical"
      />
    </aside>
  {/if}
</main>
```

### Ad-Free Premium Experience
```typescript
// src/lib/stores/adStore.ts
import { derived } from 'svelte/store';
import { userStore } from './userStore';

export const showAds = derived(
  userStore,
  ($user) => $user?.subscription === 'free'
);

// Usage in components
// <script>
//   import { showAds } from '$lib/stores/adStore';
// </script>
// {#if $showAds}
//   <AdUnit slot="..." />
// {/if}
```

## Core Web Vitals

### LCP Optimization
```svelte
<!-- Preload critical assets -->
<svelte:head>
  <link rel="preload" href="/fonts/brand-font.woff2" as="font" type="font/woff2" crossorigin />
  <link rel="preload" href={heroImage} as="image" />
</svelte:head>

<!-- Above-fold content should render immediately -->
<main>
  <HeroSection /> <!-- No lazy loading -->
  
  {#await data.belowFold}
    <Skeleton />
  {:then content}
    <BelowFoldContent {content} />
  {/await}
</main>
```

### CLS Prevention
```svelte
<!-- Reserve space for dynamic content -->
<div class="aspect-video w-full bg-muted">
  {#if chartData}
    <Chart data={chartData} />
  {/if}
</div>

<!-- Reserve space for images -->
<img
  src={src}
  alt={alt}
  width="400"
  height="300"
  class="w-full h-auto"
/>

<!-- Reserve space for ads -->
<div class="min-h-[250px]">
  <AdUnit slot="..." />
</div>
```

### FID/INP Optimization
```svelte
<script lang="ts">
  // Debounce expensive operations
  import { debounce } from '$lib/utils/timing';
  
  let searchQuery = $state('');
  
  const handleSearch = debounce((query: string) => {
    // Expensive search operation
  }, 300);
  
  $effect(() => {
    handleSearch(searchQuery);
  });
</script>

<!-- Use passive event listeners -->
<div 
  onscroll|passive={handleScroll}
  ontouchstart|passive={handleTouch}
>
  ...
</div>
```

