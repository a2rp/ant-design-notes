# 033 - Build Forms with Form and Form.Item

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./032-use-slider-rate-colorpicker-and-upload.md">Previous: Use Slider, Rate, ColorPicker, and Upload</a></td>
      <td align="right"><a href="./034-lay-out-forms-and-validate-fields.md">Next: Lay Out Forms and Validate Fields</a></td>
    </tr>
  </tbody>
</table>

<hr>



Ant Design `Form` keeps a set of field values together and coordinates validation and submission. `Form.Item` connects a named field to its child control, displays a label and help, and reports validation feedback. This chapter builds a small sign-in form and explains the pieces you will reuse in larger forms.

## Learning goals

- Create a form instance with `Form.useForm` and connect it to `Form`.
- Bind controls with `Form.Item name`.
- Define required, format, length, and custom validation rules.
- Read submitted values in `onFinish` and handle invalid submission.
- Understand `initialValues`, `setFieldsValue`, and `valuePropName`.
- Keep validation and status messages understandable.

## 1. Basic form and field binding

```jsx
import { Button, Form, Input } from 'antd';

export function SignInForm() {
  const handleFinish = (values) => {
    console.log('Valid form values:', values);
  };

  return (
    <Form
      name="sign-in"
      layout="vertical"
      onFinish={handleFinish}
      autoComplete="on"
    >
      <Form.Item
        label="Email address"
        name="email"
        rules={[
          { required: true, message: 'Enter your email address.' },
          { type: 'email', message: 'Enter an email in a valid format.' },
        ]}
      >
        <Input autoComplete="email" />
      </Form.Item>

      <Form.Item
        label="Password"
        name="password"
        rules={[{ required: true, message: 'Enter your password.' }]}
      >
        <Input.Password autoComplete="current-password" />
      </Form.Item>

      <Button type="primary" htmlType="submit">
        Sign in
      </Button>
    </Form>
  );
}
```

The `name` on `Form.Item` is the key in the form value object. A valid submission passes values like `{ email: 'person@example.com', password: '...' }` to `onFinish`. The button needs `htmlType="submit"` so the browser form submit reaches Ant Design's validation and submit flow. A normal button is not a submit button by default.

When a named `Form.Item` has one compatible control child, Form supplies the child's value and change handler. Do not also place separate React state around that same child unless there is a clear reason. Two sources of truth can become inconsistent.

## 2. Rules and validation feedback

Rules are declared in `rules`. Common rule options include `required`, `type`, `min`, `max`, `len`, `pattern`, `whitespace`, `message`, and a custom `validator`. Keep error messages actionable and close to the field.

```jsx
<Form.Item
  label="Workspace name"
  name="workspaceName"
  extra="Use a name your teammates will recognize."
  rules={[
    { required: true, message: 'Enter a workspace name.' },
    { whitespace: true, message: 'The name cannot contain only spaces.' },
    { min: 3, max: 40, message: 'Use between 3 and 40 characters.' },
  ]}
>
  <Input maxLength={40} showCount />
</Form.Item>
```

Validation timing can be configured with `validateTrigger`, commonly `onChange`, `onBlur`, or both. The form and item settings should suit the interaction. For example, validating an email after blur can avoid showing an error while a person is still typing. Required indicators are generated from required rules in the common case; `required` can also affect presentation, but the rule must still enforce the requirement.

For cross-field rules, use the rule's `dependencies` on an item that must update when another field changes, or use a custom validator. Chapter 034 will cover field layout and validation timing in more depth.

## 3. Form instance and programmatic methods

Use `Form.useForm()` when the page needs to reset fields, set values, or validate imperatively. Pass the instance to the `form` prop.

```jsx
import { Button, Form, Input, Space } from 'antd';

export function ContactForm() {
  const [form] = Form.useForm();

  const submit = async () => {
    try {
      const values = await form.validateFields();
      console.log('Ready to submit:', values);
    } catch {
      // Form displays the field errors. Focus can be moved to an error summary
      // if the surrounding page requires that behavior.
    }
  };

  return (
    <Form form={form} layout="vertical" initialValues={{ subject: 'Question' }}>
      <Form.Item
        label="Subject"
        name="subject"
        rules={[{ required: true, message: 'Enter a subject.' }]}
      >
        <Input />
      </Form.Item>
      <Form.Item label="Message" name="message">
        <Input.TextArea rows={4} />
      </Form.Item>
      <Space>
        <Button type="primary" onClick={submit}>Validate and continue</Button>
        <Button onClick={() => form.resetFields()}>Reset</Button>
      </Space>
    </Form>
  );
}
```

Important methods include:

- `getFieldValue(name)` and `getFieldsValue()` to read current values.
- `setFieldValue(name, value)` or `setFieldsValue(values)` to update fields.
- `validateFields(names?)` to validate and receive values as a promise.
- `resetFields(names?)` to reset fields to their initial values.
- `scrollToField(name)` to bring a field into view.

For ordinary submission, prefer `onFinish`. Imperative methods are useful for custom flows, such as a “Validate and preview” action.

## 4. Initial values and reset behavior

Set defaults on `Form` with `initialValues`:

```jsx
<Form initialValues={{ displayName: 'Ashish', notifications: true }}>
  {/* named Form.Item fields */}
</Form>
```

`initialValues` initializes the form and supplies reset values. It is not a reactive prop for changing a form whenever parent data changes. For later updates, call `form.setFieldsValue(nextValues)` after loading the record, or remount a form when a deliberate reset is needed. Avoid setting `initialValue` on a `Form.Item` when the form-level initial value is the appropriate owner.

