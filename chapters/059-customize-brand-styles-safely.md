# 059 - Customize Brand Styles Safely

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./058-localize-content-and-handle-direction-and-dates.md">Previous: Localize Content and Handle Direction and Dates</a></td>
      <td align="right"><a href="./060-compose-reusable-components-and-patterns.md">Next: Compose Reusable Components and Patterns</a></td>
    </tr>
  </tbody>
</table>

<hr>



A branded interface should feel distinct while remaining consistent, readable, and maintainable. Ant Design's token system is the preferred starting point because it lets the library coordinate colors, spacing, borders, and component states. Reaching immediately for broad CSS selectors can fix one screenshot while quietly breaking other pages, themes, or upgrades.

## Learning goals

- Choose global and component tokens for a brand theme.
- Apply scoped CSS through stable, documented styling APIs.
- Check contrast and interaction states across themes.
- Validate custom styling at different widths and content lengths.

## Use a design brief before changing tokens

Write down the visual goals: brand colors, type scale, density, corner shape, elevation, and the contrast requirements for text and controls. Identify which values should be global and which belong to one component. A primary brand color, for example, may be global. A special destructive button treatment should not redefine every button.

Choose a small set of intentional values instead of overriding dozens of tokens at random. Start with global tokens such as `colorPrimary`, `colorSuccess`, `borderRadius`, and `fontFamily`, then inspect the generated interface and adjust specific component tokens only when needed.

## Configure global and component tokens

Pass theme configuration through `ConfigProvider`:

```jsx
import { Button, Card, ConfigProvider } from 'antd';

const brandTheme = {
  token: {
    colorPrimary: '#5b3cc4',
    colorInfo: '#5b3cc4',
    borderRadius: 10,
    fontFamily: 'Inter, system-ui, sans-serif',
  },
  components: {
    Button: {
      controlHeight: 42,
      borderRadius: 10,
    },
    Card: {
      borderRadiusLG: 14,
    },
  },
};

export function BrandedPreview() {
  return (
    <ConfigProvider theme={brandTheme}>
      <Card title="Brand workspace">
        <Button type="primary">Create workspace</Button>
      </Card>
    </ConfigProvider>
  );
}
```

Global tokens establish a coordinated base and component tokens refine a component. Confirm token names in the documentation for the installed version. Not every token is public or supported for every component. Prefer documented tokens to editing generated CSS variables or relying on undocumented class names.

## Keep themes coherent

If the product offers light, dark, or compact modes, define each deliberately. A dark theme is not simply a dark body background; it also needs appropriate surfaces, borders, text, hover states, charts, and overlays. Use the supported theme algorithm and tokens, then test every important component in each mode.

Avoid creating a second independent source of truth with custom CSS variables that duplicate Ant Design tokens. If a design system needs its own tokens, define how they map to Ant Design's theme and update them together. Document the mapping so a future change does not leave buttons and custom elements using different brand values.

## Scope custom CSS to a real boundary

Use CSS for layout or visual details that the component tokens do not cover. Scope it to a page or component class rather than a generic selector such as `.ant-btn` across the entire app:

```jsx
import { Button } from 'antd';
import styles from './CampaignPanel.module.css';

export function CampaignPanel() {
  return (
    <section className={styles.panel}>
      <h2>Launch checklist</h2>
      <Button type="primary">Review tasks</Button>
    </section>
  );
}
```

```css
.panel {
  padding: 1.5rem;
  border: 1px solid var(--ant-color-border-secondary);
  border-radius: 1rem;
  background: var(--ant-color-bg-container);
}
```

Use the CSS variables and semantic DOM hooks documented for your version when they are the intended customization interface. Avoid targeting internal nesting such as `.ant-card > .ant-card-body > ...` unless the documented API requires it and you have a test for the behavior. Internal markup can change between releases.

## Avoid common visual regressions

Changing a primary color can affect text, icons, focus rings, chart series, and status cues. Check the contrast of normal and disabled text, hover and selected states, error feedback, and focus indicators. A brand palette must work in the light and dark modes you support. Never use a color swatch alone to communicate status.

Check at narrow widths and with longer content. Larger type or more generous spacing can reveal overflow that was hidden in the default theme. Test menus, drawers, popovers, tables, and modals because they render outside the immediate component tree in some configurations.

## Organize the theme as product code

Keep theme values in a named module, version them with the UI, and document why important choices exist. If users can choose a theme, select the theme object from state and persist only the preference, not a copy of all calculated tokens. For organization-wide brands, provide a controlled configuration boundary and validate supplied colors instead of accepting arbitrary values that can produce unreadable text.

When a token does not produce the desired result, inspect the component's token table and computed styles. Confirm the token is supported, that a nearer provider is not overriding it, and that another stylesheet is not winning the cascade. Do not stack increasingly specific selectors before understanding the source.

### Common questions

**Should I override Ant Design's CSS classes directly?** Prefer `ConfigProvider` tokens and documented component APIs. Use scoped CSS for remaining needs, and avoid depending on undocumented internal markup.

**Can component tokens replace global tokens?** They can refine one component's appearance, while global tokens coordinate the wider system. Use the narrowest level that matches the design intent.

**Does a brand color automatically have accessible contrast?** No. Check text and non-text contrast across backgrounds and interaction states, including dark mode.

**Where should theme configuration live?** Keep it in a named theme module near application configuration so it can be reviewed and reused. Avoid scattering overrides through unrelated pages.

## Key takeaways

- Start with documented global tokens, then use component tokens for targeted refinements.
- Keep custom CSS scoped and use documented semantic hooks rather than fragile internal selectors.
- Test every supported theme, state, viewport, and content length after visual changes.
- Treat brand configuration as maintained application code, not a one-off patch.

## References

- [Ant Design Customize Theme](https://ant.design/docs/react/customize-theme)
- [Ant Design Theme Editor](https://ant.design/theme-editor)
- [Ant Design ConfigProvider](https://ant.design/components/config-provider)
- [Ant Design Button design tokens](https://ant.design/components/button#design-token)
- [W3C WAI: Understanding contrast](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./058-localize-content-and-handle-direction-and-dates.md">Previous: Localize Content and Handle Direction and Dates</a></td>
      <td align="right"><a href="./060-compose-reusable-components-and-patterns.md">Next: Compose Reusable Components and Patterns</a></td>
    </tr>
  </tbody>
</table>

<hr>
