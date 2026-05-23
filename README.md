# @olmeda/design-system

Shared component library and design tokens for Olmeda Agency.

## Installation

```bash
npm install @olmeda/design-system
```

## Usage

### Components
```tsx
import { Button, Card } from '@olmeda/design-system';

export default function App() {
  return <Button variant="primary">Click me</Button>;
}
```

### Tokens
```tsx
import { colors, spacing, typography } from '@olmeda/design-system/tokens';

const styles = {
  color: colors.primary,
  padding: spacing.md,
  fontFamily: typography.fontFamily.body,
};
```

## Tokens Available

- **colors** — Brand colors, neutrals, semantic
- **spacing** — Spacing scale (xs to 3xl)
- **typography** — Fonts, sizes, weights, line heights

## Development

```bash
# Install dependencies
npm install

# Build
npm run build

# Watch mode
npm run dev

# Format code
npm run format

# Lint
npm run lint

# Test
npm run test
```

## Publishing to npm

```bash
npm version patch
npm publish
```

## License

MIT
