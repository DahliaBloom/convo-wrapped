---
description: "Testing patterns and conventions for ConvoWrapped"
globs: "**/*.test.ts,**/*.spec.ts,**/tests/**"
alwaysApply: false
---

# Testing Standards

## Testing Stack

- **Unit Tests**: Vitest
- **Component Tests**: Vitest + @testing-library/svelte
- **E2E Tests**: Playwright
- **Coverage**: Vitest coverage with v8

## Test File Organization

```
src/
├── lib/
│   ├── services/
│   │   ├── chat/
│   │   │   ├── chatService.ts
│   │   │   └── chatService.test.ts    # Colocated unit tests
│   │   └── analytics/
│   │       ├── analyticsService.ts
│   │       └── analyticsService.test.ts
│   └── components/
│       └── features/
│           └── wrapped/
│               ├── WrappedCard.svelte
│               └── WrappedCard.test.ts
tests/
├── e2e/                               # Playwright E2E tests
│   ├── auth.spec.ts
│   ├── chat-import.spec.ts
│   └── wrapped-generation.spec.ts
├── integration/                       # Integration tests
│   └── api/
│       └── chat-upload.test.ts
└── fixtures/                          # Shared test data
    ├── chats/
    │   ├── whatsapp-sample.txt
    │   └── instagram-sample.json
    └── mocks/
        └── userMock.ts
```

## Unit Testing Patterns

### Service Tests
```typescript
// src/lib/services/analytics/analyticsService.test.ts
import { describe, it, expect, vi, beforeEach } from 'vitest';
import { analyticsService } from './analyticsService';
import { createMockChat } from '../../../tests/fixtures/mocks/chatMock';

describe('AnalyticsService', () => {
  describe('analyzeChat', () => {
    it('should calculate total message count correctly', async () => {
      // Arrange
      const chat = createMockChat({
        messages: Array(100).fill(null).map((_, i) => ({
          id: `msg-${i}`,
          content: 'Test message',
          timestamp: new Date(),
        })),
      });

      // Act
      const insights = await analyticsService.analyzeChat(chat);

      // Assert
      const messageCountInsight = insights.find(
        i => i.type === 'total_messages'
      );
      expect(messageCountInsight?.value).toBe(100);
    });

    it('should identify the most active participant', async () => {
      // Arrange
      const chat = createMockChat({
        participants: [
          { id: 'user-1', name: 'Alice' },
          { id: 'user-2', name: 'Bob' },
        ],
        messages: [
          ...Array(70).fill(null).map(() => ({ senderId: 'user-1' })),
          ...Array(30).fill(null).map(() => ({ senderId: 'user-2' })),
        ],
      });

      // Act
      const stats = await analyticsService.getParticipantStats(chat);

      // Assert
      expect(stats[0].participant.name).toBe('Alice');
      expect(stats[0].messageCount).toBe(70);
    });
  });
});
```

### Parser Tests
```typescript
// src/lib/services/chat/parsers/whatsapp.test.ts
import { describe, it, expect } from 'vitest';
import { parseWhatsAppChat, detectWhatsAppFormat } from './whatsapp';
import { readFileSync } from 'fs';
import { join } from 'path';

describe('WhatsApp Parser', () => {
  const sampleChat = readFileSync(
    join(__dirname, '../../../../tests/fixtures/chats/whatsapp-sample.txt'),
    'utf-8'
  );

  describe('detectWhatsAppFormat', () => {
    it('should detect 12-hour format with AM/PM', () => {
      const line = '1/1/24, 10:30 AM - John: Hello';
      expect(detectWhatsAppFormat(line)).toBe('12h-us');
    });

    it('should detect 24-hour European format', () => {
      const line = '01.01.24, 22:30 - John: Hello';
      expect(detectWhatsAppFormat(line)).toBe('24h-eu');
    });
  });

  describe('parseWhatsAppChat', () => {
    it('should parse all messages from sample chat', () => {
      const result = parseWhatsAppChat(sampleChat);
      
      expect(result.messages.length).toBeGreaterThan(0);
      expect(result.participants.length).toBeGreaterThan(0);
    });

    it('should handle multi-line messages', () => {
      const multiLineChat = `1/1/24, 10:30 AM - John: Line 1
Line 2
Line 3
1/1/24, 10:31 AM - Jane: Response`;

      const result = parseWhatsAppChat(multiLineChat);

      expect(result.messages[0].content).toBe('Line 1\nLine 2\nLine 3');
    });

    it('should parse system messages correctly', () => {
      const withSystemMsg = `1/1/24, 10:30 AM - Messages and calls are end-to-end encrypted.
1/1/24, 10:31 AM - John: Hello`;

      const result = parseWhatsAppChat(withSystemMsg);

      expect(result.messages[0].type).toBe('system');
    });
  });
});
```

### Utility Tests
```typescript
// src/lib/utils/dateUtils.test.ts
import { describe, it, expect } from 'vitest';
import { 
  formatRelativeTime, 
  getDateRange, 
  groupByDay 
} from './dateUtils';

describe('dateUtils', () => {
  describe('formatRelativeTime', () => {
    it('should format recent dates as "just now"', () => {
      const now = new Date();
      expect(formatRelativeTime(now)).toBe('just now');
    });

    it('should format yesterday correctly', () => {
      const yesterday = new Date(Date.now() - 24 * 60 * 60 * 1000);
      expect(formatRelativeTime(yesterday)).toBe('yesterday');
    });
  });
});
```

