---
description: "TypeScript conventions and type safety standards for ConvoWrapped"
globs: "**/*.ts"
alwaysApply: false
---

# TypeScript Standards

## Strict Type Safety

Project uses strict TypeScript. Never use `any` without explicit justification.

```typescript
// ✅ Correct
function parseChat(content: string): ParsedChat {
  // ...
}

// ❌ Wrong
function parseChat(content: any): any {
  // ...
}
```

## Type Definition Patterns

### Domain Types
```typescript
// src/lib/types/chat.types.ts

/** Supported chat platforms */
export type ChatPlatform = 'whatsapp' | 'instagram';

/** A single message within a chat */
export interface Message {
  id: string;
  senderId: string;
  senderName: string;
  content: string;
  timestamp: Date;
  type: MessageType;
  metadata?: MessageMetadata;
}

/** Types of messages that can be sent */
export type MessageType = 'text' | 'image' | 'video' | 'audio' | 'document' | 'sticker';

/** Optional metadata attached to messages */
export interface MessageMetadata {
  reactions?: Reaction[];
  replyTo?: string;
  isForwarded?: boolean;
  isEdited?: boolean;
}

/** A parsed chat conversation */
export interface Chat {
  id: string;
  platform: ChatPlatform;
  title: string;
  participants: Participant[];
  messages: Message[];
  dateRange: DateRange;
  importedAt: Date;
}

/** Date range for filtering */
export interface DateRange {
  start: Date;
  end: Date;
}
```

### Utility Types
```typescript
// src/lib/types/utils.types.ts

/** Make specific properties optional */
export type PartialBy<T, K extends keyof T> = Omit<T, K> & Partial<Pick<T, K>>;

/** Make specific properties required */
export type RequiredBy<T, K extends keyof T> = T & Required<Pick<T, K>>;

/** Extract the resolved type of a Promise */
export type Awaited<T> = T extends Promise<infer U> ? U : T;

/** Result type for operations that can fail */
export type Result<T, E = Error> = 
  | { success: true; data: T }
  | { success: false; error: E };

/** Pagination parameters */
export interface PaginationParams {
  page: number;
  limit: number;
}

/** Paginated response wrapper */
export interface PaginatedResponse<T> {
  items: T[];
  total: number;
  page: number;
  limit: number;
  hasMore: boolean;
}
```

### API Types
```typescript
// src/lib/types/api.types.ts

/** Standard API response wrapper */
export interface ApiResponse<T> {
  data: T;
  message?: string;
  timestamp: string;
}

/** API error response */
export interface ApiError {
  code: string;
  message: string;
  details?: Record<string, unknown>;
}

/** Form action response (SvelteKit) */
export type ActionResponse<T = void> = 
  | { success: true; data?: T }
  | { success: false; error: string; fields?: Record<string, string> };
```

## Type Guards

```typescript
// src/lib/utils/typeGuards.ts

export function isWhatsAppChat(chat: Chat): chat is Chat & { platform: 'whatsapp' } {
  return chat.platform === 'whatsapp';
}

export function isValidMessage(msg: unknown): msg is Message {
  return (
    typeof msg === 'object' &&
    msg !== null &&
    'id' in msg &&
    'content' in msg &&
    'timestamp' in msg
  );
}

export function hasProperty<T extends object, K extends PropertyKey>(
  obj: T,
  key: K
): obj is T & Record<K, unknown> {
  return key in obj;
}
```

## Zod Schemas for Runtime Validation

```typescript
// src/lib/schemas/chat.schema.ts
import { z } from 'zod';

export const messageSchema = z.object({
  id: z.string().uuid(),
  senderId: z.string(),
  senderName: z.string().min(1),
  content: z.string(),
  timestamp: z.coerce.date(),
  type: z.enum(['text', 'image', 'video', 'audio', 'document', 'sticker']),
});

export const chatUploadSchema = z.object({
  platform: z.enum(['whatsapp', 'instagram']),
  file: z.instanceof(File).refine(
    (file) => file.size <= 50 * 1024 * 1024,
    'File must be less than 50MB'
  ),
});

// Infer types from schemas
export type Message = z.infer<typeof messageSchema>;
export type ChatUpload = z.infer<typeof chatUploadSchema>;
```

## Generic Patterns

```typescript
// Service response wrapper
export async function withErrorHandling<T>(
  operation: () => Promise<T>,
  errorMessage: string
): Promise<Result<T>> {
  try {
    const data = await operation();
    return { success: true, data };
  } catch (error) {
    console.error(errorMessage, error);
    return { 
      success: false, 
      error: error instanceof Error ? error : new Error(String(error))
    };
  }
}

// Factory function with generics
export function createStore<T>(initialValue: T) {
  let value = $state(initialValue);
  
  return {
    get value() { return value; },
    set: (newValue: T) => { value = newValue; },
    update: (fn: (current: T) => T) => { value = fn(value); },
  };
}
```

## Enum Alternatives

Prefer const objects over enums for better tree-shaking:

```typescript
// ✅ Preferred: const object with as const
export const INSIGHT_TYPE = {
  MESSAGE_COUNT: 'message_count',
  RESPONSE_TIME: 'response_time',
  ACTIVE_HOURS: 'active_hours',
  EMOJI_USAGE: 'emoji_usage',
  WORD_FREQUENCY: 'word_frequency',
} as const;

export type InsightType = typeof INSIGHT_TYPE[keyof typeof INSIGHT_TYPE];

// ❌ Avoid: TypeScript enums
enum InsightType {
  MESSAGE_COUNT = 'message_count',
  // ...
}
```

## Import/Export Conventions

```typescript
// Use type-only imports when possible
import type { Chat, Message } from '$lib/types/chat.types';
import { parseChat } from '$lib/services/chat';

// Re-export from index files
// src/lib/types/index.ts
export type * from './chat.types';
export type * from './api.types';
export type * from './utils.types';
```

## Null Handling

```typescript
// Use explicit null checks
function getFirstMessage(chat: Chat): Message | null {
  return chat.messages[0] ?? null;
}

// Use optional chaining appropriately
const senderName = message?.senderName ?? 'Unknown';

// Avoid non-null assertions (!) unless truly safe
// ❌ const name = user!.name;
// ✅ const name = user?.name ?? 'Guest';
```

