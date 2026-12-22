# Chapter 013: Work with Design Tokens and Theme Algorithms

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./012-understand-css-in-js-and-semantic-dom.md">Previous: Understand CSS-in-JS and Semantic DOM</a></td>
      <td align="right"><a href="./014-create-light-dark-and-compact-themes.md">Next: Create Light, Dark, and Compact Themes</a></td>
    </tr>
  </tbody>
</table>

<hr>



Design tokens are named values that describe the visual decisions used across an interface. Instead of scattering color codes, corner radii, and spacing values through component styles, an application can use a shared set of names such as `colorPrimary`, `colorText`, and `borderRadius`. Ant Design uses these tokens to make its components consistent and to let an application change its visual language in one place.

This chapter explains the token layers used by Ant Design, shows how seed values influence the rest of a theme, and demonstrates how to read the active token values from a React component.

## Learning goals

After this chapter, you should be able to:

- Explain what a design token is and why named values are useful.
- Describe Seed Tokens, Map Tokens, and Alias Tokens.
- Change a global token through `ConfigProvider`.
- Explain the role of a theme algorithm.
- Read theme values in a React component with `theme.useToken()`.
- Identify when a component-level token is a better choice than a global override.

## 1. What is a design token?

A design token is a named value for a reusable visual decision. For example, a color might be written directly in several places:

```jsx
<Button style={{ backgroundColor: '#3157d5' }}>Save changes</Button>
<a style={{ color: '#3157d5' }} href="/settings">Settings</a>
```

This is easy to start with, but it creates a maintenance problem. If the brand color changes, every occurrence must be found and updated. Some occurrences may be missed, and two screens can slowly become inconsistent.

A named token gives that value one shared meaning:

```jsx
const brandColor = '#3157d5';
```

Ant Design takes this idea further. Its theme system defines tokens such as `colorPrimary`, `colorText`, `colorBgContainer`, `borderRadius`, and `controlHeight`. Components use those tokens to build their visual styles. A theme change can therefore affect many components consistently.

In a project, prefer a token when the value represents a shared design decision. A one-off decorative value may still belong in a local style, but repeated values or values that should respond to a theme belong in the token system.

## 2. The three token layers

Ant Design describes its design tokens in three connected layers. These are not three unrelated lists. Each layer is derived from the previous one.

```text
Seed Tokens  ->  Map Tokens  ->  Alias Tokens  ->  Component styles
```

### Seed Tokens: the starting decisions

Seed Tokens are the starting values that express design intent. Examples include the primary color and base border radius. When the primary color changes, Ant Design can use its theme algorithm to derive related colors.

```jsx
const themeConfig = {
  token: {
    colorPrimary: '#3157d5',
    borderRadius: 8,
  },
};
```

You will normally begin theme customization with a small set of seed values. This keeps the theme coherent because Ant Design can calculate related values from them.

### Map Tokens: calculated values

Map Tokens are values derived from Seed Tokens. A primary color can produce related values for backgrounds, borders, hover states, and active states. The algorithm keeps these values related instead of requiring an application to invent each shade independently.

For example, `colorPrimaryBg` is a mapped value related to the primary color. It can also be overridden directly when a design requires a specific result:

```jsx
const themeConfig = {
  token: {
    colorPrimary: '#3157d5',
    colorPrimaryBg: '#edf1ff',
  },
};
```

Prefer changing the seed value first. If you override many mapped values individually, the color relationships can become inconsistent. A direct map override is useful when a particular derived value needs a deliberate correction.

### Alias Tokens: names based on purpose

Alias Tokens give common interface purposes a clear name. Examples include `colorText`, `colorTextSecondary`, `colorBgContainer`, and `colorLink`. A component can use an alias that describes its role rather than depending on a raw palette step.

Think of the difference this way:

| Layer | Question it answers | Example |
| --- | --- | --- |
| Seed | What basic design decision starts the theme? | `colorPrimary` |
| Map | What related value is derived from that decision? | `colorPrimaryBg` |
| Alias | What visual purpose does a value serve? | `colorTextSecondary` |

The layers help the system derive a palette and then give components purpose-focused values to consume. The exact token set can grow between Ant Design versions, so check the documentation for the version installed in your project.

## 3. Set global tokens with `ConfigProvider`

`ConfigProvider` supplies theme configuration to Ant Design components below it in the React tree. The `token` object contains global design values.

