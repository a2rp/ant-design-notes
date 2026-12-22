# 064 - Improve Performance and Bundle Size

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./063-test-components-and-user-flows.md">Previous: Test Components and User Flows</a></td>
      <td align="right"><a href="./065-debug-common-ant-design-issues.md">Next: Debug Common Ant Design Issues</a></td>
    </tr>
  </tbody>
</table>

<hr>



Performance work should begin with evidence. A slow page may be caused by a large JavaScript bundle, an expensive render, too many DOM nodes, a slow request, or a layout problem. Applying memoization everywhere can make code harder to understand without fixing the cause.

## Learning goals

- Measure production performance before changing code.
- Reduce unnecessary rendering and inspect bundle output.
- Choose pagination or virtualization based on the data and task.
- Validate performance changes against a baseline.

## Measure before changing code

Use browser performance tools, a production build, and React Profiler to identify the slow part. Compare the initial load and an interaction separately. Look at JavaScript transfer and parse time, repeated renders, long tasks, layout shifts, and network waterfalls. A development build is not a reliable measure of production bundle size or runtime performance.

Record a baseline and define what improvement matters, such as faster first route load or smooth table filtering. Recheck the same workflow after the change. If performance is already acceptable, prefer simpler code.

## Keep imports and package usage intentional

Import only the Ant Design components and icons that the app uses. Modern tooling can tree-shake many ESM imports, but the final result depends on package exports, bundler configuration, and import patterns. Avoid importing an entire icon namespace or dynamically selecting icons from a huge object when a named import can be used:

```jsx
import { SearchOutlined } from '@ant-design/icons';
import { Button, Input } from 'antd';

export function SearchAction() {
  return <Button icon={<SearchOutlined />}>Search</Button>;
}
```

Inspect the actual production bundle with the analyzer supported by the project's bundler. Do not assume that source-level import style alone proves what is included.

## Reduce unnecessary rendering

Keep state near the components that need it. If typing into a search field causes an entire dashboard to rerender, split the page into sensible regions or defer expensive derived work. Calculate derived data from the current source state and memoize it only when measurement shows the calculation is costly. `useMemo` and `useCallback` have their own complexity and do not automatically make a page faster.

Use stable keys for lists. Keep object and callback identities stable when they are inputs to expensive memoized children and changing them is causing measured work. Avoid recreating large data arrays on each render. Use React Profiler to inspect actual render frequency and duration.

## Handle large tables and collections

Rendering thousands of rows at once can create a large DOM and slow updates. Prefer server-side pagination or filtering when the dataset is large. If client-side data is suitable, use pagination and virtual scrolling only when the user experience supports it. Ant Design Table has virtual rendering options in supported versions, with constraints around scroll configuration and custom body components. Read the installed version's docs before enabling it.

Virtualization renders only the visible region, which can affect browser find, screen-reader navigation, row heights, and focus. Test keyboard movement, dynamic heights, sticky columns, and responsive behavior. For many product tables, paginating a manageable number of rows is simpler and more predictable.

## Load routes and heavy features when needed

Split infrequently used pages or heavy editors from the initial route using the router's lazy loading support or `React.lazy`. Provide a useful loading state and verify that direct deep links still work. Do not split every tiny component: too many chunks and requests can add overhead.

Defer expensive charts, maps, and rich editors until the user reaches the relevant view or explicitly opens the feature. Lazy-load large images and reserve their dimensions so content does not jump while they load.

## Avoid expensive style and layout work

Use Ant Design tokens and documented styles rather than frequently changing large inline style objects across a huge tree. Avoid measuring DOM layout in render. If custom code must measure or observe an element, use the appropriate browser APIs such as `ResizeObserver` and clean up observers. Limit animations that trigger layout or repaint across large areas.

For a dashboard, avoid rendering every chart and table on every route when only one page is visible. Use route boundaries, stable data ownership, and a clear loading strategy.

## Check bundle and network costs

Review duplicate dependencies, large locale data, icon packs, and assets. Keep dependencies current using the project's normal upgrade process, but do not upgrade a major version solely for a guessed performance gain. Compress and size images appropriately. Cache data and static assets with policies that match their freshness and privacy requirements.

Bundle analysis can reveal a package that is unexpectedly large. Replace it only after checking whether the replacement supports the needed functionality, accessibility, and maintenance expectations. Smaller code is not automatically faster if it causes more network requests or expensive runtime work.

### Common questions

**Should I wrap every component in `memo`?** No. Measure first. Memoization helps only when skipping a costly render is more valuable than comparing props and maintaining stable inputs.

**Is virtual scrolling always better for tables?** No. It can improve very large lists but adds constraints and can affect accessibility and browser features. Server pagination or ordinary pagination may be a better fit.

**Do named imports guarantee a small bundle?** No. They help bundlers identify used exports, but verify the production output with a bundle analyzer.

**Should I lazy-load every route and component?** No. Split substantial or infrequently used features. Excessive small chunks can add request and coordination overhead.

## Key takeaways

- Measure production behavior before optimizing and compare the same workflow afterward.
- Keep state and data scoped to reduce unnecessary work; memoize only where profiling justifies it.
- Use pagination or virtualization thoughtfully for large collections and test their accessibility constraints.
- Inspect bundles, defer heavy features, and optimize assets based on real evidence.

## References

- [React: Profiler](https://react.dev/reference/react/Profiler)
- [React: useMemo](https://react.dev/reference/react/useMemo)
- [Ant Design Table](https://ant.design/components/table)
- [Vite: Build Performance](https://vite.dev/guide/performance)
- [Chrome DevTools: Performance](https://developer.chrome.com/docs/devtools/performance/overview)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./063-test-components-and-user-flows.md">Previous: Test Components and User Flows</a></td>
      <td align="right"><a href="./065-debug-common-ant-design-issues.md">Next: Debug Common Ant Design Issues</a></td>
    </tr>
  </tbody>
</table>

<hr>
