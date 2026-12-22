# 045 - Explain Records with Descriptions and Timeline

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./044-display-hierarchical-data-with-tree.md">Previous: Display Hierarchical Data with Tree</a></td>
      <td align="right"><a href="./046-show-images-and-carousel-content.md">Next: Show Images and Carousel Content</a></td>
    </tr>
  </tbody>
</table>

<hr>



`Descriptions` presents a set of read-only label and value pairs, commonly on a record detail page. `Timeline` shows events in chronological or reverse chronological order. Together they can explain both the current state of a record and how it reached that state.

## Learning goals

- Present read-only information with Descriptions.
- Choose a responsive column count and layout.
- Render Descriptions with the current `items` API.
- Present ordered events with Timeline.
- Mark the newest or ongoing event and format dates consistently.
- Avoid using either component for the wrong kind of data.

## 1. Describe a record

```jsx
import { Descriptions } from 'antd';

const detailItems = [
  { key: 'order', label: 'Order number', children: 'ORD-2048' },
  { key: 'customer', label: 'Customer', children: 'Mina Patel' },
  { key: 'status', label: 'Status', children: <Tag color="processing">Processing</Tag> },
  { key: 'created', label: 'Created', children: '22 Dec 2026, 10:30 IST' },
  { key: 'address', label: 'Delivery address', children: '12 Lake Road, Bengaluru' },
];

<Descriptions
  title="Order details"
  bordered
  column={{ xs: 1, sm: 2, lg: 3 }}
  items={detailItems}
/>
```

Each item has a stable `key`, a `label`, and `children` content. The responsive `column` object controls how many items fit in a row at each breakpoint. A long address can span more columns with an item's `span` setting where supported by the installed version.

The current docs recommend the `items` API for modern versions. The older nested `<Descriptions.Item>` form is deprecated starting with the documented version 5.8.0. Check the API for the version installed in your project.

## 2. Choose layout and density

Use horizontal layout when each label and value should share a row. Use vertical layout when values need more width or when a compact mobile layout reads more naturally. `bordered` can help distinguish dense data, but borders are not required for every detail page.

```jsx
<Descriptions
  title="Workspace profile"
  layout="vertical"
  size="small"
  column={{ xs: 1, md: 2 }}
  items={profileItems}
/>
```

Do not use Descriptions as an editable form. For editable data, use Form controls. Keep empty values meaningful: show “Not provided” or an em dash? The requested writing style forbids the long dash, so use “Not provided” or “None” instead of a punctuation placeholder.

## 3. Build a timeline of events

The current Timeline API uses an `items` array. Each item can include `title`, `content`, `color`, `icon`, and `loading` according to the installed version.

```jsx
import { Timeline, Typography } from 'antd';

const events = [
  {
    key: 'created',
    title: '22 Dec, 10:30',
    content: <Typography.Text>Order created by Mina Patel.</Typography.Text>,
    color: 'blue',
  },
  {
    key: 'paid',
    title: '22 Dec, 10:34',
    content: <Typography.Text>Payment confirmed.</Typography.Text>,
    color: 'green',
  },
  {
    key: 'packing',
    title: 'In progress',
    content: 'The warehouse is preparing the parcel.',
    loading: true,
  },
];

<Timeline items={events} />
```

Make event order explicit. If the source returns newest first, either render that order intentionally or sort by a parsed timestamp before passing events. Do not sort formatted date strings lexically because locale-specific text may not sort chronologically.

## 4. Format dates consistently

Store timestamps in a stable machine-readable format, such as an ISO string, and format them for the user's locale and time zone at display time.

```jsx
const dateFormatter = new Intl.DateTimeFormat('en-IN', {
  dateStyle: 'medium',
  timeStyle: 'short',
  timeZone: 'Asia/Kolkata',
});

const label = dateFormatter.format(new Date(event.createdAt));
```

If the time zone matters, identify it. Relative time such as “5 minutes ago” can be helpful but should not be the only date information when users need an audit trail.

## 5. Add an ongoing state

For an unfinished process, use the Timeline item's loading state in versions that support it. Keep the text clear about what is happening. If a process fails, show a failure event and the next available action rather than leaving a perpetual loading marker.

For an event detail with a link or action, make the control part of the item content and give it a useful label. Avoid making the entire timeline item interactive without clear keyboard behavior.

## 6. Choose between Descriptions and a table

Descriptions is best for a single record's label and value pairs. A table is best for comparing a collection of records under shared columns. If many records each need a detail panel, the table can link to a detail view that uses Descriptions.

## Accessibility and content checklist

- Use clear labels that make sense when read out of context.
- Keep values next to their labels and avoid encoding status through color alone.
- Include an exact date for important historical events.
- Keep event order stable and explain which end is newest.
- Use responsive columns and test long values on narrow screens.
- Show current, pending, failed, and completed states with text.

## Common questions

### Can Descriptions contain links or Tags?

Yes. `children` can be React content, including a link, Tag, or formatted text. Keep the content semantically appropriate and accessible.

### What is the current Descriptions API?

The current documentation recommends the `items` array API. It notes that the nested `Descriptions.Item` syntax is deprecated in Ant Design 5.8.0 and later. Confirm the installed version before migrating.

### Should a timeline be newest first or oldest first?

Either can work if it matches the task and is clear. Many audit histories show oldest first to explain progression, while activity feeds often show newest first. Label or order the sequence consistently.

### Is “five minutes ago” enough for a compliance history?

Usually not. Add an exact timestamp and the relevant time zone for audit use. Relative time can be supplementary.

### Is Descriptions appropriate for editing a profile?

Use it for read-only review. Use Form fields for editing and validation.

## Practice questions with answers

1. **A detail page must show five fields in one column on a phone and three columns on a wide screen. What prop supports that?**  
   Configure `column` with responsive breakpoint values, for example `{ xs: 1, sm: 2, lg: 3 }`.

2. **The event API returns timestamps as ISO strings. How should the UI order them?**  
   Sort using parsed timestamps, then format them with `Intl.DateTimeFormat` for display.

3. **A process is still running. How can a timeline indicate that?**  
   Use a loading item if supported by the installed Timeline version and pair it with text describing the current step.

4. **A user must edit the values shown in Descriptions. What should the interface use?**  
   Switch to an editable Form or provide an explicit Edit action that opens one.

5. **Why is color alone insufficient for a payment status?**  
   Users may not perceive the color or may not know its meaning. Show a text label such as “Payment confirmed” alongside the color.

## Key takeaways

- Descriptions explains one record through label and value pairs.
- Timeline explains events through time and sequence.
- Prefer current APIs and check their version history before using older syntax.
- Sort by timestamps, then format them for display.
- Use text for important states and exact dates where history matters.

## References

- [Ant Design Descriptions](https://ant.design/components/descriptions/)
- [Ant Design Timeline](https://ant.design/components/timeline/)
- [MDN: Intl.DateTimeFormat](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./044-display-hierarchical-data-with-tree.md">Previous: Display Hierarchical Data with Tree</a></td>
      <td align="right"><a href="./046-show-images-and-carousel-content.md">Next: Show Images and Carousel Content</a></td>
    </tr>
  </tbody>
</table>

<hr>
