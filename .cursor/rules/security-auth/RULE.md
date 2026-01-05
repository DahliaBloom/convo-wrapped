---
description: "Security practices and authentication patterns for ConvoWrapped"
globs: "**/auth/**,**/server/**,**/*.server.ts"
alwaysApply: false
---

# Security & Authentication

## Authentication Architecture

### Auth Provider Setup
```typescript
// src/lib/server/auth/index.ts
import { SvelteKitAuth } from '@auth/sveltekit';
import Google from '@auth/sveltekit/providers/google';
import GitHub from '@auth/sveltekit/providers/github';
import Credentials from '@auth/sveltekit/providers/credentials';
import { DrizzleAdapter } from '@auth/drizzle-adapter';
import { db } from '$lib/server/db';

export const { handle, signIn, signOut } = SvelteKitAuth({
  adapter: DrizzleAdapter(db),
  providers: [
    Google({
      clientId: process.env.GOOGLE_CLIENT_ID,
      clientSecret: process.env.GOOGLE_CLIENT_SECRET,
    }),
    GitHub({
      clientId: process.env.GITHUB_CLIENT_ID,
      clientSecret: process.env.GITHUB_CLIENT_SECRET,
    }),
  ],
  callbacks: {
    session: async ({ session, user }) => {
      if (session.user) {
        session.user.id = user.id;
      }
      return session;
    },
  },
  pages: {
    signIn: '/auth/login',
    error: '/auth/error',
  },
});
```

### Protected Route Pattern
```typescript
// src/routes/(app)/+layout.server.ts
import type { LayoutServerLoad } from './$types';
import { redirect } from '@sveltejs/kit';

export const load: LayoutServerLoad = async ({ locals }) => {
  const session = await locals.auth();
  
  if (!session?.user) {
    throw redirect(302, '/auth/login');
  }

  return {
    user: {
      id: session.user.id,
      name: session.user.name,
      email: session.user.email,
      image: session.user.image,
    },
  };
};
```

### API Route Protection
```typescript
// src/routes/api/[...path]/+server.ts
import { json, error } from '@sveltejs/kit';
import type { RequestHandler } from './$types';

const requireAuth = async (locals: App.Locals) => {
  const session = await locals.auth();
  if (!session?.user) {
    throw error(401, { message: 'Authentication required', code: 'UNAUTHORIZED' });
  }
  return session.user;
};

export const POST: RequestHandler = async ({ request, locals }) => {
  const user = await requireAuth(locals);
  // ... handle authenticated request
};
```

## Data Security

### Environment Variables
```typescript
// Use $env/static/private for secrets (never exposed to client)
import { 
  DATABASE_URL,
  AUTH_SECRET,
  GOOGLE_CLIENT_SECRET,
} from '$env/static/private';

// Use $env/static/public for client-safe config
import { 
  PUBLIC_APP_URL,
  PUBLIC_ADSENSE_CLIENT_ID,
} from '$env/static/public';
```

### Input Validation
```typescript
// Always validate ALL user input server-side
import { z } from 'zod';
import { error } from '@sveltejs/kit';

const chatImportSchema = z.object({
  platform: z.enum(['whatsapp', 'instagram']),
  title: z.string().min(1).max(100).trim(),
});

export const POST: RequestHandler = async ({ request }) => {
  const body = await request.json();
  
  const result = chatImportSchema.safeParse(body);
  if (!result.success) {
    throw error(400, {
      message: 'Invalid input',
      code: 'VALIDATION_ERROR',
      details: result.error.flatten(),
    });
  }
  
  // Use result.data (validated and typed)
};
```

### File Upload Security
```typescript
// src/lib/server/uploads/validator.ts

const ALLOWED_MIME_TYPES = ['text/plain', 'application/json'];
const MAX_FILE_SIZE = 50 * 1024 * 1024; // 50MB

export async function validateChatUpload(file: File): Promise<ValidationResult> {
  const errors: string[] = [];

  // Check file size
  if (file.size > MAX_FILE_SIZE) {
    errors.push(`File too large. Maximum size is ${MAX_FILE_SIZE / 1024 / 1024}MB`);
  }

  // Check MIME type
  if (!ALLOWED_MIME_TYPES.includes(file.type)) {
    errors.push('Invalid file type. Please upload a .txt or .json file');
  }

  // Check file extension
  const ext = file.name.split('.').pop()?.toLowerCase();
  if (!['txt', 'json'].includes(ext ?? '')) {
    errors.push('Invalid file extension');
  }

  // Scan content for malicious patterns
  const content = await file.text();
  if (containsMaliciousContent(content)) {
    errors.push('File contains potentially unsafe content');
  }

  return {
    isValid: errors.length === 0,
    errors,
  };
}

function containsMaliciousContent(content: string): boolean {
  // Check for script injection attempts
  const dangerousPatterns = [
    /<script/i,
    /javascript:/i,
    /on\w+=/i, // onclick, onerror, etc.
  ];
  
  return dangerousPatterns.some(pattern => pattern.test(content));
}
```

