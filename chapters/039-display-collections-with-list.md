# 039 - Display Collections with List

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./038-summarize-data-with-statistic.md">Previous: Summarize Data with Statistic</a></td>
      <td align="right"><a href="./040-build-tables-with-table.md">Next: Build Tables with Table</a></td>
    </tr>
  </tbody>
</table>

<hr>



A list presents related records in a repeated, scannable structure. It works well for activity, messages, contacts, and compact search results. Ant Design's current documentation marks the `List` component as deprecated and documents `Listy` as its successor in versions that include it. Check the installed Ant Design version before choosing an API. The design principles in this chapter apply to either component.

## Learning goals

- Decide when a list is clearer than a table or card grid.
- Render repeated data with stable keys and a deliberate item structure.
- Add item metadata and actions without clutter.
- Handle loading, empty, and pagination states.
- Recognize the current `List` deprecation and migration direction.
- Make list actions and content accessible.

## 1. Choose a list for related records

Lists are useful when records have a similar shape but do not need dense column-by-column comparison. A table is usually better for sorting and comparing many attributes across records. Cards work well when each item needs a stronger visual boundary or a flexible layout.

## 2. Basic List API in versions that still provide it

For Ant Design versions where `List` is available, `dataSource` supplies records and `renderItem` describes each row.

```jsx
import { Avatar, List } from 'antd';

const people = [
  { id: 'u-1', name: 'Mina Patel', role: 'Product designer' },
  { id: 'u-2', name: 'Dev Malik', role: 'Frontend engineer' },
];

<List
  dataSource={people}
  renderItem={(person) => (
    <List.Item key={person.id}>
      <List.Item.Meta
        avatar={<Avatar>{person.name.slice(0, 1)}</Avatar>}
        title={<a href={`/people/${person.id}`}>{person.name}</a>}
        description={person.role}
      />
    </List.Item>
  )}
/>
```

The key must be stable across reorders and updates. Use a record ID, not the array index. `List.Item.Meta` provides a familiar title, description, and avatar arrangement. If the record needs several strongly aligned fields, consider a Table instead.

## 3. Add metadata and actions

An item can include primary content, supporting details, and actions. Keep the main task first and the secondary details quieter.

```jsx
<List.Item
  actions={[
    <Button key="open" type="link" href={`/tickets/${ticket.id}`}>Open</Button>,
    <Dropdown key="more" menu={{ items: ticketMenuItems }}>
      <Button type="text" aria-label={`More actions for ${ticket.subject}`}>
        <MoreOutlined />
      </Button>
    </Dropdown>,
  ]}
>
  <List.Item.Meta
    title={ticket.subject}
    description={`${ticket.requester} · Updated ${ticket.updatedLabel}`}
  />
  <Tag color={ticket.statusColor}>{ticket.statusLabel}</Tag>
</List.Item>
```

On narrow screens, actions and metadata may wrap. Use concise labels and ensure an action remains reachable by keyboard. Do not render a clickable row around nested buttons unless the interaction is deliberately designed and tested.

## 4. Loading and empty states

Show a loading indicator only while data is being fetched. When a completed request returns no records, show a helpful empty state that says why and offers the next useful action.

```jsx
<List
  loading={isLoading}
  dataSource={results}
  locale={{ emptyText: 'No matching tickets. Try another search.' }}
  renderItem={(ticket) => <TicketListItem key={ticket.id} ticket={ticket} />}
/>
```

If the empty state needs a button or custom explanation, provide a custom empty element or compose the loading/list states explicitly. A blank region does not tell users whether data is loading, absent, or broken.

## 5. Pagination and large collections

For a small list, client-side pagination can be reasonable. For a large or frequently changing collection, prefer server-side pagination so the browser does not fetch or render every record at once. Keep the current page, page size, and item count consistent with the displayed data.

