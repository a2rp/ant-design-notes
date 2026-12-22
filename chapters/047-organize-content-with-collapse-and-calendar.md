# 047 - Organize Content with Collapse and Calendar

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./046-show-images-and-carousel-content.md">Previous: Show Images and Carousel Content</a></td>
      <td align="right"><a href="./048-add-context-with-tooltip-popover-and-popconfirm.md">Next: Add Context with Tooltip, Popover, and Popconfirm</a></td>
    </tr>
  </tbody>
</table>

<hr>



`Collapse` hides and reveals related sections. `Calendar` presents date-based information across a month or year. They solve different problems: Collapse organizes optional content, while Calendar helps people browse or select dates in a time grid.

## Learning goals

- Configure Collapse panels with stable keys and clear labels.
- Choose independent panels or accordion behavior.
- Control active panels and lazy-render content when appropriate.
- Display date-specific data in Calendar cells.
- Handle selected date and visible month as separate state.
- Choose Calendar or DatePicker based on the interaction.

## 1. Build panels with the current Collapse items API

```jsx
import { Collapse, Typography } from 'antd';

const items = [
  {
    key: 'billing',
    label: 'Billing information',
    children: <BillingDetails />,
  },
  {
    key: 'security',
    label: 'Security settings',
    children: <SecurityDetails />,
  },
];

<Collapse items={items} />
```

The `items` API is the current recommended approach in versions where it is supported. The older `Collapse.Panel` syntax is deprecated in Ant Design 5.6.0 and later. Check your package version before copying examples.

Each panel key must be unique among its siblings. Make labels concise and ensure the revealed body is meaningfully related to the label.

## 2. Choose independent panels or accordion mode

By default, multiple panels can be open. Set `accordion` when panels are mutually exclusive and users benefit from seeing one section at a time.

```jsx
<Collapse accordion items={helpTopics} />
```

Avoid accordion mode when users need to compare details in two panels. Choose based on the content relationship, not just because the page looks shorter.

## 3. Control the active panels

Use `activeKey` and `onChange` for a controlled Collapse. Keys may be strings or numbers depending on API version. Normalize them in the same type throughout the component.

```jsx
const [activeKeys, setActiveKeys] = useState(['billing']);

<Collapse
  activeKey={activeKeys}
  onChange={(keys) => setActiveKeys(Array.isArray(keys) ? keys : [keys])}
  items={items}
/>
```

In accordion mode, the callback may use a single active key value. In multi-panel mode, it typically returns an array. Confirm the exact callback type for your version. If panel body content is expensive, prefer the default lazy rendering; use `forceRender` only when content must exist before a panel opens.

Do not put unrelated buttons in a panel header unless the trigger areas are separated clearly. A click on an action should not unexpectedly toggle the panel.

## 4. Display a Calendar with event data

Calendar uses Day.js values in current Ant Design versions. A `cellRender` callback can add a small event marker or summary to a date cell.

```jsx
import dayjs from 'dayjs';
import { Badge, Calendar, Typography } from 'antd';

const eventsByDate = {
  '2026-12-22': [{ id: 'evt-1', title: 'Design review' }],
  '2026-12-24': [{ id: 'evt-2', title: 'Release check' }],
};

function renderCell(current) {
  const key = current.format('YYYY-MM-DD');
  const events = eventsByDate[key] ?? [];

  return (
    <div>
      <Typography.Text>{current.date()}</Typography.Text>
      {events.map((event) => (
        <div key={event.id}>
          <Badge status="processing" text={event.title} />
        </div>
      ))}
    </div>
  );
}

<Calendar cellRender={renderCell} />
```

Keep cell content compact. A month cell has limited space. Show a count or short status and provide a selected-date detail panel for the full event list. Do not make a cell's information available only through a color dot.

## 5. Keep selected date and displayed month clear

Calendar's `onSelect` tells you which date the user selected. `onPanelChange` reports changes to the displayed date panel and mode. These are distinct: someone can navigate to another month without selecting an event date.

