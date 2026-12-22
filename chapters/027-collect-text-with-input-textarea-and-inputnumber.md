# Chapter 027: Collect Text with Input, TextArea, and InputNumber

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./026-navigate-flows-with-steps-pagination-and-anchor.md">Previous: Navigate Flows with Steps, Pagination, and Anchor</a></td>
      <td align="right"><a href="./028-collect-choices-with-checkbox-radio-and-switch.md">Next: Collect Choices with Checkbox, Radio, and Switch</a></td>
    </tr>
  </tbody>
</table>

<hr>



Ant Design provides `Input` for short text, `Input.TextArea` for multi-line text, and `InputNumber` for numeric values. The control should match the kind of value being collected. This chapter covers controlled values, labels, prefixes, character counts, limits, numeric formatting, and the difference between display formatting and stored data.

## Learning goals

- Use Input for single-line text and TextArea for longer content.
- Control field values with React state.
- Add clear labels, help text, character counts, and error states.
- Use InputNumber for numeric values and configure ranges and steps.
- Format a number for display without confusing it with the stored value.
- Avoid relying on client-side input limits as the only validation.

## 1. Collect a short text value

`Input` is suitable for names, search terms, titles, and other short strings:

```jsx
import { useState } from 'react';
import { Input } from 'antd';

function ProjectNameField() {
  const [name, setName] = useState('');

  return (
    <Input
      aria-label="Project name"
      maxLength={80}
      placeholder="For example, Website refresh"
      value={name}
      onChange={(event) => setName(event.target.value)}
    />
  );
}
```

`aria-label` gives the field an accessible name in this small example. In a full form, use a visible label with `Form.Item` or a native `<label>`.

## 2. Collect multi-line text with TextArea

Use `Input.TextArea` when users need to enter a description, note, or message:

```jsx
import { Input } from 'antd';

const { TextArea } = Input;

function DescriptionField() {
  return (
    <TextArea
      aria-label="Project description"
      autoSize={{ minRows: 3, maxRows: 7 }}
      maxLength={500}
      placeholder="Describe the goal and expected outcome"
      showCount
    />
  );
}
```

`autoSize` can grow the field within a range. Set a useful maximum so a long description does not take over the page. Use `showCount` when the limit matters to the user.

## 3. Add a prefix, suffix, or clear action

Input can show an icon or text around the editable value and can provide a clear action:

```jsx
import { SearchOutlined } from '@ant-design/icons';
import { Input } from 'antd';

function SearchField() {
  return (
    <Input
      allowClear
      aria-label="Search projects"
      placeholder="Search projects"
      prefix={<SearchOutlined aria-hidden="true" />}
    />
  );
}
```

An icon-only prefix is decorative when the field already has a clear label, so it can be hidden from assistive technology. If you dynamically change `prefix`, `suffix`, or `showCount`, check focus behavior. Changing the internal field structure can cause focus to move in some configurations.

## 4. Show warning and error states

Input supports a `status` property for visual validation state. Pair it with explanatory text rather than relying on color alone:

```jsx
<div>
  <Input aria-label="Email address" status="error" value="not-an-email" />
  <Typography.Text type="danger">
    Enter an email address in the format name@example.com.
  </Typography.Text>
</div>
```

In a real form, connect field status and feedback to validation. The control's visual state alone does not explain what the user must fix.

## 5. Use InputNumber for numeric values

`InputNumber` supports minimum and maximum values, a step, and controlled state:

```jsx
import { useState } from 'react';
import { InputNumber } from 'antd';

function TeamSizeField() {
  const [teamSize, setTeamSize] = useState(5);

  return (
    <InputNumber
      aria-label="Team size"
      max={250}
      min={1}
      step={1}
      value={teamSize}
      onChange={setTeamSize}
    />
  );
}
```

The `onChange` callback can provide `null` when the value is cleared, so account for that possibility in TypeScript and in application logic. Min and max are useful control constraints, but validate the submitted value in the form or data layer too.

