# 010 - Configure the Application with ConfigProvider

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./009-structure-an-ant-design-react-application.md">Previous: Structure an Ant Design React Application</a></td>
      <td align="right"><a href="./011-load-styles-and-understand-style-reset.md">Next: Load Styles and Understand Style Reset</a></td>
    </tr>
  </tbody>
</table>

<hr>



## What you will learn

After this chapter, you will be able to:

- Explain why `ConfigProvider` exists.
- Wrap the React application with a provider at the correct level.
- Set a few useful application-wide component options.
- Apply a small theme configuration with design tokens.
- Understand how nested providers affect only part of the component tree.
- Avoid common provider mistakes and understand what a provider cannot configure.

## 1. What is `ConfigProvider`?

`ConfigProvider` is an Ant Design component that supplies shared configuration to Ant Design components rendered beneath it. It uses React context, which is a way for a parent to make values available to components further down the React tree without passing every value through each intermediate component as a prop.

Configuration can include things such as theme, direction, locale, and shared component settings. If an Ant Design component is rendered under the provider, it can read the configuration from that provider.

Think of the component tree like this:

```text
ConfigProvider
└── React application
    ├── Page header
    │   └── Button
    └── Settings page
        └── Input
```

The provider is above the components that should receive the shared configuration.

## 2. Add a provider around the application

The most common place for application-wide Ant Design configuration is near the React root in `src/main.jsx`.

```jsx
import { createRoot } from 'react-dom/client';
import { ConfigProvider } from 'antd';
import App from './App.jsx';

createRoot(document.getElementById('root')).render(
  <ConfigProvider>
    <App />
  </ConfigProvider>,
);
```

The provider wraps `App`, so Ant Design components inside `App` and its descendants can read its configuration. Wrapping at this level is convenient when most of the application should share the same settings.

If your `main.jsx` uses `StrictMode`, keep it and nest the provider inside it:

```jsx
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';
import { ConfigProvider } from 'antd';
import App from './App.jsx';

createRoot(document.getElementById('root')).render(
  <StrictMode>
    <ConfigProvider>
      <App />
    </ConfigProvider>
  </StrictMode>,
);
```

`StrictMode` and `ConfigProvider` have different jobs. `StrictMode` enables extra development checks from React. `ConfigProvider` shares Ant Design configuration. The order shown allows the entire app to receive the Ant Design settings.

## 3. Set an application-wide theme

The provider's `theme` prop accepts a theme configuration. A simple example can adjust the main action color and border radius:

```jsx
import { createRoot } from 'react-dom/client';
import { ConfigProvider } from 'antd';
import App from './App.jsx';

const themeConfig = {
  token: {
    colorPrimary: '#3157d5',
    borderRadius: 8,
  },
};

createRoot(document.getElementById('root')).render(
  <ConfigProvider theme={themeConfig}>
    <App />
  </ConfigProvider>,
);
```

The values inside `token` are design tokens. A design token is a named value used to keep related styles consistent. `colorPrimary` is a seed for the main brand color. `borderRadius` sets a shared corner-rounding value. Ant Design derives many component styles from theme tokens.

Changing one token can affect multiple components, which is why a token is usually more maintainable than overriding each component independently. Chapter 013 explains token layers and theme algorithms in detail.

Choose a color with sufficient contrast for its intended use. A primary color that looks attractive on a large button may still need a contrast check for small text or other contexts.

## 4. Set a shared component size

You can provide an application-wide size for supported components with the `componentSize` prop:

```jsx
<ConfigProvider componentSize="middle">
  <App />
</ConfigProvider>
```

Common size values include `small`, `middle`, and `large`. The exact components affected and the accepted values depend on the installed Ant Design version. Check the provider documentation for that version.

Use a shared size when it makes the application more consistent. A specific component can still need a different size because its context is different. In that case, set the component's own size prop when supported.

## 5. Configure text direction or locale

The `direction` setting can configure the component layout direction. For example, a right-to-left language may need:

```jsx
<ConfigProvider direction="rtl">
  <App />
</ConfigProvider>
```

`rtl` means right to left. The default `ltr` means left to right. A complete right-to-left page also needs the document language and direction set appropriately, and application-owned styles must be checked. The provider does not automatically translate your own text.

Locale settings allow supported Ant Design components to use language-specific labels and formats. The locale object is imported from the locale entry that matches your installed version. For example, the shape of a locale import can differ between releases and build configurations. Follow the current locale instructions for your package instead of copying an old path.

The application must still provide its own translated headings, buttons, help text, and error messages. Locale configuration does not translate arbitrary strings written in your JSX.

## 6. Scope configuration with a nested provider

Sometimes one part of an application needs a different theme. You can nest a provider around that section:

```jsx
import { Button, ConfigProvider, Space } from 'antd';

function ThemeExamples() {
  return (
    <Space>
      <Button type="primary">Workspace theme</Button>

      <ConfigProvider
        theme={{
          token: {
            colorPrimary: '#00875a',
          },
        }}
      >
        <Button type="primary">Special section theme</Button>
      </ConfigProvider>
    </Space>
  );
}

export default ThemeExamples;
```

The first button uses the closest outer provider. The second button is inside the nested provider and uses its local configuration. Unchanged theme values inherit from the surrounding configuration according to the provider's theme behavior.

Nested providers are useful for deliberate local differences, such as a preview panel. Do not add a provider around every component. Too many configuration boundaries make it harder to see which settings apply.

