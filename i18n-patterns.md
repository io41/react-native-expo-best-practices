# Internationalization Patterns

## Recommended Stack

**expo-localization + react-i18next** is the production-ready combination:
- expo-localization: Device locale detection (bridge to native APIs)
- react-i18next: Translation management (6.3M weekly npm downloads)

| Library | Bundle Size | Notes |
|---------|-------------|-------|
| react-i18next | ~22.2 kB | De facto standard, excellent ecosystem |
| LinguiJS | ~10.4 kB | 50% smaller, macro-based, requires SDK 52+ |
| Intlayer | - | AI-powered, less stable on RN (watch only) |

## Basic Setup

```typescript
// i18n.ts
import i18n from 'i18next';
import { initReactI18next } from 'react-i18next';
import * as Localization from 'expo-localization';

const resources = {
  en: { translation: require('./locales/en.json') },
  es: { translation: require('./locales/es.json') },
};

i18n.use(initReactI18next).init({
  compatibilityJSON: 'v3', // Required for React Native
  resources,
  lng: Localization.getLocales()[0].languageCode,
  fallbackLng: 'en',
  interpolation: { escapeValue: false },
});

export default i18n;
```

## Project Structure

```
src/i18n/
├── index.ts
├── locales/
│   ├── en/
│   │   ├── common.json
│   │   ├── auth.json
│   │   └── settings.json
│   ├── de/
│   │   ├── common.json
│   │   ├── auth.json
│   │   └── settings.json
```

**Key naming convention:** `screen.component.key`
- `profile.form.firstName.label` tells translators exactly where string appears
- Avoid nesting deeper than 3 levels

## TypeScript Type-Safe Keys

Module augmentation provides autocomplete and compile-time validation:

```typescript
// @types/i18next.d.ts
import "i18next";
import en from "../locales/en.json";

declare module "i18next" {
  interface CustomTypeOptions {
    defaultNS: "translation";
    resources: { translation: typeof en };
    returnNull: false;
  }
}
```

For JSON files (no `as const`), generate types automatically:

```bash
npx i18next-resources-for-ts interface -i ./locales/en -o ./@types/resources.d.ts
```

## Dynamic Locale Switching

Context-based pattern for runtime language changes:

```typescript
const I18nContext = createContext(undefined);

export function I18nProvider({ children }) {
  const [locale, setLocale] = useState(null);

  const updateLocale = async (newLocale) => {
    await AsyncStorage.setItem('app_locale', newLocale);
    i18next.changeLanguage(newLocale);
    setLocale(newLocale);
  };

  useEffect(() => {
    AsyncStorage.getItem('app_locale').then(stored => {
      const lang = stored || Localization.getLocales()[0].languageCode;
      i18next.changeLanguage(lang);
      setLocale(lang);
    });
  }, []);

  return (
    <I18nContext.Provider value={{ locale, setLocale: updateLocale }}>
      {children}
    </I18nContext.Provider>
  );
}
```

## RTL Language Support

Configure in `app.json`:

```json
{
  "expo": {
    "extra": { "supportsRTL": true },
    "plugins": ["expo-localization"]
  }
}
```

**Styling for RTL:**
- Use `paddingStart`/`paddingEnd` instead of `paddingLeft`/`paddingRight`
- Use `marginStart`/`marginEnd` instead of `marginLeft`/`marginRight`
- Flexbox `row` reverses automatically in RTL

```typescript
// Manual icon flipping
const ArrowIcon = () => {
  const isRTL = I18nManager.isRTL;
  return (
    <Icon
      name="arrow-forward"
      style={{ transform: [{ scaleX: isRTL ? -1 : 1 }] }}
    />
  );
};
```

**Important:** RTL changes require app restart:
```typescript
I18nManager.forceRTL(true);
Updates.reloadAsync(); // Notify user first
```

## Pluralization

i18next native suffix format:

```json
{
  "item_one": "{{count}} item",
  "item_other": "{{count}} items",
  "item_zero": "No items"
}
```

For complex grammatical requirements (Russian, Arabic), use ICU MessageFormat:

```bash
npm install i18next-icu
```

## Testing

Testing-specific configuration:

```typescript
// i18nForTests.ts
import i18n from 'i18next';
import { initReactI18next } from 'react-i18next';

i18n.use(initReactI18next).init({
  lng: 'en',
  resources: { en: { common: require('./locales/en/common.json') } },
});

// In tests
const wrapper = ({ children }) => (
  <I18nextProvider i18n={i18n}>{children}</I18nextProvider>
);

test('renders translated text', () => {
  render(<MyComponent />, { wrapper });
  expect(screen.getByText('Welcome!')).toBeInTheDocument();
});
```

**Detecting missing translations:**

```bash
# i18next-parser extracts keys from source
npx i18next-parser

# @lingual/i18n-check validates translations
yarn i18n-check --locales locales/ -s en-US -u src/ -f i18next -o missingKeys unused
```

**E2E testing:** Use `testID` props instead of text matching for locale-agnostic tests.

## Translation Management Systems

| Platform | Key Feature |
|----------|-------------|
| Crowdin | OTA updates via `@crowdin/ota-client` |
| Lokalise | GitHub Actions with `lokalise-pull-action` |
| Phrase | Enterprise-grade workflows |

CI/CD sync workflow:

```yaml
name: Sync Translations
on:
  push:
    branches: [main]
jobs:
  sync:
    runs-on: ubuntu-latest
    steps:
      - uses: lokalise/lokalise-pull-action@v4
        with:
          api_token: ${{ secrets.LOKALISE_API_TOKEN }}
          project_id: ${{ vars.LOKALISE_PROJECT_ID }}
          translations_path: src/i18n/locales
          file_format: json
```

## Expo SDK 52+ Specifics

expo-localization config plugin for per-app language settings:

```json
{
  "plugins": [
    ["expo-localization", {
      "supportedLocales": {
        "ios": ["en", "ar", "he", "ja"],
        "android": ["en", "ar", "he", "ja"]
      }
    }]
  ]
}
```

**Hooks available:**
- `useLocales()` - triggers re-render on OS settings change
- `useCalendars()` - calendar format detection
- `getLocales()` / `getCalendars()` - synchronous access

**Note:** Expo Router doesn't support localized routes like `/en/about` - handle translations at component level.

## ESLint Validation

```javascript
// eslint.config.js
{
  plugins: ['i18next'],
  rules: {
    'i18next/no-literal-string': 'error', // Catches hardcoded strings in JSX
  },
}
```

Also consider `eslint-plugin-i18next-no-undefined-translation-keys` for key validation.

## Anti-Patterns

| Don't | Do Instead |
|-------|------------|
| Hardcode strings in JSX | Use `t('key')` with i18next |
| Nest translations > 3 levels | Use `screen.component.key` format |
| Trust user-provided locale | Validate against supported locales |
| Use `paddingLeft`/`Right` | Use `paddingStart`/`End` for RTL |
| Match text in E2E tests | Use `testID` for locale-agnostic tests |
| Skip type-safe keys | Use module augmentation |
