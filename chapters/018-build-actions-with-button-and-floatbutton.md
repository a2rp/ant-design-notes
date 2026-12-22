# Chapter 018: Build Actions with Button and FloatButton

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./017-use-icons-effectively.md">Previous: Use Icons Effectively</a></td>
      <td align="right"><a href="./019-compose-pages-with-layout.md">Next: Compose Pages with Layout</a></td>
    </tr>
  </tbody>
</table>

<hr>



Buttons trigger operations. A good button makes the next action clear, communicates its priority, and responds correctly while work is in progress or unavailable. Ant Design's `Button` covers common in-flow actions, while `FloatButton` is for a small number of important actions that should remain available as the user browses.

## Learning goals

- Choose a suitable Button type for the importance of an action.
- Set button size, shape, loading, disabled, and danger states.
- Use the correct HTML button type in a form.
- Add a floating action or a BackTop control with `FloatButton`.
- Keep action names clear and avoid multiple competing primary buttons.

## 1. Choose a Button type by priority

Ant Design provides primary, default, dashed, text, and link button styles. Use one primary action in a section when a clear main action exists. Use default styling for normal alternatives, and reserve text or link styling for lower-priority actions.

```jsx
import { Button, Space } from 'antd';

function ProjectActions() {
  return (
    <Space wrap>
      <Button type="primary">Save project</Button>
      <Button>Preview</Button>
      <Button type="dashed">Add another</Button>
      <Button type="text">More options</Button>
      <Button type="link" href="https://ant.design">
        Documentation
      </Button>
    </Space>
  );
}
```

The type describes visual priority, not the underlying business operation. Do not make every button primary. If several actions have equal importance, use default buttons and arrange them clearly.

## 2. Set shape, size, and icon

Buttons accept a size, shape, and optional icon. Combine these props with a short visible label when possible:

```jsx
import { DownloadOutlined } from '@ant-design/icons';
import { Button, Space } from 'antd';

function DownloadActions() {
  return (
    <Space>
      <Button size="large" type="primary" icon={<DownloadOutlined />}>
        Export report
      </Button>
      <Button shape="circle" aria-label="Download current report" icon={<DownloadOutlined />} />
    </Space>
  );
}
```

The icon-only example has an accessible name. Use circular or icon-only controls when the icon is familiar and space matters, but keep visible labels for actions whose meaning is not obvious.

## 3. Communicate loading and disabled states

Set `loading` while an action is running. This communicates progress and helps prevent repeated submissions. Use `disabled` when an action is unavailable, and explain the reason in nearby text when that reason would otherwise be unclear.

```jsx
import { useState } from 'react';
import { Button, Typography } from 'antd';

function SaveButton() {
  const [saving, setSaving] = useState(false);

  async function save() {
    setSaving(true);

    try {
      await new Promise((resolve) => setTimeout(resolve, 700));
    } finally {
      setSaving(false);
    }
  }

  return (
    <div>
      <Button loading={saving} onClick={save} type="primary">
        Save changes
      </Button>
      <Typography.Paragraph type="secondary">
        Saving keeps the current workspace settings.
      </Typography.Paragraph>
    </div>
  );
}
```

In a real application, replace the delay with the actual operation and handle errors. A button should not return to its normal state while the request is still unresolved.

## 4. Use danger styling for risky actions

Use the `danger` prop for actions that can remove or significantly alter data. The visual treatment warns the user, but does not replace a confirmation step when the action is difficult to undo.

```jsx
<Button danger onClick={openDeleteConfirmation}>
  Delete workspace
</Button>
```

Make the label specific. “Delete workspace” gives more information than “Continue”.

## 5. Set the HTML button type in forms

Inside a form, a button can submit or perform another action. Set `htmlType="submit"` for the submit action and `htmlType="button"` for controls that should not submit the form:

```jsx
import { Button, Form, Input } from 'antd';

function WorkspaceForm() {
  return (
    <Form onFinish={(values) => console.log(values)}>
      <Form.Item label="Workspace name" name="name" rules={[{ required: true }]}>
        <Input />
      </Form.Item>

      <Button htmlType="submit" type="primary">
        Save
      </Button>
      <Button htmlType="button" onClick={() => window.history.back()}>
        Cancel
      </Button>
    </Form>
  );
}
```

Without an explicit type, a native button inside a form may submit by default. Setting the type prevents a Cancel or helper button from accidentally submitting.

## 6. Add a floating global action

`FloatButton` is designed for a global action that should remain visible while browsing. Use it sparingly because it overlays page content and can compete with the main interface.

```jsx
import { MessageOutlined } from '@ant-design/icons';
import { FloatButton } from 'antd';

function HelpAction() {
  return (
    <FloatButton
      icon={<MessageOutlined />}
      tooltip="Open help"
      onClick={() => openHelpPanel()}
    />
  );
}
```

Place it within the page application tree and verify that it does not cover important controls on small screens. The handler must perform a real action, such as opening a help panel.

## 7. Provide a BackTop control for long pages

`FloatButton.BackTop` is a floating control that returns the user to the top after scrolling. It appears after a visibility threshold by default:

```jsx
import { FloatButton } from 'antd';

function LongPage() {
  return (
    <>
      <main>{/* Long page content */}</main>
      <FloatButton.BackTop visibilityHeight={500} />
    </>
  );
}
```

If the page scrolls inside a specific container rather than the window, configure the `target` callback to return that scrollable element. Test the control with keyboard navigation and ensure it does not obscure page content.

## Common questions

### How many primary buttons should a section have?

Usually one. A primary style signals the main action. If all actions receive the strongest style, users lose that priority cue.

### Is `disabled` always better than `loading` during a request?

Use `loading` for an action that is currently running. It communicates the pending operation and blocks repeated activation. Use `disabled` when an action cannot currently be performed for another reason.

### Can `FloatButton` replace the page's main CTA?

Usually no. It is for global or persistent utility actions, not for the primary content action that belongs in the page flow.

### What if a form button should not submit?

Set `htmlType="button"`. Use `htmlType="submit"` for the form submission action.

## Practice questions with answers

1. **A form save request is pending. Which state should the Save button show?**
   **Answer:** Set `loading` to true until the request finishes, and handle success or failure before returning it to the idle state.
2. **A form has Save and Cancel. How do you stop Cancel from submitting?**
   **Answer:** Set `htmlType="button"` on Cancel and `htmlType="submit"` on Save.
3. **A help action should remain visible on a long page. Which component fits?**
   **Answer:** `FloatButton` can provide a persistent help action. Keep it out of the way of important content and give its icon-only control a clear tooltip and accessible name.

## Key takeaways

- Button type communicates priority. Keep one clear primary action in a section.
- Loading, disabled, and danger states should match the actual operation.
- Set `htmlType` intentionally for buttons inside forms.
- Use `FloatButton` for a small number of global actions and `FloatButton.BackTop` for long pages.

## References

- [Ant Design: Button](https://ant.design/components/button/) - button types, states, and API.
- [Ant Design: FloatButton](https://ant.design/components/float-button/) - floating actions, groups, and BackTop.
- [MDN: `<button>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/button) - native button behavior and type attribute.

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./017-use-icons-effectively.md">Previous: Use Icons Effectively</a></td>
      <td align="right"><a href="./019-compose-pages-with-layout.md">Next: Compose Pages with Layout</a></td>
    </tr>
  </tbody>
</table>

<hr>