```jsx
<List
  dataSource={pageItems}
  pagination={{
    current: page,
    pageSize,
    total: totalItems,
    onChange: setPage,
    showSizeChanger: true,
  }}
  renderItem={(item) => <List.Item key={item.id}>{item.title}</List.Item>}
/>
```

When filters change, reset or reconcile the current page so it cannot point beyond the filtered results. If the dataset is very large, virtualization can reduce rendering work, but it needs careful keyboard and screen-reader testing.

## 6. Current API note: List and Listy

The current Ant Design documentation marks `List` deprecated and identifies `Listy` as its successor in Ant Design versions where Listy is available. Before adding List to a new application, check the installed version's component documentation. If migrating, the documented mapping is generally:

- `dataSource` becomes `items`.
- `renderItem` becomes `itemRender`.
- `rowKey` remains important and should be explicit.
- Header, footer, loading, and pagination may be composed around Listy.
- A card grid is often better built with `Row`, `Col`, and `Card` than with a list grid option.

Do not copy an example from a different major version without checking the local package and API. If a project uses a version that does not yet have Listy, use the component supported by that version and plan migration during a version upgrade.

## 7. Semantics and responsive behavior

Use semantic HTML for the content inside each row. A title that navigates should be an anchor or router link. An action should be a button. If rows are static, do not give them a pointer cursor or pretend they are clickable. Keep focus order aligned with visual order and provide visible focus styles.

For a dense activity list, a clear hierarchy often works well:

1. Main event or record title.
2. Person or source and time.
3. Status or category.
4. Optional secondary action.

At small widths, allow secondary information to wrap below the title rather than causing horizontal scrolling.

## Common questions

### Is Ant Design List still recommended for new projects?

The current documentation marks it deprecated and names Listy as a successor in versions that include Listy. Check your installed Ant Design version and use the component supported by that version.

### When should I use a Table instead?

Use a table when people need to compare records by shared columns, sort fields, or perform row-oriented data operations. Use a list when records are easier to scan as vertically stacked content.

### Can I use the array index as a row key?

Avoid it when records can be inserted, removed, or reordered. Use a stable record identifier so React can preserve the correct row and control state.

### Should pagination be client-side or server-side?

Client-side is suitable for a small dataset already loaded. Server-side is better for large or changing datasets because it limits transferred and rendered records.

### What should an empty list display?

State that there are no results and, where useful, explain how to get results, such as clearing a filter or creating the first record.

## Practice questions with answers

1. **A people collection needs only a name, role, and avatar. Is a table necessary?**  
   Usually not. A list provides a scannable vertical structure for records with modest metadata.

2. **A user filters a list while on page 4, and only one page of results remains. What should happen?**  
   Reset the page to 1 or move it to the last valid page, then render matching records and a consistent total.

3. **A list is empty because a search returned no matches. What is a useful message?**  
   Explain that no records match and suggest changing or clearing the search. If there is a create action, offer it when relevant.

4. **The current docs label List deprecated, but a project uses an older version. Should it immediately import Listy?**  
   No. Confirm the installed version supports Listy. Use the available API until an intentional package upgrade is made.

5. **What should be used as the list item key?**  
   A stable unique record ID, not the row's current array position.

## Key takeaways

- Choose a list for vertically scannable records and a table for structured comparison.
- Stable keys and explicit empty/loading states are essential.
- Keep primary content and secondary actions easy to distinguish.
- The current documentation deprecates List and points to Listy for versions that provide it.
- Confirm the component API against the package version installed in the project.

## References

- [Ant Design List and Listy migration guidance](https://ant.design/components/list/)
- [Ant Design Table](https://ant.design/components/table/)
- [Ant Design Empty](https://ant.design/components/empty/)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./038-summarize-data-with-statistic.md">Previous: Summarize Data with Statistic</a></td>
      <td align="right"><a href="./040-build-tables-with-table.md">Next: Build Tables with Table</a></td>
    </tr>
  </tbody>
</table>

<hr>