### Data Sanitization
```typescript
// src/lib/server/sanitize.ts
import DOMPurify from 'isomorphic-dompurify';

export function sanitizeMessage(content: string): string {
  // Remove any HTML/script content
  return DOMPurify.sanitize(content, { ALLOWED_TAGS: [] });
}

export function sanitizeForDisplay(text: string): string {
  return text
    .replace(/</g, '&lt;')
    .replace(/>/g, '&gt;')
    .replace(/"/g, '&quot;')
    .replace(/'/g, '&#039;');
}
```

## CSRF Protection

SvelteKit has built-in CSRF protection for form actions. For API routes:

```typescript
// src/hooks.server.ts
import type { Handle } from '@sveltejs/kit';

export const handle: Handle = async ({ event, resolve }) => {
  // Verify origin for mutating requests
  if (event.request.method !== 'GET') {
    const origin = event.request.headers.get('origin');
    const host = event.request.headers.get('host');
    
    if (origin && host && !origin.includes(host)) {
      return new Response('Forbidden', { status: 403 });
    }
  }

  return resolve(event);
};
```

## Rate Limiting

```typescript
// src/lib/server/rateLimit.ts
import { RateLimiter } from 'sveltekit-rate-limiter/server';

export const limiter = new RateLimiter({
  IP: [100, 'h'],      // 100 requests per hour per IP
  IPUA: [50, 'm'],     // 50 requests per minute per IP+UserAgent
});

// Usage in +server.ts
export const POST: RequestHandler = async (event) => {
  const rateLimitResult = await limiter.check(event);
  
  if (rateLimitResult.limited) {
    throw error(429, {
      message: 'Too many requests. Please try again later.',
      code: 'RATE_LIMITED',
    });
  }
  
  // ... handle request
};
```

## Data Privacy

### User Data Handling
```typescript
// src/lib/server/privacy/dataHandler.ts

/**
 * Privacy-first data handling rules:
 * 1. Chat content is processed in-memory only
 * 2. Only aggregated insights are stored
 * 3. No PII in logs
 * 4. Right to deletion honored within 24 hours
 */

export async function deleteUserData(userId: string): Promise<void> {
  await db.transaction(async (tx) => {
    // Delete in order due to foreign keys
    await tx.delete(insights).where(eq(insights.userId, userId));
    await tx.delete(wrappeds).where(eq(wrappeds.userId, userId));
    await tx.delete(chats).where(eq(chats.userId, userId));
    await tx.delete(sessions).where(eq(sessions.userId, userId));
    await tx.delete(users).where(eq(users.id, userId));
  });
  
  // Log deletion (without PII)
  console.log(`User data deleted: ${hashUserId(userId)}`);
}

export function sanitizeForLogs(data: Record<string, unknown>): Record<string, unknown> {
  const sensitiveFields = ['email', 'name', 'phoneNumber', 'content'];
  const sanitized = { ...data };
  
  for (const field of sensitiveFields) {
    if (field in sanitized) {
      sanitized[field] = '[REDACTED]';
    }
  }
  
  return sanitized;
}
```

### Secure Sharing
```typescript
// src/lib/services/sharing/shareService.ts

export function generateShareToken(): string {
  // Cryptographically secure random token
  return crypto.randomUUID();
}

export async function createShareableWrapped(
  wrapped: Wrapped,
  userId: string
): Promise<ShareableWrapped> {
  // Verify ownership
  if (wrapped.userId !== userId) {
    throw new Error('Unauthorized');
  }

  // Remove sensitive data
  return {
    id: wrapped.id,
    title: wrapped.title,
    dateRange: wrapped.dateRange,
    insights: wrapped.insights.map(sanitizeInsight),
    // No raw messages, no participant names
    generatedAt: wrapped.generatedAt,
    shareToken: generateShareToken(),
  };
}

function sanitizeInsight(insight: Insight): SanitizedInsight {
  return {
    type: insight.type,
    title: insight.title,
    value: insight.value,
    visualization: insight.visualization,
    // Remove any participant-specific breakdowns
  };
}
```

## Content Security Policy

```typescript
// src/hooks.server.ts
export const handle: Handle = async ({ event, resolve }) => {
  const response = await resolve(event);
  
  // Add security headers
  response.headers.set(
    'Content-Security-Policy',
    [
      "default-src 'self'",
      "script-src 'self' 'unsafe-inline' https://pagead2.googlesyndication.com",
      "style-src 'self' 'unsafe-inline'",
      "img-src 'self' data: https:",
      "font-src 'self' https://fonts.gstatic.com",
      "connect-src 'self' https://pagead2.googlesyndication.com",
      "frame-src https://googleads.g.doubleclick.net",
    ].join('; ')
  );
  
  response.headers.set('X-Frame-Options', 'DENY');
  response.headers.set('X-Content-Type-Options', 'nosniff');
  response.headers.set('Referrer-Policy', 'strict-origin-when-cross-origin');
  
  return response;
};
```

