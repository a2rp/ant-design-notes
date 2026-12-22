# 041 - Sort, Filter, and Paginate Table Data

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./040-build-tables-with-table.md">Previous: Build Tables with Table</a></td>
      <td align="right"><a href="./042-select-and-edit-table-rows.md">Next: Select and Edit Table Rows</a></td>
    </tr>
  </tbody>
</table>

<hr>



Tables become useful when people can narrow and order records. Ant Design Table supports local sorting and filtering through column definitions and reports changes through `onChange`. For remote data, keep query state in React and ask the service for the requested page and filters.

## Learning goals

- Add local sorting with a comparator.
- Configure a column filter and render the selected result.
- Control pagination and reset it after filter changes.
- Interpret the Table `onChange` callback.
- Separate local data operations from server-side query operations.
- Handle filtered empty results clearly.

## 1. Sort local data

Add a comparator to the relevant column. Comparators should compare values of the same kind and handle missing values deliberately.

```jsx
const columns = [
  {
    title: 'Customer',
    dataIndex: 'name',
    key: 'name',
    sorter: (a, b) => a.name.localeCompare(b.name),
  },
  {
    title: 'Amount',
    dataIndex: 'amount',
    key: 'amount',
    sorter: (a, b) => a.amount - b.amount,
    render: (amount) => currency.format(amount),
  },
];
```

Use a comparator for local sorting. For server-side sorting, use `sorter: true` and handle the sort information in `onChange`; do not sort only the currently loaded page and present it as a global sort.

## 2. Add a column filter

`filters` defines the options and `onFilter` applies a local filter to a record. `filteredValue` controls the selected values.

```jsx
const [statusFilter, setStatusFilter] = useState(null);

const columns = [
  {
    title: 'Status',
    dataIndex: 'status',
    key: 'status',
    filters: [
      { text: 'Paid', value: 'paid' },
      { text: 'Pending', value: 'pending' },
      { text: 'Failed', value: 'failed' },
    ],
    filteredValue: statusFilter,
    onFilter: (value, record) => record.status === value,
    render: (status) => <StatusTag status={status} />,
  },
];
```

When filters are controlled, update them in `Table.onChange` rather than maintaining a separate filter state that can get out of sync. For simple built-in local filters, `onFilter` receives a selected filter value and a record.

## 3. Control Table changes

The `onChange` callback receives pagination, filters, sorter, and an extra object describing the action. Use it to synchronize controls and fetch data.

```jsx
const handleTableChange = (nextPagination, filters, sorter, extra) => {
  setPage(nextPagination.current ?? 1);
  setPageSize(nextPagination.pageSize ?? 10);
  setStatusFilter(filters.status ?? null);

  if (extra.action === 'filter') {
    setPage(1);
  }
};

<Table
  rowKey="id"
  columns={columns}
  dataSource={rows}
  onChange={handleTableChange}
  pagination={{ current: page, pageSize, total: rows.length }}
/>
```

If you control pagination and filters, keep the state as the single source of truth. Resetting page when filters change prevents a stale high page number from showing an empty page even though matching rows exist.

## 4. Use client-side filtering and pagination for modest data

If all records are loaded and the dataset is modest, Table can sort, filter, and paginate locally. Keep the total based on the filtered dataset if the application builds its own page controls. The built-in Table pagination handles local data when `dataSource` contains all records.

Do not combine manual slicing with Table's internal pagination accidentally. Either pass all filtered rows to Table with pagination enabled, or pass only the current page and tell Table the remote total while controlling page changes.

## 5. Use server-side queries for larger data

For remote data, represent the view as a query object:

```jsx
const [query, setQuery] = useState({
  page: 1,
  pageSize: 20,
  status: undefined,
  sortField: 'createdAt',
  sortOrder: 'descend',
});
```

On `onChange`, update query state and fetch the requested page. The service response should include the page rows and total matching count. Do not apply `onFilter` locally to one server page and suggest that the entire dataset has been filtered.

Convert Ant Design's `sortOrder` into the API's expected direction. Whitelist sortable fields before sending them to a service. Search text should be trimmed and debounced if it triggers frequent requests.

## 6. Explain no results

An empty table can mean there are no records at all, a filter matched nothing, or a request failed. Use distinct messages. Offer a clear filter reset action for a filtered empty state.

```jsx
<Table
  locale={{
    emptyText: activeFilters
      ? <Empty description="No records match these filters." />
      : <Empty description="No records yet." />,
  }}
/>
```

For a request error, do not use the same empty text. Render an error message and retry action outside the data-empty state.

## 7. URL and state considerations

For shareable or bookmarkable tables, sync search, filters, sorting, and page with URL query parameters. When query state changes, update the URL and fetch or compute the matching data. Make browser back and forward restore the visible query where appropriate.

Avoid putting huge filter objects into the URL. Serialize a small, stable set of values and validate them when reading the URL.

## Common questions

### Should I use `onFilter` for server-loaded data?

Use it only if the entire relevant dataset is loaded locally. For server pagination, send the filter to the service and provide the resulting page and total.

### Why did filtering show an empty current page?

The filter reduced the number of pages while the current page stayed at its old number. Reset to page 1 or clamp the page to the last valid page.

### What is the difference between `sorter: true` and a comparator?

`sorter: true` indicates sorting is handled externally, often by a server. A comparator performs local ordering over the records given to the table.

### Should I paginate a small client-side array?

Pagination is useful if the list would otherwise be difficult to scan. For very short lists, pagination adds unnecessary interaction.

### Can an empty result and an API failure share one message?

No. Empty means a successful query had zero results. A failure means the request did not complete successfully. Offer retry for failures.

## Practice questions with answers

1. **A table has 1,000 records already in memory and a numeric amount column. How can it sort locally?**  
   Set `sorter: (a, b) => a.amount - b.amount` on that column.

2. **A backend returns 20 rows per page. Where should a status filter run?**  
   On the backend, across the full dataset. Send the selected status and page in query state and use the service's filtered total.

3. **A user changes filters while viewing page 5. What should happen?**  
   Reset to page 1 or choose a valid last page, then show the filtered results.

4. **A filter returns no matches. What message and action are useful?**  
   State that no records match the current filters and provide a clear action to reset or change them.

5. **Why should API sort fields be whitelisted?**  
   It prevents unsupported or unsafe field names from being sent and keeps UI sort options aligned with server capabilities.

## Key takeaways

- Local comparators and filters apply only to data available in the browser.
- Server-side tables should send sort, filter, and page state to the service.
- Keep controlled filters and pagination synchronized and reset page after filter changes.
- Explain empty results separately from request errors.
- URL query state can make useful table views shareable.

## References

- [Ant Design Table](https://ant.design/components/table/)
- [Ant Design Pagination](https://ant.design/components/pagination/)
- [React: Choosing the state structure](https://react.dev/learn/choosing-the-state-structure)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./040-build-tables-with-table.md">Previous: Build Tables with Table</a></td>
      <td align="right"><a href="./042-select-and-edit-table-rows.md">Next: Select and Edit Table Rows</a></td>
    </tr>
  </tbody>
</table>

<hr>
