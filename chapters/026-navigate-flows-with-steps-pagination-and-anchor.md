# Chapter 026: Navigate Flows with Steps, Pagination, and Anchor

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./025-switch-views-with-tabs-and-segmented-controls.md">Previous: Switch Views with Tabs and Segmented Controls</a></td>
      <td align="right"><a href="./027-collect-text-with-input-textarea-and-inputnumber.md">Next: Collect Text with Input, TextArea, and InputNumber</a></td>
    </tr>
  </tbody>
</table>

<hr>



Steps, Pagination, and Anchor all help people move through information, but they solve different navigation problems. Steps show progress through a sequence. Pagination divides a large collection into pages. Anchor moves through sections on one long page. Choose the component based on the structure users are navigating.

## Learning goals

- Use Steps to show progress in a sequence.
- Control the current step and move through a workflow.
- Use Pagination to divide a collection into pages.
- Connect page changes to the displayed data.
- Use Anchor to navigate sections within a long page.
- Distinguish navigation from merely displaying progress.

## 1. Show workflow progress with Steps

Steps uses a zero-based `current` index. The first step is `0`, the second is `1`, and so on.

```jsx
import { Steps } from 'antd';

const items = [
  { title: 'Account' },
  { title: 'Profile' },
  { title: 'Review' },
];

function ProgressHeader({ current }) {
  return <Steps current={current} items={items} />;
}
```

The items describe the sequence. `current` describes the active point in that sequence. For a flow where users should only move forward through validated screens, leave the steps non-clickable and provide explicit Back and Continue buttons.

## 2. Connect Steps to a simple flow

Keep the current index in React state and render the matching step content:

```jsx
import { useState } from 'react';
import { Button, Space, Steps } from 'antd';

const stepItems = [
  { title: 'Account' },
  { title: 'Profile' },
  { title: 'Review' },
];

function SetupFlow() {
  const [current, setCurrent] = useState(0);

  const panels = [<AccountPanel />, <ProfilePanel />, <ReviewPanel />];
  const isLastStep = current === panels.length - 1;

  return (
    <>
      <Steps current={current} items={stepItems} />
      <div>{panels[current]}</div>
      <Space>
        <Button disabled={current === 0} onClick={() => setCurrent(current - 1)}>
          Back
        </Button>
        <Button
          disabled={isLastStep}
          onClick={() => setCurrent((step) => Math.min(step + 1, panels.length - 1))}
          type="primary"
        >
          Continue
        </Button>
      </Space>
    </>
  );
}
```

This is only the navigation shell. A real flow must validate the current panel before moving forward, preserve entered values when changing steps, and provide a clear completion state. Do not let a visual progress indicator imply that an unfinished task is complete.

## 3. Make Steps clickable only when appropriate

If users are allowed to jump between steps, provide `onChange` and update the current state. Do not make future steps clickable if they require data from incomplete earlier steps.

```jsx
<Steps
  current={current}
  items={stepItems}
  onChange={(nextStep) => {
    if (nextStep <= highestCompletedStep) {
      setCurrent(nextStep);
    }
  }}
/>
```

This example limits navigation to steps already completed. In a real workflow, define exactly which steps can be revisited and how validation affects those transitions.

## 4. Divide a collection with Pagination

Pagination is useful when a collection is large enough that displaying or loading every item at once is slow or overwhelming. For client-side data, derive the visible slice from the current page and page size:

```jsx
import { useState } from 'react';
import { Pagination } from 'antd';

function PagedList({ records }) {
  const [page, setPage] = useState(1);
  const [pageSize, setPageSize] = useState(10);

  const start = (page - 1) * pageSize;
  const visibleRecords = records.slice(start, start + pageSize);

  function handlePageChange(nextPage, nextPageSize) {
    setPage(nextPage);
    setPageSize(nextPageSize);
  }

  return (
    <>
      <RecordList records={visibleRecords} />
      <Pagination
        current={page}
        onChange={handlePageChange}
        pageSize={pageSize}
        showSizeChanger
        total={records.length}
      />
    </>
  );
}
```

The visible slice must be calculated from the same page and page size that the Pagination control displays. If the data is served by an API, send the page and page size to the service and render its result rather than slicing only the current response.

## 5. Reset pagination when the data set changes

