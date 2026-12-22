# 038 - Summarize Data with Statistic

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./037-present-content-with-card-avatar-badge-and-tag.md">Previous: Present Content with Card, Avatar, Badge, and Tag</a></td>
      <td align="right"><a href="./039-display-collections-with-list.md">Next: Display Collections with List</a></td>
    </tr>
  </tbody>
</table>

<hr>



`Statistic` presents a number with a title and optional prefix or suffix. It is useful for a dashboard KPI, account balance, percentage, or count. A large number without context is not a useful summary, so include a clear label, unit, time period, and comparison when those details matter.

## Learning goals

- Display numeric values with `Statistic`.
- Format precision, separators, prefixes, suffixes, and custom values.
- Compose statistics in cards and responsive grids.
- Show loading, change direction, and comparison context.
- Format locale-sensitive values deliberately.
- Avoid misleading scales and color-only meaning.

## 1. Display a value and its unit

```jsx
import { Statistic } from 'antd';

<Statistic title="Active members" value={12840} />
<Statistic title="Monthly revenue" value={24580.5} precision={2} prefix="$" />
<Statistic title="Conversion rate" value={4.82} precision={2} suffix="%" />
```

`title` explains what the number measures. `precision` controls decimal places. `prefix` and `suffix` add a currency symbol or unit. Do not use `$` without identifying the currency if the application serves multiple regions.

## 2. Format with locale-aware rules

For standard number grouping and decimal formatting, set `groupSeparator` and `decimalSeparator` where suitable or format a value with `Intl.NumberFormat` when the product needs locale-specific behavior. Keep numeric data numeric until display time.

```jsx
const currencyFormatter = new Intl.NumberFormat('en-IN', {
  style: 'currency',
  currency: 'INR',
  maximumFractionDigits: 0,
});

<Statistic
  title="Collected this month"
  value={725000}
  formatter={(value) => currencyFormatter.format(Number(value))}
/>
```

Ant Design's built-in formatting is convenient for simple values. A custom `formatter` gives control over display but is also your responsibility: keep it stable, correctly handle the input, and do not convert a localized display string back into a number for calculations.

## 3. Compose KPI cards

```jsx
import { Card, Col, Row, Statistic } from 'antd';
import { ArrowUpOutlined } from '@ant-design/icons';

const metrics = [
  { key: 'visitors', title: 'Visitors', value: 18420, suffix: '' },
  { key: 'orders', title: 'Orders', value: 628, suffix: '' },
  { key: 'conversion', title: 'Conversion rate', value: 3.41, suffix: '%', precision: 2 },
];

export function MetricsGrid() {
  return (
    <Row gutter={[16, 16]}>
      {metrics.map((metric) => (
        <Col key={metric.key} xs={24} sm={12} xl={8}>
          <Card>
            <Statistic
              title={metric.title}
              value={metric.value}
              suffix={metric.suffix}
              precision={metric.precision}
              prefix={metric.key === 'visitors' ? <ArrowUpOutlined /> : undefined}
            />
          </Card>
        </Col>
      ))}
    </Row>
  );
}
```

The values in a KPI group should share a clear reporting period. If one card is today and another is year-to-date, state each period in its label or supporting text. Keep comparison periods consistent.

## 4. Show direction and comparison context

An arrow alone does not explain whether a change is good or bad. Pair it with text that names the baseline and period. Do not rely only on green or red.

```jsx
<Card>
  <Statistic
    title="Completed orders"
    value={628}
    valueStyle={{ color: '#237804' }}
    prefix={<ArrowUpOutlined aria-hidden="true" />}
  />
  <Typography.Text type="secondary">
    8% higher than the previous 30 days
  </Typography.Text>
</Card>
```

Use colors from the current theme or design tokens where available rather than hard-coding colors throughout a real application. For a metric where increasing is harmful, such as outstanding incidents, an upward arrow should not automatically be styled as positive.

