# Astro Starter Kit: Portfolio

```sh
npm create astro@latest -- --template portfolio
```

[![Open in StackBlitz](https://developer.stackblitz.com/img/open_in_stackblitz.svg)](https://stackblitz.com/github/withastro/astro/tree/latest/examples/portfolio)
[![Open with CodeSandbox](https://assets.codesandbox.io/github/button-edit-lime.svg)](https://codesandbox.io/p/sandbox/github/withastro/astro/tree/latest/examples/portfolio)
[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/withastro/astro?devcontainer_path=.devcontainer/portfolio/devcontainer.json)

> 🧑‍🚀 **Seasoned astronaut?** Delete this file. Have fun!

![portfolio](https://user-images.githubusercontent.com/357379/210779178-a98f0fb7-6b1a-4068-894c-8e1403e26654.jpg)

## 🧞 Commands

All commands are run from the root of the project, from a terminal:

| Command                   | Action                                           |
| :------------------------ | :----------------------------------------------- |
| `npm install`             | Installs dependencies                            |
| `npm run dev`             | Starts local dev server at `localhost:4321`      |
| `npm run build`           | Build your production site to `./dist/`          |
| `npm run preview`         | Preview your build locally, before deploying     |
| `npm run astro ...`       | Run CLI commands like `astro add`, `astro check` |
| `npm run astro -- --help` | Get help using the Astro CLI                     |

## 👀 Want to learn more?

Feel free to check [our documentation](https://docs.astro.build) or jump into our [Discord server](https://astro.build/chat).

## 🎨 Icons

This project renders icons via the `Icon` component using inline SVG fragments defined in `src/components/IconPaths.ts`.

- Add an icon: copy the SVG from a library (e.g. Phosphor, Font Awesome Free), remove the outer `<svg>` tag, and paste only the inner shapes (e.g. `<path>`, `<circle>`, `<rect>`) into `iconPaths` under a new key.
- Stroke vs fill: remove any `stroke="#000"`; for filled shapes, set `stroke="none"` so they render properly with the component.
- ViewBox scaling: the `Icon` component uses `viewBox="0 0 256 256"`. If your source SVG uses a different viewBox (e.g. 640), wrap shapes in a group with a scale transform, e.g. `<g transform="scale(0.4)">...</g>`.
- Usage: reference by key, e.g. `<Icon icon="users" size="1.5em" />`.

Credits: Some icons are adapted from Phosphor Icons and Font Awesome Free. Ensure you follow their licenses:
- Phosphor Icons: https://phosphoricons.com/
- Font Awesome Free: https://fontawesome.com/license/free