When search or filters change the collection, the current page may no longer exist. Reset to page one when the user changes a filter:

```jsx
function handleStatusChange(nextStatus) {
  setStatus(nextStatus);
  setPage(1);
}
```

Also consider the case where an external update removes the last record from the current page. Clamp the page to the new maximum or reset to the first page so the user does not see an empty result caused only by a stale page number.

For server pagination, the service usually provides a total count. Pass that total to `Pagination`, and keep the current page and page size synchronized with the request.

## 6. Show a total or range

`showTotal` can explain the size of the collection and the visible item range:

```jsx
<Pagination
  current={page}
  pageSize={pageSize}
  showTotal={(total, range) => `${range[0]}-${range[1]} of ${total} records`}
  total={records.length}
/>
```

This is especially useful in tables and admin screens. If the collection is empty, verify how the component and surrounding empty state communicate that result.

## 7. Use Anchor for sections within one page

`Anchor` links to section IDs within a long page. Each `href` should match a real element ID:

```jsx
import { Anchor } from 'antd';

const items = [
  { key: 'overview', href: '#overview', title: 'Overview' },
  { key: 'permissions', href: '#permissions', title: 'Permissions' },
  { key: 'billing', href: '#billing', title: 'Billing' },
];

function SettingsGuide() {
  return (
    <div style={{ display: 'grid', gap: 32, gridTemplateColumns: '220px 1fr' }}>
      <Anchor items={items} />
      <main>
        <section id="overview"><h2>Overview</h2></section>
        <section id="permissions"><h2>Permissions</h2></section>
        <section id="billing"><h2>Billing</h2></section>
      </main>
    </div>
  );
}
```

Give the sections headings and stable IDs. If there is a fixed header, configure the target offset so the heading does not scroll underneath it. On a narrow viewport, a vertical Anchor column may take too much space; switch to a compact layout or remove it when the document is short.

## 8. Distinguish the three components

| User need | Component | Example |
| --- | --- | --- |
| Know where they are in a required sequence | Steps | Setup wizard |
| Browse a large collection in manageable chunks | Pagination | Transaction list |
| Jump to a section in the current document | Anchor | Long settings guide |

Do not use Pagination to represent wizard progress or Steps to move through a flat data list. The user's mental model should match the component's behavior.

## Common questions

### Is the first Step index zero or one?

It is zero. If the first step is active, set `current={0}`.

### Does Pagination automatically remove or fetch records?

No. It reports a page and page size. Your application must fetch or slice the records and render the corresponding data.

### Why does a page show no rows after filtering?

The current page may be beyond the new filtered collection. Reset pagination to page one when filters change, and handle totals that shrink after updates.

### Should Anchor be used for normal page navigation?

No. Anchor is for sections within the current document. Use a router or navigation component for separate pages.

## Practice questions with answers

1. **A user completes Account, Profile, and Review in order. What component communicates this sequence?**
   **Answer:** Steps can show the current position. The application should still validate each step and control which navigation is allowed.
2. **A list has 2,000 records. What does Pagination do and what must the app do?**
   **Answer:** Pagination presents page controls. The application must fetch or slice the correct records and display them for the selected page.
3. **A guide page has six sections and users need to jump among them. What component fits?**
   **Answer:** Anchor can link to each section's stable ID within the same page.

## Key takeaways

- Steps represent progress through an ordered workflow.
- Pagination controls access to chunks of a collection, but the application supplies the records.
- Anchor navigates to sections within a single page.
- Keep current indices, totals, page sizes, and target IDs synchronized with real content.

## References

- [Ant Design: Steps](https://ant.design/components/steps/) - current step, items, and step navigation.
- [Ant Design: Pagination](https://ant.design/components/pagination/) - page state, page size, totals, and callbacks.
- [Ant Design: Anchor](https://ant.design/components/anchor/) - in-page section navigation and offsets.

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./025-switch-views-with-tabs-and-segmented-controls.md">Previous: Switch Views with Tabs and Segmented Controls</a></td>
      <td align="right"><a href="./027-collect-text-with-input-textarea-and-inputnumber.md">Next: Collect Text with Input, TextArea, and InputNumber</a></td>
    </tr>
  </tbody>
</table>

<hr>
