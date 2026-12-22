# 055 - Build a Dashboard with Ant Design

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./054-design-feedback-and-confirmation-patterns.md">Previous: Design Feedback and Confirmation Patterns</a></td>
      <td align="right"><a href="./056-create-responsive-mobile-interactions.md">Next: Create Responsive Mobile Interactions</a></td>
    </tr>
  </tbody>
</table>

<hr>



A dashboard should help someone understand a situation and decide what to do next. Ant Design supplies the layout and data display components, but it does not decide which metrics matter. This chapter assembles a sample operations dashboard and separates demonstration data from live business data.

## Learning goals

- Build a dashboard shell with Layout, Menu, and a responsive Sider.
- Present key metrics with Statistic and Card.
- Add a chart using Ant Design Charts or another chart library.
- Place alerts, recent activity, and a data table in a clear hierarchy.
- Label sample metrics as demonstration data.
- Keep the dashboard useful on narrow screens.

## 1. Define the dashboard's audience and questions

Before choosing cards, decide who uses the dashboard and what they need to know. A support lead might ask how many unresolved tickets need attention. A finance manager might focus on cash flow and overdue invoices. Avoid filling the page with metrics that have no action or decision attached.

Choose a small number of primary metrics, a trend that explains change, and a record list or alert area for the next action. Make reporting period and data freshness visible.

## 2. Create the application shell

```jsx
import { Layout, Menu, Typography } from 'antd';

const { Header, Content, Footer, Sider } = Layout;

function DashboardLayout({ children }) {
  return (
    <Layout style={{ minHeight: '100vh' }}>
      <Sider breakpoint="lg" collapsedWidth={0}>
        <div className="brand">Northstar</div>
        <Menu
          theme="dark"
          mode="inline"
          items={navigationItems}
        />
      </Sider>
      <Layout>
        <Header>
          <Typography.Title level={4}>Operations overview</Typography.Title>
        </Header>
        <Content>{children}</Content>
        <Footer>Sample dashboard for demonstration</Footer>
      </Layout>
    </Layout>
  );
}
```

`Layout.Sider` supports responsive collapse with `breakpoint` and `collapsedWidth`. At zero width, Ant Design supplies a special trigger in supported versions. Keep the page title and current section obvious when the sidebar is collapsed. For a mobile drawer interaction that needs custom behavior, use a controlled Drawer instead.

## 3. Present the key metrics

```jsx
const kpis = [
  { key: 'orders', label: 'Orders this month', value: 1842, change: '+8% from last month' },
  { key: 'revenue', label: 'Revenue this month', value: 725000, change: '+4% from last month' },
  { key: 'open', label: 'Open support tickets', value: 46, change: '12 need attention' },
];

<Row gutter={[16, 16]}>
  {kpis.map((metric) => (
    <Col key={metric.key} xs={24} sm={12} xl={8}>
      <Card>
        <Statistic title={metric.label} value={metric.value} />
        <Typography.Text type="secondary">{metric.change}</Typography.Text>
      </Card>
    </Col>
  ))}
</Row>
```

If using currency, format it with an explicit currency and locale. Always identify the time period. A KPI's trend should identify the comparison period and should not imply that every increase is positive.

## 4. Add a trend chart with honest data

Ant Design does not include a general statistical chart component in its core component package. Ant Design Charts is a separate React library. A simple line configuration can look like this:

```jsx
import { Line } from '@ant-design/charts';

const config = {
  data: monthlyOrders,
  xField: 'month',
  yField: 'orders',
  height: 280,
  point: { shapeField: 'circle' },
  tooltip: { title: 'month' },
};

<Card title="Orders over time">
  <Line {...config} />
</Card>
```

The chart container needs a width and height. Include a clear title, time range, axis units, and an accessible text summary or data table for important values. Label sample values as illustrative. Do not present invented data as real operational reporting.

## 5. Add alerts and activity after the trend

