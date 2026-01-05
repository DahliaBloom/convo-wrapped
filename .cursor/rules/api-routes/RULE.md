---
description: "SvelteKit API routes and server-side patterns for ConvoWrapped"
globs: "**/+server.ts,**/+page.server.ts,**/+layout.server.ts"
alwaysApply: false
---

# API Routes & Server-Side Patterns

## SvelteKit Server Conventions

### API Route Structure
```typescript
// src/routes/api/chat/upload/+server.ts
import { json, error } from '@sveltejs/kit';
import type { RequestHandler } from './$types';
import { chatService } from '$lib/services/chat';
import { chatUploadSchema } from '$lib/schemas/chat.schema';

export const POST: RequestHandler = async ({ request, locals }) => {
  // 1. Authentication check
  if (!locals.user) {
    throw error(401, 'Authentication required');
  }

  // 2. Parse and validate input
  const formData = await request.formData();
  const validation = chatUploadSchema.safeParse({
    platform: formData.get('platform'),
    file: formData.get('file'),
  });

  if (!validation.success) {
    throw error(400, {
      message: 'Invalid input',
      details: validation.error.flatten(),
    });
  }

  // 3. Business logic
  const result = await chatService.processUpload(
    validation.data,
    locals.user.id
  );

  if (!result.success) {
    throw error(500, result.error.message);
  }

  // 4. Response
  return json({
    data: result.data,
    message: 'Chat uploaded successfully',
  }, { status: 201 });
};
```

### Page Server Load Functions
```typescript
// src/routes/(app)/dashboard/+page.server.ts
import type { PageServerLoad, Actions } from './$types';
import { redirect, fail } from '@sveltejs/kit';
import { wrappedService } from '$lib/services/wrapped';

export const load: PageServerLoad = async ({ locals, depends }) => {
  // Redirect if not authenticated
  if (!locals.user) {
    throw redirect(302, '/auth/login');
  }

  // Dependency tracking for invalidation
  depends('app:wrappeds');

  // Fetch data with error handling
  const [wrappeds, stats] = await Promise.all([
    wrappedService.getUserWrappeds(locals.user.id),
    wrappedService.getUserStats(locals.user.id),
  ]);

  return {
    wrappeds,
    stats,
    user: locals.user,
  };
};

export const actions: Actions = {
  deleteWrapped: async ({ request, locals }) => {
    if (!locals.user) {
      return fail(401, { message: 'Not authenticated' });
    }

    const formData = await request.formData();
    const wrappedId = formData.get('wrappedId');

    if (typeof wrappedId !== 'string') {
      return fail(400, { message: 'Invalid wrapped ID' });
    }

    const result = await wrappedService.delete(wrappedId, locals.user.id);

    if (!result.success) {
      return fail(500, { message: result.error.message });
    }

    return { success: true };
  },
};
```

### Layout Server Functions
```typescript
// src/routes/(app)/+layout.server.ts
import type { LayoutServerLoad } from './$types';
import { redirect } from '@sveltejs/kit';

export const load: LayoutServerLoad = async ({ locals, url }) => {
  // Protect all (app) routes
  if (!locals.user) {
    const redirectTo = url.pathname + url.search;
    throw redirect(302, `/auth/login?redirectTo=${encodeURIComponent(redirectTo)}`);
  }

  return {
    user: locals.user,
  };
};
```

## Error Handling Patterns

### Custom Error Types
```typescript
// src/lib/server/errors.ts
export class AppError extends Error {
  constructor(
    message: string,
    public code: string,
    public statusCode: number = 500,
    public details?: Record<string, unknown>
  ) {
    super(message);
    this.name = 'AppError';
  }
}

export class ValidationError extends AppError {
  constructor(message: string, details?: Record<string, unknown>) {
    super(message, 'VALIDATION_ERROR', 400, details);
    this.name = 'ValidationError';
  }
}

export class NotFoundError extends AppError {
  constructor(resource: string, id?: string) {
    super(
      `${resource}${id ? ` with ID ${id}` : ''} not found`,
      'NOT_FOUND',
      404
    );
    this.name = 'NotFoundError';
  }
}

export class UnauthorizedError extends AppError {
  constructor(message = 'Authentication required') {
    super(message, 'UNAUTHORIZED', 401);
    this.name = 'UnauthorizedError';
  }
}
```

