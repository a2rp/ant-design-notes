# 048 - Add Context with Tooltip, Popover, and Popconfirm

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./047-organize-content-with-collapse-and-calendar.md">Previous: Organize Content with Collapse and Calendar</a></td>
      <td align="right"><a href="./049-show-dialogs-with-modal-and-drawer.md">Next: Show Dialogs with Modal and Drawer</a></td>
    </tr>
  </tbody>
</table>

<hr>



Tooltip, Popover, and Popconfirm all place content near a trigger, but they serve different purposes. Tooltip gives a short explanation. Popover can hold richer content or actions. Popconfirm asks for confirmation before an action. Choosing the right one keeps the interface helpful without adding unnecessary dialogs.

## Learning goals

- Choose between Tooltip, Popover, and Popconfirm.
- Configure trigger and placement behavior.
- Make icon-only controls understandable.
- Control visible Popovers and support actions inside them.
- Confirm compact, reversible or destructive actions appropriately.
- Ensure custom trigger components forward the needed events.

## 1. Use Tooltip for short explanations

```jsx
import { Button, Tooltip } from 'antd';
import { InfoCircleOutlined } from '@ant-design/icons';

<Tooltip title="Only workspace owners can change this setting." trigger={['hover', 'focus']}>
  <Button
    type="text"
    aria-label="Who can change this setting?"
    icon={<InfoCircleOutlined />}
  />
</Tooltip>
```

Tooltip content should be brief and informational. It should not contain a complex form or multiple actions. Trigger on focus as well as hover so keyboard users can reach the explanation. Keep the button's accessible name meaningful even if the tooltip is not visible.

## 2. Use Popover for richer information or an action

```jsx
<Popover
  title="Project owner"
  content={
    <Space direction="vertical">
      <Typography.Text>Mina Patel manages this project.</Typography.Text>
      <Button type="link" href="/people/mina-patel">View profile</Button>
    </Space>
  }
  trigger="click"
>
  <Button>Owner details</Button>
</Popover>
```

Popover can include links and buttons. If the content requires several fields, a workflow, or substantial reading, use a Drawer or Modal instead. Ensure focus behavior makes the popover content reachable, and test where it opens near viewport edges.

## 3. Control Popover visibility when needed

Use `open` and `onOpenChange` when application state needs to control the popup. Avoid adding state if the default trigger behavior is enough.

```jsx
const [open, setOpen] = useState(false);

<Popover
  open={open}
  onOpenChange={setOpen}
  trigger="click"
  title="Share project"
  content={<ShareActions onDone={() => setOpen(false)} />}
>
  <Button aria-expanded={open}>Share</Button>
</Popover>
```

Close the popover after an action completes when that matches the workflow. If the action fails, keep it open and expose the error so the person can retry.

## 4. Use Popconfirm for a compact confirmation

```jsx
<Popconfirm
  title="Archive this project?"
  description="The project will leave the active list. You can restore it later."
  okText="Archive project"
  cancelText="Keep active"
  okButtonProps={{ danger: true }}
  onConfirm={() => archiveProject(project.id)}
>
  <Button danger>Archive</Button>
</Popconfirm>
```

Use Popconfirm when the user needs a brief confirmation close to the trigger. State the consequence and make the primary action explicit. For irreversible or high-impact actions, a full Modal with more detail may be safer. For routine actions with easy undo, consider acting immediately and offering Undo instead.

## 5. Async confirmation

If confirmation triggers a request, show loading while it runs and handle failure. Do not close or report success before the operation is complete.

```jsx
const [confirming, setConfirming] = useState(false);
const [confirmOpen, setConfirmOpen] = useState(false);

const confirmArchive = async () => {
  setConfirming(true);
  try {
    await archiveProject(project.id);
    message.success('Project archived.');
    setConfirmOpen(false);
  } catch {
    message.error('The project could not be archived. Try again.');
  } finally {
    setConfirming(false);
  }
};

<Popconfirm
  open={confirmOpen}
  onOpenChange={setConfirmOpen}
  title="Archive this project?"
  onConfirm={confirmArchive}
  okButtonProps={{ loading: confirming }}
>
  <Button danger>Archive</Button>
</Popconfirm>
```

