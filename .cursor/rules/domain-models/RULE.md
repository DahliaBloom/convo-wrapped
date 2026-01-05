---
description: "Domain models and business logic for ConvoWrapped chat analytics"
globs: "**/services/**,**/types/**"
alwaysApply: false
---

# Domain Models & Business Logic

## Core Domain Entities

### Chat Domain
```typescript
// src/lib/types/chat.types.ts

export type ChatPlatform = 'whatsapp' | 'instagram';

export interface Chat {
  id: string;
  userId: string;
  platform: ChatPlatform;
  title: string;
  isGroupChat: boolean;
  participants: Participant[];
  messages: Message[];
  messageCount: number;
  dateRange: DateRange;
  importedAt: Date;
  lastAnalyzedAt?: Date;
}

export interface Participant {
  id: string;
  name: string;
  phoneNumber?: string; // WhatsApp
  username?: string;    // Instagram
  isCurrentUser: boolean;
}

export interface Message {
  id: string;
  chatId: string;
  senderId: string;
  senderName: string;
  content: string;
  timestamp: Date;
  type: MessageType;
  media?: MediaAttachment;
  reactions?: Reaction[];
  replyToId?: string;
  isDeleted: boolean;
  isEdited: boolean;
}

export type MessageType = 
  | 'text' 
  | 'image' 
  | 'video' 
  | 'audio' 
  | 'document' 
  | 'sticker'
  | 'location'
  | 'contact'
  | 'poll'
  | 'system'; // Join/leave notifications, etc.

export interface MediaAttachment {
  type: MessageType;
  filename?: string;
  mimeType?: string;
  size?: number;
  url?: string;
}

export interface Reaction {
  emoji: string;
  userId: string;
  timestamp: Date;
}

export interface DateRange {
  start: Date;
  end: Date;
}
```

### Wrapped Domain
```typescript
// src/lib/types/wrapped.types.ts

export interface Wrapped {
  id: string;
  userId: string;
  chatId: string;
  chat: Pick<Chat, 'title' | 'platform' | 'isGroupChat'>;
  title: string;
  dateRange: DateRange;
  insights: Insight[];
  highlights: Highlight[];
  generatedAt: Date;
  viewCount: number;
  isPublic: boolean;
  shareToken?: string;
}

export interface Insight {
  type: InsightType;
  title: string;
  description: string;
  value: string | number;
  metadata?: InsightMetadata;
  visualization?: VisualizationType;
}

export const INSIGHT_TYPES = {
  TOTAL_MESSAGES: 'total_messages',
  MESSAGES_PER_PERSON: 'messages_per_person',
  MOST_ACTIVE_DAY: 'most_active_day',
  MOST_ACTIVE_HOUR: 'most_active_hour',
  AVG_RESPONSE_TIME: 'avg_response_time',
  LONGEST_STREAK: 'longest_streak',
  TOP_EMOJIS: 'top_emojis',
  TOP_WORDS: 'top_words',
  MEDIA_STATS: 'media_stats',
  CONVERSATION_STARTER: 'conversation_starter',
  NIGHT_OWL: 'night_owl',
  EARLY_BIRD: 'early_bird',
} as const;

export type InsightType = typeof INSIGHT_TYPES[keyof typeof INSIGHT_TYPES];

export interface InsightMetadata {
  breakdown?: Record<string, number>;
  trend?: 'up' | 'down' | 'stable';
  comparisonPeriod?: string;
  percentageChange?: number;
}

export type VisualizationType = 
  | 'number' 
  | 'bar_chart' 
  | 'pie_chart' 
  | 'line_graph' 
  | 'word_cloud'
  | 'calendar_heatmap'
  | 'timeline';

export interface Highlight {
  type: HighlightType;
  title: string;
  message: Message;
  context?: string;
}

export type HighlightType =
  | 'first_message'
  | 'most_reacted'
  | 'longest_message'
  | 'funniest' // Based on laughing reactions
  | 'milestone'; // 1000th message, etc.
```

### User Domain
```typescript
// src/lib/types/user.types.ts

export interface User {
  id: string;
  email: string;
  name: string;
  avatarUrl?: string;
  createdAt: Date;
  subscription: SubscriptionTier;
  preferences: UserPreferences;
}

export type SubscriptionTier = 'free' | 'pro' | 'unlimited';

export interface UserPreferences {
  theme: 'light' | 'dark' | 'system';
  emailNotifications: boolean;
  defaultPrivacy: 'public' | 'private';
  timezone: string;
}

export interface UserStats {
  totalChatsImported: number;
  totalWrappedsGenerated: number;
  totalMessagesAnalyzed: number;
  joinedAt: Date;
}
```

