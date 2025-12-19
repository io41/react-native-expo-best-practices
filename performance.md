# Performance Best Practices

## Component Optimization

### React.memo for Expensive Components

```tsx
import { memo } from 'react';

interface ListItemProps {
  item: Item;
  onPress: (id: string) => void;
}

// Memoize to prevent re-renders when parent re-renders
const ListItem = memo(function ListItem({ item, onPress }: ListItemProps) {
  return (
    <Pressable onPress={() => onPress(item.id)}>
      <Text>{item.title}</Text>
    </Pressable>
  );
});

// Custom comparison for complex props
const ExpensiveItem = memo(
  function ExpensiveItem({ data, config }) {
    // Expensive render
  },
  (prevProps, nextProps) => {
    return prevProps.data.id === nextProps.data.id;
  }
);
```

### useMemo for Expensive Computations

```tsx
import { useMemo } from 'react';

function ProductList({ products, filters }) {
  // Only recompute when products or filters change
  const filteredProducts = useMemo(() => {
    return products
      .filter((p) => p.category === filters.category)
      .sort((a, b) => b.rating - a.rating);
  }, [products, filters]);

  return <FlatList data={filteredProducts} />;
}
```

### useCallback for Stable Function References

```tsx
import { useCallback } from 'react';

function ParentComponent() {
  // Stable reference - won't cause child re-renders
  const handlePress = useCallback((id: string) => {
    console.log('Pressed:', id);
  }, []);

  return <ChildList onItemPress={handlePress} />;
}
```

### Avoid Anonymous Functions in Render

```tsx
// ❌ Bad - creates new function every render
<Pressable onPress={() => handlePress(item.id)}>

// ✅ Good - stable reference with useCallback
const handleItemPress = useCallback((id: string) => {
  handlePress(id);
}, [handlePress]);

<Pressable onPress={handleItemPress}>

// ✅ Also good - bind in parent
<ListItem onPress={handlePress} itemId={item.id} />
```

## List Virtualization

### Use FlashList for Large Lists

```tsx
import { FlashList } from '@shopify/flash-list';

function ProductGrid({ products }: { products: Product[] }) {
  return (
    <FlashList
      data={products}
      renderItem={({ item }) => <ProductCard product={item} />}
      estimatedItemSize={200} // Required - average item height
      numColumns={2}
      keyExtractor={(item) => item.id}
      // Performance optimizations
      drawDistance={500} // Pre-render items 500px ahead
      overrideItemLayout={(layout, item, index, maxColumns) => {
        // Fixed size items render faster
        layout.size = 200;
      }}
    />
  );
}
```

### FlashList vs FlatList

| Feature | FlashList | FlatList |
|---------|-----------|----------|
| Cell recycling | Yes | No |
| Memory usage | Lower | Higher |
| Scroll perf | Better | Good |
| Setup | Requires estimatedItemSize | Works out of box |

**Rule:** Use FlashList for 50+ items, FlatList for smaller lists.

### Optimizing List Items

```tsx
// Separate item component (helps React's reconciliation)
const ProductCard = memo(function ProductCard({ product }: { product: Product }) {
  return (
    <View style={styles.card}>
      <Image source={{ uri: product.image }} style={styles.image} />
      <Text style={styles.title}>{product.title}</Text>
      <Text style={styles.price}>${product.price}</Text>
    </View>
  );
});

// Avoid inline styles in list items
const styles = StyleSheet.create({
  card: { padding: 16, backgroundColor: '#fff' },
  image: { width: 100, height: 100 },
  title: { fontSize: 16, fontWeight: '600' },
  price: { fontSize: 14, color: '#666' },
});
```

## Image Optimization

### Use expo-image

```tsx
import { Image } from 'expo-image';

// Optimized image loading
<Image
  source={{ uri: imageUrl }}
  style={{ width: 200, height: 200 }}
  contentFit="cover"
  placeholder={blurhash} // Show blur while loading
  transition={200} // Fade in duration
  cachePolicy="memory-disk" // Cache aggressively
/>
```

### Blurhash Placeholders

```tsx
// Generate blurhash on server, store with image metadata
const blurhash = 'L6PZfSi_.AyE_3t7t7R**0o#DgR4';

<Image
  source={{ uri: product.imageUrl }}
  placeholder={product.blurhash}
  transition={300}
/>
```

### Image Preloading

```tsx
import { Image } from 'expo-image';

// Preload images before they're needed
useEffect(() => {
  const imagesToPreload = products.map((p) => p.imageUrl);
  Image.prefetch(imagesToPreload);
}, [products]);
```

## Animations with Reanimated

### Worklet-Based Animations (UI Thread)

