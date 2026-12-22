# 068 - Capstone: Build a Responsive Admin Dashboard

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./067-upgrade-and-migrate-ant-design.md">Previous: Upgrade and Migrate Ant Design</a></td>
      <td align="right"><a href="./069-capstone-build-a-form-driven-workflow.md">Next: Capstone: Build a Form-Driven Workflow</a></td>
    </tr>
  </tbody>
</table>

<hr>



This capstone combines the foundations, navigation, forms, data display, themes, responsive layout, and testing patterns from earlier chapters. Build a fictional operations dashboard with sample data. Label the data as illustrative and do not imply that the interface connects to a real business account.

## Learning goals

- Plan a dashboard around concrete user questions.
- Compose routes, navigation, metrics, charts, and tables.
- Build responsive filters and clearly labeled sample data.
- Validate accessibility and core journeys.

## Define the product and routes

Create these pages:

- Overview: KPIs, a revenue chart, alerts, and recent activity.
- Analytics: date range controls, chart views, and a concise data summary.
- Transactions: searchable and filterable paginated records.
- Settings: profile, preferences, and notification controls.

Use a shared application shell with a sidebar, top bar, content outlet, and footer. The sidebar collapses into an accessible drawer on narrow screens. Keep the route state in the URL and derive the selected navigation key from the current route.

## Organize the project

One practical structure is:

```text
src/
  app/
    AppRoutes.jsx
    AppShell.jsx
    providers.jsx
  components/
    Sidebar/
    Topbar/
    PageHeader/
    KpiCard/
    RevenueChart/
    TransactionTable/
  data/
    dashboardData.js
    transactions.js
  pages/
    OverviewPage.jsx
    AnalyticsPage.jsx
    TransactionsPage.jsx
    SettingsPage.jsx
  theme/
    theme.js
```

Keep route page components focused on composing sections. Put repeated visual patterns in components and keep sample data outside the markup so it can be tested and changed independently.

## Build the application shell first

Use Ant Design `Layout`, `Menu`, `Drawer`, and `Button`. Desktop navigation can be a persistent sidebar. On mobile, use a menu button that opens a Drawer. Store the drawer's open state in the shell and close it after route selection. Give the trigger an accessible name and return focus when the drawer closes.

The shell should allow the content area to scroll without making the sidebar unusable. Check fixed or sticky headers carefully so they do not cover focused fields or page headings. Use router links for navigation and show the selected state based on the active route.

## Add clear overview metrics

Render four KPI cards from data. Each card can include a label, formatted value, comparison period, and trend. Color is not enough to communicate whether a number improved. Include text such as "up 8% from last month" and provide a suitable icon description when the icon adds meaning.

```jsx
const metrics = [
  { key: 'revenue', label: 'Revenue', value: '$48,294', change: 'Up 8.2%' },
  { key: 'orders', label: 'Orders', value: '1,284', change: 'Up 4.1%' },
];

function MetricCards() {
  return metrics.map((metric) => (
    <KpiCard key={metric.key} {...metric} />
  ));
}
```

Use Ant Design `Row` and `Col` or `Flex` with responsive sizing. Keep card widths and text flexible so localized labels and larger values do not overflow.

## Add charts with accessible context

Choose a chart library and give each chart a title, time period, units, and a short text summary. Provide a table or downloadable data representation when the chart contains important values. Make the chart responsive and test legends and tooltips on touch devices. The chart is illustrative sample data, so label it clearly.

Provide date range controls that update the displayed dataset or explicitly state that the selection changes the demo view. Avoid a control that appears functional but has no effect. Use a loading state if real data is eventually connected, and distinguish no data from a failed request.

## Build transaction filtering and pagination

Define sample rows with stable IDs, customer, date, amount, payment type, and status. Use Ant Design Table with column definitions and clear formatters. Add a search input and status control. Decide whether filtering and pagination are local or server-driven, then implement one consistent behavior.

For a small local sample, filter rows from the current query and status, then reset the current page when filters change. For large data, send the query to the server and use loading/error states. Show an explicit empty result message and a clear-filter action. If the table is too wide on a phone, use prioritized columns, a responsive details view, or intentional horizontal scrolling with a visible affordance.

## Add sample alerts and recent activity

Use `Alert`, `List`, `Card`, and `Tag` to distinguish severity, status, and time. Keep each alert concise and link to a relevant route where possible. Make dismiss actions accessible and define whether dismissal is only local demo state. Add a note that all dashboard metrics and records are sample data.

## Make settings useful without a backend

Settings may include a profile form, theme selector, and notification preferences. Label this page as a local demonstration if changes are only stored in browser memory or local storage. Validate fields, keep values after errors, and show a clear save confirmation. Do not represent local changes as organization-wide settings.

## Review layout and behavior

Test desktop, tablet, and narrow phone widths. Check navigation drawer open/close, selected route, card stacking, chart labels, table overflow, filter results, pagination, form validation, theme contrast, and keyboard focus. Verify deep links and refresh behavior in the production build. Add component tests for filter, empty, and form behavior, then browser tests for the core navigation and mobile drawer journey.

### Common questions

**Does this dashboard need a real API?** No. It can be a portfolio demonstration with clearly labeled sample data. A real product would need authenticated API integration, server authorization, and data lifecycle decisions.

**Should every page share the same state?** Share only what is truly global, such as theme or user context. Keep page filters and temporary form state local or in the URL when the view should be shareable.

**Can I put the chart in a Card and consider it accessible?** No. A card supplies a container, not a chart description. Add a title, units, summary, and an alternate representation for important values.

**How should the mobile table behave?** Choose based on the task. Hide secondary fields, show record cards, or provide intentional horizontal scrolling. Keep essential information and actions available.

## Completion checklist

- Shared shell and route navigation work at desktop and mobile widths.
- Dashboard, chart, alerts, transactions, and settings have coherent empty/loading/error or demo states.
- Search, filters, pagination, and date selection produce visible results.
- All sample data is labeled; no real account or backend is implied.
- Keyboard, focus, contrast, narrow layout, and production deep links are checked.

## References

- [Ant Design Layout](https://ant.design/components/layout)
- [Ant Design Menu](https://ant.design/components/menu)
- [Ant Design Table](https://ant.design/components/table)
- [Ant Design Grid](https://ant.design/components/grid)
- [Ant Design Form](https://ant.design/components/form)
- [React Router: Routing](https://reactrouter.com/start/declarative/routing)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./067-upgrade-and-migrate-ant-design.md">Previous: Upgrade and Migrate Ant Design</a></td>
      <td align="right"><a href="./069-capstone-build-a-form-driven-workflow.md">Next: Capstone: Build a Form-Driven Workflow</a></td>
    </tr>
  </tbody>
</table>

<hr>
