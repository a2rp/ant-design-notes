# 056 - Create Responsive Mobile Interactions

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./055-build-a-dashboard-with-ant-design.md">Previous: Build a Dashboard with Ant Design</a></td>
      <td align="right"><a href="./057-support-accessibility-keyboard-and-semantic-dom.md">Next: Support Accessibility, Keyboard Use, and Semantic DOM</a></td>
    </tr>
  </tbody>
</table>

<hr>



Responsive design means the interface adapts to the available space and input method while preserving the task a person came to complete. It is more than shrinking a desktop page. A useful mobile screen has a clear reading order, controls that fit a finger, content that can reflow, and navigation that remains understandable.

This chapter uses Ant Design's responsive grid, breakpoints, `Grid.useBreakpoint`, and component layout props. Examples assume a current Ant Design React release. Check the installed version's API when working in an existing application.

## Learning goals

- Design a mobile-first page without hiding essential tasks.
- Use Ant Design grid breakpoints to reflow content.
- Choose between responsive props and Grid.useBreakpoint.
- Test touch, keyboard, zoom, and narrow layouts.

## Start with the content and a narrow viewport

List the information and actions that matter before choosing columns. On a wide screen, a dashboard may show a sidebar, filters, a chart, and a table at once. On a phone, the same content should become a deliberate sequence: page heading, key figures, filters, chart, then table. Hiding a needed action to make the layout fit is not responsiveness.

Use the browser's device toolbar and test real narrow widths such as 320, 375, and 430 CSS pixels. Also check a tablet and a wide desktop. A page can look fine at one phone width and still overflow when labels, translations, or user data are longer.

## Use the responsive grid

`Row` and `Col` provide a 24-unit grid. A column may use a number for its width, and breakpoint props can override that width. The following cards occupy the full row on extra-small screens, half on small screens, and one third on large screens:

```jsx
import { Card, Col, Row } from 'antd';

const metrics = [
  { key: 'orders', title: 'Orders', value: '128' },
  { key: 'revenue', title: 'Revenue', value: '$8,420' },
  { key: 'returns', title: 'Returns', value: '6' },
];

export function MetricGrid() {
  return (
    <Row gutter={[16, 16]}>
      {metrics.map((metric) => (
        <Col key={metric.key} xs={24} sm={12} lg={8}>
          <Card title={metric.title}>{metric.value}</Card>
        </Col>
      ))}
    </Row>
  );
}
```

The responsive values are fractions of 24: `24` is full width, `12` is half, and `8` is one third. `gutter` creates consistent gaps; its array form can provide horizontal and vertical spacing. Give repeated children stable keys so React can preserve their identity when the layout changes.

## Understand breakpoints

Ant Design's grid breakpoints follow common responsive ranges: `xs`, `sm`, `md`, `lg`, `xl`, and `xxl`. The exact pixel thresholds are part of the installed library's responsive configuration and can be customized through the theme. Do not build a design around an assumed threshold without checking the version and configuration used by the application.

Responsive props are appropriate when the component itself can express the change. For example, `xs={24}` and `md={12}` makes a column reflow without JavaScript. Prefer this over reading `window.innerWidth` during render, which can be wrong on the first render and can cause hydration mismatches in server-rendered applications.

## Change composition when a breakpoint changes

Sometimes a breakpoint changes behavior, such as replacing a persistent navigation menu with a compact trigger. `Grid.useBreakpoint()` reports the active breakpoint map:

```jsx
import { Button, Grid, Menu } from 'antd';
import { MenuOutlined } from '@ant-design/icons';

export function ResponsiveNavigation({ items, onOpenMenu }) {
  const screens = Grid.useBreakpoint();
  const isCompact = !screens.md;

  if (isCompact) {
    return (
      <Button
        aria-label="Open navigation"
        icon={<MenuOutlined />}
        onClick={onOpenMenu}
      />
    );
  }

  return <Menu mode="horizontal" items={items} />;
}
```