When editing a record, ensure the incoming data is associated with the correct record. For example, if a modal switches from record A to record B, update the form instance deliberately and clear stale validation state where needed.

## 5. Controls whose value prop is not `value`

Most input controls use `value` and `onChange`. A `Checkbox` or `Switch` uses `checked`, so tell Form which prop represents the field value with `valuePropName`.

```jsx
import { Checkbox, Form, Switch } from 'antd';

export function PreferencesFields() {
  return (
    <Form initialValues={{ updates: true, termsAccepted: false }}>
      <Form.Item name="updates" label="Product updates" valuePropName="checked">
        <Switch />
      </Form.Item>
      <Form.Item
        name="termsAccepted"
        valuePropName="checked"
        rules={[
          {
            validator: (_, checked) => checked
              ? Promise.resolve()
              : Promise.reject(new Error('Accept the terms to continue.')),
          },
        ]}
      >
        <Checkbox>I agree to the terms</Checkbox>
      </Form.Item>
    </Form>
  );
}
```

Some controls emit a value in a different shape. `getValueFromEvent` can extract it from an event or callback arguments. `getValueProps` can map a stored value to child props. Use these only when a direct binding is not enough, and document the value shape so future code knows what the form stores.

## 6. A custom input must accept Form's props

Form binds a child by passing props such as `value` and `onChange`. A custom component must forward those props to a real control.

```jsx
function SlugInput({ value = '', onChange, ...rest }) {
  return (
    <Input
      {...rest}
      value={value}
      onChange={(event) => onChange?.(event.target.value.toLowerCase())}
    />
  );
}

<Form.Item name="slug" label="URL slug">
  <SlugInput />
</Form.Item>
```

If the custom component drops `value` or `onChange`, the field may appear but will not be properly controlled by Form. Preserve forwarded props, refs, and accessibility attributes when wrapping controls.

## 7. Handling submit success and failure

`onFinish` runs after validation succeeds. `onFinishFailed` receives information about invalid fields. A real request should expose a loading state and a useful failure message. Do not claim that data was saved if no service accepted it.

```jsx
<Form
  onFinish={async (values) => {
    setSaving(true);
    try {
      await saveProfile(values);
      message.success('Profile saved.');
    } catch {
      message.error('We could not save your profile. Try again.');
    } finally {
      setSaving(false);
    }
  }}
  onFinishFailed={({ errorFields }) => {
    console.log('Fields to fix:', errorFields.map(({ name }) => name.join('.')));
  }}
>
  {/* named fields and a submit button */}
</Form>
```

In production, handle server validation separately from client rules. A server can reject a value even after client validation passed. Map known server field errors back to fields with `form.setFields` and show a general message for errors that do not belong to one field.

## Common questions

### Why does `onFinish` not run when I click the button?

Check that the button is inside the `Form`, has `htmlType="submit"`, and that no field rule is failing. `onFinishFailed` can help reveal validation errors.

### Do I need `useState` for every input in an Ant Design Form?

Usually no. Named `Form.Item` fields are managed by the form instance. Use `useState` for UI state such as whether a dialog is open, not as a duplicate source of truth for each field.

### Why does changing `initialValues` not update the visible fields?

`initialValues` is for initialization and reset behavior, not reactive updates. Use `form.setFieldsValue()` when asynchronously loaded or newly selected data should populate an existing form.

### Why does a Switch always submit as false?

The Switch value prop is `checked`, while Form binds `value` by default. Set `valuePropName="checked"` on its `Form.Item`.

### Can I put descriptive text beside a field without making it part of the field value?

Yes. Put helper text in `Form.Item`'s `extra` or `help`. If the layout needs a nested form-bound control, use a nested `Form.Item noStyle` for that control.

## Practice questions with answers

1. **What shape does a form with fields named `firstName` and `email` pass to `onFinish`?**  
   It passes an object similar to `{ firstName: 'Mina', email: 'mina@example.com' }`. The `name` paths determine the keys.

2. **You want to reset fields to the values originally loaded for an edit form. Which API should you use?**  
   Use `form.resetFields()` after setting the intended initial values. If the selected record changes, first update the form intentionally with `setFieldsValue` or remount it so reset does not restore another record's stale defaults.

3. **A checkbox must be accepted before submission. How can the form enforce that?**  
   Bind it with `valuePropName="checked"` and add a validator that resolves only when the value is true.

4. **A custom input renders correctly but never shows the form's stored value. What should you inspect?**  
   Confirm the component accepts and forwards the `value` prop and calls the provided `onChange` when the user edits it.

5. **Should client-side rules replace server validation?**  
   No. Client rules improve feedback, but the server must validate data before accepting or storing it.

## Key takeaways

- `Form.Item name` binds a control to the form store and defines its value path.
- `onFinish` receives values only after validation succeeds.
- Use `initialValues` for initialization and reset, and `setFieldsValue` for later updates.
- Set `valuePropName="checked"` for Checkbox and Switch fields.
- A custom control must forward the props Form uses to bind it.
- Client validation improves interaction; a service must still validate submitted data.

## References

- [Ant Design Form](https://ant.design/components/form/)
- [Ant Design Input](https://ant.design/components/input/)
- [Ant Design Checkbox](https://ant.design/components/checkbox/)
- [Ant Design Switch](https://ant.design/components/switch/)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./032-use-slider-rate-colorpicker-and-upload.md">Previous: Use Slider, Rate, ColorPicker, and Upload</a></td>
      <td align="right"><a href="./034-lay-out-forms-and-validate-fields.md">Next: Lay Out Forms and Validate Fields</a></td>
    </tr>
  </tbody>
</table>

<hr>
