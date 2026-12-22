# 060 - Compose Reusable Components and Patterns

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./059-customize-brand-styles-safely.md">Previous: Customize Brand Styles Safely</a></td>
      <td align="right"><a href="./061-use-ant-design-with-react-router.md">Next: Use Ant Design with React Router</a></td>
    </tr>
  </tbody>
</table>

<hr>



Reusable components make interfaces more consistent when they capture a real repeated need. Reuse is not the same as making one component handle every possible variation. A good component has a clear responsibility, a small understandable API, and behavior that is tested in the contexts where it is used.

## Learning goals

- Identify repeated product meaning worth extracting.
- Design focused component props and clear state ownership.
- Separate domain data from display decisions.
- Test reusable components through their public behavior.

## Start from repeated product behavior

Look for repetition in both appearance and meaning. If several pages show a project name, owner, status, and actions in the same arrangement, that may be a reusable project summary. If two cards happen to have the same border but serve unrelated tasks, they may not need one shared component.

Before extracting, identify which parts vary: data, title, actions, loading state, empty state, and layout. Separate stable structure from genuine variation. Avoid adding props for hypothetical future cases.

## Build a focused component around Ant Design

Use Ant Design components for the common interaction and add a product-specific layer for the repeated meaning:

```jsx
import { Card, Tag, Typography } from 'antd';

const statusColor = {
  Active: 'green',
  Draft: 'default',
  Paused: 'orange',
};

export function ProjectSummary({ project, actions }) {
  return (
    <Card title={project.name} extra={actions}>
      <Typography.Paragraph>{project.description}</Typography.Paragraph>
      <Tag color={statusColor[project.status]}>{project.status}</Tag>
    </Card>
  );
}
```

This component owns the project's summary presentation. It does not own fetching, routing, or a global modal unless that responsibility is part of the product pattern. The `statusColor` lookup is explicit and easy to review. For unknown statuses, define a deliberate fallback rather than letting an invalid value silently create an inconsistent appearance.

## Choose a clear component API

Props should express intent. Prefer `onArchive` over a generic `onAction`, and `isSaving` over a vague `busy`. Define required inputs and callbacks, and decide whether the component is controlled by its parent or manages a local interaction. A controlled component receives a value and an `onChange`; the parent owns the source of truth. An uncontrolled component owns an internal default and is simpler when the state is only local.

Use composition for flexible content. Ant Design components often accept `children`, `title`, `extra`, or render-related APIs. Passing a small node can be clearer than adding several boolean props such as `showIcon`, `showDivider`, and `showExtraAction` that only fit one arrangement.

Do not spread every unknown prop indiscriminately onto a DOM node. If you accept native attributes, forward only the supported props to the right element. Keep event handlers and ARIA attributes intact when wrapping a control.

## Separate data, state, and rendering

Keep domain data independent of display details. For a table, the data model should contain a status value, not an Ant Design color. A mapping at the presentation boundary decides how that status is rendered. This makes the data usable in exports, filters, and other views.

Lift state to the nearest common owner when multiple components must coordinate. A filter control can emit the selected value; a page can own it and pass filtered rows to a table. Avoid duplicating filter state in both the control and the page unless one copy is clearly derived. Derived values should generally be calculated from the source state rather than synchronized with an effect.

## Create reusable form patterns carefully

Forms are a useful place for shared patterns such as an address block or a date range field group. A reusable field should preserve Ant Design `Form.Item` behavior: labels, validation, help text, `name`, and accessibility. Decide whether the abstraction accepts a `FormInstance`, field path, or a specific value contract. Avoid creating a generic form builder before the product has stable repeated field patterns.

For repeated collections, use stable keys and explicit add/remove behavior. Keep validation close to the field rules and test the pattern with missing, invalid, and valid values.

## Reuse layout without hiding structure

An application shell, page header, empty state, and status label often make good shared components. A component should still be easy to locate in the React tree and understand from its props. Avoid deep chains of wrappers whose only purpose is forwarding all props. If a wrapper adds no semantic, visual, or behavioral value, remove it.

Use a feature-oriented folder structure when it helps people find related UI, data, and logic. Keep global primitives small and stable. A component used only by one page can remain next to that page until reuse is proven.

## Test the contract

Test a reusable component through its public behavior: visible text, accessible roles, callback invocation, validation, and supported states. Avoid asserting undocumented Ant Design DOM internals. Include cases for long content, missing optional values, disabled state, and failure state where applicable. Visual regression snapshots can help with themes and responsive variants, but they do not replace interaction tests.

Document non-obvious prop behavior and supported values. If a component depends on a particular theme or provider, state that contract. Keep examples close to the component so future users can see the expected usage.

### Common questions

**When should I extract a component?** Extract when a meaningful structure or behavior repeats, has a clear API, or needs focused testing. Do not extract solely because a JSX block is a few lines long.

**Should a reusable component accept every Ant Design prop?** Only when broad forwarding is a deliberate part of its contract. A focused product component should expose the options callers need without mirroring the entire underlying component API accidentally.

**Should state live inside or outside a component?** Keep state inside when it is local and does not need coordination. Lift it when siblings, routes, or other parts of the page need the same source of truth.

**Is a shared component always better than duplicated markup?** No. A small amount of duplication can be clearer than an abstraction with many special cases. Reuse should reduce ongoing cognitive cost.

## Key takeaways

- Extract repeated meaning and behavior, not just similar-looking markup.
- Give components a narrow responsibility and props that communicate intent.
- Keep domain data separate from display tokens and derive view data from one source of truth.
- Test the public behavior and avoid depending on undocumented component internals.

## References

- [React: Your UI as a tree](https://react.dev/learn/understanding-your-ui-as-a-tree)
- [React: Sharing state between components](https://react.dev/learn/sharing-state-between-components)
- [React: Passing props to a component](https://react.dev/learn/passing-props-to-a-component)
- [Ant Design Form](https://ant.design/components/form)
- [Ant Design Card](https://ant.design/components/card)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./059-customize-brand-styles-safely.md">Previous: Customize Brand Styles Safely</a></td>
      <td align="right"><a href="./061-use-ant-design-with-react-router.md">Next: Use Ant Design with React Router</a></td>
    </tr>
  </tbody>
</table>

<hr>