The compact trigger needs an actual destination, such as a `Drawer` or a well-structured `Dropdown`; it should not be a decorative icon. In a full application, avoid returning entirely different navigation trees if that loses the current selected item or focus. Keep shared state above the conditional and provide a clear close action for the compact panel.

For a simpler layout change, CSS media queries or responsive component props are usually easier than JavaScript. Use `useBreakpoint` when the interaction or component structure really changes, and consider server rendering before relying on client viewport detection.

## Make dense content usable

Tables often need a different strategy on phones. First remove columns that are genuinely secondary with a clear priority rule. Use `Table`'s responsive column settings where appropriate, or present each record as a card with its most important fields. A horizontally scrollable table can be valid when comparing columns is essential, but show enough context that users understand more content exists. Do not force the entire page to scroll horizontally.

Filters should wrap or move into a compact panel. Keep the active filter visible, preserve it when the panel closes, and provide a clear reset action. A chart should have a sensible minimum height and remain understandable when its legend wraps. Do not depend on hover-only tooltips for mobile explanations.

## Design for touch, keyboard, and zoom

Buttons and links should have comfortable hit areas and enough spacing to avoid accidental taps. Use the component's supported size and layout props, and avoid placing two destructive actions tightly together. Touch is not the only mobile input: a keyboard, switch device, or screen reader may also be used. Every action needs a semantic control, an accessible name, visible focus, and a keyboard path.

Do not disable browser zoom. Test at 200 percent zoom and check that labels remain associated with inputs, dialogs fit the viewport, and sticky headers do not cover focused controls. Use text that can wrap instead of fixed-width labels. Icons that communicate an action need text or an accessible label.

## A practical responsive review

1. Inspect the page at a narrow width before adding breakpoint rules.
2. Check for clipped text, overflow, unreachable controls, and awkward empty gaps.
3. Confirm the main action remains easy to find at every width.
4. Test menu open, close, selection, and focus return on mobile.
5. Test filters, tables, dialogs, charts, and long content at 320 CSS pixels.
6. Test keyboard use and zoom in addition to touch.
7. Verify the same page with realistic long labels and translated text.

### Common questions

**Should every desktop component be hidden on mobile?** No. Keep the same essential information and actions where possible, but change their arrangement or presentation. Hide a field only when it is genuinely secondary and users have another way to reach its information.

**Should I use `Grid.useBreakpoint` for every responsive change?** No. Use responsive grid props and CSS first. Use the hook when JavaScript behavior or component composition must change.

**Is a horizontally scrolling table always wrong?** No. It can preserve column relationships for comparison. Make the scroll affordance apparent and keep the page itself from overflowing horizontally.

**How do I know the breakpoint values?** Check the responsive design token configuration for the Ant Design version in the project. Custom theme configuration may change the defaults.

## Key takeaways

- Design the narrow layout as a complete experience, not a compressed desktop screenshot.
- Use responsive grid props for ordinary reflow and `Grid.useBreakpoint` for behavior changes.
- Keep important actions reachable, controls touch-friendly, and content resilient to zoom and long text.
- Test a range of viewport sizes, keyboard operation, and real component interactions.

## References

- [Ant Design Grid](https://ant.design/components/grid)
- [Ant Design Layout](https://ant.design/components/layout)
- [Ant Design Table](https://ant.design/components/table)
- [Ant Design Drawer](https://ant.design/components/drawer)
- [MDN: Responsive design](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/CSS_layout/Responsive_Design)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./055-build-a-dashboard-with-ant-design.md">Previous: Build a Dashboard with Ant Design</a></td>
      <td align="right"><a href="./057-support-accessibility-keyboard-and-semantic-dom.md">Next: Support Accessibility, Keyboard Use, and Semantic DOM</a></td>
    </tr>
  </tbody>
</table>

<hr>
