# 012 - Understand CSS-in-JS and Semantic DOM

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./011-load-styles-and-understand-style-reset.md">Previous: Load Styles and Understand Style Reset</a></td>
      <td align="right"><a href="./013-work-with-design-tokens-and-theme-algorithms.md">Next: Work with Design Tokens and Theme Algorithms</a></td>
    </tr>
  </tbody>
</table>

<hr>



## What you will learn

After this chapter, you will be able to:

- Explain CSS-in-JS without assuming that styles are written inside a JSX string.
- Describe why Ant Design uses a style runtime.
- Understand the term Semantic DOM in component APIs.
- Add a supported class or inline style to a component part when the installed version offers that API.
- Avoid brittle CSS selectors that depend on private markup details.
- Know when a more advanced `StyleProvider` configuration is needed.

## 1. What does CSS-in-JS mean?

CSS-in-JS is an approach where style definitions are associated with JavaScript components and managed by JavaScript tooling. It does not mean that all CSS must be typed inside a JSX attribute. Styles can be represented as objects, generated from tokens, cached, and inserted into the document by a styling system.

Ant Design uses CSS-in-JS to support component styling and theme customization. In a standard React setup, the library manages component styles as components are used. Your application can use components without manually writing one stylesheet per component.

For example, this JSX uses a component and its standard styling:

```jsx
import { Button } from 'antd';

function SaveButton() {
  return <Button type="primary">Save</Button>;
}
```

When the theme changes through `ConfigProvider`, the component style system can generate styles based on the new theme values. This is one reason the library's current styling approach is more dynamic than a fixed stylesheet written only once at build time.

## 2. What happens in the browser?

At a high level:

1. React renders an Ant Design component.
2. The component reads relevant properties and theme context.
3. The style system determines the styles for that component and theme.
4. The styles are made available to the browser, often through style elements managed by the runtime.
5. The browser applies those styles to the rendered component.

The exact internal implementation is library detail. You do not need to understand its cache internals to build a form or table. What matters for application code is that the component's style can depend on its props, theme, and styling configuration.

## 3. How theming relates to CSS-in-JS

Suppose the application changes its primary color through `ConfigProvider`:

```jsx
<ConfigProvider theme={{ token: { colorPrimary: '#3157d5' } }}>
  <App />
</ConfigProvider>
```

Components under the provider can use the theme configuration. A `Button` using the primary style can then reflect the new primary color. The theme token is a named design value, not a selector aimed at one internal HTML element.

This is usually preferable to writing an override such as:

```css
.ant-btn-primary {
  background: #3157d5;
}
```

That selector targets a library implementation class. It may work today, but it can conflict with the component's hover, disabled, loading, or theme states. A supported token or component property communicates the intended change more clearly.

## 4. What is Semantic DOM?

An Ant Design component can contain several meaningful internal parts. A button can have a root element, an icon, and a text content element. Semantic DOM APIs name those parts so an application can customize them without guessing their exact HTML structure.

In Ant Design 6, the Button component documents `classNames` and `styles` for its semantic parts. A simple example can style the root part:

```jsx
import { Button } from 'antd';

function WideSaveButton() {
  return (
    <Button
      type="primary"
      styles={{
        root: {
          minWidth: 160,
        },
      }}
    >
      Save changes
    </Button>
  );
}
```

`styles` receives an object keyed by a semantic part. `root` refers to the button's root structure in the current API. The value is a CSS style object, so CSS properties use camelCase, such as `minWidth` instead of `min-width`.

You can also provide a class name for a semantic part:

```jsx
<Button
  classNames={{
    root: 'profile-save-button',
  }}
>
  Save profile
</Button>
```

Then style that class in the application stylesheet:

```css
.profile-save-button {
  min-width: 10rem;
}
```

Semantic part names and availability differ between components and versions. Open the component API page for the exact installed version before using `classNames` or `styles`.

## 5. Why not target private internal markup?

An application might inspect rendered HTML and write selectors such as:

```css
.settings-page .ant-btn > span:first-child {
  letter-spacing: 0.02em;
}
```

This couples the app to a particular internal structure. If the component changes how it wraps text or icons, the selector may stop matching or style the wrong element. It can also override loading, icon, or disabled states unintentionally.

Prefer customization in this order:

1. Use a component prop designed for the behavior or appearance.
2. Use a global design token for a shared value.
3. Use a component token for a component-specific shared value.
4. Use a documented semantic part with `classNames` or `styles` when available.
5. Use a carefully scoped custom selector only when the public API does not cover the need.

This order is a practical guide. Read the component API and test the resulting states. A custom style should not reduce text contrast, hide focus indicators, or break responsive behavior.

## 6. Class names and styles have different uses

Use `styles` for a small local style object that belongs to the component instance:

```jsx
<Button styles={{ root: { minWidth: 160 } }}>Continue</Button>
```

Use `classNames` when the style should live in a stylesheet or when you want a reusable class:

```jsx
<Button classNames={{ root: 'dialog-confirm-button' }}>
  Confirm
</Button>
```

```css
.dialog-confirm-button {
  min-width: 10rem;
}
```

Do not use an inline style just because it is possible. If several buttons share the same design, use a reusable class, a wrapper component, a design token, or a supported component configuration.

