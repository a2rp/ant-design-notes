# 042 - Select and Edit Table Rows

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./041-sort-filter-and-paginate-table-data.md">Previous: Sort, Filter, and Paginate Table Data</a></td>
      <td align="right"><a href="./043-make-data-tables-responsive.md">Next: Make Data Tables Responsive</a></td>
    </tr>
  </tbody>
</table>

<hr>



Tables often need row selection for bulk actions and an editing path for changing a record. Keep selected identity in controlled state and make edits explicit. This avoids acting on the wrong rows when data is sorted, filtered, or paginated.

## Learning goals

- Control selected rows with `rowSelection.selectedRowKeys`.
- Disable selection for records that cannot be changed.
- Build clear bulk actions and clear selection after completion.
- Understand selection across pagination and filtered data.
- Add an edit action that loads the correct record into a form.
- Handle saving and cancellation without losing unrelated row data.

## 1. Control row selection

```jsx
const [selectedKeys, setSelectedKeys] = useState([]);

const rowSelection = {
  selectedRowKeys: selectedKeys,
  onChange: (nextKeys) => setSelectedKeys(nextKeys),
  getCheckboxProps: (record) => ({
    disabled: record.status === 'locked',
    'aria-label': `Select ${record.name}`,
  }),
};

<Table
  rowKey="id"
  rowSelection={rowSelection}
  columns={columns}
  dataSource={customers}
/>
```

Because the selected keys are controlled, state determines which rows remain checked. `rowKey` must be stable and unique. `getCheckboxProps` can disable records that are not eligible for the action.

## 2. Add bulk actions

Show the action only when it is relevant, and state the number of selected records.

```jsx
{selectedKeys.length > 0 && (
  <Space role="region" aria-label="Selected customer actions">
    <Typography.Text>{selectedKeys.length} selected</Typography.Text>
    <Button
      danger
      onClick={() => setConfirmBulkArchiveOpen(true)}
    >
      Archive selected
    </Button>
    <Button onClick={() => setSelectedKeys([])}>Clear selection</Button>
  </Space>
)}
```

For a destructive bulk action, explain the effect and confirm if it is hard to reverse. After a successful action, clear or reconcile selection. If the request fails, keep the selection so the user can retry and report which records failed when a partial operation is possible.

## 3. Selection across pagination

By default, the selected keys are tied to records currently represented in the table. `preserveSelectedRowKeys` can keep selected keys when records disappear from the current `dataSource`, which is useful for server-side pagination. The application must still decide whether bulk operations apply to selections from other pages.

```jsx
const rowSelection = {
  selectedRowKeys,
  preserveSelectedRowKeys: true,
  onChange: setSelectedRowKeys,
};
```

Store IDs rather than relying only on `selectedRows`, because `selectedRows` may contain only currently available records. Before submitting, resolve selected IDs on the server and handle records that were deleted or became ineligible. When filtering changes, decide whether to keep hidden selections or clear them, then communicate that behavior.

## 4. Open an edit form for a record

The simplest safe editing flow is an explicit Edit button that opens a modal or drawer populated with the row data. The saved result should update by record ID, not by the row's previous position.

```jsx
const [editingCustomer, setEditingCustomer] = useState(null);
const [form] = Form.useForm();

const startEdit = (customer) => {
  setEditingCustomer(customer);
  form.setFieldsValue({
    name: customer.name,
    email: customer.email,
    plan: customer.plan,
  });
};

const saveEdit = async () => {
  const values = await form.validateFields();
  await updateCustomer(editingCustomer.id, values);
  setEditingCustomer(null);
  form.resetFields();
};
```

When opening a different row, overwrite all fields that belong to the form so values from the previous record do not remain. Reset when closing only if the next opening will populate the intended record. Disable duplicate saves while the request is pending.

## 5. Inline editing

Inline editing can be efficient for one or two simple fields, but it is more complex to manage. Track the editing record ID, keep the row's form values, validate before save, and show a cancel action that restores the original data.

```jsx
const [editingId, setEditingId] = useState(null);
const [form] = Form.useForm();

const beginEdit = (record) => {
  form.setFieldsValue({ name: record.name });
  setEditingId(record.id);
};

const saveRow = async (id) => {
  const values = await form.validateFields();
  await updateCustomer(id, values);
  setEditingId(null);
};
```

If using one form instance for many editable rows, ensure only the intended row is connected to the active fields. For multiple simultaneous edited rows, a map of form state by record or a clearer modal editor may be simpler.

## 6. Do not confuse optimistic updates with confirmed saves

An optimistic update changes the visible table before the server responds. This can make an interface feel fast, but it needs rollback on failure and clear handling for conflicts. A simpler flow waits for save success, then updates the local record or refetches the page.

When updating local data, match by ID:

```jsx
setCustomers((current) => current.map((customer) =>
  customer.id === saved.id ? { ...customer, ...saved } : customer,
));
```

Do not replace rows by their current array index because sorting or filtering can change positions.

## 7. Accessible selection and edit actions

- Give checkbox actions a label that identifies the row when necessary.
- Keep the selected count visible to keyboard and assistive technology users.
- Use a real button for edit and provide a record-specific accessible name for icon-only controls.
- Keep focus inside a modal while it is open and return focus to its trigger when closed.
- Confirm destructive bulk actions and explain whether all pages are included.
- Communicate save success and failure without clearing values on failure.

## Common questions

### Should selection be stored as records or keys?

Store stable row keys. Records may be stale after edits, filtering, or pagination. Resolve the latest records when performing the operation.

### Can selection remain when moving to another page?

Yes, if the product supports cross-page selection. Use `preserveSelectedRowKeys` where appropriate and make the selection count and bulk-action scope clear.

### How do I edit the correct row after sorting?

Track the record ID and update that record by ID. Do not use the row's visual index as its identity.

### When is a modal better than inline editing?

Use a modal or drawer for several fields, complex validation, or changes that need careful review. Inline editing fits simple, low-risk fields and should still expose Save and Cancel actions.

### What should happen to selection after a successful archive?

Remove archived IDs from the data and clear or reconcile selected keys. Confirm success and retain only any records that did not complete if the operation can partially fail.

## Practice questions with answers

1. **A table is sorted by name. How should an edit save find its record?**  
   Use the stable record ID and update by ID, not by the row index.

2. **A bulk operation spans server-paginated pages. What should the app store?**  
   Store selected row keys and make the cross-page behavior explicit. Resolve those IDs on the server before applying the operation.

3. **An archived row remains checked after a successful request. What needs updating?**  
   Remove the archived record from the data and clear or reconcile its key in selected state.

4. **A form modal opens for a second row and shows the first row's email. What likely went wrong?**  
   The form was not fully repopulated or reset. Set every relevant field from the selected record before showing the editor.

5. **Why should an icon-only edit button have an accessible name?**  
   The icon alone may not communicate the action or which row it affects. A label such as “Edit Mina Patel” provides context.

## Key takeaways

- Keep selection controlled by stable keys.
- Define selection scope across filters and pages.
- Edit and update rows by record ID, never by visible index.
- Populate every form field when switching edited records.
- Treat optimistic changes as a deliberate state strategy with rollback.

## References

- [Ant Design Table row selection](https://ant.design/components/table/)
- [Ant Design Form](https://ant.design/components/form/)
- [Ant Design Modal](https://ant.design/components/modal/)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./041-sort-filter-and-paginate-table-data.md">Previous: Sort, Filter, and Paginate Table Data</a></td>
      <td align="right"><a href="./043-make-data-tables-responsive.md">Next: Make Data Tables Responsive</a></td>
    </tr>
  </tbody>
</table>

<hr>
