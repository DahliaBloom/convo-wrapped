---
description: "Core project architecture and domain-driven design patterns for ConvoWrapped SaaS"
alwaysApply: true
---

# ConvoWrapped Project Architecture

## Product Overview
ConvoWrapped is a SaaS platform enabling users to connect chat platforms (WhatsApp, Instagram) and generate "wrapped" summaries with insights. Monetized via Google AdSense.

## Directory Structure

```
src/
├── lib/
│   ├── components/          # Reusable UI components
│   │   ├── ui/              # shadcn-svelte primitives
│   │   ├── features/        # Feature-specific components
│   │   │   ├── chat-import/ # Chat upload & connection flows
│   │   │   ├── wrapped/     # Wrapped generation & display
│   │   │   ├── insights/    # Analytics visualizations
│   │   │   └── auth/        # Authentication components
│   │   └── layout/          # Layout components (Header, Footer, etc.)
│   ├── services/            # Business logic layer
│   │   ├── chat/            # Chat parsing & processing
│   │   ├── analytics/       # Insight generation
│   │   ├── integrations/    # Third-party APIs (WhatsApp, Instagram)
│   │   └── ads/             # AdSense integration
│   ├── stores/              # Svelte stores for state management
│   ├── types/               # TypeScript type definitions
│   ├── utils/               # Utility functions
│   ├── constants/           # App constants and config
│   └── server/              # Server-only utilities
├── routes/
│   ├── (marketing)/         # Public marketing pages
│   ├── (app)/               # Authenticated app routes
│   │   ├── dashboard/
│   │   ├── wrapped/
│   │   └── settings/
│   ├── api/                 # API endpoints
│   └── auth/                # Auth routes
└── params/                  # SvelteKit param matchers
```

## Domain-Driven Design Principles

### Bounded Contexts
1. **Chat Import Context** - Upload, parse, validate chat exports
2. **Analytics Context** - Process chats, generate insights
3. **Wrapped Context** - Create and display wrapped summaries
4. **User Context** - Authentication, preferences, history
5. **Monetization Context** - AdSense placement, analytics

### Entity Naming Conventions
- Use domain-specific terminology consistently
- Prefix interfaces with `I` only for external contracts
- Use singular names for entities: `Chat`, `Message`, `Insight`
- Use plural for collections: `messages: Message[]`

## File Naming Conventions

```
# Components: PascalCase with descriptive names
ChatImportDialog.svelte
InsightCard.svelte

# Services/Utils: camelCase
chatParser.ts
analyticsService.ts

# Types: PascalCase, grouped by domain
chat.types.ts
wrapped.types.ts

# Stores: camelCase with 'Store' suffix
userStore.ts
chatStore.ts

# Server files: +server.ts (SvelteKit convention)
# Page files: +page.svelte, +page.server.ts
# Layout files: +layout.svelte, +layout.server.ts
```

## Module Dependencies

```
Routes → Components → Services → Types
           ↓
        Stores
           ↓
        Utils
```

- Routes should only import from lib/
- Components can use services and stores
- Services should be framework-agnostic when possible
- Types should have no runtime dependencies

## Code Organization Rules

1. **Single Responsibility**: Each file/module handles one concern
2. **Colocation**: Keep related code together (component + styles + types)
3. **Barrel Exports**: Use index.ts files for clean imports
4. **No Circular Dependencies**: Use dependency injection if needed
5. **Lazy Loading**: Split routes for optimal bundle size

## Environment Configuration

```typescript
// Use $env/static/private for server secrets
// Use $env/static/public for client-safe config
// Use $env/dynamic/* only when truly dynamic

// Example: src/lib/constants/config.ts
export const CONFIG = {
  APP_NAME: 'ConvoWrapped',
  MAX_CHAT_SIZE_MB: 50,
  SUPPORTED_PLATFORMS: ['whatsapp', 'instagram'] as const,
} as const;
```

