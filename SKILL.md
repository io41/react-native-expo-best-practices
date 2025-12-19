---
name: react-native-expo-best-practices
description: Use when building React Native or Expo mobile applications
---

# React Native & Expo Best Practices

## Overview

Production-ready patterns for Expo SDK 54+ and React Native 0.81+. New Architecture is now **default and required** - Legacy Architecture support ends with SDK 54.

## Current Stable Versions (December 2025)

| Technology | Version | Notes |
|------------|---------|-------|
| Expo SDK | 54 | Current stable, RN 0.81 + React 19.1 |
| React Native | 0.83 | Latest stable, includes React 19.2 |
| React | 19.2 | New `<Activity>` and `useEffectEvent` APIs |
| TypeScript | 5.9.x | Stable; 7.0 native preview available (10x faster) |
| Expo Router | 6.x | File-based routing |
| NativeWind | 4.1.x | Production; v5 preview requires New Arch + Tailwind v4 |

## When to Apply

- Starting new Expo/React Native projects
- Upgrading SDK versions
- Implementing navigation, state, or animations
- Styling with NativeWind/Tailwind CSS
- Reviewing React Native pull requests
- Performance optimization

## Quick Start

```bash
# New project
npx create-expo-app@latest my-app

# Install recommended deps
npx expo install expo-image react-native-reanimated react-native-gesture-handler react-native-safe-area-context nativewind zustand @tanstack/react-query react-hook-form zod
```

## Project Structure

```
my-app/
├── app/                    # Routes ONLY (Expo Router)
│   ├── _layout.tsx
│   ├── index.tsx
│   ├── (tabs)/             # Route groups
│   └── (auth)/
├── components/             # Reusable UI
│   ├── ui/                 # Base components
│   └── forms/
├── hooks/                  # Custom React hooks
├── services/               # API and external services
├── stores/                 # Zustand stores
├── utils/                  # Helper functions
├── types/                  # TypeScript types
└── assets/                 # Static assets
```

**Key rules:**
- `app/` contains routes ONLY - components, hooks, utils go elsewhere
- Use route groups `(auth)`, `(tabs)` for organization without affecting URLs
- Avoid nesting deeper than 3 levels

## Recommended Dependencies

```json
{
  "expo": "~54.0.0",
  "expo-router": "~6.0.0",
  "expo-image": "~2.0.0",
  "expo-localization": "~16.0.0",
  "react": "19.1.0",
  "react-native": "0.81.x",
  "react-native-reanimated": "~4.0.0",
  "react-native-gesture-handler": "~2.21.0",
  "react-native-safe-area-context": "~5.4.0",
  "nativewind": "~4.1.0",        // v5 preview: "nativewind@preview"
  "zustand": "~5.0.0",
  "@tanstack/react-query": "~5.62.0",
  "react-hook-form": "~7.54.0",
  "zod": "~3.24.0",
  "i18next": "~25.0.0",
  "react-i18next": "~15.0.0",
  "convex": "~1.31.0"
}
```

## TypeScript Essentials

**Always extend Expo's base and enable strict mode:**

```json
{
  "extends": "expo/tsconfig.base",
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "baseUrl": ".",
    "paths": { "@/*": ["src/*"] }
  },
  "include": ["**/*.ts", "**/*.tsx", ".expo/types/**/*.ts", "expo-env.d.ts"]
}
```

