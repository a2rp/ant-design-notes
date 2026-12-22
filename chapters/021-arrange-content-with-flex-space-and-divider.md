# Chapter 021: Arrange Content with Flex, Space, and Divider

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./020-build-responsive-grids-and-breakpoints.md">Previous: Build Responsive Grids and Breakpoints</a></td>
      <td align="right"><a href="./022-guide-users-with-breadcrumbs.md">Next: Guide Users with Breadcrumbs</a></td>
    </tr>
  </tbody>
</table>

<hr>



`Flex`, `Space`, and `Divider` all help arrange content, but they solve different problems. `Flex` is a layout container for alignment and wrapping. `Space` adds predictable gaps between inline or compact groups of children. `Divider` separates related sections or inline actions. Choosing the right one keeps page layout clear without adding unnecessary CSS.

## Learning goals

- Choose between `Flex` and `Space` for a group of elements.
- Align and distribute children with `Flex`.
- Add horizontal or vertical spacing with `Space`.
- Use `Space.Compact` for connected controls.
- Add a horizontal or vertical `Divider` with an optional label.
- Combine these components without over-nesting.

## 1. Use Flex for layout

`Flex` arranges block-level children in a row or column. Its `justify`, `align`, `gap`, and `wrap` props describe common flex layout needs:

```jsx
import { Button, Flex, Typography } from 'antd';

function PageHeading() {
  return (
    <Flex align="center" justify="space-between" wrap>
      <Typography.Title level={2} style={{ margin: 0 }}>
        Projects
      </Typography.Title>
      <Button type="primary">New project</Button>
    </Flex>
  );
}
```

Use `justify` for distribution along the main axis and `align` for alignment along the cross axis. The main axis is horizontal by default. Set `vertical` when the children should stack:

```jsx
<Flex vertical gap="middle">
  <Typography.Title level={3}>Billing details</Typography.Title>
  <Typography.Paragraph>Review the current plan and payment method.</Typography.Paragraph>
  <Button type="primary">Update billing</Button>
</Flex>
```

## 2. Allow content to wrap

If a row contains controls that may not fit on a narrow screen, use `wrap` so they can move onto another line:

```jsx
<Flex align="center" gap="small" wrap>
  <Input.Search placeholder="Search projects" />
  <Select aria-label="Filter by status" options={statusOptions} />
  <Button>Clear filters</Button>
</Flex>
```

Without wrapping, a long control group may overflow. Check the narrowest target viewport and realistic label lengths.

## 3. Use Space for even gaps between controls

`Space` is useful for a simple group whose children need consistent spacing:

```jsx
import { Button, Space } from 'antd';

function FormActions() {
  return (
    <Space>
      <Button type="primary">Save</Button>
      <Button>Cancel</Button>
    </Space>
  );
}
```

Use `size` to select a standard gap or provide a custom size. Use wrapping when the group should flow onto multiple lines:

```jsx
<Space size={[12, 8]} wrap>
  {tags.map((tag) => <Tag key={tag}>{tag}</Tag>)}
</Space>
```

`Space` adds wrapper elements around children to manage spacing. That is convenient for inline groups. For a block layout requiring alignment, wrapping, or flexible distribution, `Flex` is usually the better fit.

## 4. Choose between Flex and Space

| Need | Use |
| --- | --- |
| Put a title at the start and an action at the end | `Flex` with `justify="space-between"` |
| Place buttons with a regular gap | `Space` |
| Align several block regions and let them wrap | `Flex` |
| Add a simple vertical gap between form elements | `Space` with vertical orientation or `Flex vertical` |
| Connect controls so their borders touch | `Space.Compact` |

Do not wrap `Space` inside `Flex` by habit. Nest them only when each one has a clear job, such as a flexible page header that contains a tightly spaced group of action buttons.

## 5. Join related form controls with Space.Compact

`Space.Compact` places related controls together so their borders meet. This works for patterns such as a search input with a button or a number field with a unit selector:

```jsx
import { Button, Input, Space } from 'antd';

function SearchGroup() {
  return (
    <Space.Compact>
      <Input aria-label="Search orders" placeholder="Order number" />
      <Button type="primary">Search</Button>
    </Space.Compact>
  );
}
```

Keep the controls related. Compact mode is not a replacement for a proper form layout, and the input still needs a useful accessible label.

## 6. Separate sections with Divider

Use `Divider` to create a visual boundary between related content:

```jsx
import { Divider, Typography } from 'antd';

function AccountDetails() {
  return (
    <section>
      <Typography.Title level={3}>Account</Typography.Title>
      <AccountForm />
      <Divider />
      <Typography.Title level={3}>Security</Typography.Title>
      <SecuritySettings />
    </section>
  );
}
```

A divider can also carry a label or separate inline content:

```jsx
<Divider orientation="left">Advanced settings</Divider>

<Space separator={<Divider orientation="vertical" />}>
  <Typography.Link href="/terms">Terms</Typography.Link>
  <Typography.Link href="/privacy">Privacy</Typography.Link>
</Space>
```

The exact separator prop on `Space` can vary by Ant Design version. Check the installed version's API reference. A visual divider should represent a meaningful grouping boundary, not appear between every element.

## 7. Keep responsive and semantic behavior in mind

Layout components arrange children visually, but they do not decide the meaning or reading order of the content. Keep DOM order logical. Avoid using `order` or reverse directions to create an order that conflicts with keyboard and screen-reader reading order.

For long action rows, use `wrap` or change the layout at a breakpoint. For a simple group, `Space` can wrap. For a more involved header, `Flex` can wrap and align controls. Test with longer text and translated labels.

## Common questions

### What is the practical difference between Flex and Space?

`Flex` is a block layout tool with alignment, distribution, and wrapping controls. `Space` is a convenient way to place a gap between children in a simple group and adds wrappers around those children.

### Should I use Divider for every gap?

No. Use spacing for ordinary separation. A divider suggests a boundary between sections or a distinct group of actions.

### Does `Space.Compact` validate a group of form inputs?

No. It changes visual arrangement. Use Form and its validation rules to validate inputs.

### Can a Flex row wrap automatically?

Yes. Set `wrap` so its children can move to another line when there is not enough room.

## Practice questions with answers

1. **A heading should stay left while a button stays right. Which component and prop fit?**
   **Answer:** Use `Flex` with `justify="space-between"` and align the children as needed.
2. **Two actions need a consistent gap and no special alignment. Which component is simplest?**
   **Answer:** Use `Space`.
3. **A search input and button should visually connect. What should arrange them?**
   **Answer:** Use `Space.Compact`. Give the input an accessible label and wire the button to the search behavior.
4. **When is Divider useful?**
   **Answer:** Use it to distinguish meaningful sections or separate inline actions, not as a substitute for every spacing gap.

## Key takeaways

- `Flex` is for layout, alignment, and wrapping.
- `Space` is for consistent gaps between a simple group of children.
- `Space.Compact` joins related controls visually but does not replace form behavior.
- `Divider` signals a meaningful boundary between sections or actions.

## References

- [Ant Design: Flex](https://ant.design/components/flex/) - alignment, direction, gaps, and wrapping.
- [Ant Design: Space](https://ant.design/components/space/) - spacing groups and compact controls.
- [Ant Design: Divider](https://ant.design/components/divider/) - section and inline separators.

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./020-build-responsive-grids-and-breakpoints.md">Previous: Build Responsive Grids and Breakpoints</a></td>
      <td align="right"><a href="./022-guide-users-with-breadcrumbs.md">Next: Guide Users with Breadcrumbs</a></td>
    </tr>
  </tbody>
</table>

<hr>
