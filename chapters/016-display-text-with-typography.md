# Chapter 016: Display Text with Typography

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./015-customize-global-and-component-tokens.md">Previous: Customize Global and Component Tokens</a></td>
      <td align="right"><a href="./017-use-icons-effectively.md">Next: Use Icons Effectively</a></td>
    </tr>
  </tbody>
</table>

<hr>



Text is the main way an interface communicates labels, explanations, status, and actions. Ant Design's `Typography` components provide consistent heading, paragraph, text, and link styles. They also include useful behaviors such as copy, edit, and ellipsis when those interactions fit the task.

This chapter explains the core Typography pieces, how to keep visual heading levels aligned with document structure, and how to use interactive text features responsibly.

## Learning goals

By the end of this chapter, you can:

- Use `Typography.Title`, `Typography.Paragraph`, `Typography.Text`, and `Typography.Link`.
- Separate visual heading size from semantic document order.
- Apply secondary, status, code, keyboard, and emphasis styles.
- Add copyable or editable text when the task calls for it.
- Truncate long content with ellipsis while providing an accessible way to read it.
- Choose a native link or router link appropriately.

## 1. Import Typography

Import the `Typography` component from `antd`. Its parts can be accessed as properties:

```jsx
import { Typography } from 'antd';

const { Title, Paragraph, Text, Link } = Typography;
```

Using local names can make JSX easier to scan. You may also write `Typography.Title` and `Typography.Text` directly. Both styles refer to the same component family.

## 2. Write a readable content block

Use `Title` for a heading, `Paragraph` for a block of prose, and `Text` for inline content:

```jsx
import { Typography } from 'antd';

const { Title, Paragraph, Text } = Typography;

function ProjectOverview() {
  return (
    <article>
      <Title level={2}>Project overview</Title>
      <Paragraph>
        Review the milestones, owners, and current delivery risks for this
        workspace before the weekly planning meeting.
      </Paragraph>
      <Paragraph>
        Current status: <Text strong>On track</Text>
      </Paragraph>
    </article>
  );
}

export default ProjectOverview;
```

The components provide typography styles that fit the library. Use semantic HTML elements and heading order intentionally so the page remains understandable to people using assistive technology.

## 3. Use heading levels deliberately

`Title` supports levels from 1 through 5. The level controls the rendered heading level and associated style. A page should normally have one main heading, followed by headings that reflect the content hierarchy.

```jsx
function SettingsPage() {
  return (
    <main>
      <Typography.Title level={1}>Workspace settings</Typography.Title>

      <section aria-labelledby="profile-heading">
        <Typography.Title id="profile-heading" level={2}>
          Profile
        </Typography.Title>
        <Typography.Paragraph>
          Update the details shown to your workspace members.
        </Typography.Paragraph>
      </section>

      <section aria-labelledby="notifications-heading">
        <Typography.Title id="notifications-heading" level={2}>
          Notifications
        </Typography.Title>
      </section>
    </main>
  );
}
```

Do not choose a heading level only because its font size looks right. If the design needs a smaller or larger appearance while the document hierarchy requires a particular heading level, style that heading through a class or token while preserving the correct semantic level.

## 4. Apply text treatments

`Typography.Text` supports treatments for common content needs. Here are examples of secondary information, status, code, and keyboard instructions:

```jsx
import { Space, Typography } from 'antd';

const { Text } = Typography;

function TextExamples() {
  return (
    <Space direction="vertical">
      <Text>Primary text</Text>
      <Text type="secondary">Updated a few minutes ago</Text>
      <Text type="success">Deployment complete</Text>
      <Text type="warning">Review required</Text>
      <Text type="danger">Connection failed</Text>
      <Text code>npm run build</Text>
      <Text keyboard>Ctrl</Text>
      <Text strong>Required</Text>
      <Text mark>Highlighted phrase</Text>
      <Text underline>Underlined text</Text>
      <Text delete>Previous value</Text>
    </Space>
  );
}
```

Use these treatments to communicate meaning. A warning color should represent a warning, not merely decorate an unrelated label. Do not rely on color alone for status: include text or another clear cue as well.

## 5. Create links that match their destination

`Typography.Link` gives links Ant Design typography styling. Use a normal `href` for an external or document destination:

```jsx
<Typography.Link href="https://ant.design/components/typography/" target="_blank" rel="noreferrer">
  Read the Typography documentation
</Typography.Link>
```

If the link opens a new tab, make that behavior clear when it matters to the user. For an internal React Router route, use React Router's `Link` and apply a class or supported component integration so the link keeps client-side navigation behavior. Do not replace a router link with an ordinary `href` if that would trigger an unwanted full page load.

## 6. Add copy behavior for useful values

Copyable text is useful for values users need to reuse, such as an identifier, command, or invite code. Avoid adding copy buttons to ordinary prose without a clear reason.

```jsx
import { Typography } from 'antd';

function WorkspaceId() {
  return (
    <Typography.Paragraph
      copyable={{
        text: 'northstar-workspace-4821',
        tooltips: ['Copy workspace ID', 'Workspace ID copied'],
      }}
    >
      northstar-workspace-4821
    </Typography.Paragraph>
  );
}
```

The `copyable` prop can be a boolean or a configuration object. The exact configuration options can vary by version, so check the API reference for the installed package when customizing tooltip text, icons, or callbacks.

