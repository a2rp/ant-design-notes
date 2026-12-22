# 040 - Build Tables with Table

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./039-display-collections-with-list.md">Previous: Display Collections with List</a></td>
      <td align="right"><a href="./041-sort-filter-and-paginate-table-data.md">Next: Sort, Filter, and Paginate Table Data</a></td>
    </tr>
  </tbody>
</table>

<hr>



Use a table when people need to scan records that share the same fields, compare values by column, or take row-level actions. Ant Design `Table` accepts a `dataSource` array and a `columns` description. The most important foundation is a stable row identity and clear columns.

## Learning goals

- Decide when a table is appropriate.
- Shape a data source and define columns with `dataIndex` and `key`.
- Render formatted content and actions in a column.
- Set a stable `rowKey` and understand why it matters.
- Configure table size, borders, loading, and pagination basics.
- Consider narrow screens and semantic clarity.

## 1. Start with structured records

Each record should have a stable identifier. Keep data separate from rendering so the table can display records returned by a service later.

```jsx
const customers = [
  {
    id: 'customer-104',
    name: 'Mina Patel',
    email: 'mina@example.com',
    plan: 'Team',
    active: true,
  },
  {
    id: 'customer-105',
    name: 'Dev Malik',
    email: 'dev@example.com',
    plan: 'Starter',
    active: false,
  },
];
```

An identifier is better than using the current array position. Sorting, filtering, inserting, or deleting rows can change positions, while the record's ID stays stable.

## 2. Define columns and render a table

```jsx
import { Space, Table, Tag, Typography } from 'antd';

const columns = [
  {
    title: 'Customer',
    dataIndex: 'name',
    key: 'name',
    render: (name, customer) => (
      <Space direction="vertical" size={0}>
        <Typography.Text strong>{name}</Typography.Text>
        <Typography.Text type="secondary">{customer.email}</Typography.Text>
      </Space>
    ),
  },
  {
    title: 'Plan',
    dataIndex: 'plan',
    key: 'plan',
  },
  {
    title: 'Status',
    dataIndex: 'active',
    key: 'status',
    render: (active) => (
      <Tag color={active ? 'success' : 'default'}>
        {active ? 'Active' : 'Paused'}
      </Tag>
    ),
  },
];

<Table
  rowKey="id"
  columns={columns}
  dataSource={customers}
  pagination={{ pageSize: 10, hideOnSinglePage: true }}
/>
```

`title` is the column heading. `dataIndex` points to the value in a record. `key` identifies the column. `render` formats or composes a value, and receives the cell value and full record. Keep render functions focused so column definitions remain readable.

## 3. Use rowKey correctly

By default, Table looks for a `key` field in each data record. If your records use another identifier, provide `rowKey="id"` or a function that returns a unique value. Stable identity is required for React reconciliation, selection, and row updates.

```jsx
<Table rowKey={(record) => `${record.accountId}:${record.invoiceId}`} />
```

The composite key must be unique and stable. Do not use the row index for editable or sortable tables. A missing or duplicate key can produce warnings and cause state to appear on the wrong row.

## 4. Add a row action

An action column can render buttons with names that identify the record they affect.

```jsx
{
  title: 'Actions',
  key: 'actions',
  render: (_, record) => (
    <Space>
      <Button type="link" onClick={() => openCustomer(record.id)}>
        Open
      </Button>
      <Button
        danger
        type="link"
        aria-label={`Deactivate ${record.name}`}
        onClick={() => deactivateCustomer(record.id)}
      >
        Deactivate
      </Button>
    </Space>
  ),
}
```

Confirm destructive actions if they are difficult to reverse. Do not make the whole row clickable if it contains independent buttons without a clear interaction model.

## 5. Configure loading, empty data, and pagination

```jsx
<Table
  rowKey="id"
  columns={columns}
  dataSource={rows}
  loading={isLoading}
  locale={{ emptyText: 'No customers match these filters.' }}
  pagination={{
    current: page,
    pageSize,
    total,
    showSizeChanger: true,
    hideOnSinglePage: true,
    onChange: setPage,
  }}
/>
```

Client-side pagination is simple when all rows are already available and the set is modest. Server-side pagination is appropriate for larger datasets. In server-side mode, `total` should come from the service and changing page or filters should trigger a new request. Keep loading and empty states distinct.

## 6. Table appearance and density

Options such as `size`, `bordered`, and `scroll` help fit a table into a page. Use a compact size only when it remains readable. A border can help distinguish dense cells, but excessive rules add visual noise. In current versions, check the current semantic styling APIs rather than copying deprecated styling props from older examples.

```jsx
<Table
  size="middle"
  bordered={false}
  rowKey="id"
  columns={columns}
  dataSource={rows}
/>
```

Set sensible column widths when content needs them, and use horizontal scrolling when the data genuinely requires more width. Hiding critical fields on small screens is usually worse than allowing a contained table to scroll. Chapter 043 will focus on responsive table behavior.

## 7. Keep columns understandable

- Use short but specific column titles.
- Format dates and currency consistently.
- Keep raw identifiers available where support staff need them, but do not make them the primary content for everyone.
- Use text with status color.
- Keep action labels tied to the corresponding record.
- Provide a clear empty message and preserve filter context.

## Common questions

### What is the difference between `dataIndex` and `key`?

`dataIndex` tells a column where to read its value from a record. `key` is a unique identifier for the column definition and React rendering.

### Why should each row have a stable key?

React and Table need to associate rendered rows with records when data changes. Stable unique keys prevent state and DOM from being reused for the wrong record.

### When should I use `render`?

Use `render` to format a cell or compose content such as a Tag, link, or action. If the displayed value is already the raw field, `dataIndex` alone is simpler.

### Should I paginate in the browser or on the server?

For a small local set, browser pagination is fine. For large or frequently updated data, fetch the requested page from a service and use its reported total.

### Is a Table always better than a List for records?

No. A table is useful for shared fields and comparison. A list is often clearer for content-first records with variable metadata.

## Practice questions with answers

1. **The API returns a customer field named `customerId`, not `key`. What should the Table use?**  
   Set `rowKey="customerId"` if it is unique, or provide a function that creates a unique stable key.

2. **A table cell needs a green Active label and gray Paused label. What column property can render it?**  
   Use a `render` function that receives the value and returns a Tag with both text and an appropriate color.

3. **The table shows no rows while a request is pending. Is that the same as a completed empty result?**  
   No. Set `loading` while the request is pending. After it completes, show an empty message if the returned data is empty.

4. **A table has dozens of columns and becomes unreadable on a phone. What should you consider?**  
   Prioritize essential fields, use a contained horizontal scroll when the columns must remain available, and consider a detail view for secondary fields.

5. **Why should an action label include the customer name in some tables?**  
   It gives assistive technology and keyboard users context about which record the action affects.

## Key takeaways

- Use Table for structured records that benefit from shared columns.
- Keep row and column keys stable and unique.
- Separate data, column definitions, and actions.
- Distinguish loading, empty, and error states.
- Choose client or server pagination based on dataset size and behavior.

## References

- [Ant Design Table](https://ant.design/components/table/)
- [Ant Design Pagination](https://ant.design/components/pagination/)
- [React: Rendering Lists](https://react.dev/learn/rendering-lists)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./039-display-collections-with-list.md">Previous: Display Collections with List</a></td>
      <td align="right"><a href="./041-sort-filter-and-paginate-table-data.md">Next: Sort, Filter, and Paginate Table Data</a></td>
    </tr>
  </tbody>
</table>

<hr>