```jsx
import { Button, ConfigProvider, Space } from 'antd';

function App() {
  return (
    <ConfigProvider
      theme={{
        token: {
          colorPrimary: '#3157d5',
          borderRadius: 8,
          controlHeight: 40,
        },
      }}
    >
      <Space>
        <Button type="primary">Save changes</Button>
        <Button>Cancel</Button>
      </Space>
    </ConfigProvider>
  );
}

export default App;
```

The `Button` components receive the theme from their nearest `ConfigProvider`. The primary button uses the configured primary color, while shared controls can use the configured radius and height.

### What if the app already has a `ConfigProvider`?

Do not add a second provider automatically. Put the `theme` configuration on the provider already wrapping your application. Multiple providers can be useful for intentional nested themes, but a second provider used by accident can make some pages appear to ignore the global settings.

### Can a component still have a different style?

Yes. Global tokens define shared defaults. A specific component can be customized through `theme.components`, which is covered in Chapter 015. For a one-time visual exception, a local class or inline style can be appropriate. Use that only when the value is truly local and does not need to be shared across the product.

## 4. What is a theme algorithm?

A theme algorithm maps starting token values to related theme values. It helps calculate a consistent palette and other derived values. Ant Design provides built-in algorithms, including the default algorithm, dark algorithm, and compact algorithm.

The algorithm is configured alongside tokens:

```jsx
import { ConfigProvider, theme } from 'antd';

function App() {
  return (
    <ConfigProvider
      theme={{
        algorithm: theme.defaultAlgorithm,
        token: {
          colorPrimary: '#3157d5',
        },
      }}
    >
      <main>{/* Ant Design components go here */}</main>
    </ConfigProvider>
  );
}
```

The default algorithm is the normal light appearance. The built-in algorithms can also be combined, such as a dark appearance with compact spacing:

```jsx
import { ConfigProvider, theme } from 'antd';

const compactDarkTheme = {
  algorithm: [theme.darkAlgorithm, theme.compactAlgorithm],
};

function App() {
  return (
    <ConfigProvider theme={compactDarkTheme}>
      <main>{/* The component tree uses the combined theme */}</main>
    </ConfigProvider>
  );
}
```

An algorithm is useful when many related token values should change together. It is not a replacement for every design decision. You can still provide token overrides alongside an algorithm. Chapter 014 will build complete light, dark, and compact theme choices.

## 5. Read active tokens in a component

Most of the time, Ant Design components consume tokens automatically. A custom React component may also need to match the active theme. Use `theme.useToken()` to read the resolved token values.

```jsx
import { theme } from 'antd';

function BrandNote() {
  const { token } = theme.useToken();

  return (
    <aside
      style={{
        backgroundColor: token.colorBgContainer,
        border: `1px solid ${token.colorBorderSecondary}`,
        borderRadius: token.borderRadiusLG,
        color: token.colorText,
        padding: token.paddingLG,
      }}
    >
      This note follows the active Ant Design theme.
    </aside>
  );
}

export default BrandNote;
```

The hook returns tokens resolved for the nearest `ConfigProvider`. The component should be rendered under that provider. If the provider changes theme, the hook can return the corresponding values on the next render.

### Why use the token hook instead of copying the color?

If you copy `'#3157d5'` into custom markup, that markup will not automatically follow a later theme change. Reading `token.colorPrimary` ties the custom component to the same theme that Ant Design components use.

### Avoid unstable implementation details

Do not inspect generated class names and copy their internal values into your own CSS. Generated class names can change. Prefer the public token API. If your own CSS needs a token, Ant Design can expose CSS variables when that option is enabled in the theme configuration. The exact CSS variable setup is version-sensitive, so follow the current theme documentation rather than assuming a generated variable name.

## 6. A small practical theme exercise

The following example puts the ideas together. It defines a brand color, a comfortable radius, and a custom note that reads the active token values.

```jsx
import { Button, ConfigProvider, Space, theme } from 'antd';

function ThemePreview() {
  const { token } = theme.useToken();

  return (
    <Space direction="vertical" size="middle">
      <Button type="primary">Create workspace</Button>
      <div
        style={{
          backgroundColor: token.colorBgContainer,
          border: `1px solid ${token.colorBorderSecondary}`,
          borderRadius: token.borderRadiusLG,
          color: token.colorTextSecondary,
          padding: token.padding,
        }}
      >
        This custom panel uses resolved theme tokens.
      </div>
    </Space>
  );
}

function App() {
  return (
    <ConfigProvider
      theme={{
        token: {
          colorPrimary: '#3157d5',
          borderRadius: 8,
        },
      }}
    >
      <ThemePreview />
    </ConfigProvider>
  );
}

export default App;
```

