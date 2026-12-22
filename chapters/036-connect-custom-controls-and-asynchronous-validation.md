# 036 - Connect Custom Controls and Asynchronous Validation

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./035-build-dynamic-forms-and-dependent-fields.md">Previous: Build Dynamic Forms and Dependent Fields</a></td>
      <td align="right"><a href="./037-present-content-with-card-avatar-badge-and-tag.md">Next: Present Content with Card, Avatar, Badge, and Tag</a></td>
    </tr>
  </tbody>
</table>

<hr>



Ant Design Form can bind its built-in controls directly. A custom or third-party control needs a small adapter when it uses a different value prop, emits a different event shape, or stores a different data type. This chapter shows how to connect those controls without creating duplicate state or confusing validation.

## Learning goals

- Identify the value and event contract Form expects from a field child.
- Build custom controls that forward `value`, `onChange`, refs, and accessibility props.
- Adapt event arguments with `getValueFromEvent` and `getValueProps`.
- Normalize values for storage and display.
- Write asynchronous validation with clear progress and failure behavior.
- Avoid stale validation results and unnecessary service calls.

## 1. Understand the field binding contract

For a named `Form.Item`, Form normally passes the stored value and a handler to its child. Most Ant Design controls use `value` and `onChange`. A custom child must accept these props and call `onChange` when its value changes.

```jsx
function TagInput({ value = [], onChange, ...inputProps }) {
  const [draft, setDraft] = useState('');

  const addTag = () => {
    const nextTag = draft.trim();
    if (!nextTag || value.includes(nextTag)) return;

    onChange?.([...value, nextTag]);
    setDraft('');
  };

  return (
    <Space wrap>
      {value.map((tag) => (
        <Tag key={tag} closable onClose={() => {
          onChange?.(value.filter((item) => item !== tag));
        }}>
          {tag}
        </Tag>
      ))}
      <Input
        {...inputProps}
        value={draft}
        onChange={(event) => setDraft(event.target.value)}
        onPressEnter={(event) => {
          event.preventDefault();
          addTag();
        }}
        onBlur={addTag}
        aria-label="Add a tag"
      />
    </Space>
  );
}

<Form.Item name="tags" label="Tags">
  <TagInput />
</Form.Item>
```

The component's internal `draft` is temporary text. The committed tag array is controlled by Form. The important contract is that the custom control receives the current `value` and sends the next value through `onChange`.

## 2. Adapt a control that emits an event

Some controls call `onChange(event)` while the form should store only `event.target.value`. Normally Ant Design controls already follow the expected interface. For a custom control with a different callback, `getValueFromEvent` can extract the value.

```jsx
<Form.Item
  name="amount"
  label="Amount in cents"
  getValueFromEvent={(event) => Number(event.target.value)}
>
  <LegacyNumberInput />
</Form.Item>
```

For a control that receives a custom prop such as `selectedId`, map the stored value to child props with `getValueProps`:

```jsx
<Form.Item
  name="assigneeId"
  label="Assignee"
  getValueProps={(value) => ({ selectedId: value })}
  getValueFromEvent={(person) => person?.id}
>
  <PeoplePicker />
</Form.Item>
```

Keep the data shape deliberate. This form stores an identifier rather than the entire person object. The handler extracts the identifier, and the prop mapping passes it back to the picker.

## 3. Convert values with normalize

`normalize` converts a child's value before Form stores it. It is synchronous. Use it for stable, lightweight transforms such as trimming outer spaces or converting an empty string to `undefined`. Do not use it for asynchronous API work.

```jsx
<Form.Item
  name="username"
  label="Username"
  normalize={(value) => value?.trimStart()}
  rules={[
    { required: true, message: 'Enter a username.' },
    { whitespace: true, message: 'Username cannot contain only spaces.' },
  ]}
>
  <Input autoComplete="username" />
</Form.Item>
```

Avoid transforming a value in several places. If the API requires a different representation, a clear submit mapping can be easier to maintain than a hidden conversion in each field.

## 4. Adapt a checkbox group or rich control

For a checkbox or switch, set `valuePropName="checked"`. For a custom rich editor, keep the custom adapter narrow and ensure the editor's label and keyboard behavior work.

```jsx
function SummaryEditor({ value = '', onChange, id }) {
  return (
    <div>
      <label htmlFor={id}>Summary</label>
      <Input.TextArea
        id={id}
        value={value}
        onChange={(event) => onChange?.(event.target.value)}
        rows={5}
        maxLength={400}
        showCount
      />
    </div>
  );
}

<Form.Item name="summary" label="Summary" rules={[{ required: true }]}>
  <SummaryEditor id="project-summary" />
</Form.Item>
```

Avoid duplicating visible labels when both the wrapper and child render one. In a real adapter, decide whether the Form.Item supplies the label and pass the resulting accessibility association to the child. A composite control should expose a clear accessible name and useful focus behavior.

## 5. Asynchronous validation

A validator may return a promise. Resolve when the value is valid and reject with an `Error` when it is invalid.