Ant Design can keep a confirmation open while an async handler is pending depending on its behavior and version. Verify the desired result. If the error handling pattern closes the popup in your version, control `open` explicitly and close only after success.

## 6. Custom triggers must forward events

Tooltip and Popover need their child to receive mouse, pointer, focus, and click events. A custom wrapper that drops those props can prevent the popup from opening.

```jsx
function TriggerButton({ children, ...props }) {
  return <Button {...props}>{children}</Button>;
}

<Tooltip title="More information">
  <TriggerButton>Details</TriggerButton>
</Tooltip>
```

Forward refs when required by the underlying component and preserve `disabled`, `id`, and accessibility props. If a disabled button cannot trigger the popup, wrap it in a suitable element and explain why it is disabled without making the wrapper look interactive.

## 7. Use the right amount of content

- Tooltip: one short explanation.
- Popover: a small content panel or a few related actions.
- Popconfirm: a concise yes or no decision.
- Modal or Drawer: a longer task, complex choices, or high-impact confirmation.

Do not use a Tooltip to hold essential instructions that must remain visible. Do not use Popconfirm as a substitute for explaining the real impact of a high-risk action.

## Common questions

### Can a Tooltip contain buttons?

Tooltip is for brief information, not interactive content. Use Popover when there are actions or links.

### Why does my Tooltip not open on a custom component?

The child may not forward the event props or ref that the popup trigger needs. Spread props to a real interactive element and preserve the ref if required.

### Is Popconfirm suitable for permanently deleting an account?

Usually a full confirmation dialog is better for a high-impact action. It can explain consequences, require a typed confirmation, or provide a safer alternative.

### Should Popover open on hover or click?

Use hover and focus for optional context that does not contain actions. Use click for an interactive panel so touch users have a clear trigger.

### Should I close a Popover after a failed action?

Usually not. Keep it open, show the failure, and let the user retry or cancel.

## Practice questions with answers

1. **An icon-only button needs a short explanation. Which component is a good fit?**  
   Use Tooltip for the short explanation, and give the button its own meaningful accessible name.

2. **A popup needs a link to view an owner's profile. Tooltip or Popover?**  
   Popover, because the content includes an action.

3. **A user clicks Delete for an easy-to-restore draft. What are two reasonable patterns?**  
   Use a concise Popconfirm if accidental deletion is a concern, or delete immediately and provide a clear Undo action if restoration is simple.

4. **An archive request fails. What should the interface show?**  
   Show a specific failure message, keep the item unchanged, and allow retry. Do not report success or hide the error.

5. **A custom tooltip trigger never opens. What should be checked first?**  
   Confirm that the child forwards pointer, mouse, focus, click props and the required ref to a real DOM-backed control.

## Key takeaways

- Tooltip explains, Popover provides richer content, and Popconfirm confirms an action.
- Use focus and click behavior that works for keyboard and touch input.
- Keep confirmations proportional to the impact of the action.
- Handle asynchronous failure without claiming success.
- Custom trigger components must forward the required events and refs.

## References

- [Ant Design Tooltip](https://ant.design/components/tooltip/)
- [Ant Design Popover](https://ant.design/components/popover/)
- [Ant Design Popconfirm](https://ant.design/components/popconfirm/)
- [Ant Design Modal](https://ant.design/components/modal/)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./047-organize-content-with-collapse-and-calendar.md">Previous: Organize Content with Collapse and Calendar</a></td>
      <td align="right"><a href="./049-show-dialogs-with-modal-and-drawer.md">Next: Show Dialogs with Modal and Drawer</a></td>
    </tr>
  </tbody>
</table>

<hr>
