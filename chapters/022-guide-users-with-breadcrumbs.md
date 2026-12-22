# Chapter 022: Guide Users with Breadcrumbs

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./021-arrange-content-with-flex-space-and-divider.md">Previous: Arrange Content with Flex, Space, and Divider</a></td>
      <td align="right"><a href="./023-navigate-with-menus.md">Next: Navigate with Menus</a></td>
    </tr>
  </tbody>
</table>

<hr>



A breadcrumb shows where the current page sits in a hierarchy and gives users a short path back to higher levels. It is most useful in applications with nested sections, such as Workspace, Projects, and Project details. A breadcrumb should match the real information architecture and should not replace the main navigation.

## Learning goals

- Decide when a breadcrumb helps users.
- Render items with the current `items` API.
- Mark the current page as the final item.
- Connect breadcrumb items to React Router.
- Avoid confusing or overly long breadcrumb trails.

## 1. Build a basic breadcrumb

Ant Design `Breadcrumb` accepts an `items` array. Each item has a title, and earlier items can include a path or link:

```jsx
import { Breadcrumb } from 'antd';

function ProjectBreadcrumb() {
  return (
    <Breadcrumb
      items={[
        { title: 'Workspace', href: '/workspace' },
        { title: 'Projects', href: '/workspace/projects' },
        { title: 'Website refresh' },
      ]}
    />
  );
}
```

The final item represents the current page, so it normally does not need a navigation target. Keep labels concise and consistent with the page titles users see elsewhere.

## 2. Use breadcrumbs for hierarchical location

Breadcrumbs are most valuable when a page has at least a few meaningful levels and users may need to return to a parent. For example:

```text
Workspace / Projects / Website refresh / Activity
```

They are less useful for a flat site with only a few pages or for a workflow whose previous step is not a true parent location. In a multi-step form, a step indicator may describe progress better than a breadcrumb.

## 3. Connect breadcrumbs to React Router

Using `href` for internal routes can trigger a full browser navigation. With React Router, render the item through its `Link` component:

```jsx
import { Breadcrumb } from 'antd';
import { Link } from 'react-router-dom';

const routes = [
  { path: '/workspace', title: 'Workspace' },
  { path: '/workspace/projects', title: 'Projects' },
  { path: '/workspace/projects/website-refresh', title: 'Website refresh' },
];

function itemRender(route, params, allRoutes) {
  const currentPath = allRoutes[allRoutes.length - 1].path;
  const isCurrentPage = route.path === currentPath;

  if (isCurrentPage) {
    return <span aria-current="page">{route.title}</span>;
  }

  return <Link to={route.path}>{route.title}</Link>;
}

function RoutedBreadcrumb() {
  return <Breadcrumb itemRender={itemRender} items={routes} />;
}
```

The final route is text instead of a link and is identified as the current page. `itemRender` receives route information from the breadcrumb. Adapt this pattern to the route data and React Router version used by your application.

## 4. Add a custom separator when it helps

The default separator is `/`. A different separator can be used for the whole breadcrumb when it better fits the design:

```jsx
<Breadcrumb separator="›" items={items} />
```

Use a separator that is visually clear and does not look like another clickable item. In newer versions, individual separator items can also be represented in the `items` configuration. Check the installed version's documentation before using version-specific syntax.

## 5. Keep long paths manageable

Deep hierarchies can create long breadcrumb trails. Consider these approaches:

- Use concise names while keeping them recognizable.
- Include only meaningful parent levels.
- Use a dropdown for an intermediate level when users need access to its siblings.
- Allow the breadcrumb to wrap or scroll appropriately on narrow screens.
- Keep the current page visible and understandable.

Do not remove levels that users need to understand their location. If a path is too deep to fit, consider improving the information architecture rather than hiding essential context.

## 6. Make current location clear

The current page should be visually distinct and should not behave like a parent link. Give each earlier item a real destination. Avoid links to `#` or empty URLs, because they appear interactive without taking the user somewhere meaningful.

If a breadcrumb is the only context for a nested page, make sure it is present in the accessible page structure and that its labels communicate the hierarchy. Do not rely only on the separator shape to explain the relationship.

## Common questions

### Should the final breadcrumb item be clickable?

Usually no. It represents the current page. Show it as text and identify it as the current page where appropriate.

### Are breadcrumbs a replacement for a sidebar or primary navigation?

No. They show the current hierarchy and provide parent navigation. Primary navigation helps users move between main areas of the application.

### Should every page have a breadcrumb?

No. Use one when it helps users understand and move through a hierarchy. It can add noise to simple or flat pages.

### Can Breadcrumb use route data directly?

It can accept route-like `items`, and `itemRender` can adapt the rendered item. For client-side navigation, integrate with the router so internal links use its `Link` component.

## Practice questions with answers

1. **A page is three levels deep inside a project hierarchy. What should its breadcrumb show?**
   **Answer:** Show concise parent labels in order, followed by the current page as the final non-link item.
2. **Why use React Router's `Link` rather than an internal `href`?**
   **Answer:** The router link performs client-side navigation and preserves the router's navigation behavior instead of asking the browser to load a new document.
3. **A short registration wizard has steps but no parent-child page structure. Is a breadcrumb the best progress display?**
   **Answer:** Usually not. A step indicator more directly communicates progress through a workflow.

## Key takeaways

- Breadcrumbs show hierarchical location and provide access to parent levels.
- Use real destinations for ancestors and non-clickable text for the current page.
- Integrate internal items with the application's router.
- Keep paths concise and test them on small screens.

## References

- [Ant Design: Breadcrumb](https://ant.design/components/breadcrumb/) - items, separators, rendering, and route integration.
- [React Router: Link](https://reactrouter.com/api/components/Link) - client-side navigation links.
- [W3C WAI: Menus and Navigation](https://www.w3.org/WAI/tutorials/menus/) - accessible navigation structures.

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./021-arrange-content-with-flex-space-and-divider.md">Previous: Arrange Content with Flex, Space, and Divider</a></td>
      <td align="right"><a href="./023-navigate-with-menus.md">Next: Navigate with Menus</a></td>
    </tr>
  </tbody>
</table>

<hr>
