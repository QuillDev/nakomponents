# nakomponents

The shared React UI primitives, near-black + pink Tailwind v4 theme, and `oxlint` preset behind Nako's React web apps (including [nanotes](https://github.com/QuillDev/nanotes) and [Nakotoba](https://github.com/QuillDev/nakotoba)).

## Why nakomponents

- **One shared visual language.** Keeps buttons, inputs, modals, switches, and searchable selects consistent across every web app in the suite.
- **Drop-in theme tokens.** Import one CSS file to get the dark palette and pink accent tokens.
- **Shared lint rules.** Extend one `oxlint` config so every app follows the same bar.

## Usage

```bash
bun add github:QuillDev/nakomponents
```

Import the theme in your CSS entrypoint:

```css
@import "nakomponents/theme.css";
```

Use components directly:

```tsx
import { Button, ConfirmDialog, Input, Modal, MultiSelect, SearchableSelect, Switch } from "nakomponents";
```

## Development

```bash
bun install
bun run dev    # interactive preview gallery
bun run check  # typecheck, lint, and tests
bun run build
```
