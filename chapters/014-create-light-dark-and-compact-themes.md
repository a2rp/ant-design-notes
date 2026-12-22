# Chapter 014: Create Light, Dark, and Compact Themes

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./013-work-with-design-tokens-and-theme-algorithms.md">Previous: Work with Design Tokens and Theme Algorithms</a></td>
      <td align="right"><a href="./015-customize-global-and-component-tokens.md">Next: Customize Global and Component Tokens</a></td>
    </tr>
  </tbody>
</table>

<hr>



Ant Design provides built-in theme algorithms for a standard light appearance, a dark appearance, and compact spacing. A theme can be changed by updating the `theme` prop passed to `ConfigProvider`. This chapter builds a small theme switcher and explains how to keep the selected mode clear and predictable.

## Learning goals

By the end of this chapter, you can:

- Describe the default, dark, and compact algorithms.
- Configure a single theme with `ConfigProvider`.
- Combine dark and compact algorithms.
- Switch between themes from React state.
- Keep custom page content readable when the theme changes.
- Explain why theme mode and compact density are separate choices.

## 1. Meet the built-in algorithms

Import the `theme` object from `antd`. Its presets include:

| Preset | Purpose |
| --- | --- |
| `theme.defaultAlgorithm` | Standard light theme behavior. This is the default when no algorithm is specified. |
| `theme.darkAlgorithm` | Derives a dark color scheme. |
| `theme.compactAlgorithm` | Reduces spacing and control dimensions for denser layouts. |

An algorithm derives a related set of token values. It does not turn each component into a different component, and it does not replace the need to test the result in a real page.

The compact algorithm is about density. It is not a color mode. A compact theme can be light or dark, so it can be combined with either color algorithm.

## 2. Configure one theme

Here is the smallest dark theme configuration:

```jsx
import { Button, ConfigProvider, Input, Space, theme } from 'antd';

function App() {
  return (
    <ConfigProvider
      theme={{
        algorithm: theme.darkAlgorithm,
      }}
    >
      <Space direction="vertical">
        <Input placeholder="Search projects" />
        <Button type="primary">Create project</Button>
      </Space>
    </ConfigProvider>
  );
}

export default App;
```

Every Ant Design component under this provider receives the dark theme through context. If the application already has a root `ConfigProvider`, update its theme instead of wrapping the whole app in another provider by accident.

For the default light appearance, either omit `algorithm` or set it explicitly:

```jsx
<ConfigProvider theme={{ algorithm: theme.defaultAlgorithm }}>
  <AppContent />
</ConfigProvider>
```

Explicit configuration can make a theme choice easier to understand in code. Omitting it is fine when the standard default is desired.

## 3. Combine dark and compact algorithms

An algorithm array combines supported algorithms. This example creates dark colors and compact spacing:

```jsx
const darkCompactTheme = {
  algorithm: [theme.darkAlgorithm, theme.compactAlgorithm],
};

<ConfigProvider theme={darkCompactTheme}>
  <AppContent />
</ConfigProvider>;
```

The compact algorithm does not provide its own light or dark palette. It works with the color algorithm in the same array. You can also combine `theme.defaultAlgorithm` with `theme.compactAlgorithm` when you want a dense light theme.

## 4. Build a theme switcher with React state

The theme configuration is ordinary JavaScript data. Store a mode in React state, derive a configuration from that mode, and pass the configuration to `ConfigProvider`.

```jsx
import { useMemo, useState } from 'react';
import { Button, ConfigProvider, Space, Switch, Typography, theme } from 'antd';

function ThemeDemo() {
  const [mode, setMode] = useState('light');

  const themeConfig = useMemo(() => {
    if (mode === 'dark') {
      return { algorithm: theme.darkAlgorithm };
    }

    if (mode === 'compact') {
      return { algorithm: [theme.defaultAlgorithm, theme.compactAlgorithm] };
    }

    return { algorithm: theme.defaultAlgorithm };
  }, [mode]);

  return (
    <ConfigProvider theme={themeConfig}>
      <main style={{ minHeight: '100vh', padding: 24 }}>
        <Space direction="vertical" size="large">
          <Typography.Title level={2}>Theme preview</Typography.Title>
          <Space wrap>
            <Button onClick={() => setMode('light')}>Light</Button>
            <Button onClick={() => setMode('dark')}>Dark</Button>
            <Button onClick={() => setMode('compact')}>Compact light</Button>
          </Space>
          <Switch checkedChildren="Enabled" unCheckedChildren="Disabled" />
          <Button type="primary">Primary action</Button>
        </Space>
      </main>
    </ConfigProvider>
  );
}

export default ThemeDemo;
```

In a real application, `ConfigProvider` is often placed near the root, while a switch control may live in a header or settings page. Lift the `mode` state to the nearest shared parent so the switch and provider can both use it. A later chapter covers a fuller application setup and persistence patterns.

### Why is `useMemo` used here?

It keeps the configuration object stable while `mode` is unchanged. The example would still be understandable without it, and memoization is not a requirement for correctness. Use it when it improves clarity or avoids unnecessary work in a larger tree.

### Why does the switch not change the theme in this example?

The switch above is only an example of a control inside the themed page. The three buttons perform the mode changes. If a single switch is used for a light/dark choice, connect its `checked` value and `onChange` to the mode state. Compact density should usually remain a separate choice because it changes spacing rather than color.

## 5. Keep the theme mode separate from density

Light and dark are color modes. Compact is a density choice. If a product supports both, model them separately:

