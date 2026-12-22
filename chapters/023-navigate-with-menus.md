# Chapter 023: Navigate with Menus

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./022-guide-users-with-breadcrumbs.md">Previous: Guide Users with Breadcrumbs</a></td>
      <td align="right"><a href="./024-show-actions-with-dropdowns.md">Next: Show Actions with Dropdowns</a></td>
    </tr>
  </tbody>
</table>

<hr>



`Menu` organizes navigation choices into a horizontal or vertical interface. It supports nested items, selected states, and collapsed inline presentation. This chapter covers menu structure, controlled selection, route integration, and choosing a menu mode that matches the page.

## Learning goals

- Define menu items with the `items` prop.
- Choose horizontal, vertical, or inline mode.
- Keep the selected item in sync with the current route.
- Use submenus for meaningful navigation groups.
- Control open submenu state when the interaction requires it.
- Keep menus usable when collapsed or viewed on a small screen.

## 1. Define items with the `items` prop

The `items` prop accepts an array of menu item definitions. Give each item a stable key:

```jsx
import { AppstoreOutlined, SettingOutlined } from '@ant-design/icons';
import { Menu } from 'antd';

const items = [
  { key: 'overview', icon: <AppstoreOutlined />, label: 'Overview' },
  { key: 'settings', icon: <SettingOutlined />, label: 'Settings' },
];

function MainMenu() {
  return <Menu items={items} mode="inline" />;
}
```

Use stable keys that identify the destination or action. Avoid array indexes because the selected item can become incorrect if the item order changes.

## 2. Choose a menu mode

Ant Design supports three common modes:

| Mode | Typical use |
| --- | --- |
| `horizontal` | Primary navigation across the top of a page. |
| `inline` | Sidebar navigation with submenus shown in the menu. |
| `vertical` | Compact navigation where submenus open as popups. |

```jsx
<Menu items={items} mode="horizontal" />
```

Use the mode that fits the page shell and its navigation depth. A horizontal menu with too many items can become crowded. A vertical menu can be more suitable inside a sidebar.

## 3. Keep selected state aligned with the route

For route-based navigation, derive `selectedKeys` from the current location. This ensures the selected item remains correct after a refresh or direct link visit.

```jsx
import { Link, useLocation } from 'react-router-dom';
import { Menu } from 'antd';

const navigation = [
  { path: '/overview', label: 'Overview' },
  { path: '/reports', label: 'Reports' },
  { path: '/settings', label: 'Settings' },
];

function SideNavigation() {
  const location = useLocation();

  const items = navigation.map((item) => ({
    key: item.path,
    label: <Link to={item.path}>{item.label}</Link>,
  }));

  const selectedKey = navigation
    .filter((item) => location.pathname.startsWith(item.path))
    .sort((a, b) => b.path.length - a.path.length)[0]?.path;

  return (
    <Menu
      items={items}
      mode="inline"
      selectedKeys={selectedKey ? [selectedKey] : []}
    />
  );
}
```

The longest matching path handles nested routes such as `/reports/annual` by selecting `/reports`. If route patterns can overlap in more complex ways, derive the active menu key from your route configuration instead of relying on string matching.

## 4. Add a submenu for a real group

Use `children` to represent a meaningful hierarchy:

```jsx
const items = [
  {
    key: 'workspace',
    label: 'Workspace',
    children: [
      { key: '/workspace/members', label: <Link to="/workspace/members">Members</Link> },
      { key: '/workspace/billing', label: <Link to="/workspace/billing">Billing</Link> },
    ],
  },
];
```

Do not nest menus just to reduce a long list. Group only destinations that belong together and use labels that explain the category. Deeply nested menus make destinations harder to discover.

## 5. Control selected and open state

`defaultSelectedKeys` and `defaultOpenKeys` set initial state. Use `selectedKeys` and `openKeys` when application state should control the menu after the initial render:

```jsx
const [openKeys, setOpenKeys] = useState(['workspace']);

<Menu
  items={items}
  mode="inline"
  openKeys={openKeys}
  onOpenChange={setOpenKeys}
  selectedKeys={[currentPageKey]}
/>
```

Controlled state is useful when route changes should open a parent submenu. Do not control a state value and also expect `default...` props to keep updating it. Defaults are for initialization; controlled props provide the current value.

## 6. Support a collapsed sidebar

When a sidebar is collapsed, icons may remain while labels are hidden. Provide recognizable icons and keep tooltips enabled when appropriate:

```jsx
<Menu
  inlineCollapsed={collapsed}
  items={items}
  mode="inline"
  selectedKeys={[currentPageKey]}
/>
```

The containing `Layout.Sider` can also control the collapsed state. Test keyboard navigation, tooltip behavior, and selection at both widths. If an item has no icon, its purpose may be hard to discover in the collapsed state.

## 7. Menus are not always navigation

Use a navigation menu for destinations. For commands such as Duplicate, Archive, or Delete, use a Dropdown or another action menu. A navigation item should lead somewhere, while an action item performs an operation. Clear semantics help users understand the result of selecting an item.

## Common questions

### Should I use `defaultSelectedKeys` for a routed application?

It can set an initial selection, but it does not automatically follow later route changes. Use controlled `selectedKeys` derived from the current router location when the selection must remain accurate.

### What is the difference between `openKeys` and `selectedKeys`?

`selectedKeys` identifies selected menu items. `openKeys` identifies expanded submenus. A submenu can be open without one of its child links being the current page.

### Can a Menu item navigate through React Router?

Yes. Render a router `Link` inside the item label or handle the menu selection by navigating with the router. A `Link` keeps the menu item a real link and preserves client-side navigation behavior.

### Should I use Menu for every list of links?

No. Use Menu for structured navigation. For a few footer links or inline links, ordinary anchors or router links may be simpler.

## Practice questions with answers

1. **A sidebar selection should change after direct URL entry. Which state approach is best?**
   **Answer:** Derive controlled `selectedKeys` from the current route so the correct item is selected even after a refresh or deep link.
2. **A user needs to archive the current record. Is that a navigation item?**
   **Answer:** No. Archiving is an action. Use an action menu or button rather than a navigation Menu item.
3. **The selected route is `/reports/annual`, but the menu item is `/reports`. How can it remain selected?**
   **Answer:** Match the current path to the most specific applicable parent route, or derive the menu key from the route configuration.

## Key takeaways

- Use `items` with stable keys and select a mode that fits the page shell.
- Keep selected state derived from the current route in routed applications.
- Use submenus for meaningful groups, not as an automatic answer to long lists.
- `openKeys` controls expanded groups; `selectedKeys` controls the active item.
- Use Menu for navigation and a separate action pattern for commands.

## References

- [Ant Design: Menu](https://ant.design/components/menu/) - item definitions, modes, and controlled state.
- [React Router: `useLocation`](https://reactrouter.com/api/hooks/useLocation) - reading the current route location.
- [React Router: Link](https://reactrouter.com/api/components/Link) - client-side navigation links.

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./022-guide-users-with-breadcrumbs.md">Previous: Guide Users with Breadcrumbs</a></td>
      <td align="right"><a href="./024-show-actions-with-dropdowns.md">Next: Show Actions with Dropdowns</a></td>
    </tr>
  </tbody>
</table>

<hr>
