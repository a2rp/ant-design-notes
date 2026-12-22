# 049 - Show Dialogs with Modal and Drawer

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./048-add-context-with-tooltip-popover-and-popconfirm.md">Previous: Add Context with Tooltip, Popover, and Popconfirm</a></td>
      <td align="right"><a href="./050-give-feedback-with-alert-message-and-notification.md">Next: Give Feedback with Alert, Message, and Notification</a></td>
    </tr>
  </tbody>
</table>

<hr>



Modal and Drawer present a focused task above the current page. A Modal interrupts the page to ask for a decision or a compact task. A Drawer slides in from an edge and keeps more of the current page in view. Use either only when the task benefits from remaining in context.

## Learning goals

- Choose Modal or Drawer based on task size and context.
- Control visibility with `open` and close handlers.
- Build a form flow with loading, validation, and success handling.
- Understand form state retention and `destroyOnHidden`.
- Keep focus, labels, and close behavior accessible.
- Avoid stacking overlays or overusing dialog patterns.

## 1. Open and close a Modal

```jsx
const [open, setOpen] = useState(false);

<Button type="primary" onClick={() => setOpen(true)}>
  Edit profile
</Button>

<Modal
  title="Edit profile"
  open={open}
  onCancel={() => setOpen(false)}
  footer={null}
>
  <ProfileForm onCancel={() => setOpen(false)} />
</Modal>
```

The `open` prop is controlled by React state. `onCancel` handles the close icon, mask click, and Escape according to the component configuration. Use `footer={null}` when the form supplies its own actions, and ensure there is still a clear Cancel or Close control.

## 2. Choose Modal or Drawer

Use Modal when a focused decision or short form should take precedence. Use Drawer for editing or inspecting more information while retaining the page context, especially when the form has multiple sections or row details.

Consider a dedicated route instead when the task is long, requires deep links, or should survive a refresh. Avoid opening a Drawer from a Modal unless the workflow clearly needs a nested task and the focus order remains understandable.

## 3. Submit a form and show pending state

```jsx
function ProfileModal({ open, onClose }) {
  const [form] = Form.useForm();
  const [saving, setSaving] = useState(false);

  const save = async () => {
    const values = await form.validateFields();
    setSaving(true);
    try {
      await updateProfile(values);
      message.success('Profile updated.');
      onClose();
    } catch {
      message.error('Profile could not be updated. Try again.');
    } finally {
      setSaving(false);
    }
  };

  return (
    <Modal
      title="Edit profile"
      open={open}
      onCancel={onClose}
      confirmLoading={saving}
      onOk={save}
      okText="Save changes"
    >
      <Form form={form} layout="vertical">
        <Form.Item
          name="displayName"
          label="Display name"
          rules={[{ required: true, message: 'Enter a display name.' }]}
        >
          <Input autoComplete="name" />
        </Form.Item>
      </Form>
    </Modal>
  );
}
```

`confirmLoading` communicates a pending Modal OK action and reduces duplicate submits. If validation rejects, Ant Design shows field errors and the dialog should remain open. On a service error, keep the entered values and show a retryable failure message.

## 4. Use a Drawer for contextual editing

```jsx
<Drawer
  title="Edit team member"
  placement="right"
  width={520}
  open={drawerOpen}
  onClose={closeDrawer}
  extra={<Button onClick={closeDrawer}>Cancel</Button>}
  footer={
    <Space>
      <Button onClick={closeDrawer}>Cancel</Button>
      <Button type="primary" loading={saving} onClick={saveMember}>
        Save member
      </Button>
    </Space>
  }
>
  <MemberForm form={form} />
</Drawer>
```

Drawers support placement from different edges. Keep the width responsive and the primary action visible when content is long. Avoid duplicating Cancel in both the header extra area and footer unless it serves a clear purpose.

## 5. Form state and unmounting

Modal content is preserved by default while the Modal component remains mounted. `destroyOnHidden` unmounts hidden content in versions that support it. A Form can still preserve its field values, so set `preserve={false}` when each opening must start clean.

```jsx
<Modal open={open} destroyOnHidden onCancel={close}>
  <Form preserve={false} initialValues={initialValues}>
    {/* fields */}
  </Form>
</Modal>
```

For edit forms, it may be better to load the selected record and call `form.setFieldsValue` every time it opens. Do not rely on a modal unmount to select the correct record or clear stale values.

## 6. Accessibility and focus

Dialogs should have a clear title, a keyboard-accessible close path, and a predictable focus sequence. Check whether focus moves into the dialog on open and returns to the triggering control on close. Do not remove the close icon and mask interaction without providing another obvious exit. For a long Drawer, ensure its content scrolls while actions remain reachable.

Do not use the mask as the only way to close. Avoid putting essential information only in a tooltip or animation. When unsaved changes could be lost, confirm before closing and explain what will be discarded.

## 7. Context and imperative dialogs

Static calls such as `Modal.confirm()` are convenient for a quick confirmation but can be harder to integrate with context providers. Prefer the `App` context methods or the component form when the dialog needs theme, locale, or application context. Keep an imperative confirmation simple.

## Common questions

### Should I use `open` or old `visible`?

Current Modal and Drawer APIs use `open`. Older versions used `visible`; check the installed package version and avoid mixing APIs from different releases.

### When should a Drawer be used instead of a Modal?

Use a Drawer when a longer edit or record inspection benefits from the page remaining visible. Use a Modal for a focused decision or compact task.

### Why does a form retain old values after closing a Modal?

Form values are preserved by default. Reset the form or use `preserve={false}` when a fresh form is required. For edit flows, explicitly set values from the selected record.

### Should a dialog close when saving fails?

No. Keep it open, preserve input, and explain how to retry or correct the issue.

### Is a full-screen page ever better?

Yes. Use a route for long workflows, deep-linkable content, or tasks that should survive refresh and navigation.

## Practice questions with answers

1. **A user edits a table record using a short three-field form. Which overlay can work?**  
   A Modal is suitable for a compact focused edit. A Drawer can work if keeping the table context visible is valuable.

2. **A save request fails after validation succeeds. What should happen to the dialog?**  
   Leave it open, preserve values, display an error, and allow retry.

3. **A create form should always open blank. What should you configure?**  
   Reset the form on open or close, and consider `destroyOnHidden` with `Form preserve={false}` in a supported version.

4. **A long setup task needs a shareable URL and should survive refresh. What is preferable?**  
   Use a dedicated route rather than a Modal or Drawer.

5. **Why should a dialog have more than a mask-click close path?**  
   Keyboard users need an accessible close mechanism, and some users may not know the mask can be clicked. Provide a close button and expected Escape behavior.

## Key takeaways

- Modal focuses attention; Drawer supports a longer contextual task.
- Use controlled `open` state and keep close behavior explicit.
- Preserve data on errors and show a loading state while saving.
- Reset or reinitialize Form deliberately when dialogs reopen.
- Choose a route for long or deep-linkable workflows.

## References

- [Ant Design Modal](https://ant.design/components/modal/)
- [Ant Design Drawer](https://ant.design/components/drawer/)
- [Ant Design Form](https://ant.design/components/form/)
- [W3C WAI-ARIA Authoring Practices: Dialog](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./048-add-context-with-tooltip-popover-and-popconfirm.md">Previous: Add Context with Tooltip, Popover, and Popconfirm</a></td>
      <td align="right"><a href="./050-give-feedback-with-alert-message-and-notification.md">Next: Give Feedback with Alert, Message, and Notification</a></td>
    </tr>
  </tbody>
</table>

<hr>
