# 034 - Lay Out Forms and Validate Fields

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./033-build-forms-with-form-and-formitem.md">Previous: Build Forms with Form and Form.Item</a></td>
      <td align="right"><a href="./035-build-dynamic-forms-and-dependent-fields.md">Next: Build Dynamic Forms and Dependent Fields</a></td>
    </tr>
  </tbody>
</table>

<hr>



A form can contain correct fields and still feel difficult if labels are far from controls, errors are vague, or validation interrupts someone while they type. This chapter focuses on form layout and validation decisions that make longer forms easier to scan and complete.

## Learning goals

- Select vertical, horizontal, or inline form layout for the task.
- Align labels and controls with `labelCol` and `wrapperCol`.
- Choose required marks and validation timing intentionally.
- Write cross-field and asynchronous rules.
- Use dependencies, `validateFirst`, and field validation APIs appropriately.
- Make error feedback clear and navigable.

## 1. Choose a layout for the task

`layout="vertical"` places labels above controls. It works well for most responsive forms and for long labels or small screens. `layout="horizontal"` places labels beside controls and can be efficient for compact settings forms. `layout="inline"` is intended for short, compact forms such as a search bar, not a long registration workflow.

```jsx
<Form layout="vertical">
  <Form.Item label="Full name" name="fullName">
    <Input />
  </Form.Item>
</Form>
```

Start with a vertical layout when the screen width is uncertain. Horizontal forms can use grid props to allocate columns:

```jsx
<Form
  layout="horizontal"
  labelCol={{ xs: { span: 24 }, sm: { span: 7 } }}
  wrapperCol={{ xs: { span: 24 }, sm: { span: 17 } }}
>
  <Form.Item label="Display name" name="displayName">
    <Input />
  </Form.Item>
</Form>
```

The `xs` settings stack label and control on narrow screens. `sm` uses a side-by-side arrangement. Adjust the spans so that the label and input widths add up to the grid width, usually 24. Do not squeeze a long label into a narrow column just to preserve a desktop layout.

## 2. Required marks, optional fields, and help

Ant Design can show a required mark from rules or use `requiredMark` on the Form to customize how required and optional fields are indicated. Be consistent and explain the convention near the start of a long form if needed.

```jsx
<Form layout="vertical" requiredMark="optional">
  <Form.Item
    label="Work email"
    name="email"
    rules={[{ required: true, message: 'Enter your work email.' }]}
  >
    <Input type="email" autoComplete="email" />
  </Form.Item>

  <Form.Item label="Phone number (optional)" name="phone">
    <Input type="tel" autoComplete="tel" />
  </Form.Item>
</Form>
```

Use `extra` for persistent guidance and `help` for a specific message. Avoid placing a paragraph of instructions under every field. Put general instructions once, then keep field help short and relevant.

## 3. Choose when validation runs

Rules may run on a control's change, blur, or form submit. Use `validateTrigger` on `Form` or `Form.Item` to adjust this. A field that has an easily checked format can validate on blur. A required field can be checked on submit so the form does not flash errors before the person interacts.

```jsx
<Form layout="vertical" validateTrigger="onBlur">
  <Form.Item
    label="Email"
    name="email"
    validateTrigger={['onBlur', 'onSubmit']}
    rules={[
      { required: true, message: 'Enter an email address.' },
      { type: 'email', message: 'Check the email format.' },
    ]}
  >
    <Input autoComplete="email" />
  </Form.Item>
</Form>
```

Exact triggering behavior can depend on form configuration and component version. Verify it with the installed version. For expensive remote checks, do not call a service on every keystroke. Consider `validateDebounce`, `validateTrigger="onBlur"`, and short-circuiting rules with `validateFirst`.

## 4. Validate related fields

For confirmation fields such as password and confirm password, the second field depends on the first. Use `dependencies` so it revalidates when the source changes, and write a validator that compares the values.

```jsx
<Form.Item
  label="Password"
  name="password"
  rules={[
    { required: true, message: 'Enter a password.' },
    { min: 12, message: 'Use at least 12 characters.' },
  ]}
>
  <Input.Password autoComplete="new-password" />
</Form.Item>

<Form.Item
  label="Confirm password"
  name="confirmPassword"
  dependencies={['password']}
  rules={[
    { required: true, message: 'Confirm your password.' },
    ({ getFieldValue }) => ({
      validator(_, value) {
        if (!value || getFieldValue('password') === value) {
          return Promise.resolve();
        }
        return Promise.reject(new Error('The passwords do not match.'));
      },
    }),
  ]}
>
  <Input.Password autoComplete="new-password" />
</Form.Item>
```

The first condition allows the required rule to report a missing value. The custom rule then checks equality. Keep `dependencies` and `shouldUpdate` from being used redundantly on the same item unless there is a specific documented reason.

