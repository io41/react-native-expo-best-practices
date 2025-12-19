# State Management Patterns

## Decision Framework

| State Type | Solution | Example |
|------------|----------|---------|
| Local UI | `useState` / `useReducer` | Form inputs, toggles, modals |
| Shared UI | React Context | Theme, locale, feature flags |
| Client-side global | **Zustand** | Auth, user preferences, cart |
| Server/API data | **TanStack Query** | Users, products, API responses |
| Complex business logic | Redux Toolkit | Large enterprise apps |

**Rule of thumb:** Use Zustand for client state, TanStack Query for server state.

## Zustand Patterns

### Basic Store

```typescript
// stores/counterStore.ts
import { create } from 'zustand';

interface CounterState {
  count: number;
  increment: () => void;
  decrement: () => void;
  reset: () => void;
}

export const useCounterStore = create<CounterState>((set) => ({
  count: 0,
  increment: () => set((state) => ({ count: state.count + 1 })),
  decrement: () => set((state) => ({ count: state.count - 1 })),
  reset: () => set({ count: 0 }),
}));
```

### Persisted Store (AsyncStorage)

```typescript
// stores/authStore.ts
import { create } from 'zustand';
import { persist, createJSONStorage } from 'zustand/middleware';
import AsyncStorage from '@react-native-async-storage/async-storage';

interface User {
  id: string;
  email: string;
  name: string;
}

interface AuthState {
  user: User | null;
  token: string | null;
  isAuthenticated: boolean;
  login: (user: User, token: string) => void;
  logout: () => void;
  updateUser: (updates: Partial<User>) => void;
}

export const useAuthStore = create<AuthState>()(
  persist(
    (set) => ({
      user: null,
      token: null,
      isAuthenticated: false,

      login: (user, token) => set({
        user,
        token,
        isAuthenticated: true
      }),

      logout: () => set({
        user: null,
        token: null,
        isAuthenticated: false
      }),

      updateUser: (updates) => set((state) => ({
        user: state.user ? { ...state.user, ...updates } : null,
      })),
    }),
    {
      name: 'auth-storage',
      storage: createJSONStorage(() => AsyncStorage),
    }
  )
);
```

### Secure Store (Sensitive Data)

```typescript
// stores/secureAuthStore.ts
import { create } from 'zustand';
import { persist, createJSONStorage, StateStorage } from 'zustand/middleware';
import * as SecureStore from 'expo-secure-store';

const secureStorage: StateStorage = {
  getItem: async (name) => {
    return await SecureStore.getItemAsync(name);
  },
  setItem: async (name, value) => {
    await SecureStore.setItemAsync(name, value);
  },
  removeItem: async (name) => {
    await SecureStore.deleteItemAsync(name);
  },
};

export const useSecureAuthStore = create(
  persist(
    (set) => ({
      token: null,
      setToken: (token: string) => set({ token }),
      clearToken: () => set({ token: null }),
    }),
    {
      name: 'secure-auth',
      storage: createJSONStorage(() => secureStorage),
    }
  )
);
```

### Slices Pattern (Large Stores)

```typescript
// stores/appStore.ts
import { create } from 'zustand';

interface UserSlice {
  user: User | null;
  setUser: (user: User) => void;
}

interface SettingsSlice {
  theme: 'light' | 'dark';
  setTheme: (theme: 'light' | 'dark') => void;
}

const createUserSlice = (set): UserSlice => ({
  user: null,
  setUser: (user) => set({ user }),
});

const createSettingsSlice = (set): SettingsSlice => ({
  theme: 'light',
  setTheme: (theme) => set({ theme }),
});

export const useAppStore = create<UserSlice & SettingsSlice>((...a) => ({
  ...createUserSlice(...a),
  ...createSettingsSlice(...a),
}));
```

### Using Zustand in Components

```tsx
// Selecting single value (recommended - prevents re-renders)
const count = useCounterStore((state) => state.count);

// Selecting action
const increment = useCounterStore((state) => state.increment);

// Selecting multiple values (creates new object each render)
// ❌ Avoid
const { count, increment } = useCounterStore();

// ✅ Better - use shallow equality
import { shallow } from 'zustand/shallow';
const { count, increment } = useCounterStore(
  (state) => ({ count: state.count, increment: state.increment }),
  shallow
);

// Or select individually
const count = useCounterStore((s) => s.count);
const increment = useCounterStore((s) => s.increment);
```

## TanStack Query Patterns

### Setup Provider

```tsx
// app/_layout.tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';

const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 5 * 60 * 1000, // 5 minutes
      gcTime: 10 * 60 * 1000,   // 10 minutes (formerly cacheTime)
      retry: 2,
      refetchOnWindowFocus: false, // Disable for mobile
    },
  },
});

export default function RootLayout() {
  return (
    <QueryClientProvider client={queryClient}>
      <Stack />
    </QueryClientProvider>
  );
}
```

### Basic Query

