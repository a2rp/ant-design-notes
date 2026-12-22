# 054 - Design Feedback and Confirmation Patterns

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./053-guide-users-with-tour.md">Previous: Guide Users with Tour</a></td>
      <td align="right"><a href="./055-build-a-dashboard-with-ant-design.md">Next: Build a Dashboard with Ant Design</a></td>
    </tr>
  </tbody>
</table>

<hr>



Feedback should answer three questions: what happened, what is happening now, and what can the person do next? Confirmation should prevent meaningful mistakes without making routine work slow. This chapter combines the component examples from earlier lessons into a decision process for real workflows.

## Learning goals

- Match feedback strength to urgency and impact.
- Choose between inline state, Alert, Message, Notification, Result, Popconfirm, and Modal.
- Decide when Undo is safer than a confirmation dialog.
- Write messages that name the outcome and next step.
- Prevent duplicate feedback and recoverable state loss.
- Design both success and failure paths.

## 1. Match feedback to the task

Use the least disruptive pattern that still makes the outcome clear:

| Situation | Suitable pattern | Why |
| --- | --- | --- |
| A visible field has invalid input | Form.Item error | The correction belongs beside the field |
| A small action succeeded | Message | Brief confirmation that does not interrupt |
| A page-wide condition needs attention | Alert | Persistent context near affected content |
| A background process needs an update or action | Notification | More detail can remain available |
| A long workflow has a meaningful final state | Result | Strong completion message and next steps |
| A compact risky action needs confirmation | Popconfirm | Confirmation appears next to the action |
| A high-impact action needs explanation | Modal | More space for consequences and choices |

If the updated state is already visible and obvious, another message may be unnecessary. Avoid showing an Alert, Message, and Notification for the same event.

## 2. Write messages that explain the outcome

Prefer “Profile saved” over “Done.” Prefer “We could not save the profile. Your edits are still here. Try again.” over “Error.” A useful message identifies the object, action, result, and next step when needed.

For a consequential error, keep the information in the page as well as any transient message. A short Message may disappear before the person can act. Preserve entered values and provide a retry or recovery path.

## 3. Choose confirmation or Undo

Confirmation adds a step before the action. Undo lets the action happen and provides a way to reverse it. Use Undo when the action is low-risk and reliably reversible. Use confirmation when the action is difficult to reverse, changes many records, or has consequences that need to be understood first.

```jsx
async function archiveDraft(id) {
  const previous = await archive(id);
  message.open({
    type: 'success',
    content: 'Draft archived.',
    duration: 6,
  });

  showUndoAction({
    label: 'Undo',
    onClick: () => restore(previous),
  });
}
```

An Undo action must actually work for long enough to use, including when network requests are involved. If reversal is no longer possible after a short period, state that. Do not offer an Undo that is only cosmetic.

## 4. Make confirmations specific

```jsx
<Popconfirm
  title="Remove Dev Malik from this workspace?"
  description="Dev will lose access to workspace projects. Existing comments will remain."
  okText="Remove member"
  cancelText="Keep member"
  okButtonProps={{ danger: true }}
  onConfirm={() => removeMember(member.id)}
>
  <Button danger>Remove member</Button>
</Popconfirm>
```

State what will happen and whether it can be reversed. Use a full Modal for high-impact operations, complex choices, or a typed confirmation. Do not use generic “Are you sure?” when the object and effect can be named.

## 5. Confirm only when it prevents a real problem

Repeated confirmations teach people to click through. Confirm a meaningful, irreversible, or broad action. For routine changes, make the action easy to reverse or save automatically with clear feedback.

For destructive actions, provide a safe cancel option and ensure focus returns to the initiating control. If the user confirms and the request fails, leave the data unchanged, keep enough context to retry, and show the failure.

## 6. Use progress and completion feedback as a sequence

For a long operation, show progress or a non-blocking loading state, then show the final result. Do not show a success message before the service confirms success. If a request cannot report percent complete, use an indeterminate indicator and realistic text such as “Generating your report.”

After completion, offer a small number of relevant next actions. A Result page should not become a second dashboard of unrelated content.

## 7. Consider timing, persistence, and access

- Keep field errors until corrected or no longer applicable.
- Keep critical page state visible; a timeout should not erase an unresolved error.
- Make transient success duration long enough to notice but not obstructive.
- Use non-urgent announcement roles for ordinary updates where supported.
- Make close, cancel, retry, and Undo actions keyboard-accessible.
- Avoid automatic navigation that hides important completion details.

## Common questions

### Should every successful action show a toast?

No. If the result is immediately visible, a toast may add noise. Use it when confirmation prevents uncertainty, such as saving or copying.

### Is Undo always better than confirmation?

No. Undo is appropriate for low-risk, reliably reversible actions. Confirmation is more appropriate when the impact is broad or reversal is difficult.

### When is Popconfirm too small?

When the action has significant consequences, several options, or an explanation that needs more space. Use a Modal or a dedicated flow.

### What should happen after a failed destructive request?

The record should remain unchanged, the dialog or context should stay available, and the error should explain how to retry.

### Can a Result screen automatically navigate away?

Only if that behavior is expected and clearly communicated. Keep important details and manual next actions available long enough to review.

## Practice questions with answers

1. **A user copies a short URL and can see it in the page. Is a notification required?**  
   Usually not. A brief Message can confirm the copy action if the clipboard result would otherwise be uncertain.

2. **A user deletes a recoverable draft. Which pattern may reduce friction?**  
   Delete it and offer a real Undo action for a clear time window. Use confirmation if the action is not reliably reversible.

3. **An operation removes access for 40 people and cannot be undone. What is suitable?**  
   Use a detailed Modal that names the scope and consequence, provides a safe cancel action, and may require an explicit typed confirmation.

4. **A save fails but all text fields clear. What is the main issue?**  
   The interface lost user input despite failure. Preserve values, show a recoverable error, and allow retry.

5. **A success state is obvious because a new record appears in the list. Must the app show a toast?**  
   Not always. Use one only if it reduces uncertainty or gives a useful next action.

## Key takeaways

- Choose feedback according to context, urgency, and consequence.
- State the result and next step in plain language.
- Prefer Undo for low-risk reversible actions and confirmation for high-impact actions.
- Preserve user data when requests fail.
- Avoid duplicate or unnecessary messages.

## References

- [Ant Design Feedback design guidance](https://ant.design/docs/spec/feedback/)
- [Ant Design Message and Feedback](https://ant.design/docs/spec/research-message-and-feedback/)
- [Ant Design Result page guidance](https://ant.design/docs/spec/research-result/)
- [Ant Design Popconfirm](https://ant.design/components/popconfirm/)
- [Ant Design Modal](https://ant.design/components/modal/)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./053-guide-users-with-tour.md">Previous: Guide Users with Tour</a></td>
      <td align="right"><a href="./055-build-a-dashboard-with-ant-design.md">Next: Build a Dashboard with Ant Design</a></td>
    </tr>
  </tbody>
</table>

<hr>
