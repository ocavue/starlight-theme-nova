# starlight-theme-nova

## 0.13.0

### Minor Changes

- 64fd737: Open the mobile sidebar with the Popover API, as Starlight 0.42 does. A custom `Header` or `MobileMenuToggle` opens it with `popovertarget="starlight__sidebar"`. The theme no longer sets or reads `body[data-mobile-menu-expanded]`.

### Patch Changes

- e90eec0: Pressing Escape now closes an open Twoslash tooltip even when its trigger does not have focus.
- aed8b25: Make the theme toggle accessible to screen readers.

## 0.12.3

### Patch Changes

- 8bae64e: Update dependencies.

## 0.12.2

### Patch Changes

- 1b4e140: Fix a `__filename is not defined in ES module scope` build error when the theme is installed with pnpm.

## 0.12.1

### Patch Changes

- bc5fe28: Update dependencies.

## 0.12.0

### Minor Changes

- a59a445: Require Astro 7 and Starlight 0.41.

## 0.11.11

### Patch Changes

- 0506639: Update dependencies.

## 0.11.10

### Patch Changes

- 8ad7800: Update dependencies.

## 0.11.9

### Patch Changes

- 3051c74: Update dependencies.

## 0.11.8

### Patch Changes

- 4da45ed: Update dependencies.

## 0.11.7

### Patch Changes

- e472644: Fix list style.

## 0.11.6

### Patch Changes

- 4e57a17: Update dependency `shiki` to v4.

## 0.11.5

### Patch Changes

- a76a357: Fix an issue that link underline in the markdown content is not applied.

## 0.11.4

### Patch Changes

- 1169ff2: Update `<CodeTabs>` component styles.

## 0.11.3

### Patch Changes

- 7a0187b: Update Tailwind CSS installation instructions.

## 0.11.2

### Patch Changes

- 56dc52a: Fix dark mode.

## 0.11.1

### Patch Changes

- c1daa40: Fix an issue where the sidebar might not be hidden automatically on smaller screens.

## 0.11.0

### Minor Changes

- 858ceed: `starlight-theme-nova` now detects if [Tailwind CSS](https://tailwindcss.com/) is used in your project and will use it for styling when available. This enhancement will help reduce the bundle size by reusing Tailwind CSS classes if you're already using Tailwind CSS.

  Please note that Tailwind CSS is optional. You can still use `starlight-theme-nova` if you don't want to use Tailwind CSS.

## 0.10.0

### Minor Changes

- f599bf5: Prevent adjustments of font size after orientation changes in iOS.

## 0.9.5

### Patch Changes

- 1176859: Update dependencies.

## 0.9.4

### Patch Changes

- 8189a97: Correct a typo in an error message.

## 0.9.3

### Patch Changes

- 75033dc: Provide a better error message when a translation is not found.

## 0.9.2

### Patch Changes

- 0388ff7: Adjust sidebar padding.

## 0.9.1

### Patch Changes

- 38934d1: Add i18n support for option `nav`.

## 0.9.0

### Minor Changes

- 9c56508: Support for custom heading IDs / anchor links by adding `{#heading-id}` to the heading.

## 0.8.1

### Patch Changes

- 135f55b: Tweak the menu button style on small screens.

## 0.8.0

### Minor Changes

- 5a83443: Add `icon` and `iconPlacement` props to the `LinkButton` component for better customization. Now Nova's `<LinkButton>` component accepts the same props in Starlight's [`<LinkButton>` component](https://starlight.astro.build/components/link-buttons/).

## 0.7.4

### Patch Changes

- abce0ab: Fix an issue where Nova styles were not being applied after user `@astrojs/starlight-tailwind`.

## 0.7.3

### Patch Changes

- becc4aa: Update dependencies.
- Updated dependencies [becc4aa]
  - shiki-twoslash-renderer@0.0.4

## 0.7.2

### Patch Changes

- 9d154c3: Adjust inline code background color inside asides.

## 0.7.1

### Patch Changes

- 0f9c6f1: Fix a bug where the code blocks have double borders.

## 0.7.0

### Minor Changes

- f902875: Groups all of the Nova theme CSS declarations into a single `nova` [cascade layer](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics/Cascade_layers).

## 0.6.1

### Patch Changes

- 2f3d2cb: Update twoslash renderer colors.
- Updated dependencies [2f3d2cb]
  - shiki-twoslash-renderer@0.0.3

## 0.6.0

### Minor Changes

- 43c9c80: Improve button active animations.
- 43c9c80: Decrease heading font size.

## 0.5.0

### Minor Changes

- 1a954fd: Support the new `social` configuration syntax for Starlight v0.33.0.

  See the Starlight changelog for details: https://github.com/withastro/starlight/blob/cf3cec1b/packages/starlight/CHANGELOG.md#0330

## 0.4.0

### Minor Changes

- 0dd1733: Add `<CodeFile>` component to display code from local files.

## 0.3.0

### Minor Changes

- effb232: Now you can add a title to your code blocks.

  ````md
  ```ts title="index.ts"
  function foo() {
    console.log('Hello, world!')
  }
  ```
  ````

## 0.2.1

### Patch Changes

- 0c1d7a0: Update the icons in the theme select button.

## 0.2.0

### Minor Changes

- dc83307: Add the ability to override some components from the theme.

  For example, if you don't like the `<ThemeSelect>` component provided by the theme (perhaps you prefer to have an "auto" option), you can override it to Starlight's default.

  ```js
  // astro.config.mjs
  import { defineConfig } from 'astro/config'
  import starlight from '@astrojs/starlight'
  import starlightThemeNova from 'starlight-theme-nova'

  export default defineConfig({
    integrations: [
      starlight({
        plugins: [starlightThemeNova()],
        components: {
          // Note: To override `<ThemeSelect>` you also need to override `<ThemeProvider>`.
          ThemeProvider: '@astrojs/starlight/components/ThemeProvider.astro',
          ThemeSelect: '@astrojs/starlight/components/ThemeSelect.astro',
        },
        // ...
      }),
    ],
  })
  ```

## 0.1.1

### Patch Changes

- 0cfd165: Update search styles.

## 0.1.0

### Minor Changes

- 27becd4: Release v0.1.0.