```jsx
const checkTeamSlug = async (_, slug) => {
  if (!slug) return;

  if (!/^[a-z0-9-]{3,30}$/.test(slug)) {
    throw new Error('Use 3 to 30 lowercase letters, numbers, or hyphens.');
  }

  const result = await api.checkSlug(slug);
  if (!result.available) {
    throw new Error('That workspace address is already in use.');
  }
};

<Form.Item
  name="slug"
  label="Workspace address"
  validateTrigger="onBlur"
  validateDebounce={300}
  rules={[{ required: true }, { validator: checkTeamSlug }]}
  hasFeedback
>
  <Input addonBefore="example.com/" />
</Form.Item>
```

Use local checks first so obviously invalid values do not trigger a request. Debounce or validate on blur to reduce traffic. A failure to reach the service should be reported as a temporary check failure, not as proof that the value is unavailable.

## 6. Handle stale requests

If a person changes a value while a remote check is in flight, an older response must not overwrite the result for the newer value. Ant Design Form handles its own validation promise lifecycle, but the service adapter should still avoid stale side effects. One pattern is to keep the validator pure: return or throw a validation result and do not set unrelated React state from an old request.

For custom checks outside rules, track the checked value along with the result, or abort the previous request with `AbortController` when possible. Never show “available” for a value different from the one currently in the field.

```jsx
const latestRequest = useRef(0);

const validateCode = async (_, code) => {
  const requestId = ++latestRequest.current;
  const result = await api.checkCode(code);

  if (requestId !== latestRequest.current) return;
  if (!result.valid) throw new Error('That code is not valid.');
};
```

Use this pattern only where the validation library cannot already discard an outdated result. Test fast successive edits and delayed responses.

## 7. Keep loading and errors understandable

Form can display a validating state with feedback on supported controls. For actions outside field validation, show an explicit loading state on the submit button and prevent duplicate submissions.

```jsx
const [saving, setSaving] = useState(false);

const handleFinish = async (values) => {
  setSaving(true);
  try {
    await api.save(values);
    message.success('Changes saved.');
  } catch {
    message.error('Changes could not be saved. Check your connection and try again.');
  } finally {
    setSaving(false);
  }
};

<Form onFinish={handleFinish}>
  {/* fields */}
  <Button type="primary" htmlType="submit" loading={saving}>
    Save changes
  </Button>
</Form>
```

Do not clear user-entered values just because a save failed. Keep the form available for correction or retry. Map service field errors to matching items with `form.setFields` when possible.

## Common questions

### Why does a custom control ignore changes from Form?

It may not forward the `value` prop or may fail to call the supplied `onChange`. Confirm the adapter contract and inspect the actual callback arguments.

### When should I use `getValueFromEvent`?

Use it when the child emits an event or argument list that does not match the value Form should store. Keep it small and deterministic.

### Is `normalize` suitable for a remote lookup?

No. It is synchronous value conversion. Use an async validator or a separate effect for network work.

### Should an async validator show a server outage as “invalid value”?

No. Distinguish a value that fails validation from a check that could not complete. Give the person a retry path when the service is unavailable.

### Do I need custom stale-request logic in every validator?

No. Use it only when asynchronous work can update state outside the form's validation lifecycle. Prefer a pure promise validator and test quick edits with delayed responses.

## Practice questions with answers

1. **A people picker emits a full object but the API expects an ID. What should the form store?**  
   Store the ID. Use `getValueFromEvent` to extract `person.id` and `getValueProps` to pass that ID back to the picker.

2. **A remote slug availability check happens on every keystroke. What is a better setup?**  
   Validate on blur or use `validateDebounce`, perform local format checks first, and keep the server authoritative at final submission.

3. **A custom field is controlled but does not update. What callback contract should it follow?**  
   Receive the current `value`, call the provided `onChange(nextValue)` when it changes, and forward relevant props such as `id`, `disabled`, and accessibility attributes.

4. **The user submits and the save request fails. Should the form reset?**  
   No. Preserve entered values and show a clear failure message so the person can retry or correct the data.

5. **A delayed response says a previous code is valid after the user entered a new code. How do you avoid showing a stale success?**  
   Associate each response with the value or request that produced it, ignore stale responses, or abort the old request. Keep validation functions free of unrelated stale state updates.

## Key takeaways

- A custom field must implement the Form value and change-handler contract.
- Use `getValueFromEvent` and `getValueProps` to adapt mismatched interfaces.
- Keep normalization synchronous and predictable.
- Debounce expensive validation and distinguish invalid data from service failure.
- Preserve user input on save failure and guard against stale async responses.

## References

- [Ant Design Form](https://ant.design/components/form/)
- [Ant Design Input](https://ant.design/components/input/)
- [Ant Design Button](https://ant.design/components/button/)
- [React: Sharing state between components](https://react.dev/learn/sharing-state-between-components)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./035-build-dynamic-forms-and-dependent-fields.md">Previous: Build Dynamic Forms and Dependent Fields</a></td>
      <td align="right"><a href="./037-present-content-with-card-avatar-badge-and-tag.md">Next: Present Content with Card, Avatar, Badge, and Tag</a></td>
    </tr>
  </tbody>
</table>

<hr>