## Service Interfaces

### Analytics Service
```typescript
// src/lib/services/analytics/types.ts

export interface AnalyticsService {
  analyzeChat(chat: Chat): Promise<Insight[]>;
  getMessageDistribution(chat: Chat): MessageDistribution;
  getActivityPatterns(chat: Chat): ActivityPattern[];
  getParticipantStats(chat: Chat): ParticipantStat[];
}

export interface MessageDistribution {
  byDay: Record<string, number>;    // 'Monday' -> count
  byHour: Record<number, number>;   // 0-23 -> count
  byMonth: Record<string, number>;  // '2024-01' -> count
  byParticipant: Record<string, number>;
}

export interface ActivityPattern {
  participantId: string;
  averageMessagesPerDay: number;
  mostActiveHour: number;
  averageResponseTimeMinutes: number;
  longestStreak: number;
}

export interface ParticipantStat {
  participant: Participant;
  messageCount: number;
  wordCount: number;
  mediaCount: number;
  emojiCount: number;
  topEmojis: EmojiStat[];
  topWords: WordStat[];
  averageMessageLength: number;
}

export interface EmojiStat {
  emoji: string;
  count: number;
}

export interface WordStat {
  word: string;
  count: number;
}
```

### Chat Parser Interface
```typescript
// src/lib/services/chat/parsers/types.ts

export interface ChatParser {
  platform: ChatPlatform;
  parse(content: string): ParsedChat;
  validate(content: string): ValidationResult;
}

export interface ParsedChat {
  title: string;
  participants: Participant[];
  messages: Message[];
  metadata: ChatMetadata;
}

export interface ChatMetadata {
  exportDate?: Date;
  format: string;
  encoding: string;
  totalLines: number;
  parseErrors: ParseError[];
}

export interface ParseError {
  line: number;
  content: string;
  reason: string;
}

export interface ValidationResult {
  isValid: boolean;
  platform?: ChatPlatform;
  errors: string[];
  warnings: string[];
}
```

## Business Rules

### Subscription Limits
```typescript
// src/lib/constants/limits.ts

export const SUBSCRIPTION_LIMITS = {
  free: {
    maxChatsPerMonth: 3,
    maxMessagesPerChat: 10000,
    maxWrappedsStored: 5,
    features: ['basic_insights'],
  },
  pro: {
    maxChatsPerMonth: 20,
    maxMessagesPerChat: 100000,
    maxWrappedsStored: 50,
    features: ['basic_insights', 'advanced_insights', 'export_pdf'],
  },
  unlimited: {
    maxChatsPerMonth: Infinity,
    maxMessagesPerChat: Infinity,
    maxWrappedsStored: Infinity,
    features: ['basic_insights', 'advanced_insights', 'export_pdf', 'api_access'],
  },
} as const;

export type Feature = 
  | 'basic_insights'
  | 'advanced_insights'
  | 'export_pdf'
  | 'api_access';

export function canUseFeature(tier: SubscriptionTier, feature: Feature): boolean {
  return SUBSCRIPTION_LIMITS[tier].features.includes(feature);
}
```

### Privacy & Data Handling
```typescript
// src/lib/services/privacy/dataHandler.ts

/**
 * All chat data handling must follow these rules:
 * 1. Chat content is never stored in plain text on servers
 * 2. Analysis is performed in-memory and only insights are stored
 * 3. Users can delete all their data at any time
 * 4. Shared wrappeds never expose raw message content
 */

export interface DataRetentionPolicy {
  rawChatData: 'session-only';  // Deleted after processing
  analyticsData: '90-days';      // Auto-deleted after 90 days
  wrappedData: 'until-deleted';  // User controlled
  accountData: 'until-deleted';  // User controlled
}

export function sanitizeForSharing(wrapped: Wrapped): SanitizedWrapped {
  // Remove any PII or raw message content
  return {
    ...wrapped,
    insights: wrapped.insights.map(sanitizeInsight),
    highlights: [], // Don't share raw messages
  };
}
```

