# 035 - Build Dynamic Forms and Dependent Fields

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./034-lay-out-forms-and-validate-fields.md">Previous: Lay Out Forms and Validate Fields</a></td>
      <td align="right"><a href="./036-connect-custom-controls-and-asynchronous-validation.md">Next: Connect Custom Controls and Asynchronous Validation</a></td>
    </tr>
  </tbody>
</table>

<hr>



Some forms have a changing shape. A person may add several team members, addresses, or line items, or select an option that reveals more questions. Ant Design provides `Form.List` for repeatable groups and dependencies or watched values for conditional fields.

## Learning goals

- Render a repeatable group with `Form.List`.
- Add, remove, and reorder list entries without inventing unstable React keys.
- Validate individual entries and the list as a whole.
- Use `dependencies`, `shouldUpdate`, or `Form.useWatch` for conditional fields.
- Understand nested field name paths and preserve behavior.
- Keep dynamic forms accessible and predictable.

## 1. Create a repeatable group

`Form.List` provides the current fields and operations. Each field includes a stable `key` for React and a `name` path segment for the form store.

```jsx
import { Button, Form, Input, Space } from 'antd';
import { MinusCircleOutlined, PlusOutlined } from '@ant-design/icons';

export function InviteForm() {
  return (
    <Form layout="vertical" onFinish={(values) => console.log(values)}>
      <Form.List
        name="invitees"
        rules={[
          {
            validator: async (_, invitees = []) => {
              if (invitees.length < 1) {
                throw new Error('Add at least one teammate.');
              }
            },
          },
        ]}
      >
        {(fields, { add, remove }, { errors }) => (
          <>
            {fields.map(({ key, name, ...restField }) => (
              <Space key={key} align="baseline">
                <Form.Item
                  {...restField}
                  name={[name, 'email']}
                  label={`Teammate ${name + 1} email`}
                  rules={[
                    { required: true, message: 'Enter an email address.' },
                    { type: 'email', message: 'Check the email format.' },
                  ]}
                >
                  <Input type="email" autoComplete="email" />
                </Form.Item>
                <Button
                  danger
                  type="text"
                  icon={<MinusCircleOutlined />}
                  aria-label={`Remove teammate ${name + 1}`}
                  onClick={() => remove(name)}
                />
              </Space>
            ))}
            <Form.ErrorList errors={errors} />
            <Button
              type="dashed"
              icon={<PlusOutlined />}
              onClick={() => add({ email: '' })}
            >
              Add teammate
            </Button>
          </>
        )}
      </Form.List>
      <Button htmlType="submit" type="primary">Continue</Button>
    </Form>
  );
}
```

The submitted value has an array under `invitees`, such as `[{ email: 'mina@example.com' }]`. Use the provided `key` as the React `key`, and use the provided `name` in the field path. Do not use the array index as the React key because removing an item can cause React to reuse the wrong input instance.

`Form.List` supplies `add`, `remove`, and `move`. Initialize an entry with `add({ email: '' })` if a starting shape helps. Use `move(from, to)` for a reorder interaction and preserve the form's field identity.

## 2. Validate entries and the list

Put per-item rules on each nested `Form.Item`. Put a list-level validator on `Form.List` for conditions such as “at least one address” or “no duplicate emails.” Render the list-level errors with `Form.ErrorList`.

```jsx
<Form.List
  name="emails"
  rules={[
    {
      validator: async (_, emails = []) => {
        const normalized = emails.map((item) => item?.email?.trim().toLowerCase());
        if (new Set(normalized).size !== normalized.length) {
          throw new Error('Each email address must be unique.');
        }
      },
    },
  ]}
>
  {(fields, operations, { errors }) => (
    <>
      {fields.map(({ key, name, ...fieldProps }) => (
        <Form.Item
          key={key}
          {...fieldProps}
          name={[name, 'email']}
          rules={[{ required: true, message: 'Enter an email.' }]}
        >
          <Input aria-label={`Email ${name + 1}`} />
        </Form.Item>
      ))}
      <Form.ErrorList errors={errors} />
    </>
  )}
</Form.List>
```

For production data, normalize values consistently before comparison. Decide whether duplicates should be case-sensitive. In this example the validator trims spaces and compares lowercase values, so `Mina@example.com` and `mina@example.com` count as duplicates.

## 3. Conditional fields with dependencies

Use `dependencies` when a field depends on another field and should revalidate or update when that source changes. For rendering a conditional block, `shouldUpdate` can render a function based on current form values.

```jsx
<Form.Item
  name="deliveryMethod"
  label="Delivery method"
  rules={[{ required: true, message: 'Choose a delivery method.' }]}
>
  <Select
    options={[
      { value: 'email', label: 'Email' },
      { value: 'courier', label: 'Courier' },
    ]}
  />
</Form.Item>

<Form.Item noStyle shouldUpdate={(previous, current) =>
  previous.deliveryMethod !== current.deliveryMethod
}>
  {({ getFieldValue }) => getFieldValue('deliveryMethod') === 'courier' ? (
    <Form.Item
      name="streetAddress"
      label="Street address"
      rules={[{ required: true, message: 'Enter the delivery address.' }]}
    >
      <Input autoComplete="street-address" />
    </Form.Item>
  ) : null}
</Form.Item>
```

