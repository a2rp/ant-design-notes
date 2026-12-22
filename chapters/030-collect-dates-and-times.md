# Chapter 030: Collect Dates and Times

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./029-choose-values-with-select-autocomplete-and-mentions.md">Previous: Choose Values with Select, AutoComplete, and Mentions</a></td>
      <td align="right"><a href="./031-choose-hierarchical-and-multiple-values.md">Next: Choose Hierarchical and Multiple Values</a></td>
    </tr>
  </tbody>
</table>

<hr>



Date and time controls help users select calendar dates, time-of-day values, or ranges. Ant Design provides `DatePicker` and `TimePicker`, including range variants. These controls return date-library values as well as formatted strings, so the application should decide how to validate and store the information.

## Learning goals

- Use DatePicker for a date and RangePicker for a date range.
- Use TimePicker for a time of day.
- Control picker values with React state.
- Set display formats and disable invalid dates or times.
- Explain the difference between a local date, a time of day, and a timestamp.
- Handle locale and timezone requirements deliberately.

## 1. Select a date

The basic `DatePicker` lets a user choose a calendar date:

```jsx
import { DatePicker } from 'antd';

function StartDateField() {
  return (
    <DatePicker
      aria-label="Project start date"
      format="MMM D, YYYY"
      placeholder="Select a start date"
    />
  );
}
```

The `format` prop controls the displayed and parsed format. The picker uses Day.js by default. If application code directly imports Day.js, declare it as a direct dependency rather than relying on it only as a transitive package.

## 2. Keep a date value in React state

The controlled value is a Day.js object or `null`:

```jsx
import { useState } from 'react';
import { DatePicker } from 'antd';

function DueDateField() {
  const [dueDate, setDueDate] = useState(null);

  return (
    <DatePicker
      aria-label="Due date"
      value={dueDate}
      onChange={setDueDate}
    />
  );
}
```

When the user clears the field, `onChange` can pass `null`. Account for this in TypeScript types and before formatting or submitting the value.

## 3. Restrict the selectable date range

Use `disabledDate` to prevent choices outside the allowed range:

```jsx
import dayjs from 'dayjs';
import { DatePicker } from 'antd';

function FutureDateField() {
  return (
    <DatePicker
      aria-label="Scheduled date"
      disabledDate={(current) => current && current.isBefore(dayjs(), 'day')}
    />
  );
}
```

This example disables dates before today. Business rules should also be checked when the form is submitted. A user may keep an old page open while the rule changes, or a request may bypass the browser control.

## 4. Select a date range

`DatePicker.RangePicker` collects a start and end date:

```jsx
import { DatePicker } from 'antd';

function ReportingPeriod() {
  return (
    <DatePicker.RangePicker
      aria-label="Reporting date range"
      format="YYYY-MM-DD"
      onChange={(dates, dateStrings) => {
        console.log(dates, dateStrings);
      }}
    />
  );
}
```

In a real application, label the range with visible text. Validate that both endpoints are present when the range is required and that the start is not after the end. Range values can contain an open endpoint while the user is still selecting.

## 5. Select a time

TimePicker collects time-of-day information:

```jsx
import { TimePicker } from 'antd';

function MeetingTime() {
  return (
    <TimePicker
      aria-label="Meeting time"
      format="HH:mm"
      minuteStep={15}
      placeholder="Choose a time"
    />
  );
}
```

Use a format that matches the expected audience. `HH:mm` is a 24-hour format; a 12-hour format uses a format such as `h:mm A` together with `use12Hours`.

## 6. Disable invalid times

`disabledTime` can restrict hours, minutes, or seconds. For example, prevent selecting hours outside a business window:

```jsx
<TimePicker
  aria-label="Support appointment time"
  disabledTime={() => ({
    disabledHours: () => [0, 1, 2, 3, 4, 5, 6, 7, 18, 19, 20, 21, 22, 23],
  })}
  format="HH:mm"
/>
```

Disabled choices communicate the available range. Validate the chosen time again when saving because the schedule can change between selection and submission.

## 7. Understand date, time, and timestamp values

These values are different:

- **Calendar date:** A date such as 2026-12-22. It may not represent a specific instant or timezone.
- **Time of day:** A value such as 09:30. It needs a date and timezone to identify a moment on the global timeline.
- **Timestamp:** A specific instant, usually represented with an offset or in UTC.

Store what the product means. A birthday is usually a calendar date, not a timestamp that should shift across timezones. A scheduled meeting needs a date, time, and timezone. A server event time is an instant and is commonly stored in UTC, then displayed in the user's locale.

Do not silently convert a calendar-only date into UTC midnight unless the data model requires that behavior. Timezone conversion can move the visible calendar date for users in other regions.

## 8. Set locale and formats intentionally

Date formatting and picker text should match the user's locale. `ConfigProvider` can set component locale, while application code should format stored values according to the intended locale and timezone. Locale affects labels and presentation; it does not replace timezone conversion or business validation.

Use one clear format consistently in a form. If the displayed format differs from the stored API format, convert explicitly at the application boundary and document that rule.

## Common questions

### What value does DatePicker return?

With the default date library, `onChange` provides a Day.js object or `null`, along with a formatted date string. Use the object for date operations and convert to the application's storage format deliberately.

### Should a birthday be stored as UTC midnight?

Usually not. A birthday is a calendar date. Treating it as an instant can display the previous or next date in another timezone. Store a date-only representation when that matches the business meaning.

### Does `disabledDate` provide complete validation?

No. It improves the selection experience. Validate the submitted value in the application and on the server where appropriate.

### Why can a TimePicker value not identify a global moment by itself?

A time like 09:30 has no date or timezone. It becomes a specific instant only when combined with a date and timezone rules.

## Practice questions with answers

1. **A report filters records between two calendar dates. Which control fits?**
   **Answer:** Use `DatePicker.RangePicker` and validate both endpoints.
2. **A meeting happens at 9:30 AM in a specific office timezone. Is a time string enough?**
   **Answer:** No. Store the date and time with the intended timezone or an equivalent timestamp strategy.
3. **A birthday appears one day earlier for some users. What kind of modeling issue should you check?**
   **Answer:** Check whether a date-only value was stored as a UTC timestamp and then converted across timezones.

## Key takeaways

- Use DatePicker and TimePicker for calendar and time values, not generic text fields.
- Handle `null`, range endpoints, and validation explicitly.
- Disabled values improve interaction but do not replace submission validation.
- Store calendar dates, time-of-day values, and timestamps according to their different meanings.
- Locale and timezone are related but separate concerns.

## References

- [Ant Design: DatePicker](https://ant.design/components/date-picker/) - date, range, format, and disabled-date APIs.
- [Ant Design: TimePicker](https://ant.design/components/time-picker/) - time formats, steps, and disabled times.
- [Day.js: Parsing and Formatting](https://day.js.org/docs/en/parse/parse) - the date-library values used by the default picker setup.
- [IANA Time Zone Database](https://www.iana.org/time-zones) - timezone rules for systems that work with local civil time.

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./029-choose-values-with-select-autocomplete-and-mentions.md">Previous: Choose Values with Select, AutoComplete, and Mentions</a></td>
      <td align="right"><a href="./031-choose-hierarchical-and-multiple-values.md">Next: Choose Hierarchical and Multiple Values</a></td>
    </tr>
  </tbody>
</table>

<hr>
