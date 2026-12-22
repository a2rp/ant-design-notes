# Chapter 017: Use Icons Effectively

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./016-display-text-with-typography.md">Previous: Display Text with Typography</a></td>
      <td align="right"><a href="./018-build-actions-with-button-and-floatbutton.md">Next: Build Actions with Button and FloatButton</a></td>
    </tr>
  </tbody>
</table>

<hr>



Icons help people recognize actions and concepts quickly, but an icon should not make an interface harder to understand. Ant Design Icons provides React components for icons that work with Ant Design's visual system. This chapter covers installation, imports, sizing, color, accessible labels, and choosing an icon that fits its purpose.

## Learning goals

- Import an icon from `@ant-design/icons` and render it in React.
- Pair icons with labels when the meaning might be unclear.
- Give icon-only buttons accessible names.
- Adjust icon size and color through component props or CSS.
- Avoid importing or decorating icons in ways that reduce clarity.

## 1. Install and import an icon

The icon package is installed separately from `antd`:

```bash
npm install @ant-design/icons
```

Import only the icons that a file uses. For example:

```jsx
import { SearchOutlined, UserOutlined } from '@ant-design/icons';
import { Button, Input, Space } from 'antd';

function SearchToolbar() {
  return (
    <Space>
      <Input prefix={<SearchOutlined />} placeholder="Search members" />
      <Button icon={<UserOutlined />}>Invite member</Button>
    </Space>
  );
}

export default SearchToolbar;
```

Icon names usually describe a shape or action and end with a style suffix such as `Outlined`, `Filled`, or `TwoTone`. Check the icon documentation for the exact exported name.

## 2. Use an icon as part of a labeled action

When a button has visible text, the text explains the action. The icon can support recognition:

```jsx
import { PlusOutlined } from '@ant-design/icons';
import { Button } from 'antd';

<Button type="primary" icon={<PlusOutlined />}>
  Add project
</Button>
```

Choose an icon that reinforces the label. If the icon could suggest a different action, omit it. A familiar text label is more important than visual decoration.

## 3. Give icon-only controls an accessible name

If the button has no visible text, provide an accessible name with `aria-label`:

```jsx
<Button
  aria-label="Open search"
  icon={<SearchOutlined />}
  onClick={openSearch}
/>
```

Do not assume that a screen reader can infer the intended action from the icon shape. The accessible name should describe what the control does, such as “Open search” or “Delete draft”. If a tooltip is also needed, add it as supplementary guidance. A tooltip does not replace the accessible name.

## 4. Control size and color

An icon follows the surrounding text size by default in many contexts. You can set an explicit size with a style when the design requires it:

```jsx
<SearchOutlined style={{ fontSize: 20 }} />
```

Prefer inheriting the surrounding color so the icon stays aligned with the text and theme. For a purposeful state color, use a semantic token:

```jsx
import { WarningOutlined } from '@ant-design/icons';
import { theme } from 'antd';

function WarningMark() {
  const { token } = theme.useToken();

  return <WarningOutlined style={{ color: token.colorWarning }} />;
}
```

This keeps the icon consistent when the theme changes. Avoid setting an icon color that implies success, danger, or warning when the action has no such meaning.

## 5. Make decorative icons quiet

Sometimes an icon is purely decorative and the adjacent text fully communicates the meaning. In that case, it can be hidden from assistive technology:

```jsx
<span>
  <CheckCircleOutlined aria-hidden="true" />
  <span>Saved</span>
</span>
```

If the icon itself is the only content of a control, do not hide it in a way that removes the button's accessible name. Give the button a label as shown above.

## 6. Keep repeated icon use consistent

Use the same icon for the same action throughout an application. Put recurring icon choices in a small shared component or a central mapping when that improves consistency:

```jsx
const statusIcons = {
  complete: <CheckCircleOutlined aria-hidden="true" />,
  warning: <WarningOutlined aria-hidden="true" />,
};

function StatusLabel({ status, children }) {
  return (
    <span>
      {statusIcons[status]}
      <span>{children}</span>
    </span>
  );
}
```

This pattern is useful when the same meaning appears in many places. For only one or two uses, a mapping may add unnecessary indirection.

## Common questions

### Do I need to install the icon package to use icons?

Yes, install `@ant-design/icons` in the project. It is a separate package from `antd`.

### Should every button have an icon?

No. Add an icon when it helps identify the action or improves scanning. Do not add one only to fill space.

### Is a tooltip enough for an icon-only button?

No. Add an accessible name such as `aria-label`. Tooltips may be unavailable to some users and can require a pointer interaction.

### Can icons use a CSS class?

Yes. A class is useful for repeated visual styling. For state-sensitive colors, Ant Design tokens or semantic component styles are usually more reliable than fixed color values.

## Practice questions with answers

1. **An icon-only button shows a trash icon. What else does it need?**
   **Answer:** Give the button an accessible name such as `aria-label="Delete task"`, and ensure the action has an appropriate confirmation or undo behavior when needed.
2. **A button already says “Export report”. Is the export icon required?**
   **Answer:** No. Use it only if it improves recognition without making the button noisy.
3. **A check icon appears next to the visible word “Saved”. Should the icon be announced?**
   **Answer:** It can be marked decorative with `aria-hidden="true"` because the text already conveys the status.

## Key takeaways

- Install `@ant-design/icons` separately and import the specific icons you use.
- Visible text should explain an action; an icon supports recognition.
- Icon-only controls need accessible names.
- Use theme tokens for semantic colors and keep repeated meanings consistent.

## References

- [Ant Design Icons](https://ant.design/components/icon/) - icon component behavior and usage.
- [Ant Design Icons package](https://github.com/ant-design/ant-design-icons) - package exports and project information.
- [W3C WAI: Button Tutorial](https://www.w3.org/WAI/tutorials/forms/buttons/) - accessible button names and behavior.

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./016-display-text-with-typography.md">Previous: Display Text with Typography</a></td>
      <td align="right"><a href="./018-build-actions-with-button-and-floatbutton.md">Next: Build Actions with Button and FloatButton</a></td>
    </tr>
  </tbody>
</table>

<hr>