## 7. Runtime style and static style modes

The default runtime style mechanism is suitable for the examples in this course. Ant Design also supports special setups, including Ant Design 6 `zeroRuntime`, where styles are prebuilt and loaded separately. Server-rendered apps may extract style output so the first HTML response includes the required styles.

These approaches change where styles come from and how they are delivered. They do not change the basic idea that component styles must be available to the browser. Use the official setup guide for the project's build tool and rendering mode.

## 8. `StyleProvider` is for targeted styling configuration

Ant Design provides `StyleProvider` through its CSS-in-JS package for cases such as style insertion into a Shadow DOM, compatibility transforms, or arranging CSS layers alongside another styling system.

For example, a web component using Shadow DOM may need styles inserted into the shadow root instead of the main document. That is a specialized setup. A normal Vite React app should not add `StyleProvider` without a reason.

Before adding one, answer:

- What style problem are you solving?
- Which Ant Design and CSS-in-JS package versions are installed?
- Does the official compatibility guide show this provider option?
- Have you checked the cascade and visual states after applying it?

## 9. Common questions

### Does CSS-in-JS mean I cannot use CSS files?

No. You can use application CSS files for layout and custom content. CSS-in-JS describes how Ant Design manages its component styles, not a ban on stylesheets.

### Do I need to configure CSS-in-JS to use Ant Design?

Usually not. The library's default setup manages component styles. Add specialized configuration only for a documented need such as Shadow DOM or a deliberate cascade-layer strategy.

### What are the `root`, `icon`, and `content` semantic parts?

They are named parts exposed by the Button API in Ant Design 6. `root` is the button element structure, `icon` is its icon region, and `content` is its text region. Other components expose their own semantic part names. Always check that component's API.

### Can I use `styles` on every component?

No. The API varies. Some components and versions expose semantic `styles` and `classNames`; others may expose different customization props. Read the component documentation before using them.

### Should I always avoid library class names?

Avoid depending on undocumented internal class names or DOM nesting. Prefer documented props, tokens, and semantic structure APIs. If a class is documented as a customization API, it can be used according to that component's documentation.

### Why can a CSS override work in one state but fail in another?

The component may use different rules for hover, focus, disabled, loading, or other states. Selector priority and CSS layer order also affect which declaration wins. A token or supported prop often handles these states more consistently.

### Does the browser receive CSS from JavaScript?

In a CSS-in-JS setup, JavaScript tooling can create or manage stylesheet rules that the browser then applies as CSS. The browser still evaluates CSS; the method that supplies the rules is what differs.

### Is CSS-in-JS always faster than a stylesheet?

No approach is always faster in every situation. Runtime styles, static extracted styles, caching, server rendering, and application size all affect performance. Use a special static mode only after understanding its setup and measuring the relevant application need.

## 10. Practice with answers

### Exercise 1: Explain the term

Explain CSS-in-JS in one sentence.

**Answer:** CSS-in-JS is an approach where JavaScript tooling associates style definitions with components and manages how the resulting CSS becomes available to the browser.

### Exercise 2: Choose a customization method

The whole product should use a new primary color. Should you target each Button's private internal markup?

**Answer:** No. Set the shared primary design token in the application theme so related components can use the same design decision.

### Exercise 3: Select a semantic part

In an Ant Design 6 Button, you need a local minimum width on the full control. Which documented semantic part is relevant?

**Answer:** The `root` part is the whole button control. Use the documented `styles.root` or `classNames.root` API if it is available in the installed version.

### Exercise 4: Compare style object and class name

When might `classNames` be a better choice than `styles`?

**Answer:** Use `classNames` when the rule belongs in a stylesheet, should be reused, or needs to be organized with the rest of the application CSS. Use `styles` for a small local style object.

### Exercise 5: Decide on `StyleProvider`

Your ordinary Vite page uses default Ant Design styles and has no third-party cascade conflict. Should you add `StyleProvider`?

**Answer:** No. Keep the default setup. Add `StyleProvider` only when a documented requirement, such as Shadow DOM or a deliberate style-layer strategy, calls for it.

## Chapter recap

- CSS-in-JS associates component styling with JavaScript and manages how CSS reaches the browser.
- Ant Design's default setup provides component styles without a manual full stylesheet import.
- Semantic DOM APIs expose named component parts for supported customization.
- Prefer tokens and documented props over selectors that depend on private markup.
- Use `styles` for small local style objects and `classNames` for stylesheet-based rules.
- `StyleProvider`, static style extraction, and `zeroRuntime` are specialized configurations.
- Check the installed version's component documentation because semantic APIs vary.

## References

- [Ant Design Button: API and Semantic DOM](https://ant.design/components/button/)
- [Ant Design CSS compatibility guide](https://ant.design/docs/react/compatible-style/)
- [Ant Design: Customize theme](https://ant.design/docs/react/customize-theme/)
- [Ant Design server-side rendering](https://ant.design/docs/react/server-side-rendering/)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./011-load-styles-and-understand-style-reset.md">Previous: Load Styles and Understand Style Reset</a></td>
      <td align="right"><a href="./013-work-with-design-tokens-and-theme-algorithms.md">Next: Work with Design Tokens and Theme Algorithms</a></td>
    </tr>
  </tbody>
</table>

<hr>