## 7. Provider scope follows the React tree

Only descendants of the provider receive its context. A component rendered outside the provider does not read the provider's settings, even if it appears nearby on screen.

This is especially important for popup content. Dropdowns, tooltips, and dialogs may render their popup in a different DOM location, but Ant Design maintains the relevant React relationship for its components. Custom portals and APIs that create independent React roots may need special handling.

Some static methods, such as direct static calls to message, notification, or modal helpers, may not receive the same React context as components under `ConfigProvider`. If such a method needs theme or locale context, use the context-aware API documented for the installed version, such as a hook-based API or the `App` component where appropriate. Later feedback chapters explain those patterns.

## 8. Keep global configuration small and intentional

Good application-wide configuration is limited to settings that should genuinely be shared. A reasonable initial provider may set a theme token and component size:

```jsx
<ConfigProvider
  componentSize="middle"
  theme={{
    token: {
      colorPrimary: '#3157d5',
      borderRadius: 8,
    },
  }}
>
  <App />
</ConfigProvider>
```

Avoid adding provider settings just because they exist in the API. For each one, ask:

- Which components need this setting?
- Should it be global or local?
- Does the application also need a matching HTML or CSS setting?
- Will changing this value make the interface clearer and more consistent?
- Have the affected components been checked after the change?

## 9. Common questions

### Is `ConfigProvider` required to use Ant Design?

No. Components can use their default configuration without an explicit provider. Add it when the application needs shared configuration such as a theme, direction, locale, or component size.

### Where should the main provider go?

Usually around the root application component in `main.jsx`. This gives the app's descendants access to the shared configuration. A provider can also be placed around a smaller section when the setting should be local.

### Does `ConfigProvider` configure plain HTML elements?

No. It provides configuration to Ant Design components that read its context. It does not automatically set every page style or translate plain HTML text.

### Does the provider translate all of my UI text?

No. Locale settings can affect supported Ant Design component text and formatting. Your own headings, descriptions, and button labels still need application-provided translations.

### Do theme tokens replace every CSS rule?

No. Tokens cover shared theme values and component styling, but an application may still need layout CSS and local styles. Prefer tokens for shared design decisions and use local styles for page-specific layout.

### Can a local provider override an application theme?

Yes. A nested provider can apply a local configuration to descendants. Unchanged values follow the documented inheritance behavior for the installed version.

### Why did a static notification ignore my theme?

Some static methods create content outside the current component context. They may not receive settings from `ConfigProvider`. Use a context-aware hook or the documented `App` component integration when the notification needs provider values.

### Can I use a different button size on one page?

Yes. A component-level prop can override the shared size when supported. Use a local override only when the page context justifies the difference.

### Does `direction="rtl"` translate my content?

No. It configures direction for supported Ant Design components. The application must provide the correct translated text and check its own layout and document metadata.

## 10. Practice with answers

### Exercise 1: Find the provider boundary

In this tree, which components can read the configuration from `ConfigProvider`?

```text
ConfigProvider
└── App
    ├── Header
    └── SettingsPage
        └── Input
OutsideWidget
```

**Answer:** `App`, `Header`, `SettingsPage`, and `Input` are descendants and can read the provider's context. `OutsideWidget` is not a descendant, so it does not receive that configuration.

### Exercise 2: Choose global or local theme

The whole app uses one brand color, but a small embedded preview intentionally shows a different brand. Where should each theme be configured?

**Answer:** Configure the main brand theme in the application-level provider. Wrap the preview in a nested provider with its own primary token.

### Exercise 3: Understand locale scope

You set an Ant Design locale, but your custom button still says **Save** in English. Why?

**Answer:** The locale setting does not translate application-owned JSX strings. Your app must supply translated button text itself.

### Exercise 4: Diagnose a missing theme

A button rendered outside the provider keeps the default theme. What is the likely problem?

**Answer:** The button is not a descendant of the provider in the React tree. Move it under the correct provider or add an intentional provider around its section.

### Exercise 5: Choose a configuration

The entire app should use the same primary color and medium-sized controls. Which provider props can express those settings?

**Answer:** Use `theme={{ token: { colorPrimary: '...' } }}` to set the shared primary token and `componentSize="middle"` for the shared component size. Confirm supported names and values in the documentation for the installed major version.

## Chapter recap

- `ConfigProvider` passes shared settings to Ant Design descendants through React context.
- Wrapping the root app in `main.jsx` is a useful place for application-wide settings.
- Theme tokens and shared component settings can improve consistency.
- Nested providers can create deliberate local differences.
- Locale does not translate application-owned text, and direction does not replace document or style checks.
- Some static methods do not receive the same provider context. Use the documented context-aware API when needed.
- Keep global settings intentional and verify the result with the installed package version.

## References

- [Ant Design ConfigProvider](https://ant.design/components/config-provider/)
- [Ant Design App component](https://ant.design/components/app/)
- [Ant Design: Customize theme](https://ant.design/docs/react/customize-theme/)
- [React: Passing data deeply with context](https://react.dev/learn/passing-data-deeply-with-context)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./009-structure-an-ant-design-react-application.md">Previous: Structure an Ant Design React Application</a></td>
      <td align="right"><a href="./011-load-styles-and-understand-style-reset.md">Next: Load Styles and Understand Style Reset</a></td>
    </tr>
  </tbody>
</table>

<hr>
