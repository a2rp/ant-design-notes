# Chapter 028: Collect Choices with Checkbox, Radio, and Switch

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./027-collect-text-with-input-textarea-and-inputnumber.md">Previous: Collect Text with Input, TextArea, and InputNumber</a></td>
      <td align="right"><a href="./029-choose-values-with-select-autocomplete-and-mentions.md">Next: Choose Values with Select, AutoComplete, and Mentions</a></td>
    </tr>
  </tbody>
</table>

<hr>



Checkbox, Radio, and Switch all collect choices, but they communicate different interactions. A checkbox supports one independent choice or several selections. A radio group selects exactly one option from a small set. A switch immediately turns a setting on or off. Choosing the right control helps users predict what will happen.

## Learning goals

- Use Checkbox for independent or multiple selections.
- Use Radio.Group when one option must be selected from a small set.
- Use Switch for an immediate on/off setting.
- Control each component with React state.
- Group related choices with a visible label and useful descriptions.
- Bind Switch correctly when used with Ant Design Form.

## 1. Use Checkbox for multiple independent choices

`Checkbox.Group` can render a set of choices from an options array:

```jsx
import { useState } from 'react';
import { Checkbox } from 'antd';

const permissionOptions = [
  { label: 'View reports', value: 'reports' },
  { label: 'Manage members', value: 'members' },
  { label: 'Edit billing', value: 'billing' },
];

function PermissionChoices() {
  const [permissions, setPermissions] = useState(['reports']);

  return (
    <Checkbox.Group
      aria-label="Workspace permissions"
      options={permissionOptions}
      value={permissions}
      onChange={setPermissions}
    />
  );
}
```

The `onChange` handler receives the selected values. Each option is independent, so users can choose none, one, or several according to the product rule.

## 2. Use an individual checkbox for a submitted agreement

A single checkbox is appropriate for an agreement or a preference that is saved as part of a form:

```jsx
<Checkbox checked={acceptedTerms} onChange={(event) => setAcceptedTerms(event.target.checked)}>
  I have read and accept the terms.
</Checkbox>
```

Do not pre-check an agreement the user must actively accept. If the state is an immediate setting that takes effect as soon as it changes, a Switch may communicate that behavior more clearly.

## 3. Select one option with Radio.Group

Use a radio group when users must choose exactly one from a small visible set:

```jsx
import { useState } from 'react';
import { Radio } from 'antd';

function BillingCycle() {
  const [cycle, setCycle] = useState('monthly');

  return (
    <Radio.Group
      aria-label="Billing cycle"
      options={[
        { label: 'Monthly', value: 'monthly' },
        { label: 'Yearly', value: 'yearly' },
      ]}
      value={cycle}
      onChange={(event) => setCycle(event.target.value)}
    />
  );
}
```

The options are visible together, which makes comparison easy. When there are many choices, a Select control can save space. Do not use radio buttons when users should be able to select multiple options.

## 4. Use Switch for an immediate setting

Switch represents an on/off state that takes effect directly:

```jsx
import { useState } from 'react';
import { Space, Switch, Typography } from 'antd';

function EmailNotifications() {
  const [enabled, setEnabled] = useState(true);

  return (
    <Space>
      <Switch checked={enabled} onChange={setEnabled} />
      <Typography.Text>Email notifications</Typography.Text>
    </Space>
  );
}
```

The nearby text identifies the setting. Do not rely on the switch's visual position or color alone to explain what it controls. If changing it calls a service, show a loading state and communicate success or failure.

## 5. Choose the right interaction

| Need | Control | Typical behavior |
| --- | --- | --- |
| Select several independent features | Checkbox group | Selection is often submitted with a form. |
| Accept one condition | Single Checkbox | User marks an agreement or choice. |
| Choose one item from a few visible options | Radio group | One value is selected at a time. |
| Turn a setting on or off now | Switch | State changes immediately. |

The component choice should match the effect. If the user expects a change to be applied only after pressing Save, a checkbox may fit better than an immediate Switch.

## 6. Bind Switch to Form correctly

Ant Design Form binds a field to the `value` property by default. Switch uses `checked`, so set `valuePropName="checked"`:

```jsx
import { Button, Form, Switch } from 'antd';

function PreferencesForm() {
  return (
    <Form
      initialValues={{ weeklySummary: false }}
      onFinish={(values) => savePreferences(values)}
    >
      <Form.Item
        label="Send a weekly summary"
        name="weeklySummary"
        valuePropName="checked"
      >
        <Switch />
      </Form.Item>
      <Button htmlType="submit" type="primary">Save preferences</Button>
    </Form>
  );
}
```

Without `valuePropName`, Form may pass a `value` prop while the Switch expects `checked`, and the displayed state may not match the form value.

## 7. Use indeterminate for a partial group selection

A parent checkbox can show an indeterminate state when some, but not all, child choices are selected. It is a visual summary, not a third stored value:

```jsx
<Checkbox
  checked={allSelected}
  indeterminate={someSelected && !allSelected}
  onChange={handleSelectAll}
>
  Select all permissions
</Checkbox>
```

Compute `allSelected` and `someSelected` from the child values. The persisted data should remain the actual selected values.

## Common questions

### Can Radio.Group allow no selection?

It can begin without a selected value when the application allows it, but decide whether the field is optional or required. Use form validation to communicate a required choice.

### Should Switch be used in a form?

Yes, when appropriate. If the form submits the setting later, bind it with `valuePropName="checked"`. If the switch saves immediately, communicate pending and error states.

### Does Checkbox.Group return checkbox event objects?

No. Its `onChange` callback receives the selected values array. An individual Checkbox's `onChange` receives an event whose `target.checked` contains the boolean value.

### Is indeterminate a saved state?

No. It represents a partial selection of child options. Store the selected child values and derive the indeterminate presentation from them.

## Practice questions with answers

1. **Users can choose several project notification types and save them later. Which control fits?**
   **Answer:** Use Checkbox.Group because choices are independent and multiple values can be selected before submission.
2. **Users must choose exactly one billing interval from Monthly and Yearly. Which control fits?**
   **Answer:** Use Radio.Group so the options are visible and mutually exclusive.
3. **A preference should apply as soon as the user toggles it. Which control fits?**
   **Answer:** Use Switch and handle its immediate state change, including any save feedback.
4. **A Switch inside Form does not show its initial form value. What is a common fix?**
   **Answer:** Add `valuePropName="checked"` to its `Form.Item` because Switch uses `checked` instead of the default `value` binding.

## Key takeaways

- Checkbox supports independent choices and multi-select groups.
- Radio.Group enforces one choice from a small visible set.
- Switch communicates an immediate on/off setting.
- Use labels and descriptions to explain what each control changes.
- Form binds Switch through `checked`, so set `valuePropName="checked"`.

## References

- [Ant Design: Checkbox](https://ant.design/components/checkbox/) - single and grouped checkbox values.
- [Ant Design: Radio](https://ant.design/components/radio/) - mutually exclusive choices.
- [Ant Design: Switch](https://ant.design/components/switch/) - immediate on/off state and Form binding.
- [Ant Design: Form](https://ant.design/components/form/) - field binding and submission behavior.

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./027-collect-text-with-input-textarea-and-inputnumber.md">Previous: Collect Text with Input, TextArea, and InputNumber</a></td>
      <td align="right"><a href="./029-choose-values-with-select-autocomplete-and-mentions.md">Next: Choose Values with Select, AutoComplete, and Mentions</a></td>
    </tr>
  </tbody>
</table>

<hr>