## 6. Format a number for display

`formatter` changes the displayed text. `parser` converts user-edited display text back to a numeric value:

```jsx
import { InputNumber } from 'antd';

function PriceField() {
  return (
    <InputNumber
      defaultValue={1250}
      formatter={(value) => `$ ${value}`.replace(/\B(?=(\d{3})+(?!\d))/g, ',')}
      min={0}
      parser={(value) => Number(value?.replace(/\$\s?|,/g, '') ?? 0)}
      precision={2}
      step={0.25}
    />
  );
}
```

The stored number should remain numeric. Do not store a display string such as `"$ 1,250"` when the application needs to calculate totals. For currency, use a deliberate locale and currency strategy and test decimal entry carefully.

## 7. Understand controlled and uncontrolled inputs

An uncontrolled input uses `defaultValue` for its initial value and manages later edits internally. A controlled input uses `value` and an `onChange` handler so React state is the source of truth.

```jsx
<Input defaultValue="Initial title" />

<Input value={title} onChange={(event) => setTitle(event.target.value)} />
```

Do not supply `value` without a change handler when the field should be editable. That makes it read-only in practice. Use controlled inputs when the form needs to coordinate validation, conditional fields, previews, or resets.

## 8. Use labels and constraints that explain the task

Placeholders are examples, not labels. A placeholder disappears while the user types and may have low contrast. Use a visible label and, when helpful, short help text. Describe units and limits explicitly, such as “Budget in USD” or “Team size, 1 to 250”.

`maxLength` can limit text, but it should match a clearly communicated product rule. When text length is important, show a count. For numeric inputs, explain allowed ranges and units near the control.

## Common questions

### When should I use InputNumber instead of Input with `type="number"`?

Use `InputNumber` when the value is numeric and the user benefits from numeric stepping, bounds, or numeric formatting. Use a text Input for identifiers that contain digits but are not quantities, such as phone numbers or postal codes.

### Does `min` or `max` guarantee submitted data is valid?

No. They guide the component interaction, but application and server validation should still check the submitted value. Controlled state can also temporarily contain a value outside the current bounds.

### Can TextArea's controlled value temporarily exceed `maxLength`?

In a controlled setup, the component displays the value supplied by application state. Ensure the state update and validation logic enforce the expected limit when exact storage constraints matter.

### Should every field show a character counter?

No. Show a counter when a meaningful limit exists or users need to plan content length. A counter on every field creates unnecessary visual noise.

## Practice questions with answers

1. **A user enters a phone number. Is InputNumber the right component?**
   **Answer:** Usually not. A phone number is an identifier, not a quantity for arithmetic. Use a text Input and validate its format for the relevant region.
2. **A description is limited to 500 characters. How can the control communicate that?**
   **Answer:** Use TextArea with `maxLength={500}` and `showCount`, plus a visible field label.
3. **A price should display with a currency symbol but remain numeric in state. What props help?**
   **Answer:** Use `formatter` and `parser` with InputNumber and keep the application value numeric.

## Key takeaways

- Match the input component to the meaning of the value, not just how it looks.
- Give every field a visible or accessible label and explain meaningful limits.
- Use controlled state when the application needs to coordinate field behavior.
- Keep numeric values separate from formatted display strings.
- Validate important constraints in the application and data layer.

## References

- [Ant Design: Input](https://ant.design/components/input/) - text fields, TextArea, counts, and status.
- [Ant Design: InputNumber](https://ant.design/components/input-number/) - numeric values, ranges, formatting, and parsing.
- [MDN: `<label>`](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/label) - associating a visible label with a form control.

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./026-navigate-flows-with-steps-pagination-and-anchor.md">Previous: Navigate Flows with Steps, Pagination, and Anchor</a></td>
      <td align="right"><a href="./028-collect-choices-with-checkbox-radio-and-switch.md">Next: Collect Choices with Checkbox, Radio, and Switch</a></td>
    </tr>
  </tbody>
</table>

<hr>