The `ThemePreview` component is inside `ConfigProvider`, so `theme.useToken()` reads the configured values. The button uses Ant Design's built-in styling, and the custom panel uses token values for its border, radius, background, text, and padding.

## 7. Common questions

### Do I need to define every token myself?

No. Ant Design supplies defaults. Begin by changing only the tokens that express the brand or product needs, such as `colorPrimary`, `borderRadius`, and `fontSize`. Add more overrides only when you have a specific reason.

### Should I override a Seed Token or a Map Token?

Start with a Seed Token when you want the overall derived theme to change. Use a Map Token override when one calculated value needs a precise adjustment. Avoid overriding many map values without reviewing the resulting relationships.

### Are Alias Tokens separate from Map Tokens?

They are separate layers in the documented token model, but an alias often refers to a map value or a specially processed map value. The important practical difference is naming by purpose: an alias such as `colorTextSecondary` communicates how a component should use the value.

### Can I use `theme.useToken()` outside a React component?

No. `theme.useToken()` is a React hook and must follow the Rules of Hooks. Call it at the top level of a function component or a custom hook. For code that needs token values outside the React lifecycle, Ant Design documents a static token retrieval API. Choose that API based on the installed Ant Design version.

### Why is my custom component not changing when I switch theme?

Check that it reads tokens with `theme.useToken()` and that it is rendered inside the `ConfigProvider` whose theme changes. A hard-coded color will not follow the provider. Also check that the theme state is actually being passed to the provider.

### Can I combine multiple algorithms?

Yes. The `algorithm` setting accepts an array. For example, `algorithm: [theme.darkAlgorithm, theme.compactAlgorithm]` combines the dark and compact algorithms. Use a combination only when the resulting contrast, spacing, and component behavior have been reviewed together.

## 8. Practice questions with answers

### Question 1: A product needs a new brand blue across its buttons and links. Which token should you try first?

**Answer:** Start with `colorPrimary`. It is a seed value from which Ant Design can derive related theme colors. If a particular link or component still needs a special treatment, consider the relevant alias or component token after checking the result.

### Question 2: A custom panel should use the same container background and border as the active theme. What should it read?

**Answer:** Read `colorBgContainer` and an appropriate border token such as `colorBorderSecondary` with `theme.useToken()`. This keeps the panel aligned with the active `ConfigProvider` theme.

### Question 3: A design asks for a dark interface with tighter controls. How can the built-in algorithms be combined?

**Answer:** Pass an array such as `algorithm: [theme.darkAlgorithm, theme.compactAlgorithm]` in the `ConfigProvider` theme configuration. Then test text contrast and control usability in the actual screens.

### Question 4: Why should a developer avoid copying an internal Ant Design generated class selector?

**Answer:** Generated class names and internal markup are implementation details and can change between versions. Public tokens and component APIs are more stable customization points.

## Key takeaways

- Design tokens name shared visual decisions so an interface can stay consistent.
- Seed Tokens provide starting intent, Map Tokens hold derived values, and Alias Tokens describe common purposes.
- `ConfigProvider` supplies global token and algorithm settings to components beneath it.
- Algorithms derive related values and can be combined for supported theme variations.
- `theme.useToken()` lets custom React UI follow the active theme.
- Begin with a few intentional overrides and verify the rendered interface before adding more.

## References

- [Ant Design: Customize Theme](https://ant.design/docs/react/customize-theme/) - token layers, theme algorithms, configuration, and token access.
- [Ant Design: ConfigProvider](https://ant.design/components/config-provider/) - provider API and theme configuration.
- [React: Rules of Hooks](https://react.dev/reference/rules/rules-of-hooks) - rules for calling hooks such as `theme.useToken()`.

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./012-understand-css-in-js-and-semantic-dom.md">Previous: Understand CSS-in-JS and Semantic DOM</a></td>
      <td align="right"><a href="./014-create-light-dark-and-compact-themes.md">Next: Create Light, Dark, and Compact Themes</a></td>
    </tr>
  </tbody>
</table>

<hr>
