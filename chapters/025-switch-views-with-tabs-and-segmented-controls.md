# Chapter 025: Switch Views with Tabs and Segmented Controls

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./024-show-actions-with-dropdowns.md">Previous: Show Actions with Dropdowns</a></td>
      <td align="right"><a href="./026-navigate-flows-with-steps-pagination-and-anchor.md">Next: Navigate Flows with Steps, Pagination, and Anchor</a></td>
    </tr>
  </tbody>
</table>

<hr>



Tabs and Segmented both let users choose one option from a small set, but they are suited to different jobs. Tabs are navigation between related content panels. Segmented is a compact single-choice control that often changes a view or setting. This chapter shows how to select the right one and keep selection state connected to the displayed content.

## Learning goals

- Define Tabs with the `items` prop.
- Control the active tab with React state.
- Decide when Segmented is a better fit than Tabs.
- Handle tab content and inactive panel rendering.
- Keep selected controls understandable on narrow screens.

## 1. Create tabs with items

Each tab item has a stable `key`, a visible `label`, and its panel `children`:

```jsx
import { Tabs } from 'antd';

const items = [
  {
    key: 'activity',
    label: 'Activity',
    children: <ActivityPanel />,
  },
  {
    key: 'members',
    label: 'Members',
    children: <MembersPanel />,
  },
];

function ProjectTabs() {
  return <Tabs items={items} />;
}
```

The first tab is active by default. Use `defaultActiveKey` to choose another initial tab. Use `activeKey` and `onChange` when application state should control the active panel.

## 2. Control the active tab

The controlled pattern is useful when another action can change the selected panel or when the selection must synchronize with route or query state:

```jsx
import { useState } from 'react';
import { Button, Tabs } from 'antd';

function ProjectDetails() {
  const [activeKey, setActiveKey] = useState('activity');

  const items = [
    { key: 'activity', label: 'Activity', children: <ActivityPanel /> },
    { key: 'files', label: 'Files', children: <FilesPanel /> },
  ];

  return (
    <>
      <Button onClick={() => setActiveKey('files')}>Open files</Button>
      <Tabs activeKey={activeKey} items={items} onChange={setActiveKey} />
    </>
  );
}
```

Do not provide `activeKey` without updating it in response to `onChange`, or the selected tab will appear stuck. If the tab selection should not affect other application logic, the uncontrolled `defaultActiveKey` pattern is simpler.

## 3. Choose between Tabs and Segmented

Use Tabs for related panels that may contain substantial content, such as Activity, Members, and Settings. Use Segmented for a compact choice among a few modes, such as List and Board, or Day and Month.

```jsx
import { Segmented } from 'antd';

function ViewPicker({ view, onViewChange }) {
  return (
    <Segmented
      aria-label="Project view"
      options={['List', 'Board']}
      value={view}
      onChange={onViewChange}
    />
  );
}
```

The selected value should actually change the view. A control that only looks selected but leaves the content unchanged is misleading.

## 4. Use Segmented to switch the displayed content

Store the selected mode in state and render the matching content:

```jsx
import { useState } from 'react';
import { Segmented } from 'antd';

function TeamDirectory() {
  const [view, setView] = useState('People');

  return (
    <>
      <Segmented
        aria-label="Directory view"
        options={['People', 'Teams']}
        value={view}
        onChange={setView}
      />
      {view === 'People' ? <PeopleList /> : <TeamList />}
    </>
  );
}
```

For icon-only options, provide accessible labels and avoid making the choice depend on recognizing an icon alone. Keep the number of choices small so the control remains compact and scannable.

## 5. Understand inactive tab panels

By default, tab panel content may remain mounted after switching away. This can preserve local state but may keep expensive components in memory. `destroyOnHidden` can remove inactive panels when that behavior is appropriate:

```jsx
<Tabs destroyOnHidden items={items} />
```

Use this for panels that are expensive and do not need to preserve their local state. Do not enable it blindly if users expect unsaved form values to remain when they switch tabs. Confirm the API supported by your installed version.

## 6. Keep tab labels and content clear

- Use concise labels that name the panel's content.
- Keep each panel focused on the selected label.
- Do not create a tab for a single action such as Delete.
- If the choice is a route between pages, consider using navigation rather than an in-page tab.
- On narrow screens, test long labels and tab-bar overflow.

Tabs switch panels inside a page. If each choice needs a distinct URL and browser history, route navigation may be a better model. A query parameter can be useful when the selected tab should be shareable without being a separate route.

## Common questions

### Should I use Tabs for every two-way choice?

No. Use Segmented for compact mode selection and Tabs for related content panels. A Switch or Radio can be more suitable when the choice is a setting or form value.

### What is the difference between `defaultActiveKey` and `activeKey`?

`defaultActiveKey` sets the initial uncontrolled selection. `activeKey` is controlled by application state and should be paired with `onChange` to update that state.

### Do Tabs automatically make every panel a separate route?

No. Tabs normally switch content within the current page. Use a router when each destination needs its own URL or browser-history behavior.

### Should inactive panels always be destroyed?

No. Keeping them mounted preserves state but uses resources. Destroying them can reduce retained work but may discard unsaved values. Choose based on panel behavior.

## Practice questions with answers

1. **A page switches between a long Activity panel and a Members panel. Which control fits?**
   **Answer:** Tabs are a good fit because each option reveals a related content panel.
2. **A dashboard switches between List and Board with only a few options. What is a compact choice?**
   **Answer:** Use Segmented and connect its value to the content being displayed.
3. **A tab selection must be changed by a button elsewhere on the page. Which Tabs props are needed?**
   **Answer:** Control `activeKey` with React state and update it with `onChange` and the other button action.

## Key takeaways

- Tabs organize related panels; Segmented selects a compact mode or option.
- Controlled selection must update state when the user changes the control.
- Panel mounting behavior affects both performance and preservation of local state.
- Use route navigation when choices represent separate destinations with their own URLs.

## References

- [Ant Design: Tabs](https://ant.design/components/tabs/) - items, active state, and panel behavior.
- [Ant Design: Segmented](https://ant.design/components/segmented/) - single-choice modes and controlled selection.
- [React: Sharing State Between Components](https://react.dev/learn/sharing-state-between-components) - placing selection state where related controls can use it.

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./024-show-actions-with-dropdowns.md">Previous: Show Actions with Dropdowns</a></td>
      <td align="right"><a href="./026-navigate-flows-with-steps-pagination-and-anchor.md">Next: Navigate Flows with Steps, Pagination, and Anchor</a></td>
    </tr>
  </tbody>
</table>

<hr>
