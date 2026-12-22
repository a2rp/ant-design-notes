# 043 - Make Data Tables Responsive

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./042-select-and-edit-table-rows.md">Previous: Select and Edit Table Rows</a></td>
      <td align="right"><a href="./044-display-hierarchical-data-with-tree.md">Next: Display Hierarchical Data with Tree</a></td>
    </tr>
  </tbody>
</table>

<hr>



A table can have many useful columns on a desktop and become unusable on a phone. Responsive design means preserving the task and information, not merely shrinking every column. Decide which fields are essential, which can move into a detail view, and when contained horizontal scrolling is appropriate.

## Learning goals

- Identify the task a table supports before choosing a mobile layout.
- Prioritize columns and use responsive visibility deliberately.
- Configure horizontal scrolling without making the whole page overflow.
- Keep row actions and headers understandable at narrow widths.
- Offer a card or detail alternative when tabular comparison no longer works.
- Test zoom, keyboard navigation, and long content.

## 1. Start with the table's purpose

Ask what users need to do: compare values across records, inspect one record, or take actions. If comparison is essential, preserve column headings and provide a scrollable table region. If mobile users mainly inspect individual records, a list or card view can present the key fields more clearly.

Do not hide columns solely to make the page look tidy. A hidden field can prevent someone from making a decision. If secondary columns are removed, offer a row detail action that exposes them.

## 2. Use a contained horizontal scroll region

Ant Design Table supports horizontal scrolling through `scroll.x`. Use an explicit width or maximum-content strategy that fits the actual table and keep scroll within its container.

```jsx
<div className="table-scroll-region" aria-label="Scrollable transaction table">
  <Table
    rowKey="id"
    columns={columns}
    dataSource={transactions}
    scroll={{ x: 980 }}
    pagination={pagination}
  />
</div>
```

```css
.table-scroll-region {
  max-width: 100%;
  overflow-x: auto;
}
```

Make the scroll area obvious enough to discover. Avoid applying `overflow-x: hidden` to the page because it can cut off content or keyboard focus. If the table includes sticky or fixed columns, test z-index and overlays at all viewport sizes.

## 3. Set useful column widths

Widths can prevent critical labels from becoming unreadable. Assign width to columns with predictable content and allow descriptive columns to flex. Keep a stable identifier for fixed columns when supported by the installed version.

```jsx
const columns = [
  { title: 'Order', dataIndex: 'orderNumber', key: 'order', width: 140, fixed: 'left' },
  { title: 'Customer', dataIndex: 'customer', key: 'customer', width: 220 },
  { title: 'Description', dataIndex: 'description', key: 'description', width: 320 },
  { title: 'Status', dataIndex: 'status', key: 'status', width: 140 },
  { title: 'Amount', dataIndex: 'amount', key: 'amount', width: 150, align: 'right' },
];
```

Set `scroll.x` to a width that can contain the defined columns. Avoid forcing tiny values into narrow cells. If a column has long text, choose a deliberate wrap, ellipsis with access to the full value, or a detail view.

## 4. Choose a card view for narrow screens

Sometimes the best mobile table is a record card. Render the same data in a different structure when a breakpoint changes, while preserving actions and labels.

```jsx
function ResponsiveOrders({ orders }) {
  const screens = Grid.useBreakpoint();

  if (screens.md) {
    return <Table rowKey="id" columns={columns} dataSource={orders} />;
  }

  return (
    <List
      dataSource={orders}
      renderItem={(order) => (
        <List.Item key={order.id}>
          <Card size="small" title={order.number}>
            <Descriptions column={1} size="small">
              <Descriptions.Item label="Customer">{order.customer}</Descriptions.Item>
              <Descriptions.Item label="Status">{order.status}</Descriptions.Item>
              <Descriptions.Item label="Total">{currency.format(order.total)}</Descriptions.Item>
            </Descriptions>
          </Card>
        </List.Item>
      )}
    />
  );
}
```