```jsx
const [selectedDate, setSelectedDate] = useState(dayjs());
const [visibleMonth, setVisibleMonth] = useState(dayjs());

<Calendar
  value={visibleMonth}
  onSelect={setSelectedDate}
  onPanelChange={(nextValue) => setVisibleMonth(nextValue)}
  cellRender={renderCell}
/>
```

When `value` is controlled, update it intentionally. If selection should not force a particular visible month, keep month navigation and selected date in separate state and derive the Calendar value according to the product behavior.

## 6. Disable dates and define business rules

Use `disabledDate` to prevent selecting dates that are not valid for the task, such as dates in the past. Keep validation in the submit flow too because data and rules can change.

```jsx
<Calendar
  disabledDate={(currentDate) => currentDate.isBefore(dayjs(), 'day')}
/>
```

Do not mutate the Day.js value provided by the callback. Use immutable operations and confirm date boundaries in the intended time zone.

## 7. Calendar or DatePicker?

Use Calendar when a month or year view is central and users browse date-specific information. Use DatePicker when someone needs to enter one date inside a form. Calendar occupies more space and should not be added when a compact picker does the job.

## Accessibility and content checklist

- Make panel labels descriptive and communicate whether multiple panels can be open.
- Ensure Collapse controls work by keyboard and focus remains visible.
- Keep Calendar cell content short and provide a detail view for the selected day.
- Include text for event status and counts, not color alone.
- Use clear date labels and time-zone rules for schedule data.
- Make month navigation and date selection distinguishable.

## Common questions

### Should every panel be open by default?

No. Open the section that is most useful or use all-closed when the content is optional. Do not hide critical instructions behind a collapsed panel.

### Does Collapse accordion mode allow more than one open panel?

No. Accordion mode allows only one active panel at a time. Use the default mode when users should compare multiple sections.

### Why is a Calendar cell event list abbreviated?

Calendar cells have limited space. Use a short count or summary, then show full events for the selected date in a nearby panel or drawer.

### Does clicking a date always mean selecting an event?

No. It may only change the selected date. Define whether it opens details, selects an input value, or updates a schedule view.

### When should I use DatePicker instead of Calendar?

Use DatePicker for a single date field in a form. Use Calendar when browsing dates and their associated information is a primary task.

## Practice questions with answers

1. **A user should compare Billing and Security sections side by side. Which Collapse mode is suitable?**  
   Use independent panels and do not enable `accordion`, so both can remain open.

2. **A month cell has six events. Should all six full descriptions be rendered inside the cell?**  
   Usually not. Show a concise count or short summary and display the full list when that date is selected.

3. **What is the difference between `onSelect` and `onPanelChange`?**  
   `onSelect` reports a selected date. `onPanelChange` reports changes to the displayed calendar panel and its mode.

4. **A form needs one due date. Should it show a full month Calendar by default?**  
   Usually use DatePicker because the task is entering one value. Use Calendar only when browsing schedule context is important.

5. **A date is disabled in the browser, so can the server trust it?**  
   No. The service must validate dates when accepting the submitted data.

## Key takeaways

- Collapse groups optional content; accordion mode enforces one open panel.
- Use stable panel keys and the current `items` API when supported.
- Calendar is for date browsing and date-based context, while DatePicker is for compact date entry.
- Keep event cells concise and show full selected-date details elsewhere.
- Keep date navigation, selection, and business validation explicit.

## References

- [Ant Design Collapse](https://ant.design/components/collapse/)
- [Ant Design Calendar](https://ant.design/components/calendar/)
- [Ant Design DatePicker](https://ant.design/components/date-picker/)
- [Day.js documentation](https://day.js.org/docs/en/parse/parse)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./046-show-images-and-carousel-content.md">Previous: Show Images and Carousel Content</a></td>
      <td align="right"><a href="./048-add-context-with-tooltip-popover-and-popconfirm.md">Next: Add Context with Tooltip, Popover, and Popconfirm</a></td>
    </tr>
  </tbody>
</table>

<hr>
