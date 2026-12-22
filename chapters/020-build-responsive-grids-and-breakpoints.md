# Chapter 020: Build Responsive Grids and Breakpoints

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./019-compose-pages-with-layout.md">Previous: Compose Pages with Layout</a></td>
      <td align="right"><a href="./021-arrange-content-with-flex-space-and-divider.md">Next: Arrange Content with Flex, Space, and Divider</a></td>
    </tr>
  </tbody>
</table>

<hr>



Responsive layouts rearrange content to fit the available space. Ant Design's `Row` and `Col` form a 24-column grid, and responsive props let a column use different widths at different viewport breakpoints. This chapter explains the grid model, gutters, responsive spans, ordering, and when a different layout approach may be simpler.

## Learning goals

- Place `Col` components inside `Row` components.
- Understand how a 24-column grid is divided.
- Set responsive column spans and gutters.
- Use offsets and ordering carefully.
- Use `Grid.useBreakpoint()` when the component behavior itself must change.
- Check layouts across narrow and wide viewports.

## 1. Understand the 24-column grid

An Ant Design grid row has 24 logical columns. The `span` prop controls how much of the row a column occupies:

```jsx
import { Col, Row } from 'antd';

function TwoColumns() {
  return (
    <Row gutter={16}>
      <Col span={12}>Half-width content</Col>
      <Col span={12}>The other half</Col>
    </Row>
  );
}
```

Each column spans 12 out of 24 columns, so they each occupy half the row. A `span` of 8 occupies one third, and a `span` of 6 occupies one quarter.

Every `Col` should be a child of a `Row`. The row manages the grid spacing and alignment.

## 2. Add horizontal and vertical gutters

The `gutter` prop sets the spacing between columns. A responsive object can change the spacing at different viewport widths:

```jsx
<Row gutter={{ xs: 8, sm: 16, md: 24, lg: 32 }}>
  <Col xs={24} md={12}>
    <Panel title="Activity" />
  </Col>
  <Col xs={24} md={12}>
    <Panel title="Summary" />
  </Col>
</Row>
```

For both horizontal and vertical gaps, use an array:

```jsx
<Row gutter={[24, 16]}>
  <Col span={8}><Panel title="One" /></Col>
  <Col span={8}><Panel title="Two" /></Col>
  <Col span={8}><Panel title="Three" /></Col>
</Row>
```

The first value is horizontal spacing and the second is vertical spacing. Responsive objects can also be used for each direction:

```jsx
<Row gutter={[{ xs: 12, md: 24 }, { xs: 12, md: 20 }]}>
  <Col xs={24} md={8}><Panel title="Overview" /></Col>
  <Col xs={24} md={8}><Panel title="Usage" /></Col>
  <Col xs={24} md={8}><Panel title="Billing" /></Col>
</Row>
```

## 3. Give columns different spans by breakpoint

Responsive props use breakpoints such as `xs`, `sm`, `md`, `lg`, `xl`, and `xxl`. A common design stacks cards on a phone, uses two columns on a tablet, and three columns on a desktop:

```jsx
<Row gutter={[16, 16]}>
  {cards.map((card) => (
    <Col key={card.id} xs={24} sm={12} lg={8}>
      <Card title={card.title}>{card.description}</Card>
    </Col>
  ))}
</Row>
```

Here, each card takes the full row at `xs`, half at `sm`, and one third at `lg`. Responsive props can be objects when you need more settings at a breakpoint:

```jsx
<Col xs={{ span: 24 }} md={{ span: 16, offset: 4 }}>
  <Article />
</Col>
```

Check the current Grid docs for exact breakpoint widths, because they can be customized through theme configuration and may differ from assumptions based on another CSS framework.

## 4. Align and order content

`Row` supports alignment and justification values for flex-based arrangement:

```jsx
<Row align="middle" justify="space-between">
  <Col><Typography.Title level={3}>Reports</Typography.Title></Col>
  <Col><Button type="primary">Export</Button></Col>
</Row>
```

