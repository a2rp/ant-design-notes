# 050 - Give Feedback with Alert, Message, and Notification

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./049-show-dialogs-with-modal-and-drawer.md">Previous: Show Dialogs with Modal and Drawer</a></td>
      <td align="right"><a href="./051-show-progress-loading-and-skeleton-states.md">Next: Show Progress, Loading, and Skeleton States</a></td>
    </tr>
  </tbody>
</table>

<hr>



Alert, Message, and Notification communicate different kinds of feedback. Alert stays in the page and can be read in context. Message is a brief, temporary response to an action. Notification is a larger floating update that can include more detail or actions. Use the least disruptive component that communicates the result.

## Learning goals

- Choose the right feedback component for the situation.
- Write concise success, warning, and error messages.
- Use Message and Notification with application context.
- Choose a duration and urgency level deliberately.
- Avoid duplicate or excessive announcements.
- Distinguish transient feedback from persistent state.

## 1. Use Alert for persistent in-page context

```jsx
import { Alert, Button } from 'antd';

<Alert
  type="warning"
  showIcon
  message="Billing details need attention"
  description="The current payment method expires this month. Update it to avoid an interruption."
  action={<Button size="small">Update payment method</Button>}
/>
```

An Alert is visible in the page near the content it affects. Use `info`, `success`, `warning`, or `error` according to the meaning. A closable Alert should not be the only source of a critical unresolved state. If a user closes it, make sure the required information remains available elsewhere.

## 2. Use Message for brief action feedback

Message is appropriate for short feedback such as “Draft saved” or “Link copied.” Use the `App` component or `message.useMessage` to connect the message API to context providers.

```jsx
import { App, Button } from 'antd';

function SaveButton() {
  const { message } = App.useApp();

  const save = async () => {
    try {
      await saveDraft();
      message.success('Draft saved.');
    } catch {
      message.error('Draft could not be saved. Try again.');
    }
  };

  return <Button onClick={save}>Save draft</Button>;
}

function Root() {
  return <App><SaveButton /></App>;
}
```

If using `message.useMessage`, render its `contextHolder` inside the providers whose context the message should receive. Static methods can be convenient in some versions but may not receive theme, locale, or application context. Check current documentation for version-specific deprecations.

## 3. Use Notification for a larger update

Notification can show a title, description, placement, duration, and actions. Use its hook API when context is needed.

```jsx
function ExportAction() {
  const [api, contextHolder] = notification.useNotification();

  const showExport = () => {
    api.success({
      title: 'Export is ready',
      description: 'Your CSV report is ready to download.',
      duration: 0,
      actions: <Button size="small" href="/downloads/report.csv">Download CSV</Button>,
      role: 'status',
    });
  };

  return (
    <>
      {contextHolder}
      <Button onClick={showExport}>Export report</Button>
    </>
  );
}
```

The current API uses `title` and `description`; older examples may use `message` for the notification title. Verify the installed Ant Design version. Persistent notifications with `duration: 0` require an obvious close button. Use `role="status"` for non-urgent updates where supported. The default alert role can interrupt a screen reader, so do not use it for routine low-priority information.

## 4. Match the feedback to the event

- “Copied” can use a short Message.
- “Your report is ready” with a download action can use Notification.
- “This account is read-only” should be an in-page Alert near the affected area.
- “Save failed” should be visible and leave the user's data intact.
- “There are no results” belongs in the empty state, not a notification that disappears.

Do not display the same message as an Alert, Message, and Notification at once. Repeated announcements create noise and can make an important error harder to find.

## 5. Duration, placement, and urgency

Brief, low-risk confirmations can disappear after a short period. A message that contains an action or important information needs enough time to read and may need to stay until dismissed. Place notifications where they do not cover important controls. On narrow screens, verify that the notification does not obscure the page action.

Success, warning, and error color should match the content. State the result in text as well. An error needs a useful next step, not merely “Something went wrong.”

## 6. Persistent state versus transient feedback

Feedback components are not a substitute for application state. If a service is unavailable, the page should continue to show that state after the Message disappears. If an item is saved, the updated record should be visible in the interface. Use transient feedback to confirm an interaction, while keeping important state in the page.

## Common questions

### How do I choose between Message and Notification?

Use Message for brief feedback with no extra task. Use Notification when the update needs more detail, a persistent presence, or an action.

### When should I use Alert?

Use Alert for information that belongs within the page and should remain visible alongside the affected content.

### Why use `App.useApp()` or a hook API?

The context-aware APIs can receive theme, locale, and other providers. Static calls may not see the context where the call originated.

### Should an error Message disappear quickly?

A brief error can work for a recoverable action if the page also preserves the error state and gives a next step. A consequential error should remain visible until understood or resolved.

### Should notifications use the alert role?

Only when the content is urgent enough to interrupt reading. Routine updates are better announced as status where supported.

## Practice questions with answers

1. **A user copies a link and needs a short confirmation. Which component is appropriate?**  
   A brief success Message is usually enough.

2. **A report has finished and includes a Download action. Which component fits?**  
   A Notification can provide the larger update and action, with a clear title and enough time to use it.

3. **A workspace is read-only until an administrator changes a setting. Where should that information appear?**  
   Use an in-page Alert near the controls or content affected by the read-only state.

4. **A save request fails, but the Message disappears after a few seconds. How does the user know the draft is still unsaved?**  
   Keep a persistent unsaved or error state in the page and preserve the entered data. The Message can supplement that state.

5. **Why should routine low-priority notifications avoid an assertive alert role?**  
   It can interrupt screen-reader output. Use a less interruptive status announcement for ordinary updates.

## Key takeaways

- Alert is persistent page context, Message is brief feedback, and Notification is a larger floating update.
- Use context-aware hook APIs when theme, locale, or app context matters.
- Keep messages specific and provide a next step for errors.
- Match duration and announcement urgency to importance.
- Keep important state visible after transient feedback disappears.

## References

- [Ant Design Alert](https://ant.design/components/alert/)
- [Ant Design Message](https://ant.design/components/message/)
- [Ant Design Notification](https://ant.design/components/notification/)
- [Ant Design App](https://ant.design/components/app/)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./049-show-dialogs-with-modal-and-drawer.md">Previous: Show Dialogs with Modal and Drawer</a></td>
      <td align="right"><a href="./051-show-progress-loading-and-skeleton-states.md">Next: Show Progress, Loading, and Skeleton States</a></td>
    </tr>
  </tbody>
</table>

<hr>
