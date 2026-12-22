# 061 - Use Ant Design with React Router

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./060-compose-reusable-components-and-patterns.md">Previous: Compose Reusable Components and Patterns</a></td>
      <td align="right"><a href="./062-connect-forms-to-apis-and-asynchronous-data.md">Next: Connect Forms to APIs and Asynchronous Data</a></td>
    </tr>
  </tbody>
</table>

<hr>



Ant Design provides visual and interaction components. React Router connects pages to URLs and browser navigation. They work well together when each has a clear job: the router owns location and route matching, while Ant Design renders navigation and layout. This chapter uses the declarative APIs common to current React Router releases; check the documentation for the version installed in your app because package modes and APIs evolve.

## Learning goals

- Compose shared Ant Design layouts with nested routes.
- Connect Menu selection to the current URL.
- Keep shareable filter state in query parameters.
- Verify deep links, focus, and scroll behavior.

## Define routes separately from the application shell

The shell usually contains persistent navigation, a header, and a content outlet. Route pages provide the changing content. With the declarative router API:

```jsx
import { createBrowserRouter, RouterProvider } from 'react-router-dom';
import { AppShell } from './AppShell';
import { OverviewPage } from './pages/OverviewPage';
import { ProjectsPage } from './pages/ProjectsPage';
import { NotFoundPage } from './pages/NotFoundPage';

const router = createBrowserRouter([
  {
    path: '/',
    element: <AppShell />,
    children: [
      { index: true, element: <OverviewPage /> },
      { path: 'projects', element: <ProjectsPage /> },
      { path: '*', element: <NotFoundPage /> },
    ],
  },
]);

export function App() {
  return <RouterProvider router={router} />;
}
```

The shell must render an `Outlet` where the matched child route appears:

```jsx
import { Layout } from 'antd';
import { Outlet } from 'react-router-dom';

export function AppShell() {
  return (
    <Layout className="app-shell">
      <AppSidebar />
      <Layout>
        <AppHeader />
        <Layout.Content>
          <Outlet />
        </Layout.Content>
      </Layout>
    </Layout>
  );
}
```

Nested routes keep shared layout in one place. The child page changes without duplicating the sidebar and header. Use an index route for the shell's default page and a route-specific not-found page for unknown paths.

## Connect an Ant Design Menu to the URL

Use `Link` or `NavLink` for navigation rather than a clickable `div`. The URL should update browser history and support opening in a new tab. For a menu, derive the selected key from the current location:

```jsx
import { Menu } from 'antd';
import { NavLink, useLocation } from 'react-router-dom';

const items = [
  {
    key: '/',
    label: <NavLink to="/">Overview</NavLink>,
  },
  {
    key: '/projects',
    label: <NavLink to="/projects">Projects</NavLink>,
  },
];

export function AppSidebar() {
  const location = useLocation();
  const selectedKey = location.pathname.startsWith('/projects')
    ? '/projects'
    : '/';

  return <Menu items={items} mode="inline" selectedKeys={[selectedKey]} />;
}
```

For complex route patterns, use a helper that maps route matches to menu keys instead of accumulating `startsWith` checks. Keep parent menu groups open when a descendant route is active. On mobile, close the navigation drawer after a route selection and ensure focus returns to its trigger.

## Keep filters and pagination in the URL when useful

If a user should be able to bookmark, share, or refresh a filtered view, represent that state in query parameters. React Router exposes `useSearchParams`:

```jsx
import { Select } from 'antd';
import { useSearchParams } from 'react-router-dom';

export function StatusFilter() {
  const [searchParams, setSearchParams] = useSearchParams();
  const status = searchParams.get('status') ?? 'all';

  function updateStatus(nextStatus) {
    const next = new URLSearchParams(searchParams);
    if (nextStatus === 'all') {
      next.delete('status');
    } else {
      next.set('status', nextStatus);
    }
    next.delete('page');
    setSearchParams(next);
  }

  return (
    <Select
      aria-label="Filter projects by status"
      onChange={updateStatus}
      value={status}
      options={[
        { value: 'all', label: 'All statuses' },
        { value: 'active', label: 'Active' },
        { value: 'paused', label: 'Paused' },
      ]}
    />
  );
}
```

The selected value comes from the URL, so Back and Forward can restore prior filters. Remove a page parameter when a filter change makes the current page invalid. Keep transient interface state such as whether a tooltip is open in component state unless it needs to be shareable.

## Load route content and handle failures

Large page components can be lazy-loaded with `React.lazy` and `Suspense`, or with the router's route data APIs where appropriate. Provide a loading state that communicates progress and a route error boundary that explains what users can do next. Avoid rendering a blank page while data loads. Ant Design `Spin`, `Skeleton`, `Alert`, and `Result` can help, but the message should fit the actual failure.

When a direct URL is refreshed in production, the web server must serve the app entry point for client-side routes. Configure the deployment platform's single-page application fallback and test deep links, not only navigation from the home page.

## Accessibility and scroll behavior

Use real links so keyboard and browser behavior work naturally. Set a meaningful document title on navigation, move focus to the new page heading when appropriate, and announce route changes for assistive technology when your setup requires it. A sidebar that remains visible should not trap focus. After navigating from a mobile drawer, close it and place focus sensibly.

For long pages, decide whether navigation should preserve scroll position or start the new route at the top. React Router has scroll restoration APIs in supported router modes. If implementing a small custom scroll-to-top component, listen to location changes and avoid interrupting back/forward restoration unexpectedly.

### Common questions

**Should Ant Design Menu own routing?** No. Menu can display selection and invoke actions, but React Router should own the URL and navigation history. Use links within menu items and derive selection from the location.

**Should every UI state go in query parameters?** No. Put state in the URL when sharing, bookmarking, or browser history is valuable. Keep temporary presentation state local.

**Why does a route work by clicking but fail on refresh?** The production server may not be configured to return the app entry point for client-side paths. Add the platform's SPA fallback and test a direct deep link.

**Can I use Ant Design's `Link` for page navigation?** Ant Design Typography has a Link component, but it is not a router link by default. Use React Router `Link` or `NavLink` to get client-side navigation and preserve expected link behavior.

## Key takeaways

- Keep route matching and history in React Router, and use Ant Design for layout and controls.
- Build shared shells with nested routes and `Outlet`.
- Derive selected navigation and shareable filters from the current location.
- Test direct deep links, refresh fallback, keyboard navigation, focus, and scroll behavior.

## References

- [React Router: Routing](https://reactrouter.com/start/declarative/routing)
- [React Router: Link](https://reactrouter.com/api/components/Link)
- [React Router: useSearchParams](https://reactrouter.com/api/hooks/useSearchParams)
- [React Router: ScrollRestoration](https://reactrouter.com/api/components/ScrollRestoration)
- [Ant Design Menu](https://ant.design/components/menu)
- [Ant Design Layout](https://ant.design/components/layout)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./060-compose-reusable-components-and-patterns.md">Previous: Compose Reusable Components and Patterns</a></td>
      <td align="right"><a href="./062-connect-forms-to-apis-and-asynchronous-data.md">Next: Connect Forms to APIs and Asynchronous Data</a></td>
    </tr>
  </tbody>
</table>

<hr>