Columns support responsive `order`, `offset`, `push`, and `pull` settings. Use visual reordering with care. The DOM reading and keyboard order should still make sense. If content should appear in a different order on mobile, consider rendering a structure whose semantic order is already appropriate instead of relying only on visual movement.

## 5. Read breakpoints in component logic

Sometimes only CSS layout is not enough. `Grid.useBreakpoint()` reports which breakpoints are active so a component can change behavior:

```jsx
import { Grid, Menu } from 'antd';

function NavigationMenu({ items }) {
  const screens = Grid.useBreakpoint();
  const compact = !screens.md;

  return (
    <Menu
      items={items}
      mode={compact ? 'horizontal' : 'inline'}
    />
  );
}
```

Use JavaScript breakpoint logic only when the component behavior changes, such as a menu mode. Prefer responsive layout props or CSS when only spacing and columns need to change. Avoid reading `window.innerWidth` during render because it can be incorrect during server rendering and does not automatically subscribe to resize changes.

## 6. Make content flexible, not only the grid

A grid can be responsive while a child still overflows. Check these common causes:

- A long unbroken string, code block, or URL needs wrapping or overflow handling.
- A table may need a scroll container or fewer columns on small screens.
- A chart should size itself to a responsive parent.
- A card image may need `width: 100%` and a suitable aspect ratio.
- A flex child may need `minWidth: 0` so it can shrink.

Always test real or realistic content. Empty boxes can hide overflow problems that appear when the data is longer.

## Common questions

### Why does the grid use 24 columns?

Twenty-four divides evenly into many useful layouts, including halves, thirds, quarters, sixths, and eighths. This gives a page flexible span choices.

### Does `xs={24} md={12}` mean the columns are hidden on smaller screens?

No. It means a column spans all 24 columns at `xs` and half the row at `md` and larger. To hide content, use an explicit responsive display approach and consider whether hiding it is appropriate.

### Should I use Grid or CSS Grid?

Use Ant Design Grid when its 24-column spans, responsive props, and gutters fit the page. CSS Grid is often clearer for a custom two-dimensional layout with named areas or tracks. Choose the simplest tool that expresses the design.

### Can I change the breakpoint sizes?

Ant Design supports breakpoint customization through theme configuration. Check the current Grid documentation for the supported configuration and test the results across the intended viewport sizes.

## Practice questions with answers

1. **A card should fill a phone row and occupy one third of a desktop row. What spans fit?**
   **Answer:** Use `xs={24}` and `lg={8}`. The first uses all 24 columns; the second uses 8 of 24.
2. **How do you set both row and column spacing?**
   **Answer:** Pass an array to `gutter`, such as `gutter={[24, 16]}`, where the first number is horizontal and the second is vertical spacing.
3. **The only responsive difference is a larger gap at desktop size. Should you use a breakpoint hook?**
   **Answer:** No. Use a responsive gutter object. Use `Grid.useBreakpoint()` when component logic or behavior must change.
4. **A long name makes a grid wider than the viewport. Is changing the column span enough?**
   **Answer:** Not necessarily. Make the content itself wrap or truncate appropriately, and allow flexible children to shrink.

## Key takeaways

- `Row` and `Col` use a 24-column grid, and every column belongs inside a row.
- Breakpoint props and responsive gutters adapt layouts without manual viewport listeners.
- Use `Grid.useBreakpoint()` for behavior changes, not simple spacing changes.
- Check actual content for overflow and keep visual order consistent with reading order.

## References

- [Ant Design: Grid](https://ant.design/components/grid/) - Row, Col, responsive spans, gutters, and breakpoint hook.
- [Ant Design: Layout](https://ant.design/components/layout/) - composing larger page regions around grid content.
- [MDN: CSS Grid Layout](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_grid_layout) - an alternative for custom two-dimensional layouts.

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./019-compose-pages-with-layout.md">Previous: Compose Pages with Layout</a></td>
      <td align="right"><a href="./021-arrange-content-with-flex-space-and-divider.md">Next: Arrange Content with Flex, Space, and Divider</a></td>
    </tr>
  </tbody>
</table>

<hr>