```jsx
const [colorMode, setColorMode] = useState('light');
const [isCompact, setIsCompact] = useState(false);

const algorithm = [
  colorMode === 'dark' ? theme.darkAlgorithm : theme.defaultAlgorithm,
  ...(isCompact ? [theme.compactAlgorithm] : []),
];

const themeConfig = { algorithm };
```

This state allows four combinations: light, dark, compact light, and compact dark. The algorithm array is assembled in the component body from current state, so `ConfigProvider` receives the matching result on each render.

Avoid a single state variable with unclear values such as `active`. Names like `colorMode` and `isCompact` make it obvious which user preference each control changes.

## 6. Make custom content follow the mode

Ant Design components receive theme values from `ConfigProvider`. Custom elements written with fixed colors do not automatically follow those tokens. Use `theme.useToken()` in a component that needs to blend with the active theme:

```jsx
import { theme } from 'antd';

function SummaryPanel() {
  const { token } = theme.useToken();

  return (
    <section
      style={{
        backgroundColor: token.colorBgContainer,
        border: `1px solid ${token.colorBorderSecondary}`,
        borderRadius: token.borderRadiusLG,
        color: token.colorText,
        padding: token.paddingLG,
      }}
    >
      <h2 style={{ color: token.colorText }}>Weekly summary</h2>
      <p style={{ color: token.colorTextSecondary }}>
        The panel uses values from the active theme.
      </p>
    </section>
  );
}
```

This panel changes its colors when the provider changes from light to dark. The hook must be called inside a React component under the provider. Chapter 013 explains the token model in more detail.

## 7. Test the combinations

Theme switching should be checked across the full page, not only on a button. For each supported mode, inspect:

1. Primary and secondary text contrast.
2. Inputs, selected states, disabled controls, and validation feedback.
3. Cards, tables, popovers, modals, and other layered surfaces.
4. Custom page content that uses tokens.
5. Compact layouts at narrow viewport sizes.
6. Focus indicators and hover states.

If a color looks incorrect, first identify whether it comes from a global token, a component token, or custom CSS. Then change the narrowest correct layer. Avoid compensating for one theme by hard-coding a value that breaks another theme.

## 8. Common questions

### Does Ant Design automatically remember the selected theme after refresh?

No. The provider applies the theme supplied by your application. If a preference should survive a refresh, the application must store and restore it, for example with local storage. Persistence is application logic, not an automatic effect of selecting an algorithm.

### Do I need the default algorithm in a light compact theme?

Use `[theme.defaultAlgorithm, theme.compactAlgorithm]` to explicitly request standard light colors with compact dimensions. If the default algorithm is omitted, the default color behavior may still apply, but listing both makes the intended combination explicit.

### Can I nest a `ConfigProvider` to theme one area differently?

Yes. A nested provider can apply a local theme to a subtree. Use this intentionally, such as for an isolated preview or embedded tool. For an application-wide theme selector, changing the root provider is usually simpler and avoids confusing differences between neighboring sections.

### Can dark and compact be used together?

Yes. Pass both algorithms in an array: `[theme.darkAlgorithm, theme.compactAlgorithm]`. The dark algorithm sets the color behavior, and the compact algorithm adjusts density.

### Why do my own CSS colors stay light in dark mode?

Those colors are likely hard-coded in your CSS. Use tokens through `theme.useToken()` or use a deliberate theme-aware CSS variable strategy so custom content can change along with Ant Design components.

## 9. Practice questions with answers

### Question 1: Which algorithm should you use for a conventional light interface?

**Answer:** Use `theme.defaultAlgorithm`, or omit `algorithm` to use the normal default behavior.

### Question 2: You need dark colors and smaller controls. What configuration should you pass?

**Answer:** Pass `algorithm: [theme.darkAlgorithm, theme.compactAlgorithm]` to the `theme` prop of `ConfigProvider`.

### Question 3: A user preference should remain selected after a page refresh. Does changing `ConfigProvider` alone handle that?

**Answer:** No. Store the selected preference in application storage, read it when the app starts, and pass the restored value into `ConfigProvider`.

### Question 4: A custom panel does not adapt when the page becomes dark. What is the first thing to inspect?

**Answer:** Inspect the panel's hard-coded colors. Replace shared theme-sensitive values with active tokens returned by `theme.useToken()`.

## Key takeaways

- The default, dark, and compact algorithms are presets for related theme behavior.
- Compact controls spacing and density, so it can be combined with light or dark colors.
- React state can select an algorithm, and `ConfigProvider` applies it to descendant components.
- Custom markup needs tokens or a theme-aware styling approach to follow a mode change.
- Persist user preferences explicitly if they should remain after refresh.
- Test contrast, states, overlays, and responsive layouts in every supported theme combination.

## References

- [Ant Design: Customize Theme](https://ant.design/docs/react/customize-theme/) - preset algorithms, combining algorithms, and provider theme configuration.
- [Ant Design: ConfigProvider](https://ant.design/components/config-provider/) - the theme provider API.
- [React: `useMemo`](https://react.dev/reference/react/useMemo) - memoizing a derived theme configuration when useful.
- [React: Sharing State Between Components](https://react.dev/learn/sharing-state-between-components) - lifting the selected mode so a control and provider use the same state.

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./013-work-with-design-tokens-and-theme-algorithms.md">Previous: Work with Design Tokens and Theme Algorithms</a></td>
      <td align="right"><a href="./015-customize-global-and-component-tokens.md">Next: Customize Global and Component Tokens</a></td>
    </tr>
  </tbody>
</table>

<hr>