**Key rules:**
- Always `strict: true` (Expo base doesn't include it)
- Use `noUncheckedIndexedAccess` for safer array access
- Validate API responses with Zod
- Use branded types for IDs (`UserId`, `ProductId`)
- Prefer `type` over `interface` unless extensibility needed

## State Management Decision

| Complexity | Solution |
|------------|----------|
| Local component | `useState` / `useReducer` |
| Shared UI state | React Context |
| App-wide state | **Zustand** (recommended) |
| Server/API data | **TanStack Query** |
| Complex logic | Redux Toolkit |

## Internationalization (i18n)

**Recommended stack:** expo-localization + react-i18next

```typescript
// i18n.ts
import i18n from 'i18next';
import { initReactI18next } from 'react-i18next';
import * as Localization from 'expo-localization';

i18n.use(initReactI18next).init({
  compatibilityJSON: 'v3', // Required for React Native
  resources: {
    en: { translation: require('./locales/en.json') },
    es: { translation: require('./locales/es.json') },
  },
  lng: Localization.getLocales()[0].languageCode,
  fallbackLng: 'en',
  interpolation: { escapeValue: false },
});
```

**Key rules:**
- Use `screen.component.key` naming (e.g., `profile.form.firstName.label`)
- Enable type-safe keys via module augmentation (see `i18n-patterns.md`)
- Use `paddingStart`/`paddingEnd` instead of `Left`/`Right` for RTL support
- RTL direction changes require app restart

## Convex Backend

Convex provides full React Native parity with web. Same `useQuery`, `useMutation`, `usePaginatedQuery` hooks.

```typescript
// app/_layout.tsx
import { ConvexProvider, ConvexReactClient } from "convex/react";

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

**Key rules:**
- Always set `unsavedChangesWarning: false` for React Native
- Use `EXPO_PUBLIC_` prefix for env vars (not `VITE_`)
- Define schema in `convex/schema.ts` for full type inference
- Use new API: `ctx.db.get("table", id)` not `ctx.db.get(id)`
- No built-in offline sync—use Replicache if needed

## Essential Patterns

### Expo Router Layout with SafeAreaProvider

```tsx
// app/_layout.tsx
import { Stack } from 'expo-router';
import { SafeAreaProvider } from 'react-native-safe-area-context';

export default function RootLayout() {
  return (
    <SafeAreaProvider>
      <Stack>
        <Stack.Screen name="(tabs)" options={{ headerShown: false }} />
        <Stack.Screen name="modal" options={{ presentation: 'modal' }} />
      </Stack>
    </SafeAreaProvider>
  );
}
```

### Navigation

```tsx
import { Link, router } from 'expo-router';

// Declarative
<Link href="/profile/123">View Profile</Link>

// Imperative
router.push('/settings');
router.replace('/login');
router.back();
```

### Safe Area Handling

**Always use `react-native-safe-area-context`** (React Native's built-in `SafeAreaView` is deprecated):

```tsx
// Basic SafeAreaView usage
import { SafeAreaView } from 'react-native-safe-area-context';

function Screen() {
  return (
    <SafeAreaView style={{ flex: 1 }}>
      {/* Content respects notches and home indicators */}
    </SafeAreaView>
  );
}

// Control which edges apply insets
<SafeAreaView edges={['top', 'left', 'right']}> {/* Exclude bottom */}

// Use hook for granular control
import { useSafeAreaInsets } from 'react-native-safe-area-context';

function FloatingButton() {
  const insets = useSafeAreaInsets();
  return (
    <View style={{ paddingBottom: Math.max(insets.bottom, 16) }}>
      <Button title="Action" />
    </View>
  );
}
```

### Zustand Store

```typescript
import { create } from 'zustand';
import { persist, createJSONStorage } from 'zustand/middleware';
import AsyncStorage from '@react-native-async-storage/async-storage';

export const useAuthStore = create(
  persist(
    (set) => ({
      user: null,
      login: (user, token) => set({ user, token, isAuthenticated: true }),
      logout: () => set({ user: null, token: null, isAuthenticated: false }),
    }),
    { name: 'auth-storage', storage: createJSONStorage(() => AsyncStorage) }
  )
);
```

## Anti-Patterns

| Don't | Do Instead |
|-------|------------|
| Use `SafeAreaView` from react-native | Use `SafeAreaView` from `react-native-safe-area-context` |
| Use `Image` from react-native | Use `expo-image` |
| Use FlatList for large lists | Use `@shopify/flash-list` |
| Use `any` types | Enable strict TypeScript |
| Use `latest` image tags | Pin specific versions |
| Skip resource limits on K8s | Always set requests/limits |
| Use `time.Sleep` for sync | Use condition-based waiting |
| Hardcode strings in JSX | Use `t('key')` with i18next |
| Use `paddingLeft`/`Right` | Use `paddingStart`/`End` for RTL |
| Match text in E2E tests | Use `testID` for locale-agnostic tests |
| Use Redux for Convex data | Use Convex `useQuery` subscriptions |
| Skip Convex schema | Define schema for type inference |
| Use `VITE_` env prefix | Use `EXPO_PUBLIC_` for Expo |
| Mix StyleSheet.create with NativeWind | Use `className` for all NativeWind styling |
| Use NativeWind v5 in production | Use v4.1.x (v5 is preview only) |
| Name file `nativewind.d.ts` | Name it `nativewind-env.d.ts` |

## SDK 54 Changes

1. **Precompiled iOS builds** - Clean builds ~10s instead of ~120s
2. **expo-file-system** - Import from `expo-file-system` (not `/next`)
3. **Android edge-to-edge** - Enabled by default, cannot disable
4. **New Architecture** - Required, Legacy support ending

## app.json Essentials

```json
{
  "expo": {
    "newArchEnabled": true,
    "experiments": { "typedRoutes": true },
    "plugins": ["expo-router"]
  }
}
```

## Detailed References

For comprehensive patterns, see:
- `typescript-patterns.md` - Strict config, Zod validation, branded types, component typing
- `expo-router-patterns.md` - File conventions, layouts, navigation
- `state-management.md` - Zustand and TanStack Query patterns
- `performance.md` - Optimization, animations, bundle size
- `i18n-patterns.md` - Internationalization, RTL support, type-safe keys, testing
- `convex-patterns.md` - Convex setup, queries, mutations, auth, optimistic updates
- `nativewind-patterns.md` - NativeWind v4/v5 setup, styling, dark mode, migration

## Verification Checklist

- [ ] SafeAreaProvider wraps app root in `_layout.tsx`
- [ ] Using `SafeAreaView` from `react-native-safe-area-context` (NOT from `react-native`)
- [ ] New Architecture enabled (`newArchEnabled: true`)
- [ ] Typed routes enabled (`experiments.typedRoutes: true`)
- [ ] TypeScript strict mode enabled
- [ ] `tsc --noEmit` passes with zero errors
- [ ] API responses validated with Zod
- [ ] Using expo-image, not Image
- [ ] Using FlashList for long lists
- [ ] Zustand for client state, TanStack Query for server state
- [ ] No `any` types without justification
- [ ] All screens handle loading/error/empty states
- [ ] i18n: Type-safe translation keys via module augmentation
- [ ] i18n: RTL-friendly styles (paddingStart/End, not Left/Right)
- [ ] i18n: No hardcoded strings in JSX (use `t()` function)
- [ ] Convex: `unsavedChangesWarning: false` in client config
- [ ] Convex: Schema defined for type inference
- [ ] Convex: Using new `ctx.db.get("table", id)` API
- [ ] NativeWind: Using v4.1.x for production (v5 is preview only)
- [ ] NativeWind: nativewind-env.d.ts exists (NOT nativewind.d.ts)
- [ ] NativeWind: Metro config uses `withNativeWind()` wrapper
- [ ] NativeWind: tailwind.config.js includes nativewind preset