Use responsive rendering carefully so the same data does not become two competing interactive copies. The branch should render only one representation at a time. Keep filters and page state shared above the breakpoint-specific view.

## 5. Keep headers and actions usable

Column headings should describe the data. If an icon replaces a text header, provide an accessible label or tooltip. Keep row actions reachable without requiring a hover-only interaction. On touch devices, hover is not a reliable way to reveal a control.

For fixed action columns, test narrow viewport behavior. Make sure menus and dialogs are not clipped by the table scroll container. Prefer simple named buttons when a row has only one or two actions.

## 6. Consider text zoom and keyboard navigation

Test at 200% zoom and with keyboard-only interaction. A wide table can remain scrollable, but users must be able to reach the scroll region and controls in a logical order. Check that focus rings are not clipped. Ensure horizontal scrolling does not make the rest of the page scroll sideways.

Avoid using a table solely for visual alignment. Use semantic table structures for genuinely tabular data. A responsive list should retain meaningful headings and labels when columns are no longer visible.

## 7. Validate responsive states with real content

Test the longest customer names, amounts, status labels, and action text. Also test empty data, loading, errors, many pages, and filters. A layout that works with short sample values may fail with production strings or localized text.

## Common questions

### Should I hide columns on small screens?

Only if those fields are not needed for the current mobile task and remain accessible through another clear path, such as a row detail view.

### Is horizontal scrolling an accessibility failure?

Not by itself. A contained, discoverable scroll region can be appropriate for wide tabular data. The page should not gain accidental horizontal overflow, and keyboard focus must remain visible and usable.

### Should I use a card view or scrollable table?

Use a scrollable table when comparing multiple rows by shared columns matters. Use cards or a list when people inspect one record at a time and labels read more naturally vertically.

### Can I hide row actions until hover?

Avoid hover-only actions because touch and keyboard users may not discover them. Keep actions visible or expose them with a focusable, clearly named control.

### What should be tested with longer text?

Check whether cells wrap, truncate, or expand as intended, whether actions remain available, and whether long translations cause a page-wide overflow.

## Practice questions with answers

1. **A finance table must compare amounts across multiple rows on mobile. What is one reasonable layout?**  
   Keep the semantic table in a contained horizontal scroll region, preserve headings, and test keyboard access and focus visibility.

2. **A mobile user mainly needs order number, status, and total. What alternative can simplify the view?**  
   Render one order per card with explicit labels, shared filters, and the same row actions.

3. **Why is a hover-only menu unsuitable for a row action?**  
   Touch users have no hover, and keyboard users may not know the action exists. Use a focusable button or visible action.

4. **A hidden column contains the only delivery address. Is hiding it acceptable?**  
   Only if the address is available through an obvious row detail path and the mobile task remains possible.

5. **The whole page scrolls horizontally after adding `scroll.x`. What should be checked?**  
   Constrain the table to its own max-width scroll container, inspect fixed-width content and wrappers, and remove accidental overflow from the page shell.

## Key takeaways

- Responsive tables should preserve the task, not just shrink columns.
- Use contained horizontal scrolling for true cross-row comparison.
- Use cards or lists when a vertical record summary fits mobile use better.
- Keep actions, headers, labels, and keyboard focus available.
- Test long content and zoom, not only ideal sample data.

## References

- [Ant Design Table](https://ant.design/components/table/)
- [Ant Design Grid](https://ant.design/components/grid/)
- [Ant Design Descriptions](https://ant.design/components/descriptions/)
- [W3C WAI: Tables tutorial](https://www.w3.org/WAI/tutorials/tables/)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./042-select-and-edit-table-rows.md">Previous: Select and Edit Table Rows</a></td>
      <td align="right"><a href="./044-display-hierarchical-data-with-tree.md">Next: Display Hierarchical Data with Tree</a></td>
    </tr>
  </tbody>
</table>

<hr>
