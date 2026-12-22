# 066 - Use Ant Design with Next.js and Server Rendering

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./065-debug-common-ant-design-issues.md">Previous: Debug Common Ant Design Issues</a></td>
      <td align="right"><a href="./067-upgrade-and-migrate-ant-design.md">Next: Upgrade and Migrate Ant Design</a></td>
    </tr>
  </tbody>
</table>

<hr>



Next.js App Router pages and layouts are Server Components by default. Ant Design includes interactive controls that need browser behavior, while its CSS-in-JS styles must be collected correctly during server rendering to avoid a flash of unstyled content. Integration requires a small amount of framework-specific setup and clear boundaries between server-rendered and interactive UI.

Next.js and Ant Design APIs change over time. Use the official integration guide for the versions installed in your project, especially when using a major framework upgrade.

## Learning goals

- Configure first-render style extraction for the App Router.
- Separate Server Components from interactive client boundaries.
- Place Ant Design providers where context is needed.
- Check hydration and production hard-refresh behavior.

## Add the Ant Design style registry

For the App Router, the Ant Design guide recommends `@ant-design/nextjs-registry` so first-screen styles can be extracted and injected into the HTML. Install the package using the project package manager, then place the registry around the application tree in the root layout:

```tsx
import type { ReactNode } from 'react';
import { AntdRegistry } from '@ant-design/nextjs-registry';

export default function RootLayout({ children }: { children: ReactNode }) {
  return (
    <html lang="en">
      <body>
        <AntdRegistry>{children}</AntdRegistry>
      </body>
    </html>
  );
}
```

Follow the current integration documentation if the registry API or supported Next.js versions differ. Verify the first server response and a hard refresh, not only client-side navigation. Missing style extraction can appear as a brief unstyled flash or differences between initial load and later navigation.

## Keep Server and Client boundaries small

A page can fetch data and render static structure on the server. Add `'use client'` at the top of the smallest module that needs state, event handlers, context, or browser APIs. That directive marks a client entry point and its imported module graph for client-side use, so placing it on the root layout without need can increase shipped JavaScript.

For example, keep the page as a Server Component and place a small interactive control behind a client boundary:

```tsx
// app/projects/page.tsx
import { ProjectFilters } from './ProjectFilters';
import { getProjects } from '@/lib/projects';

export default async function ProjectsPage() {
  const projects = await getProjects();

  return (
    <main>
      <h1>Projects</h1>
      <ProjectFilters projects={projects} />
    </main>
  );
}
```

```tsx
// app/projects/ProjectFilters.tsx
'use client';

import { Select } from 'antd';
import { useState } from 'react';

export function ProjectFilters({ projects }) {
  const [status, setStatus] = useState('all');
  const options = [
    { value: 'all', label: 'All projects' },
    { value: 'active', label: 'Active projects' },
  ];

  return <Select onChange={setStatus} options={options} value={status} />;
}
```

Props crossing the server/client boundary must be serializable. Do not pass callbacks, class instances, or browser-only objects from a Server Component to a Client Component. A Server Component can render and pass content through a `children` slot to a client wrapper when that composition fits the design.

## Place providers where they are needed

`ConfigProvider` uses React context and should live in a client component when it needs to provide interactive theme or locale context to Ant Design controls. Keep that provider focused rather than marking every route file as client code. A common structure is a small `app/providers.tsx` client component rendered from the server root layout:

```tsx
// app/providers.tsx
'use client';

import type { ReactNode } from 'react';
import { ConfigProvider } from 'antd';

export function Providers({ children }: { children: ReactNode }) {
  return <ConfigProvider>{children}</ConfigProvider>;
}
```

```tsx
// app/layout.tsx
import type { ReactNode } from 'react';
import { AntdRegistry } from '@ant-design/nextjs-registry';
import { Providers } from './providers';

export default function RootLayout({ children }: { children: ReactNode }) {
  return (
    <html lang="en">
      <body>
        <AntdRegistry>
          <Providers>{children}</Providers>
        </AntdRegistry>
      </body>
    </html>
  );
}
```

The registry handles style collection; the provider supplies runtime configuration. Their order should follow the official guide for the installed versions. Keep application data fetching on the server where practical and pass the minimal serializable data needed by client controls.

## Use components within the App Router

Interactive Ant Design components such as `Button` event handlers, `Form`, `Select`, `Modal`, and `DatePicker` need a client boundary where state or events are used. A component can still render initial HTML during the first response, then hydrate in the browser. Server rendering does not mean the component has no client JavaScript if it is interactive.

The official Ant Design guide notes limitations with some dotted sub-component APIs in Next.js App Router, for example `<Select.Option />` or `<Typography.Text />` in certain integration setups. Prefer the documented `options` or standalone imports where required, and verify behavior against the current guide instead of assuming every API pattern works identically in every bundler.

## Avoid hydration mismatches

The first server output and browser's first render need to agree. Avoid reading `window`, `localStorage`, or viewport size during the initial render. Random IDs, current timestamps, user locale, and time zone can also produce different markup. Render a deterministic initial state, then load browser-only preferences using the supported client lifecycle.

If the interface depends on a saved theme, decide whether to initialize it before hydration with an approved framework mechanism or apply it after mount with a brief consistent fallback. Do not hide hydration errors with suppression unless the mismatch is intentional and localized.

## Verify the production behavior

Run the production build and inspect server-rendered routes. Test a direct URL and hard refresh, check that styles appear immediately, and exercise interactive components after hydration. Confirm there are no browser-global access errors on the server, no hydration warnings, and no unnecessary client bundle expansion from overly broad client boundaries.

### Common questions

**Do I add `'use client'` to every Ant Design component file?** No. Add it at the client entry point where interactivity or browser APIs are needed. Descendant imports in that client module graph are included automatically.

**Does `AntdRegistry` make every component a Server Component?** No. It handles style extraction for server rendering. Interactive controls still need client-side behavior.

**Can the root layout remain a Server Component if it includes providers?** Yes. Render a focused client `Providers` component inside the server layout and keep the rest of the layout server-rendered.

**Why do styles appear after a flash?** Check that the current App Router registry integration is installed and wrapped correctly. Also inspect CSS order and ensure you tested a hard refresh of the production build.

## Key takeaways

- Use the official Ant Design Next.js registry integration for App Router style extraction.
- Keep server-rendered pages and data fetching server-side, adding narrow client boundaries for interactivity.
- Treat `ConfigProvider` as a focused client provider when context or interactive configuration requires it.
- Test hard refresh, hydration, initial styles, and direct routes in a production build.

## References

- [Ant Design: Usage with Next.js](https://ant.design/docs/react/use-with-next)
- [Ant Design Next.js App Router Registry](https://github.com/ant-design/nextjs-registry)
- [Next.js: Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)
- [Next.js: use client directive](https://nextjs.org/docs/app/api-reference/directives/use-client)
- [Next.js: CSS-in-JS libraries](https://nextjs.org/docs/app/building-your-application/styling/css-in-js)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./065-debug-common-ant-design-issues.md">Previous: Debug Common Ant Design Issues</a></td>
      <td align="right"><a href="./067-upgrade-and-migrate-ant-design.md">Next: Upgrade and Migrate Ant Design</a></td>
    </tr>
  </tbody>
</table>

<hr>
