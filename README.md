# React component library

Twelve React components with a light and a dark theme, written in TypeScript and documented in Storybook. Published on npm as [`@hatef_khodkar/storybook`](https://www.npmjs.com/package/@hatef_khodkar/storybook).

Live Storybook: https://hkhodkar.github.io/story-book/

## Components

Badge, Bottom sheet, Button, Checkbox, Colors, Dialog, Expansion panel, Input, Loading, Pagination, Report card and Select.

Every component has a page with its props and stories for its variants. The theme switch is in the Storybook toolbar.

## Use it

It works with React 16.8, 17 and 18.

```bash
npm install @hatef_khodkar/storybook
```

```tsx
import { Button } from "@hatef_khodkar/storybook";
import "@hatef_khodkar/storybook/dist/index.esm.css";

<Button variant="primary">Save</Button>
```

For the dark theme, set `data-mode="dark"` on the `html` element.

## Built with

React 18, TypeScript, Tailwind CSS 3, Storybook 8, Jest with Testing Library, and Rollup for the package.

## Run it

```bash
npm install
npm run test:generate-output
npm run storybook
```

Then open http://localhost:6006. The second command runs the 140 tests and writes the results that Storybook shows, so it has to come first.

## License

MIT, see [LICENSE](https://github.com/hkhodkar/story-book/blob/master/LICENSE).
