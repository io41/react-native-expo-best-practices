# Convex Patterns for Expo

## Overview

Convex provides **full React Native/Expo parity** with web development. The same `convex/react` module works identically on mobile—`useQuery`, `useMutation`, `usePaginatedQuery`, and all auth helpers.

## Setup

**Required configuration:** Disable browser-only unsaved changes warning:

```typescript
// app/_layout.tsx
import { ConvexProvider, ConvexReactClient } from "convex/react";
import { Stack } from "expo-router";

const convex = new ConvexReactClient(process.env.EXPO_PUBLIC_CONVEX_URL!, {
  unsavedChangesWarning: false,  // Required for React Native
});

export default function RootLayout() {
  return (
    <ConvexProvider client={convex}>
      <Stack />
    </ConvexProvider>
  );
}
```

**Environment variables:** Use `EXPO_PUBLIC_` prefix (not `VITE_`).

## Type-Safe Schema

Running `bunx convex dev` generates types in `convex/_generated/`. Define a schema for full type inference:

```typescript
// convex/schema.ts
import { defineSchema, defineTable } from "convex/server";
import { v } from "convex/values";

export default defineSchema({
  messages: defineTable({
    text: v.string(),
    userId: v.id("users"),
    channelId: v.id("channels"),
    createdAt: v.number(),
  }).index("by_channel", ["channelId"]),

  users: defineTable({
    name: v.string(),
    email: v.string(),
  }),
});
```

**Using generated types in components:**

```typescript
import { Doc, Id } from "../convex/_generated/dataModel";

function MessageCard({ message }: { message: Doc<"messages"> }) {
  // Full autocomplete for message.text, message.userId, etc.
}

function ChannelView({ channelId }: { channelId: Id<"channels"> }) {
  // Type-safe document ID
}
```

**Inferring function return types:**

```typescript
import { FunctionReturnType } from "convex/server";
import { api } from "../convex/_generated/api";

type TasksData = FunctionReturnType<typeof api.tasks.get>;
```

## Queries and Mutations

Convex eliminates Redux/MobX for server-synced data. Every `useQuery` creates a WebSocket subscription with automatic updates.

```typescript
export default function TaskList() {
  const tasks = useQuery(api.tasks.get);

  if (tasks === undefined) {
    return <ActivityIndicator />;  // Loading state
  }

  return (
    <FlatList
      data={tasks}
      renderItem={({ item }) => <TaskItem task={item} />}
    />
  );
}
```

**Conditional queries** prevent unnecessary subscriptions:

```typescript
const userProfile = useQuery(
  api.users.getProfile,
  isLoggedIn ? { userId } : "skip"  // "skip" prevents backend call
);
```

## New API (Convex 1.31.0+)

Database methods now take table name as first argument:

```typescript
// Old API (deprecated but works)
await ctx.db.get(id);
await ctx.db.patch(id, { message: "Updated" });

// New API (December 2025+)
await ctx.db.get("messages", id);
await ctx.db.patch("messages", id, { message: "Updated" });
```

Run ESLint migration helper:
```bash
bunx eslint --fix --rule '@convex-dev/explicit-table-ids: error' .
```

## Optimistic Updates

For responsive UI despite network latency:

```typescript
const addTask = useMutation(api.tasks.create).withOptimisticUpdate(
  (localStore, args) => {
    const currentTasks = localStore.getQuery(api.tasks.get);
    if (currentTasks !== undefined) {
      localStore.setQuery(api.tasks.get, {}, [
        ...currentTasks,
        { _id: crypto.randomUUID(), text: args.text, isCompleted: false },
      ]);
    }
  },
);
```

## Authentication with Clerk

Clerk is the most documented auth option for Convex + Expo:

```typescript
import { ClerkProvider, useAuth } from "@clerk/clerk-expo";
import { ConvexProviderWithClerk } from "convex/react-clerk";

export default function RootLayout() {
  return (
    <ClerkProvider tokenCache={tokenCache} publishableKey={clerkKey}>
      <ConvexProviderWithClerk client={convex} useAuth={useAuth}>
        <App />
      </ConvexProviderWithClerk>
    </ClerkProvider>
  );
}
```

**Alternative auth options:**
- Auth0: `convex/react-auth0`
- Better Auth: `@convex-dev/better-auth` (requires Convex 1.25.0+)
- Convex Auth (beta): Native auth without external providers

## Offline Support

Convex **does not provide built-in offline sync**. Network blips are handled gracefully (mutations queue and retry), but true offline-first requires:

- **Replicache**: IndexedDB-based persistence with conflict resolution
- **Custom caching**: `@react-native-async-storage/async-storage`
- **Curvilinear** (alpha): Experimental Convex sync engine

## AI Assistant Integration

Convex has excellent AI/Claude integration:

**MCP Server setup:**
```bash
claude mcp add-json convex '{"type":"stdio","command":"bunx","args":["convex","mcp","start"]}'
```

**IDE rules files:**
- Cursor: `https://convex.link/convex_rules.mdc` → `.cursor/rules/`
- Universal: `https://convex.link/convex_rules.txt`
- LLM context: `https://www.convex.dev/llms.txt`

**Best practices for AI-assisted development:**
- Keep `bunx convex dev` running for continuous type generation
- Break changes into steps: Schema → Functions → React → Cleanup
- Create `convex_instructions.md` with project-specific context

## Validators (1.31.0+)

New validator methods for cleaner schemas:

```typescript
import { v } from "convex/values";

// Nullable fields
const schema = v.object({
  bio: v.nullable(v.string()),
});

// Object manipulation
const baseUser = v.object({ name: v.string(), email: v.string() });
const publicUser = baseUser.pick("name");           // Only name
const updateUser = baseUser.partial();              // All optional
const extendedUser = baseUser.extend({ role: v.string() });
```

## Essential Commands

```bash
# Initialize Convex in Expo project
bunx convex init

# Start dev server (generates types on file changes)
bunx convex dev

# Deploy to production
bunx convex deploy

# Add MCP to Claude Code
claude mcp add-json convex '{"type":"stdio","command":"bunx","args":["convex","mcp","start"]}'
```

## Anti-Patterns

| Don't | Do Instead |
|-------|------------|
| Use Redux for server data | Use Convex `useQuery` subscriptions |
| Skip schema definition | Define schema for full type inference |
| Forget `unsavedChangesWarning: false` | Always set for React Native |
| Use `VITE_` env prefix | Use `EXPO_PUBLIC_` prefix |
| Assume offline works | Plan for Replicache or custom caching |
| Use old `ctx.db.get(id)` API | Use new `ctx.db.get("table", id)` API |
