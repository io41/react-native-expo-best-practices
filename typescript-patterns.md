# TypeScript Patterns for Expo/React Native

## Current TypeScript Landscape (December 2025)

| Version | Status | Notes |
|---------|--------|-------|
| **5.9.3** | Latest Stable | `--module node20`, improved editor support |
| **7.0** | Native Preview | Go-based compiler, 10x faster, `@typescript/native-preview` |

**TypeScript 7 Native Port**: Rewritten in Go (Project Corsa), 10x faster type-checking, 99.6% complete. Test with `npm install -D @typescript/native-preview`.

## Recommended tsconfig.json

### Minimal (Extends Expo Base)

```json
{
  "extends": "expo/tsconfig.base",
  "compilerOptions": {
    "strict": true,
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"]
    }
  },
  "include": [
    "**/*.ts",
    "**/*.tsx",
    ".expo/types/**/*.ts",
    "expo-env.d.ts"
  ]
}
```

**Note**: Expo's base does NOT include `strict: true`. Always add it.

### Full Strict Configuration

```json
{
  "extends": "expo/tsconfig.base",
  "compilerOptions": {
    // === Strict Mode (essential) ===
    "strict": true,

    // === Beyond Strict (recommended) ===
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noImplicitOverride": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "noPropertyAccessFromIndexSignature": true,

    // === Code Quality ===
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "forceConsistentCasingInFileNames": true,

    // === Path Aliases ===
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"],
      "@components/*": ["src/components/*"],
      "@hooks/*": ["src/hooks/*"],
      "@utils/*": ["src/utils/*"]
    }
  },
  "include": ["**/*.ts", "**/*.tsx", ".expo/types/**/*.ts", "expo-env.d.ts"],
  "exclude": ["node_modules", "babel.config.js", "metro.config.js"]
}
```

## Strict Mode Flags

| Flag | Effect |
|------|--------|
| `noImplicitAny` | No implicit `any` types |
| `strictNullChecks` | `null`/`undefined` are distinct |
| `strictFunctionTypes` | Contravariant function params |
| `useUnknownInCatchVariables` | Catch is `unknown`, not `any` |
| `noUncheckedIndexedAccess` | `arr[0]` returns `T | undefined` |
| `exactOptionalPropertyTypes` | `{ x?: string }` ≠ `{ x: string | undefined }` |

## Component Typing

```typescript
// ✅ Preferred: Inline props type
function Button({ label, onPress }: { label: string; onPress: () => void }) {
  return <Pressable onPress={onPress}><Text>{label}</Text></Pressable>;
}

// ✅ Also good: Separate interface for complex props
interface ProfileCardProps {
  user: User;
  onFollow?: () => void;
  variant?: 'compact' | 'full';
}

function ProfileCard({ user, onFollow, variant = 'full' }: ProfileCardProps) {
  // ...
}

// ❌ Avoid: React.FC (adds implicit children, less explicit)
const Button: React.FC<ButtonProps> = ({ label }) => { ... }
```

## Hook Typing

```typescript
interface UseCounterReturn {
  count: number;
  increment: () => void;
  decrement: () => void;
  reset: () => void;
}

function useCounter(initialValue = 0): UseCounterReturn {
  const [count, setCount] = useState(initialValue);

  const increment = useCallback(() => setCount(c => c + 1), []);
  const decrement = useCallback(() => setCount(c => c - 1), []);
  const reset = useCallback(() => setCount(initialValue), [initialValue]);

  return { count, increment, decrement, reset };
}
```

## Expo Router Typed Routes

Enable in `app.json`:

```json
{
  "expo": {
    "experiments": { "typedRoutes": true }
  }
}
```

Usage:

```typescript
import { Link, useLocalSearchParams } from 'expo-router';

// Autocomplete works for href
<Link href="/user/123" />
<Link href={{ pathname: '/user/[id]', params: { id: '123' } }} />

// Typed params
export default function UserScreen() {
  const { id } = useLocalSearchParams<'/user/[id]'>();
  // id is typed as string
}
```

## Zod for Runtime Validation

```typescript
import { z } from 'zod';

const UserSchema = z.object({
  id: z.string().uuid(),
  name: z.string().min(1),
  email: z.string().email(),
  createdAt: z.string().datetime(),
});

type User = z.infer<typeof UserSchema>;

// API response validation
async function fetchUser(id: string): Promise<User> {
  const response = await fetch(`/api/users/${id}`);
  const data = await response.json();
  return UserSchema.parse(data); // Throws if invalid
}

// Safe parsing (no throw)
const result = UserSchema.safeParse(data);
if (result.success) {
  const user = result.data;
} else {
  console.error(result.error.issues);
}
```

## Branded Types for IDs

