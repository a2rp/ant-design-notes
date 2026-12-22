# Chapter 015: Customize Global and Component Tokens

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./014-create-light-dark-and-compact-themes.md">Previous: Create Light, Dark, and Compact Themes</a></td>
      <td align="right"><a href="./016-display-text-with-typography.md">Next: Display Text with Typography</a></td>
    </tr>
  </tbody>
</table>

<hr>



Global tokens set shared visual defaults across an Ant Design application. Component tokens let you adjust one component family without changing every other component. Knowing which layer to edit helps keep a theme consistent and prevents a local styling request from turning into a collection of unrelated overrides.

This chapter builds on the token layers in Chapter 013 and the theme algorithms in Chapter 014. It covers global overrides, component-specific overrides, nested themes, and a practical way to decide where a change belongs.

## Learning goals

After this chapter, you should be able to:

- Set global tokens through `ConfigProvider`.
- Override tokens for one component under `theme.components`.
- Explain how a component token differs from a global token.
- Decide when to use a global token, component token, or local style.
- Apply a scoped theme to one subtree with a nested provider.
- Verify a customization across theme modes and component states.

## 1. Global tokens set shared defaults

Global tokens belong in the `token` object of the `theme` configuration. They express values that should be shared by many components.

```jsx
import { Button, ConfigProvider, Input, Space } from 'antd';

const appTheme = {
  token: {
    colorPrimary: '#3157d5',
    borderRadius: 8,
    fontSize: 15,
    controlHeight: 40,
  },
};

function App() {
  return (
    <ConfigProvider theme={appTheme}>
      <Space direction="vertical">
        <Input placeholder="Workspace name" />
        <Button type="primary">Create workspace</Button>
      </Space>
    </ConfigProvider>
  );
}

export default App;
```

Because these settings are global, they can influence several component types. For example, changing `colorPrimary` can affect primary buttons, links, active controls, and other components that use the primary theme color.

Start with a small set of global tokens. A good first pass often includes the primary color, font family or size, border radius, and control height. Add a global override only when the decision should be shared.

## 2. Component tokens target one component family

If only one component needs a different appearance, put its override under `theme.components`. The key is the component name, such as `Button`, `Input`, or `Card`.

```jsx
import { Button, Card, ConfigProvider, Space } from 'antd';

const appTheme = {
  token: {
    colorPrimary: '#3157d5',
    borderRadius: 8,
  },
  components: {
    Button: {
      borderRadius: 999,
      controlHeight: 42,
    },
    Card: {
      borderRadiusLG: 16,
    },
  },
};

function App() {
  return (
    <ConfigProvider theme={appTheme}>
      <Space>
        <Button type="primary">Rounded action</Button>
        <Card title="Summary">Card surface</Card>
      </Space>
    </ConfigProvider>
  );
}

export default App;
```

The global `borderRadius` remains available across the application, while the `Button` and `Card` entries add more specific values for those component families. Use the token names supported by the Ant Design version in your project. If a value seems to have no effect, check the component token documentation and installed version before trying selectors that target internal markup.

## 3. Choose the narrowest suitable layer

Use the following decision process:

1. **Should this decision affect many component types?** Use a global token.
2. **Should it affect one component family across the app?** Use a component token.
3. **Is it a one-off layout or visual detail in one piece of custom UI?** Use a local class or style.

For example, if every control should be slightly taller, use the appropriate global control token. If only buttons should have fully rounded corners, use a Button component token. If one promotional card needs a unique illustration offset, that belongs to the local card layout rather than the global theme.

This keeps the theme easier to reason about. A component token should not be used to hide a page-specific layout issue, and a global token should not be changed just to fix one isolated component.

## 4. Override the component algorithm only when needed

Component token values normally override the global values for that component. In Ant Design versions that support a component-level `algorithm` option, you can opt into deriving that component's tokens from the global algorithm.

```jsx
const appTheme = {
  algorithm: theme.darkAlgorithm,
  components: {
    Button: {
      colorPrimary: '#7357e8',
      algorithm: true,
    },
  },
};
```

Here, `algorithm: true` lets the Button component derive related component token values using the global algorithm. Component-level algorithm support was added in Ant Design 5.8.0. Check the documentation for your installed version before relying on it. If you do not need algorithm-derived component values, omit the setting and keep the override simple.

This option is not a switch that should be added to every component by default. First test the normal global theme and component overrides. Enable component derivation only when the desired component palette needs to follow the algorithm.

## 5. Use a nested provider for an intentional local theme

A nested `ConfigProvider` can apply a theme to a subtree. This is useful for a clearly isolated region, such as a theme preview or an embedded tool. It is usually unnecessary for a single token override that can live in the root configuration.

```jsx
import { Button, Card, ConfigProvider, Space, theme } from 'antd';

function Page() {
  return (
    <Space direction="vertical" size="large">
      <Button type="primary">Page action</Button>

      <ConfigProvider
        theme={{
          algorithm: theme.darkAlgorithm,
          token: {
            colorPrimary: '#a995ff',
          },
        }}
      >
        <Card title="Dark preview">
          This card and its Ant Design descendants use the nested theme.
          <Button type="primary">Preview action</Button>
        </Card>
      </ConfigProvider>
    </Space>
  );
}

export default Page;
```

