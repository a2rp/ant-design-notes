# 011 - Load Styles and Understand Style Reset

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./010-configure-the-application-with-configprovider.md">Previous: Configure the Application with ConfigProvider</a></td>
      <td align="right"><a href="./012-understand-css-in-js-and-semantic-dom.md">Next: Understand CSS-in-JS and Semantic DOM</a></td>
    </tr>
  </tbody>
</table>

<hr>



## What you will learn

After this chapter, you will understand:

- How Ant Design component styles reach the browser.
- Why a basic React app usually does not need to import one large component stylesheet.
- What a CSS reset does and when the Ant Design reset may help.
- How your own CSS and a reset can change native elements and component appearance.
- Why old Ant Design style instructions may not apply to a newer version.
- What the `zeroRuntime` theme option changes in Ant Design 6.

## 1. The browser needs styles

React describes and renders elements. CSS controls how those elements look. A browser cannot display a polished interface from JavaScript component structure alone unless styles are available to it.

With Ant Design, component styles are part of the library's styling system. In the default setup for current releases, Ant Design provides styles through its CSS-in-JS styling mechanism. CSS-in-JS means that component style rules are associated with JavaScript components and are made available as those components are rendered.

This means a typical component import is enough to use the standard styles:

```jsx
import { Button } from 'antd';

function SaveButton() {
  return <Button type="primary">Save</Button>;
}
```

You normally do not add an old global import such as `antd/dist/antd.css` to a standard Vite app using the default style behavior. That instruction comes from older or special setup guides and can be wrong for the project version.

## 2. What is a reset stylesheet?

Browsers have default styles for native HTML elements. For example, headings have default margins, buttons have browser-specific appearance, and lists have default indentation. A reset stylesheet reduces or normalizes some of these defaults so pages start from more consistent assumptions.

A reset does not build your design. It does not choose your page layout, brand colors, or component structure. It changes baseline browser styles.

Ant Design provides an optional reset stylesheet in its package. When imported, it affects native HTML elements in the page as well as the environment in which components appear. It is optional because an application may already have a reset or may want to preserve certain browser defaults.

In a Vite entry file, the package reset can be imported like this when the installed package contains that entry:

```jsx
import 'antd/dist/reset.css';
```

This import is different from importing a complete component stylesheet. It provides reset rules, not every component's styles.

## 3. Decide whether to use the reset

Ask these questions before importing a reset:

- Does the application already use another reset or CSS framework?
- Do default margins and controls create a real consistency problem?
- Does the project want Ant Design's baseline for native elements?
- Have headings, links, forms, and other native content been checked after the reset is added?
- Does the current compatibility guide require a specific cascade-layer setup?

If the app is a simple Vite project and its native elements look reasonable, you can begin without the optional reset. Add it when the project has a clear need and then review the page.

## 4. Avoid stacking resets without a plan

Using multiple resets can make it difficult to understand which stylesheet controls a rule. A broad reset may remove a useful default, while a second framework may add its own baseline later in the cascade.

For example, if a reset removes the default heading margin and a later stylesheet adds another margin, the final result depends on cascade order and selector priority. The browser does not know which stylesheet you intended to be the authority.

Keep the baseline simple:

1. Identify the reset already used by the app, if any.
2. Decide which reset should own the base rules.
3. Load it once in a predictable place.
4. Add application styles after defining how the cascade should work.
5. Inspect common native elements and Ant Design components after the change.

## 5. Understand CSS cascade and specificity

The cascade determines which matching CSS declaration wins. Important inputs include origin, cascade layer, specificity, and source order. Specificity is a measure of selector strength. A broad selector such as `button` generally has lower specificity than a class selector.

Ant Design uses CSS-in-JS and, in supported versions, lowers selector priority with `:where(...)` by default. This helps application styles override components with less effort. A reset stylesheet or another global stylesheet can still affect the result, especially if the cascade layers and import order are not planned.

If you import Ant Design's reset in a project that uses layered styles, follow the current [CSS compatibility guide](https://ant.design/docs/react/compatible-style/). The guide explains how to put reset styles and Ant Design styles into appropriate layers. Do not copy a CSS-layer setup unless you understand which stylesheets it applies to.

## 6. Keep application CSS focused

Your own CSS is still useful for page layout, custom sections, and content that is not provided by Ant Design. For example, a global stylesheet can set the page background and minimum height:

```css
html,
body,
#root {
  min-height: 100%;
}

body {
  margin: 0;
}
```

This is a small application rule, not a complete reset. If you use a reset, check whether it already sets body margin before adding a duplicate rule.

Avoid broad overrides such as:

```css
button {
  all: unset;
}
```

This can remove expected appearance and interaction cues from native buttons and Ant Design buttons. If you need a custom style, scope it to an application class or use a supported component token or prop.

## 7. Ant Design 6 `zeroRuntime` is a special mode

By default, Ant Design generates component styles through its styling runtime. Ant Design 6 also provides a `zeroRuntime` mode. When enabled, components do not generate their styles at runtime, so the application must import the prebuilt Ant Design CSS for that setup.

Conceptually, the configuration looks like this:

```jsx
import 'antd/dist/antd.css';
import { ConfigProvider } from 'antd';

function Root({ children }) {
  return (
    <ConfigProvider theme={{ zeroRuntime: true }}>
      {children}
    </ConfigProvider>
  );
}

export default Root;
```

This is not the default beginner setup. Do not enable `zeroRuntime` unless you deliberately want that styling mode and have followed its current documentation. If you enable it, the static stylesheet and any cascade layers must be configured together.

## 8. Diagnose an unstyled component

If a component appears unstyled, check the simplest possibilities first:

1. Confirm that the component is imported from the intended package.
2. Confirm that the package installation completed.
3. Check the browser console and terminal for errors.
4. Check that custom CSS has not overridden the component styles.
5. Confirm that `zeroRuntime` was not enabled without importing the required static CSS.
6. Check the official style instructions for the installed Ant Design version.

Do not immediately add several historical CSS imports. Find out whether the project uses the default style runtime, static styles, or a special integration.

## 9. Common questions

### Do I need to import `antd/dist/antd.css` in a normal Vite app?

Usually not when using Ant Design's default CSS-in-JS style behavior. The component styles are supplied by the library. A full stylesheet import is used for special setups such as Ant Design 6 `zeroRuntime` or other documented configurations.

### Do I need to import `antd/dist/reset.css`?

No. It is optional. Import it if the app needs Ant Design's reset rules for native HTML elements and after checking for conflicts with other reset or global styles.

### Does the reset style all Ant Design components?

No. A reset establishes baseline styles for native elements. Component styling is handled by the library's component style system or a special static-style configuration.

### Why does an old tutorial ask me to import a stylesheet?

The tutorial may target an older Ant Design version or a special build mode. Read the date and version, then compare its style instructions with the official documentation for your installed version.

### Can a reset make a component look wrong?

Yes. A reset affects global HTML elements and may interact with Ant Design's stylesheet order or cascade layers. Check the compatibility guide and inspect the result after importing it.

### What is `zeroRuntime`?

It is an Ant Design 6 theme setting that disables runtime component style generation. The application must provide the prebuilt component stylesheet. It is a deliberate performance and styling configuration, not a required setup step.

### Can I still write my own CSS?

Yes. Use application CSS for layout and application-specific content. Prefer component props and design tokens when changing shared Ant Design component appearance. Keep selectors scoped so they do not unexpectedly affect unrelated components.

### Why did a body margin return after I imported a reset?

Check whether your reset includes a body margin rule and inspect which stylesheet loads last. One declaration may be overriding another. Remove redundant rules or adjust the cascade intentionally.

## 10. Practice with answers

### Exercise 1: Choose the default setup

You created a Vite React app, installed `antd`, and have not enabled `zeroRuntime`. Do you need to import a full Ant Design CSS file just to see a `Button`?

**Answer:** Usually no. The default styling system supplies component styles. Check the docs if the project has a special build or styling configuration.

### Exercise 2: Decide whether to add a reset

Your project already imports a global reset from another library. Should you automatically import the Ant Design reset too?

**Answer:** No. First check what the existing reset does and whether the app needs another one. Multiple resets can overlap and create unexpected cascade behavior.

### Exercise 3: Diagnose a raw-looking Ant Design component

The app has `theme={{ zeroRuntime: true }}` but no component stylesheet import. What is the likely cause?

**Answer:** `zeroRuntime` disables runtime component style generation. The special setup needs the generated or packaged Ant Design CSS as described in the current documentation.

### Exercise 4: Keep a custom style safe

You want to add spacing around one page's save button. Should you write a global `button` selector?

**Answer:** No. Scope the style to the page or a dedicated class, or use an appropriate component prop. A global button selector can affect unrelated native and Ant Design buttons.

### Exercise 5: Check after importing the reset

Name four things to inspect after adding a reset.

**Answer:** Inspect headings, paragraphs, links, and form controls. Also check Ant Design buttons and cards, as well as spacing and cascade behavior. Any four of these are valid.

## Chapter recap

- Ant Design's default component styling is provided through its styling system.
- A reset stylesheet normalizes browser defaults. It does not replace component styles or define a whole design.
- Ant Design's reset is optional. Do not stack resets without understanding their overlap.
- CSS cascade order, specificity, and layers can affect the appearance of components.
- Ant Design 6 `zeroRuntime` is a special mode that requires a static component stylesheet.
- Prefer current instructions for the installed version over old stylesheet recipes.

## References

- [Ant Design CSS compatibility guide](https://ant.design/docs/react/compatible-style/)
- [Ant Design: Customize theme](https://ant.design/docs/react/customize-theme/)
- [Ant Design of React: introduction and installation](https://ant.design/docs/react/introduce/)
- [MDN: Introduction to the CSS cascade](https://developer.mozilla.org/en-US/docs/Web/CSS/Cascade)
- [MDN: CSS specificity](https://developer.mozilla.org/en-US/docs/Web/CSS/Specificity)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./010-configure-the-application-with-configprovider.md">Previous: Configure the Application with ConfigProvider</a></td>
      <td align="right"><a href="./012-understand-css-in-js-and-semantic-dom.md">Next: Understand CSS-in-JS and Semantic DOM</a></td>
    </tr>
  </tbody>
</table>

<hr>