## 7. Make inline text editable only for a clear workflow

Typography can provide an editable text interaction. The application still owns the data state and should decide what happens when the user saves a change.

```jsx
import { useState } from 'react';
import { Typography } from 'antd';

function EditableLabel() {
  const [name, setName] = useState('Quarterly planning');

  return (
    <Typography.Title
      level={3}
      editable={{
        tooltip: 'Edit project name',
        onChange: setName,
      }}
    >
      {name}
    </Typography.Title>
  );
}
```

This example saves edits in component state only. A real application must connect the callback to its data layer and report success or failure. If editing requires several fields, permissions, or confirmation, use a form rather than turning a heading into a complex editor.

## 8. Handle long text with ellipsis

Long content can disrupt dense layouts. Typography supports ellipsis for text and paragraphs. For multi-line paragraph truncation, configure the number of lines and an expansion control:

```jsx
<Typography.Paragraph
  ellipsis={{
    rows: 3,
    expandable: true,
    symbol: 'Read more',
  }}
>
  A long project summary can include context, risks, decisions, and next steps.
  In a compact list, show a few lines first and let the reader expand the full
  text when they need it.
</Typography.Paragraph>
```

Ellipsis is appropriate for previews, cards, or dense tables when space is limited. It should not hide information that is necessary to complete a task. Use an expansion control or a detail view so the full content remains available.

## 9. Use a content wrapper for article-like text

`Typography` can wrap content and establish default typography styling for document-like material. This is helpful for an article or detail panel that contains native paragraphs, lists, and headings.

```jsx
import { Typography } from 'antd';

function HelpArticle() {
  return (
    <Typography>
      <Typography.Title level={2}>Invite a teammate</Typography.Title>
      <Typography.Paragraph>
        Workspace administrators can invite people from the members page.
      </Typography.Paragraph>
      <Typography.Paragraph>
        Before sending an invitation, confirm that the email address is correct.
      </Typography.Paragraph>
      <ul>
        <li>Open Workspace settings.</li>
        <li>Select Members.</li>
        <li>Choose Invite member and complete the form.</li>
      </ul>
    </Typography>
  );
}
```

For dense structured data, use a component designed for that purpose, such as `Table`, rather than relying on typography styles to replace a data component.

## 10. Common questions

### Should I use `Title` for every large piece of text?

No. Use a heading when the text labels a section in the document structure. A large price, statistic, or decorative phrase may be better represented by `Text` with an appropriate style or by a component designed for that content.

### Can `Title level={2}` appear after `Title level={4}`?

It can render, but the document outline may be confusing. Use levels that reflect the page hierarchy. A level 4 heading should normally be nested under a level 3 section, not used simply because its visual size seems convenient.

### Does `Typography.Link` handle application routes automatically?

No. It is a styled link component. For React Router navigation, use React Router's `Link` or its documented integration with the Typography link component. The routing library must handle the internal route.

### Should text truncation be used for error messages?

Usually not. Users need the full error to understand what to fix. If space is limited, provide a way to expand the complete message and ensure the important part is visible.

### Does an editable Typography component save data to a server?

No. The component exposes an edit interaction and callback. The application decides how to validate and persist the changed value.

## 11. Practice questions with answers

### Question 1: A settings page has a main heading and two sections. Which heading levels are a reasonable starting point?

**Answer:** Use a level 1 heading for the page title and level 2 headings for the two main sections. Choose the hierarchy based on document structure, then adjust appearance through styling if needed.

### Question 2: A user must copy a workspace identifier. Which feature fits the job?

**Answer:** Use `Typography.Text` or `Typography.Paragraph` with the `copyable` prop, and consider a clear tooltip that explains the action and its completed state.

### Question 3: A project card needs a short preview of a long summary. How can the full summary remain available?

**Answer:** Use a multi-line `ellipsis` configuration with an expansion control such as `expandable: true`. This keeps the card compact while allowing the user to reveal the full content.

### Question 4: A large number is displayed as a dashboard KPI. Must it be a heading?

**Answer:** No. A KPI is data, not necessarily a section heading. Use a statistic-oriented component or styled text, and use a separate heading to name the metric when appropriate.

## Key takeaways

- Use `Title`, `Paragraph`, `Text`, and `Link` for clear text roles.
- Preserve heading hierarchy for document structure, not just visual size.
- Use status and emphasis styles to communicate meaning, with text cues as well as color.
- Copy and edit interactions should solve a real user task and connect to application behavior.
- Ellipsis should keep complete content available when the user needs it.
- Use route-aware links for internal application navigation.

## References

- [Ant Design: Typography](https://ant.design/components/typography/) - component usage, formatting, copy, edit, and ellipsis APIs.
- [React Router: Link](https://reactrouter.com/api/components/Link) - client-side links for route navigation.
- [W3C WAI: Headings](https://www.w3.org/WAI/tutorials/page-structure/headings/) - structuring headings so the document is understandable.

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./015-customize-global-and-component-tokens.md">Previous: Customize Global and Component Tokens</a></td>
      <td align="right"><a href="./017-use-icons-effectively.md">Next: Use Icons Effectively</a></td>
    </tr>
  </tbody>
</table>

<hr>
