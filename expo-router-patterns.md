# Expo Router Patterns (v6.x)

## File-Based Routing Structure

```
app/
├── _layout.tsx          # Root layout
├── index.tsx            # Home route (/)
├── about.tsx            # Static route (/about)
├── [id].tsx             # Dynamic route (/123, /abc)
├── [...rest].tsx        # Catch-all route
├── +not-found.tsx       # 404 handler
├── +html.tsx            # HTML customization (web)
├── (tabs)/              # Route group (no URL impact)
│   ├── _layout.tsx      # Tab navigator
│   ├── index.tsx        # First tab (/)
│   └── settings.tsx     # Settings tab (/settings)
├── (auth)/              # Auth group
│   ├── _layout.tsx
│   ├── login.tsx        # /login
│   └── register.tsx     # /register
└── profile/
    ├── index.tsx        # /profile
    ├── [userId].tsx     # /profile/123
    └── settings/
        └── index.tsx    # /profile/settings
```

## Route Conventions

| Pattern | Meaning | Example URL |
|---------|---------|-------------|
| `index.tsx` | Default route for directory | `/` or `/profile` |
| `[param].tsx` | Dynamic segment | `/user/123` |
| `[...rest].tsx` | Catch-all segments | `/docs/a/b/c` |
| `(group)/` | Route group (no URL) | Organize without affecting path |
| `_layout.tsx` | Layout wrapper | Persistent UI, navigation config |
| `+not-found.tsx` | 404 page | Unmatched routes |
| `+html.tsx` | Custom HTML wrapper | Web-only customization |

## Layout Patterns

### Root Layout with Fonts

```tsx
// app/_layout.tsx
import { Stack } from 'expo-router';
import { useFonts } from 'expo-font';
import * as SplashScreen from 'expo-splash-screen';
import { useEffect } from 'react';

SplashScreen.preventAutoHideAsync();

export default function RootLayout() {
  const [fontsLoaded] = useFonts({
    'Inter-Regular': require('../assets/fonts/Inter-Regular.ttf'),
  });

  useEffect(() => {
    if (fontsLoaded) {
      SplashScreen.hideAsync();
    }
  }, [fontsLoaded]);

  if (!fontsLoaded) return null;

  return (
    <Stack>
      <Stack.Screen name="(tabs)" options={{ headerShown: false }} />
      <Stack.Screen name="modal" options={{ presentation: 'modal' }} />
    </Stack>
  );
}
```

### Tab Navigator Layout

```tsx
// app/(tabs)/_layout.tsx
import { Tabs } from 'expo-router';
import { Ionicons } from '@expo/vector-icons';

export default function TabLayout() {
  return (
    <Tabs screenOptions={{ tabBarActiveTintColor: '#007AFF' }}>
      <Tabs.Screen
        name="index"
        options={{
          title: 'Home',
          tabBarIcon: ({ color, size }) => (
            <Ionicons name="home" size={size} color={color} />
          ),
        }}
      />
      <Tabs.Screen
        name="settings"
        options={{
          title: 'Settings',
          tabBarIcon: ({ color, size }) => (
            <Ionicons name="settings" size={size} color={color} />
          ),
        }}
      />
    </Tabs>
  );
}
```

### Auth-Protected Layout

```tsx
// app/(auth)/_layout.tsx
import { Redirect, Stack } from 'expo-router';
import { useAuthStore } from '@/stores/authStore';

export default function AuthLayout() {
  const isAuthenticated = useAuthStore((s) => s.isAuthenticated);

  if (!isAuthenticated) {
    return <Redirect href="/login" />;
  }

  return <Stack />;
}
```

## Navigation Patterns

### Declarative Navigation (Link)

```tsx
import { Link } from 'expo-router';

// Simple link
<Link href="/about">About</Link>

// With dynamic params
<Link href="/user/123">View User</Link>

// With typed params
<Link href={{ pathname: '/user/[id]', params: { id: 'bacon' } }}>
  View User
</Link>

// Replace instead of push
<Link href="/login" replace>Login</Link>

// As child (wrap custom component)
<Link href="/profile" asChild>
  <Pressable>
    <Text>Profile</Text>
  </Pressable>
</Link>
```

### Imperative Navigation (router)

```tsx
import { router } from 'expo-router';

// Push new screen
router.push('/settings');

// Replace current screen
router.replace('/login');

// Go back
router.back();

// Dismiss modals until reaching path
router.dismissTo('/home');

// Navigate with params
router.push({
  pathname: '/user/[id]',
  params: { id: '123' },
});

// Check if can go back
if (router.canGoBack()) {
  router.back();
}
```

### Reading Route Params

```tsx
import { useLocalSearchParams, useGlobalSearchParams } from 'expo-router';

// Type-safe params (recommended)
const { id } = useLocalSearchParams<{ id: string }>();

// Multiple params
const { userId, postId } = useLocalSearchParams<{
  userId: string;
  postId: string;
}>();

// Global params (shared across nested navigators)
const params = useGlobalSearchParams();
```

## TypeScript Integration

### Enable Typed Routes

```json
// app.json
{
  "expo": {
    "experiments": {
      "typedRoutes": true
    }
  }
}
```

### Generated Types

After enabling, routes are typed automatically:

```tsx
import { router } from 'expo-router';

// ✅ Valid - route exists
router.push('/settings');

// ❌ Error - route doesn't exist
router.push('/nonexistent');

// ✅ Params are typed
router.push({ pathname: '/user/[id]', params: { id: '123' } });
```

## Modal Patterns

### Present as Modal

```tsx
// app/_layout.tsx
<Stack.Screen
  name="modal"
  options={{
    presentation: 'modal',
    headerShown: false,
  }}
/>

// Navigate to modal
router.push('/modal');

// Dismiss modal
router.back();
// or
router.dismissTo('/home');
```

### Full-Screen Modal

```tsx
<Stack.Screen
  name="fullscreen-modal"
  options={{
    presentation: 'fullScreenModal',
    animation: 'slide_from_bottom',
  }}
/>
```

## Deep Linking

### Configure Scheme

```json
// app.json
{
  "expo": {
    "scheme": "myapp"
  }
}
```

### Handle Deep Links

Deep links automatically work with file-based routes:
- `myapp://profile/123` → `app/profile/[id].tsx`
- `myapp://settings` → `app/settings.tsx`

## Best Practices

1. **Keep `app/` for routes only** - Components, hooks, utils go in separate directories
2. **Use route groups for organization** - `(auth)`, `(tabs)`, `(onboarding)`
3. **Avoid deep nesting** - More than 3 levels becomes hard to manage
4. **Use meaningful paths** - `/settings/account` not `/settings/screen1`
5. **TypeScript for params** - Enable typed routes in app.json
6. **Prefer Link over router.push** - More accessible, supports web better
7. **Use layouts for shared UI** - Headers, tab bars, auth checks

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| Putting components in `app/` | Move to `components/` |
| Deep nesting (4+ levels) | Flatten with route groups |
| Hardcoding paths | Use typed routes |
| Missing `_layout.tsx` | Add layout for navigation config |
| Using `useNavigation` | Use `router` from expo-router |