Use Alert for an important current condition and a list or cards for recent events. Keep the most actionable items visible. Each event should explain what happened, when, and what action is available.

```jsx
<Alert
  type="warning"
  showIcon
  message="Four invoices are overdue"
  action={<Button size="small" href="/invoices?status=overdue">Review invoices</Button>}
/>
```

Avoid turning every minor update into a banner. Reserve prominent alerts for a condition that requires attention.

## 6. Add a table for records

A dashboard table should show a useful sample of records and link to the full list. Use stable row keys and show date, value, status, or owner only when those fields help the dashboard task. Filtering and pagination behavior should be consistent with the data source.

## 7. Compose the page in a useful order

A common order is:

1. Page heading with reporting period and last updated time.
2. Primary KPIs.
3. Main trend chart and a related breakdown.
4. Alerts that need attention.
5. Recent records or activity with a link to the full workflow.

Let the layout stack naturally on smaller screens. Avoid very dense KPI grids, tiny charts, and tables that force the entire page to scroll sideways. Test long values and different browser zoom levels.

## 8. Make sample data explicit

If the project is a front-end demonstration, add a visible note such as “Sample analytics for demonstration. These figures do not represent a live account.” Place it near the dashboard heading and in the README. Use stable demo values and do not imply a backend connection that does not exist.

## Common questions

### Does Ant Design itself include a chart library?

The core component library has data display components but not general charting. Ant Design Charts is a separate package and can be integrated for React charts.

### How many KPIs should a dashboard show?

Only enough to answer the audience's primary questions. A few well-labeled metrics are easier to interpret than a large grid without priorities.

### Should every dashboard use a sidebar?

No. Use one when the application has several major areas and persistent navigation helps. A smaller tool may be clearer with a top navigation bar.

### How do I make a chart accessible?

Provide a concise title and text summary, expose important values in a table or equivalent, and do not communicate the trend with color alone.

### Can example figures look realistic?

They can be plausible for a visual demo, but the interface must label them as sample data and avoid claiming a live connection.

## Practice questions with answers

1. **A KPI reads `$725,000` but has no period or currency. What is missing?**  
   State the currency and time range, such as “INR revenue this month,” and identify any comparison baseline.

2. **The app has no backend but displays a detailed revenue chart. What should the page say?**  
   Clearly label the metrics and chart as sample demonstration data, not live account figures.

3. **The dashboard has a main trend and a table of every record. What should the table show?**  
   Show a small actionable sample, such as recent records or items needing attention, and link to the full list.

4. **The chart uses a blue line to mean growth. Is that sufficient?**  
   No. Add a title, axes or values, time context, and a written summary so the trend is understandable without color.

5. **The Sider disappears on small screens and there is no navigation button. What is missing?**  
   Provide a visible responsive trigger or use a controlled Drawer so users can still reach dashboard sections.

## Key takeaways

- Build the dashboard around decisions and audience questions.
- Use Layout for the shell, Statistic for KPIs, and a separate chart library for charts.
- Add labels, periods, and text summaries to make metrics interpretable.
- Keep alerts actionable and tables focused.
- Mark demonstration data clearly when no live service is connected.

## References

- [Ant Design Layout](https://ant.design/components/layout/)
- [Ant Design Statistic](https://ant.design/components/statistic/)
- [Ant Design Table](https://ant.design/components/table/)
- [Ant Design Charts Quick Start](https://ant-design-charts.antgroup.com/en/manual/getting-started/)
- [Ant Design Charts Introduction](https://ant-design-charts.antgroup.com/en/manual/introduction/)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./054-design-feedback-and-confirmation-patterns.md">Previous: Design Feedback and Confirmation Patterns</a></td>
      <td align="right"><a href="./056-create-responsive-mobile-interactions.md">Next: Create Responsive Mobile Interactions</a></td>
    </tr>
  </tbody>
</table>

<hr>