Only descendants of the nested provider use its configuration. The outer page remains under the outer provider. Keep nested themes visibly bounded so users understand why one part of a page looks different.

## 6. Keep custom content in sync

Component tokens style Ant Design components. For custom React markup, read active values with `theme.useToken()` or establish a deliberate CSS variable strategy.

```jsx
import { theme } from 'antd';

function Notice() {
  const { token } = theme.useToken();

  return (
    <aside
      style={{
        backgroundColor: token.colorInfoBg,
        border: `1px solid ${token.colorInfoBorder}`,
        borderRadius: token.borderRadius,
        color: token.colorText,
        padding: token.padding,
      }}
    >
      Custom content follows the active theme tokens.
    </aside>
  );
}
```

If the chosen token is not available in the installed version, consult that version's token reference and choose a supported semantic value. Do not assume that a token name from a newer release exists in an older project.

## 7. A practical customization workflow

When a design request arrives, work through these steps:

1. Identify the component and the state that needs to change: default, hover, focus, selected, disabled, or error.
2. Decide whether the change is shared globally, specific to a component family, or local to a custom layout.
3. Find the public token name in the documentation for the installed version.
4. Add the smallest appropriate override to the provider configuration.
5. Render the component in every supported theme and relevant state.
6. Check contrast, focus visibility, spacing, and behavior at narrow widths.
7. Remove any temporary CSS override that is no longer needed.

Changing a normal-state color is not enough if the component also has hover, focus, disabled, and validation states. Test the complete interaction, especially when overriding a primary color or control background.

## 8. Common questions

### What is the difference between `theme.token` and `theme.components`?

`theme.token` defines global design values that may be used by many components. `theme.components` contains overrides scoped to named component families. For example, a global radius can establish the common shape, and a Button override can make buttons more rounded without changing cards or inputs.

### Should every style be a design token?

No. Shared and theme-sensitive values are good token candidates. One-off layout details, such as a particular panel's grid gap or illustration position, usually belong in that component's CSS or styles. Avoid turning every pixel value into a global design decision.

### Why did my component override not apply?

Check that the component is under the expected `ConfigProvider`, that the provider is not being replaced by another nested provider, and that the token name exists for the installed version. Also check whether the desired styling is controlled by a component token or by a global alias.

### Can a nested provider inherit the outer theme?

Theme configuration supports inheritance by default. A nested provider can provide selected overrides while preserving the inherited configuration. If you set `inherit` explicitly or replace configuration in a way that changes inheritance, check the current provider documentation and inspect the resulting subtree.

### Should I use a CSS selector against the component's internal class?

Use the documented token or component API first. Internal markup and generated class names can change. A normal class for your own wrapper is appropriate for layout, but styling internal component details through undocumented selectors is more likely to break after an upgrade.

## 9. Practice questions with answers

### Question 1: Every input and button should use a taller control size. Where should you start?

**Answer:** Start with the appropriate global control-height token in `theme.token`, because the request applies to multiple component families. Verify the result in all control states and on smaller screens.

### Question 2: Only `Card` components need a larger corner radius. Which configuration is the best fit?

**Answer:** Add the supported radius token under `theme.components.Card`. This scopes the change to cards rather than changing all component surfaces.

### Question 3: One custom notice needs the theme's information background color. Should you change the global primary color?

**Answer:** No. Read an appropriate information token with `theme.useToken()` inside the custom notice. The primary color controls a different design purpose.

### Question 4: Why should component token names be checked against the installed package version?

**Answer:** Token availability and behavior can differ between Ant Design versions. A name copied from documentation for another version might be unsupported and have no visible effect.

## Key takeaways

- Global tokens describe shared defaults; component tokens scope changes to one component family.
- Local styles remain suitable for one-off layout details.
- Start at the narrowest layer that correctly represents the design decision.
- Nested providers are useful for deliberate isolated themes, but should be easy to understand.
- Check public token names and behavior against the version used by the project.
- Test states and theme modes, not only the default appearance.

## References

- [Ant Design: Customize Theme](https://ant.design/docs/react/customize-theme/) - global tokens, component tokens, algorithm behavior, and nested providers.
- [Ant Design: ConfigProvider](https://ant.design/components/config-provider/) - provider configuration and inheritance options.
- [Ant Design: Button](https://ant.design/components/button/) - a component reference for checking supported component behavior and tokens.
- [React: Sharing State Between Components](https://react.dev/learn/sharing-state-between-components) - organizing shared theme state in an application.

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./014-create-light-dark-and-compact-themes.md">Previous: Create Light, Dark, and Compact Themes</a></td>
      <td align="right"><a href="./016-display-text-with-typography.md">Next: Display Text with Typography</a></td>
    </tr>
  </tbody>
</table>

<hr>
