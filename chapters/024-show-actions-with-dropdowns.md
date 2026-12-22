# Chapter 024: Show Actions with Dropdowns

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./023-navigate-with-menus.md">Previous: Navigate with Menus</a></td>
      <td align="right"><a href="./025-switch-views-with-tabs-and-segmented-controls.md">Next: Switch Views with Tabs and Segmented Controls</a></td>
    </tr>
  </tbody>
</table>

<hr>



Dropdown hides a set of related choices behind a trigger. It is useful when a control has several actions and showing them all would make the page crowded. This chapter covers menu items, trigger modes, controlled visibility, safe actions, and how Dropdown differs from navigation Menu and Popover.

## Learning goals

- Build a Dropdown using the `menu` prop and an item array.
- Choose click or hover triggers deliberately.
- Handle an item selection by key.
- Control the open state when the page needs to coordinate popups.
- Use Dropdown for actions and keep destructive actions clear.
- Check keyboard and touch behavior.

## 1. Create a basic action dropdown

Pass a `menu` configuration containing `items` and an `onClick` handler:

```jsx
import { EllipsisOutlined } from '@ant-design/icons';
import { Button, Dropdown } from 'antd';

const items = [
  { key: 'rename', label: 'Rename' },
  { key: 'duplicate', label: 'Duplicate' },
  { type: 'divider' },
  { key: 'archive', label: 'Archive' },
];

function ProjectActions() {
  function handleMenuClick({ key }) {
    if (key === 'rename') openRenameDialog();
    if (key === 'duplicate') duplicateProject();
    if (key === 'archive') openArchiveConfirmation();
  }

  return (
    <Dropdown menu={{ items, onClick: handleMenuClick }} trigger={['click']}>
      <Button aria-label="Project actions" icon={<EllipsisOutlined />} />
    </Dropdown>
  );
}
```

The button is the trigger. The menu handler receives the selected item key. In an actual application, implement each action and report any failure to the user.

## 2. Choose trigger behavior

`trigger` accepts `click`, `hover`, or `contextMenu` values. Click is usually the clearest choice for action menus because it works with pointer and touch input. Hover can be convenient for desktop-only previews, but it is not available on touchscreens.

```jsx
<Dropdown menu={{ items }} trigger={['click']}>
  <Button>More actions</Button>
</Dropdown>
```

Use `contextMenu` when the menu is intentionally tied to a right-click action. Do not make essential actions reachable only through hover.

## 3. Control open state

By default, Dropdown manages whether it is open. Use the `open` and `onOpenChange` props when another part of the application needs to control visibility:

```jsx
import { useState } from 'react';
import { Button, Dropdown } from 'antd';

function ControlledDropdown({ items }) {
  const [open, setOpen] = useState(false);

  return (
    <Dropdown
      menu={{ items }}
      onOpenChange={setOpen}
      open={open}
      trigger={['click']}
    >
      <Button aria-expanded={open}>
        Choose action
      </Button>
    </Dropdown>
  );
}
```

For a normal dropdown, uncontrolled behavior is simpler. In controlled mode, let Dropdown handle the trigger and use `onOpenChange` to store its reported state. The `aria-expanded` state makes the open state available to assistive technology when the trigger is a suitable button.

## 4. Use Dropdown.Button for a primary action plus alternatives

`Dropdown.Button` combines a main button action with a menu of related alternatives:

```jsx
import { Dropdown } from 'antd';

function ExportActions() {
  const items = [
    { key: 'csv', label: 'Export CSV' },
    { key: 'pdf', label: 'Export PDF' },
  ];

  return (
    <Dropdown.Button
      menu={{ items, onClick: ({ key }) => exportReport(key) }}
      onClick={() => exportReport('default')}
      type="primary"
    >
      Export report
    </Dropdown.Button>
  );
}
```

Use this only when the left action is a real default operation and the menu items are alternatives to it. If the main button does nothing useful, use a regular Dropdown trigger instead.

## 5. Label and protect destructive actions

Mark a risky item with `danger` and make its label specific. For an irreversible operation, open a confirmation dialog instead of deleting immediately:

```jsx
const items = [
  { key: 'rename', label: 'Rename' },
  { key: 'delete', danger: true, label: 'Delete project' },
];

function handleMenuClick({ key }) {
  if (key === 'delete') {
    setDeleteDialogOpen(true);
  }
}
```

Dropdown communicates a choice, but it does not supply the business logic or confirmation policy for the action.

## 6. Choose between Dropdown, Menu, and Popover

- Use `Menu` when the items are the primary navigation structure.
- Use `Dropdown` when a trigger reveals a group of actions or choices.
- Use `Popover` when the popup is custom content such as a small form or explanation, rather than a menu of actions.

Do not put a full form inside a Dropdown menu. Use a Popover, Drawer, or Modal that is designed for richer content.

## 7. Check dismissal and keyboard behavior

Dropdown normally closes after a menu item is chosen and supports dismissal through its built-in popup interaction. Test the trigger with keyboard focus, Enter or Space, Escape, and outside clicks. Keep the trigger a real interactive element such as a `Button`, and make icon-only triggers accessible with a label.

If a selected item opens a dialog, verify that the dropdown closes and focus moves to the dialog in a usable way. Do not build a separate document-level outside-click handler unless the standard Dropdown behavior cannot meet a specific requirement.

## Common questions

### Should I use hover for a dropdown that works on phones?

No. Hover is not a reliable touch interaction. Use click for menus that must work on phones and tablets.

### Does a Dropdown provide the action implementation?

No. It displays the menu and reports item selection. Your application must perform the corresponding action.

### Why did a controlled dropdown fail to close after clicking an item?

The application may be keeping `open` set to `true`. In controlled mode, update the state from `onOpenChange` and close it when application behavior requires it. Item selection does not always call the open-change handler in every configuration, so close explicitly in the menu click handler when necessary.

### When should I use Popover instead?

Use Popover for custom popup content such as a small interactive panel. Use Dropdown for a menu of choices or actions.

## Practice questions with answers

1. **A row has Rename, Duplicate, and Archive actions. What component can group them?**
   **Answer:** Use a Dropdown with a clear action trigger and a menu `items` array.
2. **The menu must work on touchscreen devices. Which trigger should you choose?**
   **Answer:** Use `trigger={['click']}` rather than relying on hover.
3. **An item deletes a project. What should happen when it is selected?**
   **Answer:** Mark it as dangerous, use a specific label, and open a confirmation step when deletion is not easily reversible.

## Key takeaways

- Dropdown groups actions behind a trigger; Menu structures navigation.
- Click is a reliable trigger for touch and pointer interfaces.
- Use controlled `open` state only when the application needs to coordinate visibility.
- Implement item behavior and dismissal intentionally.
- Use a richer popup component when the content is a form rather than a menu.

## References

- [Ant Design: Dropdown](https://ant.design/components/dropdown/) - menu configuration, trigger modes, and visibility control.
- [Ant Design: Menu](https://ant.design/components/menu/) - structured navigation menus.
- [Ant Design: Popover](https://ant.design/components/popover/) - popup content beyond action menus.

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./023-navigate-with-menus.md">Previous: Navigate with Menus</a></td>
      <td align="right"><a href="./025-switch-views-with-tabs-and-segmented-controls.md">Next: Switch Views with Tabs and Segmented Controls</a></td>
    </tr>
  </tbody>
</table>

<hr>