## 5. Asynchronous validation

A remote username check can use a promise-returning validator. The service should be called only when the value is plausible, and the UI should explain validating and failure states.

```jsx
const validateHandle = async (_, value) => {
  if (!value) return;
  if (!/^[a-z0-9_]{3,20}$/i.test(value)) {
    throw new Error('Use 3 to 20 letters, numbers, or underscores.');
  }

  const available = await checkHandleAvailability(value);
  if (!available) {
    throw new Error('That handle is already in use.');
  }
};

<Form.Item
  label="Workspace handle"
  name="handle"
  validateDebounce={400}
  rules={[{ validator: validateHandle }]}
>
  <Input autoComplete="off" />
</Form.Item>
```

The debounce reduces repeated checks while someone types. The remote service remains authoritative because availability can change between validation and submit. Handle network failure as a distinct situation from “already in use”; do not claim the value is taken when the service could not be reached.

## 6. Group repeated validation and avoid noisy errors

`validateFirst` can stop after the first failing rule for a field. This is useful when later rules depend on earlier assumptions or when one clear message is enough.

```jsx
<Form.Item
  name="postalCode"
  label="Postal code"
  validateFirst
  rules={[
    { required: true, message: 'Enter a postal code.' },
    { pattern: /^[0-9]{5}$/, message: 'Enter a 5-digit postal code.' },
  ]}
>
  <Input inputMode="numeric" autoComplete="postal-code" />
</Form.Item>
```

Do not rely on placeholders as the only labels. Show the error beside the field, preserve the entered value after failure, and avoid changing page layout in a way that hides the submit button unexpectedly. For a long form, consider a concise error summary that links or scrolls to invalid fields.

## 7. Inspect and set validation programmatically

You can ask the form to validate specific fields or attach a known server error:

```jsx
try {
  await form.validateFields(['email', 'password']);
} catch {
  // The corresponding Form.Item fields display their rule messages.
}

form.setFields([
  {
    name: 'email',
    errors: ['This email is already associated with an account.'],
  },
]);
```

Use programmatic errors for meaningful service responses. Clear or replace them when the relevant value changes, and avoid showing the same error both in a toast and next to the field without a reason.

## Common questions

### Which layout should I use on a narrow screen?

Vertical layout is usually the clearest. If a horizontal layout is needed on a wide screen, use responsive label and wrapper spans that stack at the smallest breakpoint.

### Should every field validate on each keystroke?

No. Immediate validation can distract or produce expensive requests. Choose a trigger that gives feedback at a helpful moment, and debounce remote validation.

### When should I use `dependencies`?

Use it when a field's validation or rendering depends on the value of another named field, such as confirming a password or showing a conditional field.

### Is a client-side “available” result guaranteed at submit time?

No. Another user or process can claim the value after the check. The service must check again when it saves the form.

### Can I use placeholder text instead of a label?

Do not use placeholder as the only label. It disappears during typing and may not be announced consistently. Keep a visible label and use placeholder only as an example or hint.

## Practice questions with answers

1. **A settings form has long labels and must work on phones. What layout is a sensible starting point?**  
   Use vertical layout. If using horizontal layout on wider screens, configure responsive label and wrapper spans to stack on the narrow breakpoint.

2. **A confirm-password error should update when the original password changes. What two pieces are needed?**  
   Add `dependencies={['password']}` and a validator that compares the confirmation value with `getFieldValue('password')`.

3. **An availability check calls a remote service while typing. How can unnecessary calls be reduced?**  
   Validate on blur or use `validateDebounce`, and check basic local format before making the request.

4. **Why should a postal code pattern rule follow a required rule?**  
   The required rule can provide a clear missing-value message first. `validateFirst` can stop after it fails instead of also reporting a format error for an empty value.

5. **A service responds that an email is already registered. Where can the error be shown?**  
   Use `form.setFields` to attach the server message to the email field, while also handling general request failures separately.

## Key takeaways

- Choose layout based on reading order and available width.
- Make required status and field instructions clear.
- Validate at a helpful time, not automatically on every keystroke.
- Use `dependencies` and promise validators for related or remote checks.
- Client validation improves feedback but cannot replace server validation.

## References

- [Ant Design Form](https://ant.design/components/form/)
- [Ant Design Input](https://ant.design/components/input/)
- [Ant Design Form design guidance](https://ant.design/docs/spec/data-entry/)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./033-build-forms-with-form-and-formitem.md">Previous: Build Forms with Form and Form.Item</a></td>
      <td align="right"><a href="./035-build-dynamic-forms-and-dependent-fields.md">Next: Build Dynamic Forms and Dependent Fields</a></td>
    </tr>
  </tbody>
</table>

<hr>
