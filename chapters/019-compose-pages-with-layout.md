# Chapter 019: Compose Pages with Layout

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./018-build-actions-with-button-and-floatbutton.md">Previous: Build Actions with Button and FloatButton</a></td>
      <td align="right"><a href="./020-build-responsive-grids-and-breakpoints.md">Next: Build Responsive Grids and Breakpoints</a></td>
    </tr>
  </tbody>
</table>

<hr>



Most application pages have a shared structure: a navigation area, a header, a main content region, and sometimes a footer or sidebar. Ant Design's `Layout` components provide a starting structure for these regions. They do not decide the complete page design for you, but they help organize a responsive shell.

## Learning goals

- Compose a page with `Layout`, `Header`, `Sider`, `Content`, and `Footer`.
- Use `Layout.Sider` for a collapsible navigation region.
- Configure responsive collapse with a breakpoint.
- Understand when to use a fixed, sticky, or normal-flow region.
- Make a layout resilient to long content and small viewports.

## 1. Start with the basic structure

`Layout` can be nested to express the page regions. A common arrangement places a header above a sidebar and content, then a footer below them.

```jsx
import { Layout, Typography } from 'antd';

const { Header, Content, Footer, Sider } = Layout;

function WorkspacePage() {
  return (
    <Layout style={{ minHeight: '100vh' }}>
      <Sider theme="light">
        <div style={{ padding: 16 }}>Northstar</div>
      </Sider>
      <Layout>
        <Header style={{ background: '#fff' }}>
          <Typography.Text strong>Workspace</Typography.Text>
        </Header>
        <Content style={{ padding: 24 }}>
          <Typography.Title level={1}>Overview</Typography.Title>
          <Typography.Paragraph>Workspace content goes here.</Typography.Paragraph>
        </Content>
        <Footer>© 2026 Northstar</Footer>
      </Layout>
    </Layout>
  );
}

export default WorkspacePage;
```

`minHeight: '100vh'` allows the shell to fill at least the viewport height. If the content grows, the page can grow too. This is often safer than assigning a fixed height to the entire page and clipping its content.

## 2. Add navigation with `Menu`

Use `Menu` inside the sider for navigation items. Prefer stable keys and connect selection to the application router or state.

```jsx
import { AppstoreOutlined, SettingOutlined } from '@ant-design/icons';
import { Layout, Menu } from 'antd';

const items = [
  { key: '/overview', icon: <AppstoreOutlined />, label: 'Overview' },
  { key: '/settings', icon: <SettingOutlined />, label: 'Settings' },
];

function Sidebar() {
  return (
    <Layout.Sider breakpoint="lg" collapsedWidth={0}>
      <Menu
        defaultSelectedKeys={['/overview']}
        items={items}
        mode="inline"
      />
    </Layout.Sider>
  );
}
```

This configuration collapses the sider when the viewport becomes narrower than the `lg` breakpoint. Setting `collapsedWidth={0}` makes it disappear from the content layout and provides a special trigger. For a production application, decide how users open the navigation on small screens and test the trigger with keyboard and touch input.

## 3. Build a responsive shell

The following example keeps the main content flexible and lets `Layout.Sider` collapse below a breakpoint:

```jsx
import { Menu, Layout, Typography } from 'antd';

const { Header, Content, Footer, Sider } = Layout;

function AdminShell({ children }) {
  return (
    <Layout style={{ minHeight: '100vh' }}>
      <Sider breakpoint="lg" collapsedWidth={0} width={240}>
        <div style={{ color: '#fff', padding: 20 }}>Northstar Admin</div>
        <Menu
          defaultSelectedKeys={['overview']}
          items={[
            { key: 'overview', label: 'Overview' },
            { key: 'reports', label: 'Reports' },
          ]}
          mode="inline"
        />
      </Sider>
      <Layout>
        <Header style={{ alignItems: 'center', display: 'flex' }}>
          <Typography.Title level={4} style={{ margin: 0 }}>
            Admin workspace
          </Typography.Title>
        </Header>
        <Content style={{ minWidth: 0, padding: 24 }}>
          {children}
        </Content>
        <Footer>Workspace administration</Footer>
      </Layout>
    </Layout>
  );
}

export default AdminShell;
```

