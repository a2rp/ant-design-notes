# 037 - Present Content with Card, Avatar, Badge, and Tag

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./036-connect-custom-controls-and-asynchronous-validation.md">Previous: Connect Custom Controls and Asynchronous Validation</a></td>
      <td align="right"><a href="./038-summarize-data-with-statistic.md">Next: Summarize Data with Statistic</a></td>
    </tr>
  </tbody>
</table>

<hr>



Card, Avatar, Badge, and Tag help organize and identify content. A Card groups information about one subject. Avatar represents a person or entity. Badge draws attention to a count or status. Tag labels a category or attribute. Use them together only when each element has a clear job.

## Learning goals

- Build a content card with title, description, metadata, and actions.
- Choose an appropriate Card variant and composition.
- Represent people with image, initials, or an icon Avatar.
- Use Badge for counts and status without hiding meaning from assistive technology.
- Use Tag for short categories and status labels.
- Keep repeated cards consistent and responsive.

## 1. Build a useful Card

```jsx
import { Avatar, Button, Card, Space, Tag, Typography } from 'antd';
import { UserOutlined } from '@ant-design/icons';

export function ProjectCard({ project }) {
  return (
    <Card
      title={project.name}
      extra={<Tag color="processing">In progress</Tag>}
      actions={[
        <Button key="open" type="link">Open project</Button>,
        <Button key="more" type="link">More actions</Button>,
      ]}
    >
      <Typography.Paragraph>{project.description}</Typography.Paragraph>
      <Space wrap>
        <Avatar.Group max={{ count: 3 }}>
          {project.members.map((member) => (
            <Avatar
              key={member.id}
              src={member.avatarUrl}
              alt={member.name}
              icon={<UserOutlined />}
            />
          ))}
        </Avatar.Group>
        <Typography.Text type="secondary">
          Updated {project.updatedLabel}
        </Typography.Text>
      </Space>
    </Card>
  );
}
```

Card can display a title, extra content, body, cover, tabs, and actions. Prefer semantic content inside it: real headings, text, and buttons. Do not make a whole card clickable if it also contains separate actions unless the interaction and keyboard behavior remain unambiguous. A card is a container, not automatically a link or button.

For a repeated grid, give each card a consistent structure and let the layout respond to available width:

```jsx
<Row gutter={[16, 16]}>
  {projects.map((project) => (
    <Col key={project.id} xs={24} sm={12} xl={8}>
      <ProjectCard project={project} />
    </Col>
  ))}
</Row>
```

Use Card's `size`, `variant`, and semantic styling props in ways supported by your installed version. Older props can become deprecated, so check the component API before applying old examples from search results.

## 2. Represent a person with Avatar

Avatar accepts an image, text, or icon. Use a person's initials as a useful fallback when an image is absent. Supply alternative text for an image that conveys identity. If the avatar is decorative because the same name is adjacent, an empty alt may avoid duplicate announcements.

```jsx
function MemberIdentity({ member }) {
  const initials = member.name
    .split(/\s+/)
    .map((part) => part[0])
    .slice(0, 2)
    .join('')
    .toUpperCase();

  return (
    <Space>
      <Avatar src={member.avatarUrl} alt={member.avatarUrl ? member.name : undefined}>
        {initials}
      </Avatar>
      <div>
        <Typography.Text strong>{member.name}</Typography.Text>
        <br />
        <Typography.Text type="secondary">{member.role}</Typography.Text>
      </div>
    </Space>
  );
}
```

Use `Avatar.Group` for a small group. If there are more people than fit, configure its `max` behavior so the overflow count is clear. Do not rely on tiny faces to communicate the full list of members. Provide a nearby count or accessible label if the group is important.

## 3. Use Badge for counts and status

Badge is commonly used for a count near a notification control or an indicator near an avatar. Make the meaning of the count available in text or the control's accessible name.

```jsx
<Badge count={unreadCount} overflowCount={99}>
  <Button
    aria-label={`Notifications, ${unreadCount} unread`}
    icon={<BellOutlined />}
  />
</Badge>
```

Use `showZero` when zero itself matters. For text-based status, `Badge status` and `text` can display a dot with a label. Avoid a dot with no explanation when its meaning is important.

```jsx
<Badge status="success" text="All systems operational" />
<Badge status="warning" text="Review required" />
```

`count` is a visible numeric marker. It should not be the only signal that a button has a particular action. Keep the accessible name on the button and include the count when it changes what the user should expect.