## 5. Loading and unavailable values

When a value is still being fetched, use the component's loading state or a Skeleton that matches the surrounding layout. Distinguish loading from a genuine zero. For unavailable data, show an explanation such as “Not enough data yet” instead of `0` if zero would be misleading.

```jsx
<Statistic title="Active sessions" value={activeSessions} loading={isLoading} />
```

For a known empty count, show zero. For a failed request, use an error message and retry action. Do not show a stale value as current unless its age is clear.

## 6. Use countdowns only for real time-sensitive states

Statistic includes countdown-related examples and API. A countdown should be driven by an actual timestamp and should explain what happens when it reaches zero. It is not a substitute for a server-enforced deadline.

```jsx
<Statistic.Countdown
  title="Offer ends in"
  value={Date.now() + 1000 * 60 * 30}
  onFinish={() => setOfferExpired(true)}
/>
```

If expiration has business consequences, the server must enforce it. The client clock can be inaccurate or manipulated. Keep the post-expiration state clear.

## 7. Make data summaries accessible and honest

- Use a specific title, such as “Refund requests this week,” rather than “Requests.”
- Include the unit, currency, date range, or denominator needed to interpret the value.
- Explain changes in words and do not rely on color alone.
- Distinguish zero, loading, unavailable, and error states.
- Avoid excessive precision that implies measurement accuracy the source data does not have.
- Ensure values fit at narrow widths and at larger text sizes.

## Common questions

### Should I pass a number or a preformatted string?

Pass a number when possible so Statistic can apply precision and separators. Use a formatter for a deliberate locale or domain-specific display, while keeping the original numeric value for calculations.

### When should I use `formatter`?

Use it when standard formatting does not match the required display, such as a locale-aware currency string. Keep formatting logic centralized if several metrics share the same rule.

### Is an upward trend always positive?

No. Whether a change is positive depends on what is measured. Explain the change in text and select visual treatment based on the metric's meaning.

### Should unavailable data be displayed as zero?

Only if the measured value is known to be zero. Use an unavailable or error state when the data could not be retrieved or the metric cannot yet be calculated.

### Can a client-side countdown enforce a deadline?

No. It displays time based on the browser clock. A server must validate any actual deadline or expiration rule.

## Practice questions with answers

1. **A KPI shows 12,000 but does not say what or when. What is missing?**  
   It needs a specific metric title and relevant period, plus units or comparison context where necessary.

2. **The API returns `null` because the report has not loaded. Should Statistic show zero?**  
   No. Show loading while the request is pending, then an unavailable or empty explanation if no value exists. Zero should mean a measured zero.

3. **A monthly revenue number needs Indian rupee formatting. What is a maintainable approach?**  
   Keep the underlying value numeric and format it with a shared `Intl.NumberFormat` for `en-IN` and `INR`, then render the result with `formatter` or adjacent text.

4. **An upward incident count is harmful. Should it use green styling?**  
   No. Interpret direction using the metric's meaning and explain the comparison with text.

5. **Can a countdown alone guarantee that an offer has expired?**  
   No. It is a display. The service must enforce expiration when a user attempts the action.

## Key takeaways

- Statistic emphasizes a number; its title and supporting context explain the number.
- Keep data numeric and format it at presentation time.
- Show the unit, period, baseline, and state needed for interpretation.
- Loading, zero, unavailable, and error are different states.
- Use semantic context rather than color alone to indicate a good or bad change.

## References

- [Ant Design Statistic](https://ant.design/components/statistic/)
- [Ant Design Card](https://ant.design/components/card/)
- [MDN: Intl.NumberFormat](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./037-present-content-with-card-avatar-badge-and-tag.md">Previous: Present Content with Card, Avatar, Badge, and Tag</a></td>
      <td align="right"><a href="./039-display-collections-with-list.md">Next: Display Collections with List</a></td>
    </tr>
  </tbody>
</table>

<hr>