```tsx
import Animated, {
  useAnimatedStyle,
  useSharedValue,
  withSpring,
  withTiming,
} from 'react-native-reanimated';

function AnimatedCard() {
  const scale = useSharedValue(1);
  const opacity = useSharedValue(1);

  // Runs on UI thread - no JS bridge overhead
  const animatedStyle = useAnimatedStyle(() => ({
    transform: [{ scale: scale.value }],
    opacity: opacity.value,
  }));

  const handlePressIn = () => {
    scale.value = withSpring(0.95);
  };

  const handlePressOut = () => {
    scale.value = withSpring(1);
  };

  return (
    <Pressable onPressIn={handlePressIn} onPressOut={handlePressOut}>
      <Animated.View style={[styles.card, animatedStyle]}>
        {/* content */}
      </Animated.View>
    </Pressable>
  );
}
```

### Gesture-Driven Animations

```tsx
import { Gesture, GestureDetector } from 'react-native-gesture-handler';
import Animated, {
  useAnimatedStyle,
  useSharedValue,
  withSpring,
} from 'react-native-reanimated';

function DraggableCard() {
  const translateX = useSharedValue(0);
  const translateY = useSharedValue(0);

  const gesture = Gesture.Pan()
    .onUpdate((e) => {
      translateX.value = e.translationX;
      translateY.value = e.translationY;
    })
    .onEnd(() => {
      translateX.value = withSpring(0);
      translateY.value = withSpring(0);
    });

  const animatedStyle = useAnimatedStyle(() => ({
    transform: [
      { translateX: translateX.value },
      { translateY: translateY.value },
    ],
  }));

  return (
    <GestureDetector gesture={gesture}>
      <Animated.View style={[styles.card, animatedStyle]}>
        {/* content */}
      </Animated.View>
    </GestureDetector>
  );
}
```

### Animation Best Practices

```tsx
// ✅ Use worklets for calculations
const clamp = (value: number, min: number, max: number) => {
  'worklet';
  return Math.min(Math.max(value, min), max);
};

// ✅ Derive values in worklets
const animatedStyle = useAnimatedStyle(() => {
  const clampedScale = clamp(scale.value, 0.5, 1.5);
  return { transform: [{ scale: clampedScale }] };
});

// ❌ Avoid - triggers JS bridge
const animatedStyle = useAnimatedStyle(() => {
  console.log(scale.value); // Don't do this
  return { transform: [{ scale: scale.value }] };
});
```

## Bundle Size Optimization

### Analyze Bundle

```bash
# Export with source maps
npx expo export --dump-sourcemap

# Analyze
npx source-map-explorer dist/_expo/static/js/*.js
```

### Tree Shaking Imports

```tsx
// ❌ Bad - imports entire library
import { format, parse, addDays } from 'date-fns';

// ✅ Good - tree-shakeable imports
import format from 'date-fns/format';
import parse from 'date-fns/parse';
import addDays from 'date-fns/addDays';

// ✅ Also good for lodash
import debounce from 'lodash/debounce';
```

### Lazy Loading Screens

```tsx
import { lazy, Suspense } from 'react';

// Lazy load heavy screens
const HeavyScreen = lazy(() => import('./HeavyScreen'));

function App() {
  return (
    <Suspense fallback={<LoadingSpinner />}>
      <HeavyScreen />
    </Suspense>
  );
}
```

## Startup Performance

### Reduce Initial Bundle

- Lazy load features not needed on startup
- Use dynamic imports for heavy dependencies
- Defer non-critical initialization

### Splash Screen Management

```tsx
import * as SplashScreen from 'expo-splash-screen';

// Prevent auto-hide
SplashScreen.preventAutoHideAsync();

export default function App() {
  const [isReady, setIsReady] = useState(false);

  useEffect(() => {
    async function prepare() {
      // Load fonts, fetch initial data
      await loadFonts();
      await fetchUserData();
      setIsReady(true);
    }
    prepare();
  }, []);

  useEffect(() => {
    if (isReady) {
      SplashScreen.hideAsync();
    }
  }, [isReady]);

  if (!isReady) return null;

  return <App />;
}
```

## Performance Checklist

- [ ] Using FlashList for lists with 50+ items
- [ ] Using expo-image instead of Image
- [ ] Memoizing expensive components with React.memo
- [ ] Using useCallback for event handlers passed to children
- [ ] Using useMemo for expensive computations
- [ ] Animations use Reanimated (UI thread)
- [ ] No console.log in production
- [ ] Tree-shaking imports (lodash, date-fns)
- [ ] Splash screen managed properly
- [ ] Bundle size analyzed and optimized

## Anti-Patterns

| Don't | Do Instead |
|-------|------------|
| Inline styles in lists | StyleSheet.create |
| Anonymous functions in JSX | useCallback |
| FlatList for 100+ items | FlashList |
| `Image` from react-native | `expo-image` |
| Animated API | Reanimated |
| console.log in production | Remove or use __DEV__ guard |
| Import entire libraries | Tree-shakeable imports |