## 4. Use Tag for labels

Tags identify a concise category, filter, or status. A Tag can be static or closable. A clickable Tag is a different interaction and should be implemented with a real button or other semantic control.

```jsx
<Space wrap>
  <Tag color="blue">Design</Tag>
  <Tag color="green">Published</Tag>
  <Tag color="warning">Needs review</Tag>
</Space>
```

For a removable user-entered label, provide a clear accessible context and handle removal in state:

```jsx
<Tag
  closable
  onClose={(event) => {
    event.preventDefault();
    removeLabel(label.id);
  }}
>
  {label.name}
</Tag>
```

Preventing the default close allows application state to control whether the Tag disappears. If removal needs confirmation, use a separate action pattern rather than making the close button surprising.

## 5. Combine the pieces without visual noise

Use a Card to establish a content boundary, an Avatar to identify an owner, a Badge to show a count or current status, and Tags for short labels. Do not use all four by default. On a narrow screen, wrap metadata or move secondary details below the title.

```jsx
<Card
  title={<Space><Avatar size="small">MP</Avatar><span>Migration guide</span></Space>}
  extra={<Badge status="processing" text="Draft" />}
>
  <Typography.Paragraph ellipsis={{ rows: 2, expandable: true }}>
    A practical guide to moving account data into the new workspace.
  </Typography.Paragraph>
  <Space wrap>
    <Tag color="purple">Platform</Tag>
    <Tag color="cyan">6 min read</Tag>
  </Space>
</Card>
```

Ensure truncated text can be expanded or opened somewhere. Do not encode status only by color. Keep actions visible and keyboard reachable.

## Common questions

### Is Card a semantic HTML article element?

Card is a styled container. Choose the semantic element inside it based on content, such as a heading and an `article` for a standalone story. The visual component does not decide document meaning automatically.

### Should an Avatar always have alt text?

If the image communicates identity and that identity is not already announced nearby, provide meaningful alt text. If the adjacent name already identifies the person and the image is decorative, avoid duplicate announcement.

### Should Badge count zero be visible?

Show zero only when it carries useful information. For unread notifications, hiding zero often keeps the interface quiet. For a queue where zero confirms there are no items, showing it can be useful.

### When is a Tag clickable?

When it applies a filter or action. Implement that behavior with a semantic button and clear pressed or selected state. A visual Tag alone should not imply clickability.

### Can a Card have multiple actions?

Yes, but label actions clearly and ensure they are separate keyboard controls. Avoid nested buttons or a clickable parent containing child buttons.

## Practice questions with answers

1. **A card shows an owner's photo and the owner's name beside it. What alt strategy avoids duplicate speech?**  
   If the adjacent name already provides the identity, treat the image as decorative with an empty alternative. Otherwise supply the person's name as the image alternative.

2. **A notification button has a red count of 4. What should its accessible name communicate?**  
   It should identify the action and the count, for example “Notifications, 4 unread.”

3. **A Tag filters a list when selected. What should it be rendered as?**  
   Use a semantic button with a clear label and selected state, rather than relying on a static Tag that only looks interactive.

4. **A project card has no members. Should it render an empty Avatar.Group?**  
   Usually not. Show a meaningful empty state such as “No members yet” or an invite action instead.

5. **Why should a card with multiple actions not use one broad click handler on its entire surface?**  
   It can make nested actions ambiguous, create nested interactive controls, and complicate keyboard navigation. Give the primary navigation and secondary actions distinct controls.

## Key takeaways

- Card groups related content; it does not automatically define semantics or navigation.
- Avatar needs a sensible image, initials, or icon fallback and deliberate alternative text.
- Badge communicates a count or status; give important meaning a text equivalent.
- Tags are labels unless implemented as an explicit control.
- Use responsive composition and avoid adding decorative markers that do not help a decision.

## References

- [Ant Design Card](https://ant.design/components/card/)
- [Ant Design Avatar](https://ant.design/components/avatar/)
- [Ant Design Badge](https://ant.design/components/badge/)
- [Ant Design Tag](https://ant.design/components/tag/)
- [W3C WAI: Images tutorial](https://www.w3.org/WAI/tutorials/images/)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./036-connect-custom-controls-and-asynchronous-validation.md">Previous: Connect Custom Controls and Asynchronous Validation</a></td>
      <td align="right"><a href="./038-summarize-data-with-statistic.md">Next: Summarize Data with Statistic</a></td>
    </tr>
  </tbody>
</table>

<hr>