```typescript
// Prevent ID mixups at compile time
declare const brand: unique symbol;
type Brand<T, B> = T & { [brand]: B };

type UserId = Brand<string, 'UserId'>;
type ProductId = Brand<string, 'ProductId'>;

const createUserId = (id: string): UserId => id as UserId;
const createProductId = (id: string): ProductId => id as ProductId;

function getUser(id: UserId): Promise<User> { ... }
function getProduct(id: ProductId): Promise<Product> { ... }

const userId = createUserId('abc123');
const productId = createProductId('xyz789');

getUser(userId);      // ✅
getUser(productId);   // ❌ Type error!
```

## Discriminated Unions for State

```typescript
type AsyncState<T> =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'success'; data: T }
  | { status: 'error'; error: Error };

function UserProfile({ state }: { state: AsyncState<User> }) {
  switch (state.status) {
    case 'idle':
      return null;
    case 'loading':
      return <ActivityIndicator />;
    case 'success':
      return <Text>{state.data.name}</Text>;
    case 'error':
      return <Text>Error: {state.error.message}</Text>;
  }
}
```

## Zustand with TypeScript

```typescript
import { create } from 'zustand';

interface AuthState {
  user: User | null;
  isLoading: boolean;
  login: (email: string, password: string) => Promise<void>;
  logout: () => void;
}

const useAuthStore = create<AuthState>((set) => ({
  user: null,
  isLoading: false,

  login: async (email, password) => {
    set({ isLoading: true });
    try {
      const user = await authService.login(email, password);
      set({ user, isLoading: false });
    } catch {
      set({ isLoading: false });
      throw new Error('Login failed');
    }
  },

  logout: () => set({ user: null }),
}));
```

## Context with Strict Types

```typescript
interface ThemeContextValue {
  theme: 'light' | 'dark';
  toggleTheme: () => void;
}

const ThemeContext = createContext<ThemeContextValue | null>(null);

function useTheme(): ThemeContextValue {
  const context = useContext(ThemeContext);
  if (!context) {
    throw new Error('useTheme must be used within ThemeProvider');
  }
  return context;
}
```

## TanStack Query with TypeScript

```typescript
import { useQuery, useMutation } from '@tanstack/react-query';

function useUser(userId: string) {
  return useQuery({
    queryKey: ['user', userId],
    queryFn: async (): Promise<User> => {
      const res = await fetch(`/api/users/${userId}`);
      if (!res.ok) throw new Error('Failed to fetch user');
      return UserSchema.parse(await res.json());
    },
  });
}

function useUpdateUser() {
  return useMutation({
    mutationFn: async (data: { id: string; name: string }) => {
      const res = await fetch(`/api/users/${data.id}`, {
        method: 'PATCH',
        body: JSON.stringify({ name: data.name }),
      });
      return UserSchema.parse(await res.json());
    },
  });
}
```

## Type Imports

```typescript
// ✅ Use type-only imports
import type { User, Product } from './types';
import { fetchUser } from './api';

// ✅ Inline type imports
import { type User, fetchUser } from './api';
```

## Error Handling

```typescript
// ✅ Use unknown in catch blocks (automatic with strict)
try {
  await riskyOperation();
} catch (error) {
  if (error instanceof ApiError) {
    handleApiError(error);
  } else if (error instanceof Error) {
    console.error(error.message);
  } else {
    console.error('Unknown error:', error);
  }
}
```

## ESLint Configuration

```javascript
// eslint.config.js (flat config)
import tseslint from '@typescript-eslint/eslint-plugin';
import tsParser from '@typescript-eslint/parser';

export default [
  {
    files: ['**/*.ts', '**/*.tsx'],
    languageOptions: {
      parser: tsParser,
      parserOptions: { project: './tsconfig.json' },
    },
    plugins: { '@typescript-eslint': tseslint },
    rules: {
      '@typescript-eslint/no-explicit-any': 'error',
      '@typescript-eslint/no-unused-vars': ['error', { argsIgnorePattern: '^_' }],
      '@typescript-eslint/consistent-type-imports': 'error',
      '@typescript-eslint/no-floating-promises': 'error',
    },
  },
];
```

## Quick Reference

| Pattern | Good | Bad |
|---------|------|-----|
| Type imports | `import type { User }` | `import { User }` (if type-only) |
| Optional props | `prop?: string` | `prop: string \| undefined` |
| Array access | `arr[0]` → `T \| undefined` | Trust array bounds |
| API data | Validate with Zod | Cast to type |
| Error handling | Check `instanceof` | Assume error type |
| IDs | Branded types | Plain strings |
| State | Discriminated unions | Boolean flags |
| Hooks | Explicit return types | Inferred complex types |

## Anti-Patterns

| Don't | Do Instead |
|-------|------------|
| Use `any` | Use `unknown` if truly unknown |
| Use `as` assertions | Validate with Zod or type guards |
| Use `!` non-null assertion | Handle nullability properly |
| Use `React.FC` | Function with typed props |
| Implicit complex returns | Explicit return types on hooks |
| Boolean flags for state | Discriminated unions |