## Component Testing

```typescript
// src/lib/components/features/wrapped/WrappedCard.test.ts
import { describe, it, expect, vi } from 'vitest';
import { render, screen, fireEvent } from '@testing-library/svelte';
import WrappedCard from './WrappedCard.svelte';
import { createMockWrapped } from '../../../../tests/fixtures/mocks/wrappedMock';

describe('WrappedCard', () => {
  it('should render wrapped title and date', () => {
    const wrapped = createMockWrapped({
      title: 'My 2024 Chat Wrapped',
      generatedAt: new Date('2024-12-15'),
    });

    render(WrappedCard, { props: { wrapped } });

    expect(screen.getByText('My 2024 Chat Wrapped')).toBeInTheDocument();
    expect(screen.getByText(/Dec 15, 2024/)).toBeInTheDocument();
  });

  it('should call onView when view button is clicked', async () => {
    const onView = vi.fn();
    const wrapped = createMockWrapped();

    render(WrappedCard, { props: { wrapped, onView } });

    await fireEvent.click(screen.getByRole('button', { name: /view/i }));

    expect(onView).toHaveBeenCalledWith(wrapped.id);
  });

  it('should show share button only for public wrappeds', () => {
    const privateWrapped = createMockWrapped({ isPublic: false });
    const publicWrapped = createMockWrapped({ isPublic: true });

    const { rerender } = render(WrappedCard, { props: { wrapped: privateWrapped } });
    expect(screen.queryByRole('button', { name: /share/i })).not.toBeInTheDocument();

    rerender({ wrapped: publicWrapped });
    expect(screen.getByRole('button', { name: /share/i })).toBeInTheDocument();
  });
});
```

## E2E Testing with Playwright

```typescript
// tests/e2e/chat-import.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Chat Import Flow', () => {
  test.beforeEach(async ({ page }) => {
    // Login before each test
    await page.goto('/auth/login');
    await page.fill('[name="email"]', 'test@example.com');
    await page.fill('[name="password"]', 'testpassword');
    await page.click('button[type="submit"]');
    await expect(page).toHaveURL('/dashboard');
  });

  test('should upload a WhatsApp chat export', async ({ page }) => {
    await page.goto('/dashboard');
    await page.click('text=Import Chat');

    // Select platform
    await page.click('text=WhatsApp');

    // Upload file
    const fileInput = page.locator('input[type="file"]');
    await fileInput.setInputFiles('tests/fixtures/chats/whatsapp-sample.txt');

    // Wait for processing
    await expect(page.locator('text=Processing')).toBeVisible();
    await expect(page.locator('text=Import successful')).toBeVisible({ timeout: 30000 });

    // Verify chat appears in list
    await expect(page.locator('[data-testid="chat-list"]')).toContainText('Sample Chat');
  });

  test('should show validation error for invalid file', async ({ page }) => {
    await page.goto('/dashboard');
    await page.click('text=Import Chat');
    await page.click('text=WhatsApp');

    const fileInput = page.locator('input[type="file"]');
    await fileInput.setInputFiles('tests/fixtures/invalid-file.txt');

    await expect(page.locator('text=Invalid chat format')).toBeVisible();
  });
});
```

## Test Fixtures

```typescript
// tests/fixtures/mocks/chatMock.ts
import type { Chat, Message, Participant } from '$lib/types';

export function createMockChat(overrides: Partial<Chat> = {}): Chat {
  return {
    id: 'chat-123',
    userId: 'user-456',
    platform: 'whatsapp',
    title: 'Test Chat',
    isGroupChat: false,
    participants: [
      createMockParticipant({ id: 'p1', name: 'Alice' }),
      createMockParticipant({ id: 'p2', name: 'Bob' }),
    ],
    messages: [],
    messageCount: 0,
    dateRange: {
      start: new Date('2024-01-01'),
      end: new Date('2024-12-31'),
    },
    importedAt: new Date(),
    ...overrides,
  };
}

export function createMockMessage(overrides: Partial<Message> = {}): Message {
  return {
    id: `msg-${Math.random().toString(36).slice(2)}`,
    chatId: 'chat-123',
    senderId: 'p1',
    senderName: 'Alice',
    content: 'Test message',
    timestamp: new Date(),
    type: 'text',
    isDeleted: false,
    isEdited: false,
    ...overrides,
  };
}

export function createMockParticipant(overrides: Partial<Participant> = {}): Participant {
  return {
    id: 'participant-123',
    name: 'Test User',
    isCurrentUser: false,
    ...overrides,
  };
}
```

## Vitest Configuration

```typescript
// vitest.config.ts
import { defineConfig } from 'vitest/config';
import { svelte } from '@sveltejs/vite-plugin-svelte';

export default defineConfig({
  plugins: [svelte({ hot: !process.env.VITEST })],
  test: {
    include: ['src/**/*.{test,spec}.{js,ts}'],
    globals: true,
    environment: 'jsdom',
    setupFiles: ['./tests/setup.ts'],
    coverage: {
      provider: 'v8',
      reporter: ['text', 'html'],
      exclude: ['node_modules/', 'tests/', '**/*.d.ts'],
    },
  },
  resolve: {
    alias: {
      $lib: '/src/lib',
    },
  },
});
```