### Error Handler Utility
```typescript
// src/lib/server/errorHandler.ts
import { error } from '@sveltejs/kit';
import { AppError } from './errors';

export function handleError(err: unknown): never {
  console.error('Server error:', err);

  if (err instanceof AppError) {
    throw error(err.statusCode, {
      message: err.message,
      code: err.code,
      details: err.details,
    });
  }

  if (err instanceof Error) {
    throw error(500, {
      message: 'An unexpected error occurred',
      code: 'INTERNAL_ERROR',
    });
  }

  throw error(500, {
    message: 'An unexpected error occurred',
    code: 'UNKNOWN_ERROR',
  });
}
```

## Service Layer Pattern

```typescript
// src/lib/services/chat/chatService.ts
import type { Chat, ChatUpload } from '$lib/types';
import type { Result } from '$lib/types/utils.types';
import { db } from '$lib/server/db';
import { parseWhatsAppChat } from './parsers/whatsapp';
import { parseInstagramChat } from './parsers/instagram';

class ChatService {
  async processUpload(upload: ChatUpload, userId: string): Promise<Result<Chat>> {
    try {
      // Parse based on platform
      const parser = upload.platform === 'whatsapp' 
        ? parseWhatsAppChat 
        : parseInstagramChat;
      
      const content = await upload.file.text();
      const parsed = parser(content);

      // Store in database
      const chat = await db.chat.create({
        data: {
          ...parsed,
          userId,
          importedAt: new Date(),
        },
      });

      return { success: true, data: chat };
    } catch (err) {
      return {
        success: false,
        error: err instanceof Error ? err : new Error('Failed to process upload'),
      };
    }
  }

  async getUserChats(userId: string): Promise<Chat[]> {
    return db.chat.findMany({
      where: { userId },
      orderBy: { importedAt: 'desc' },
    });
  }

  async getById(chatId: string, userId: string): Promise<Chat | null> {
    return db.chat.findFirst({
      where: { id: chatId, userId },
    });
  }
}

export const chatService = new ChatService();
```

## Hooks Configuration

```typescript
// src/hooks.server.ts
import type { Handle, HandleServerError } from '@sveltejs/kit';
import { sequence } from '@sveltejs/kit/hooks';
import { authHandle } from '$lib/server/auth';

// Authentication hook
const auth: Handle = async ({ event, resolve }) => {
  // Get session from cookie/token
  const session = await authHandle(event);
  event.locals.user = session?.user ?? null;
  
  return resolve(event);
};

// Logging hook
const logging: Handle = async ({ event, resolve }) => {
  const start = Date.now();
  const response = await resolve(event);
  const duration = Date.now() - start;
  
  console.log(`${event.request.method} ${event.url.pathname} - ${response.status} (${duration}ms)`);
  
  return response;
};

export const handle = sequence(auth, logging);

export const handleError: HandleServerError = async ({ error, event }) => {
  console.error('Unhandled error:', error, 'URL:', event.url.pathname);
  
  return {
    message: 'An unexpected error occurred',
    code: 'INTERNAL_ERROR',
  };
};
```

## App Locals Type
```typescript
// src/app.d.ts
declare global {
  namespace App {
    interface Error {
      code?: string;
      details?: Record<string, unknown>;
    }
    interface Locals {
      user: {
        id: string;
        email: string;
        name: string;
      } | null;
    }
    interface PageData {
      user?: App.Locals['user'];
    }
  }
}

export {};
```