```typescript
// hooks/useUsers.ts
import { useQuery } from '@tanstack/react-query';
import { api } from '@/services/api/client';

interface User {
  id: string;
  name: string;
  email: string;
}

export function useUsers() {
  return useQuery({
    queryKey: ['users'],
    queryFn: async (): Promise<User[]> => {
      const response = await api.get('/users');
      return response.data;
    },
  });
}

// Usage
function UserList() {
  const { data: users, isLoading, error, refetch } = useUsers();

  if (isLoading) return <LoadingSpinner />;
  if (error) return <ErrorMessage error={error} />;

  return (
    <FlatList
      data={users}
      renderItem={({ item }) => <UserCard user={item} />}
      onRefresh={refetch}
    />
  );
}
```

### Query with Parameters

```typescript
// hooks/useUser.ts
export function useUser(userId: string) {
  return useQuery({
    queryKey: ['users', userId],
    queryFn: async () => {
      const response = await api.get(`/users/${userId}`);
      return response.data;
    },
    enabled: !!userId, // Don't fetch if no userId
  });
}
```

### Mutations

```typescript
// hooks/useCreateUser.ts
import { useMutation, useQueryClient } from '@tanstack/react-query';

interface CreateUserDTO {
  name: string;
  email: string;
}

export function useCreateUser() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: async (newUser: CreateUserDTO) => {
      const response = await api.post('/users', newUser);
      return response.data;
    },
    onSuccess: () => {
      // Invalidate and refetch users list
      queryClient.invalidateQueries({ queryKey: ['users'] });
    },
    onError: (error) => {
      console.error('Failed to create user:', error);
    },
  });
}

// Usage
function CreateUserForm() {
  const createUser = useCreateUser();

  const handleSubmit = (data: CreateUserDTO) => {
    createUser.mutate(data, {
      onSuccess: () => {
        router.back();
      },
    });
  };

  return (
    <Form onSubmit={handleSubmit}>
      {/* form fields */}
      <Button
        onPress={handleSubmit}
        disabled={createUser.isPending}
      >
        {createUser.isPending ? 'Creating...' : 'Create User'}
      </Button>
    </Form>
  );
}
```

### Optimistic Updates

```typescript
export function useUpdateUser() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: async ({ id, updates }: { id: string; updates: Partial<User> }) => {
      const response = await api.patch(`/users/${id}`, updates);
      return response.data;
    },
    onMutate: async ({ id, updates }) => {
      // Cancel outgoing refetches
      await queryClient.cancelQueries({ queryKey: ['users', id] });

      // Snapshot previous value
      const previousUser = queryClient.getQueryData(['users', id]);

      // Optimistically update
      queryClient.setQueryData(['users', id], (old: User) => ({
        ...old,
        ...updates,
      }));

      return { previousUser };
    },
    onError: (err, variables, context) => {
      // Rollback on error
      if (context?.previousUser) {
        queryClient.setQueryData(['users', variables.id], context.previousUser);
      }
    },
    onSettled: (data, error, variables) => {
      // Always refetch to ensure consistency
      queryClient.invalidateQueries({ queryKey: ['users', variables.id] });
    },
  });
}
```

### Infinite Queries (Pagination)

```typescript
export function useInfiniteUsers() {
  return useInfiniteQuery({
    queryKey: ['users', 'infinite'],
    queryFn: async ({ pageParam = 1 }) => {
      const response = await api.get(`/users?page=${pageParam}&limit=20`);
      return response.data;
    },
    getNextPageParam: (lastPage) => lastPage.nextPage ?? undefined,
    initialPageParam: 1,
  });
}

// Usage with FlashList
function InfiniteUserList() {
  const { data, fetchNextPage, hasNextPage, isFetchingNextPage } = useInfiniteUsers();

  const users = data?.pages.flatMap((page) => page.users) ?? [];

  return (
    <FlashList
      data={users}
      renderItem={({ item }) => <UserCard user={item} />}
      estimatedItemSize={80}
      onEndReached={() => {
        if (hasNextPage && !isFetchingNextPage) {
          fetchNextPage();
        }
      }}
      onEndReachedThreshold={0.5}
      ListFooterComponent={isFetchingNextPage ? <LoadingSpinner /> : null}
    />
  );
}
```

## Combining Zustand + TanStack Query

```typescript
// Auth token from Zustand, API calls with TanStack Query
export function useProtectedQuery<T>(
  queryKey: string[],
  queryFn: () => Promise<T>
) {
  const token = useAuthStore((s) => s.token);

  return useQuery({
    queryKey,
    queryFn,
    enabled: !!token,
  });
}

// API client with auth header
import axios from 'axios';
import { useAuthStore } from '@/stores/authStore';

export const api = axios.create({
  baseURL: process.env.EXPO_PUBLIC_API_URL,
});

api.interceptors.request.use((config) => {
  const token = useAuthStore.getState().token;
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});
```

## Anti-Patterns

| Don't | Do Instead |
|-------|------------|
| Store server data in Zustand | Use TanStack Query for server state |
| `useEffect` + `useState` for fetching | Use `useQuery` |
| Manual cache invalidation | Use `queryClient.invalidateQueries` |
| Destructure entire store | Select specific values with selectors |
| Store derived data | Compute in selectors or `useMemo` |