`noStyle` removes the extra visual Form.Item wrapper from the updater. Keep the comparison narrow so unrelated field changes do not rerender the conditional block. For many cases, `Form.useWatch` in a child component is easier to read and test.

## 4. Watch a value with Form.useWatch

`Form.useWatch` subscribes a component to a field value and lets normal React conditional rendering use that value.

```jsx
function AddressFields({ form }) {
  const country = Form.useWatch('country', form);

  return country === 'US' ? (
    <Form.Item
      name="state"
      label="State"
      rules={[{ required: true, message: 'Choose a state.' }]}
    >
      <Select options={usStates} />
    </Form.Item>
  ) : (
    <Form.Item name="region" label="Region">
      <Input />
    </Form.Item>
  );
}

function ShippingForm() {
  const [form] = Form.useForm();

  return (
    <Form form={form} layout="vertical">
      <Form.Item name="country" label="Country">
        <Select options={countryOptions} />
      </Form.Item>
      <AddressFields form={form} />
    </Form>
  );
}
```

The current documentation also supports selector-based `useWatch` in newer versions. Check the version used by your project before relying on a newer signature. A watched field must usually be registered; pass preserve options only when watching a field that is not currently rendered.

## 5. Decide what happens to hidden values

If a conditional field unmounts, decide whether its value should remain in the form. `preserve` controls whether a removed field keeps its value. Keeping a hidden value can be useful if a person switches away and back. Clearing it can be safer when the old value would be invalid or surprising on submission.

```jsx
<Form.Item
  name="companyName"
  label="Company name"
  preserve={false}
  rules={[{ required: true, message: 'Enter your company name.' }]}
>
  <Input />
</Form.Item>
```

Use `preserve={false}` only when removing the field should remove its value. If retaining data, make sure the submit handler understands that a hidden value may still be present. Add tests for switching between choices and submitting each state.

## 6. Nested field paths

Name paths can represent nested objects. A list of addresses can store each item as an object, with fields such as `street`, `city`, and `postalCode`.

```jsx
<Form.List name="addresses">
  {(fields) => fields.map(({ key, name, ...rest }) => (
    <section key={key} aria-label={`Address ${name + 1}`}>
      <Form.Item {...rest} name={[name, 'city']} label="City">
        <Input autoComplete="address-level2" />
      </Form.Item>
      <Form.Item {...rest} name={[name, 'postalCode']} label="Postal code">
        <Input autoComplete="postal-code" />
      </Form.Item>
    </section>
  ))}
</Form.List>
```

The resulting value is an array of objects. Prefer meaningful object properties over parallel arrays because grouped fields then remain associated when users reorder or remove an entry.

## Common questions

### Why do Form.List fields have both `key` and `name`?

`key` is a stable React rendering identity. `name` is the current index or path segment in the form value. Use each for its intended purpose.

### Where should list validation errors appear?

Per-entry errors belong on nested `Form.Item` controls. Rules for the whole array belong on `Form.List` and can be shown with `Form.ErrorList`.

### Should a hidden conditional field be submitted?

Choose deliberately. The default preserve behavior can retain its value after unmounting. Use `preserve={false}` if the value must be removed, or sanitize the submit payload if the business rule says hidden values are irrelevant.

### Is `shouldUpdate` always the best way to render conditional fields?

No. It is useful for a small condition inside a form. `Form.useWatch` can make a separate conditional component easier to understand. Avoid watching the entire form unless necessary.

### Can I use Form.List to reorder rows?

Yes. Use the `move` operation supplied by Form.List and provide a keyboard-accessible way to reorder, not only drag and drop.

## Practice questions with answers

1. **A user removes the second row from a list. Which value should be used as the React key?**  
   Use the stable `key` supplied by Form.List. Use `name` for the field path and operations, not as the React key.

2. **You need at least one team invite and valid email on every row. Where do the rules go?**  
   Put the email format and required rules on each nested `Form.Item`, and put the minimum-one-entry rule on `Form.List`.

3. **A shipping address should appear only when courier delivery is selected. Name one valid approach.**  
   Watch `deliveryMethod` with `Form.useWatch` in a child component, or use a narrowly configured `Form.Item noStyle shouldUpdate` render function.

4. **If a user switches from courier to email, must the old address remain?**  
   That is a product decision. Set `preserve={false}` to remove it when the field unmounts, or retain it if switching back should restore the user's entry. Ensure submission follows the same rule.

5. **How should a list-level duplicate error be displayed?**  
   Add a validator to Form.List and render its returned errors with `Form.ErrorList`, while keeping individual field errors on their Form.Item.

## Key takeaways

- Use Form.List for repeated, structured values and its operations for changes.
- Keep React keys stable and name paths meaningful.
- Separate field-level validation from list-level validation.
- Use dependencies or Form.useWatch to build dependent fields.
- Decide whether unmounted conditional values should be preserved.
- Support keyboard operation for any reordering interaction.

## References

- [Ant Design Form and Form.List](https://ant.design/components/form/)
- [Ant Design Select](https://ant.design/components/select/)
- [React: Rendering Lists](https://react.dev/learn/rendering-lists)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./034-lay-out-forms-and-validate-fields.md">Previous: Lay Out Forms and Validate Fields</a></td>
      <td align="right"><a href="./036-connect-custom-controls-and-asynchronous-validation.md">Next: Connect Custom Controls and Asynchronous Validation</a></td>
    </tr>
  </tbody>
</table>

<hr>
