# 065 - Debug Common Ant Design Issues

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./064-improve-performance-and-bundle-size.md">Previous: Improve Performance and Bundle Size</a></td>
      <td align="right"><a href="./066-use-ant-design-with-nextjs-and-server-rendering.md">Next: Use Ant Design with Next.js and Server Rendering</a></td>
    </tr>
  </tbody>
</table>

<hr>



When a component looks or behaves unexpectedly, make the problem reproducible before adding a CSS override. Record the Ant Design version, React version, browser, provider configuration, and smallest component example that shows the issue. Many apparent component bugs come from missing styles, conflicting providers, stale state, or an unsupported customization.

## Learning goals

- Match component APIs to the installed Ant Design version.
- Trace style and theme problems with provider and browser tools.
- Diagnose form, overlay, key, and hydration issues.
- Reduce failures to a reproducible example.

## Check version and supported API first

Read the installed package version and use matching documentation. Ant Design APIs and tokens can change between major releases, and examples found online may belong to a different version. Check the project's lockfile and package manager output rather than assuming the latest docs match.

When a prop does nothing, verify its exact name, expected type, and version availability. Check the browser console and terminal for warnings. An invalid prop may be ignored, passed to the DOM, or produce a warning without an obvious failure.

## Diagnose missing or inconsistent styles

Confirm the application has the required Ant Design style setup for the installed release. Check the official installation instructions for CSS-in-JS or any reset stylesheet used by the version. Look for global resets, CSS frameworks, or selectors that override component styles. Inspect computed styles in browser developer tools to find which declaration wins.

If a theme token appears ignored, inspect the nearest `ConfigProvider`, nested providers, theme algorithm, and component-specific tokens. A child provider can override a parent. Confirm the token is supported for that component and version. Avoid escalating selector specificity until you know the source of the conflicting style.

## Diagnose Form behavior

If a field does not update, check that `Form.Item name` is set and the control follows the expected `value` and `onChange` contract. Custom components may need `valuePropName`, `trigger`, or a controlled adapter. Avoid maintaining a second state copy that competes with the form store.

If initial values do not change after data arrives, remember that `initialValues` initializes the form and is not a reactive binding. Use the Form instance's supported `setFieldsValue` or `resetFields` methods when loading or switching records. Watch for field names that do not match the submitted object shape. A validation error that is not visible may be caused by rules not being attached to the field or by custom rendering that hides feedback.

## Diagnose overlays and stacking

Tooltip, Dropdown, Modal, and Popover may render in a portal. If the overlay is clipped or positioned unexpectedly, inspect its container, ancestor transforms, scroll containers, and z-index context. Use documented container props for the installed version. Do not set a huge global z-index, which can put the overlay above unrelated system dialogs and still fail inside another stacking context.

If clicking inside an overlay closes it, inspect event propagation and controlled `open` state. If the overlay does not close after selection, check whether the component is controlled and whether the parent updates its state. Test Escape, outside click, and focus return.

## Diagnose React key and state problems

Warnings about missing keys usually indicate that repeated children need stable identifiers. Do not use array position when items can be inserted, removed, or reordered. For a table, confirm every record has a unique `rowKey` or key field. Incorrect keys can make selected state or input values appear attached to the wrong row.

If the UI displays old values after an update, find the source of truth. Check whether state is mutated in place, whether a stale closure is used, or whether an effect is synchronizing duplicate state. Create new arrays and objects for React updates and derive display values from the current state.

## Diagnose SSR and hydration problems

Server-rendered applications can fail hydration when the server and browser produce different initial markup. Causes include viewport-dependent rendering, timestamps, random IDs, locale or time-zone differences, and theme state read only from browser storage. Use the framework's supported Ant Design SSR integration and ensure generated styles are collected and ordered as documented.

Do not silence hydration warnings without fixing the mismatch. Make the initial render deterministic, then apply browser-only state in the supported client lifecycle. Follow the framework and Ant Design instructions for style extraction and cache handling.

## Create a minimal reproduction

1. Capture the exact error and steps that trigger it.
2. Confirm package versions and reproduce in a small component.
3. Remove unrelated providers, CSS, and state until the issue remains.
4. Inspect warnings, computed styles, props, and network responses.
5. Compare the example with documentation for the installed version.
6. Add a regression test after identifying the cause.

For production-only issues, compare production build settings, browser console output, deployment environment, and direct-route behavior. A development server may hide missing SPA fallback, asset path, or environment configuration problems.

### Common questions

**Why does a theme token not change the component?** It may be unsupported for that component, overridden by a nested provider or CSS rule, or named differently in the installed version. Inspect the documented token table and computed styles.

**Why is a Form field missing from submitted values?** Check `Form.Item name`, the custom control's value contract, conditional field preservation, and the exact form instance being submitted.

**Why is a popup behind another element even with a high z-index?** Stacking contexts and portal containers affect ordering. Inspect the overlay container and positioned ancestors instead of raising z-index globally.

**Should I disable warnings to clean the console?** No. Warnings often identify real contract or accessibility problems. Fix the cause and suppress only a documented, understood false positive in a narrow scope.

## Key takeaways

- Match documentation and examples to the installed Ant Design version.
- Inspect provider configuration and computed styles before writing overrides.
- Keep form and React state contracts clear, stable, and singular.
- Reduce failures to a small reproduction and add a regression test once fixed.

## References

- [Ant Design FAQ](https://ant.design/docs/react/faq)
- [Ant Design Form](https://ant.design/components/form)
- [Ant Design ConfigProvider](https://ant.design/components/config-provider)
- [React: Hydration errors](https://react.dev/errors/418)
- [React: Rendering lists](https://react.dev/learn/rendering-lists)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./064-improve-performance-and-bundle-size.md">Previous: Improve Performance and Bundle Size</a></td>
      <td align="right"><a href="./066-use-ant-design-with-nextjs-and-server-rendering.md">Next: Use Ant Design with Next.js and Server Rendering</a></td>
    </tr>
  </tbody>
</table>

<hr>