`minWidth: 0` on the content region is a useful flex-layout safeguard. It allows wide descendants to respect the available layout width instead of forcing the whole shell wider. Tables and charts may still need their own responsive treatment.

## 4. Decide how scrolling should work

The simplest option is normal document scrolling. It works well for most pages and keeps browser behavior predictable. A fixed or sticky header can help users reach navigation on a long page, but it needs care:

- A fixed header is removed from normal flow, so reserve space for it.
- A sticky header remains in flow but sticks after reaching its scroll boundary.
- A sidebar can stay visible while the content scrolls, but ensure the sidebar itself can scroll if its navigation is taller than the viewport.
- Avoid creating nested scroll areas unless the interaction benefits from them.

Ant Design's Layout gives the structural regions. CSS controls positioning and scrolling. Test the result at realistic content lengths instead of only with a short placeholder page.

## 5. Use `hasSider` only when it helps

`Layout` can infer whether it contains a `Sider`. The `hasSider` property is available when the layout needs that information explicitly, such as avoiding a brief layout shift in a server-rendered page. In an ordinary client-rendered page with a direct `Sider` child, you usually do not need to set it manually.

## Common questions

### Does `Layout` automatically create a mobile navigation drawer?

No. `Sider` can collapse at a configured breakpoint, but your application still needs to make the mobile navigation behavior usable. The zero-width trigger can help, and some products choose a dedicated drawer or menu button.

### Should I give the entire page a fixed height?

Usually not. A fixed height can clip long content or create nested scrolling unexpectedly. Use `minHeight: '100vh'` when the shell should fill the viewport but still grow with its content.

### Why does content create horizontal scrolling beside a sider?

A child such as a table, chart, or long text block may have a minimum width larger than the available content area. Set `minWidth: 0` on flexible layout regions and give wide child content its own responsive behavior.

### Can I put two sidebars in a layout?

Yes. Layout supports nested structures and more than one `Sider`. Use multiple sidebars only when the information architecture needs them, and verify the remaining content width at common viewport sizes.

## Practice questions with answers

1. **What is a good starting height for an application shell that should fill the viewport but grow with content?**
   **Answer:** Use `minHeight: '100vh'` on the outer `Layout` rather than a fixed page height.
2. **How can a sider collapse below a desktop breakpoint?**
   **Answer:** Set `breakpoint`, for example `breakpoint="lg"`, and choose an appropriate `collapsedWidth`. A width of zero gives a special trigger.
3. **A chart forces the content area wider than the viewport. What should you inspect?**
   **Answer:** Check the chart container and flexible content region. Set `minWidth: 0` on the content region and configure the chart to fit its responsive parent.

## Key takeaways

- `Layout` provides page structure through Header, Sider, Content, and Footer.
- Use `Sider` breakpoints for responsive collapse and make the small-screen open behavior clear.
- Prefer normal document flow unless a fixed or sticky region provides a concrete benefit.
- Long content, charts, and tables need their own responsive checks.

## References

- [Ant Design: Layout](https://ant.design/components/layout/) - layout regions, responsive sider behavior, and API.
- [Ant Design: Menu](https://ant.design/components/menu/) - navigation menu structure and props.
- [MDN: CSS `min-height`](https://developer.mozilla.org/en-US/docs/Web/CSS/min-height) - viewport-based minimum height behavior.

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./018-build-actions-with-button-and-floatbutton.md">Previous: Build Actions with Button and FloatButton</a></td>
      <td align="right"><a href="./020-build-responsive-grids-and-breakpoints.md">Next: Build Responsive Grids and Breakpoints</a></td>
    </tr>
  </tbody>
</table>

<hr>
