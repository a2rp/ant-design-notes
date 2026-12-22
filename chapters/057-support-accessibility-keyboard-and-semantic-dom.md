# 057 - Support Accessibility, Keyboard Use, and Semantic DOM

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./056-create-responsive-mobile-interactions.md">Previous: Create Responsive Mobile Interactions</a></td>
      <td align="right"><a href="./058-localize-content-and-handle-direction-and-dates.md">Next: Localize Content and Handle Direction and Dates</a></td>
    </tr>
  </tbody>
</table>

<hr>



Accessibility is part of making a control understandable and operable for more people. Ant Design provides many useful defaults, but a component library cannot decide whether the page's labels make sense, whether a custom interaction has a keyboard equivalent, or whether a status change is communicated. The application is responsible for those decisions.

This chapter covers practical checks for React interfaces made with Ant Design. Test with the exact library version and assistive technology combinations that matter to your users.

## Learning goals

- Use semantic controls and meaningful accessible names.
- Keep focus and keyboard behavior predictable.
- Communicate validation and dynamic state changes.
- Combine automated checks with manual accessibility review.

## Start with semantic HTML

Use the HTML element that matches the action. A link navigates to a destination. A button performs an action. A heading identifies a section. A form label identifies its control. Replacing these with generic `div` elements removes built-in behavior that browsers and assistive technology understand.

```jsx
import { Button, Form, Input } from 'antd';

export function SignInForm() {
  return (
    <Form layout="vertical" onFinish={(values) => console.log(values)}>
      <Form.Item
        label="Email address"
        name="email"
        rules={[{ required: true, message: 'Enter your email address.' }]}
      >
        <Input autoComplete="email" type="email" />
      </Form.Item>
      <Button htmlType="submit" type="primary">
        Continue
      </Button>
    </Form>
  );
}
```

`label` provides a visible label and associates it with the field. Do not use placeholder text as the only label because it disappears while typing and may have weak contrast. Set appropriate autocomplete and input types to help browsers offer useful input assistance.

## Give controls useful names

An icon-only control needs an accessible name describing its purpose. Ant Design `Button` accepts `aria-label`:

```jsx
import { DeleteOutlined } from '@ant-design/icons';
import { Button } from 'antd';

export function RemoveButton({ onRemove }) {
  return (
    <Button
      aria-label="Remove project"
      danger
      icon={<DeleteOutlined />}
      onClick={onRemove}
    />
  );
}
```

Names should describe the action and, where needed, its target. A screen with several icon buttons all named "Edit" is ambiguous. Prefer "Edit billing address" or associate the button with a row label. Avoid repeating decorative icon text in the accessible name when it adds no meaning.

## Preserve keyboard operation

Every interactive feature should work without a pointer. Native buttons, links, inputs, and Ant Design controls generally provide expected keyboard behavior. Custom controls must deliberately support focus, activation, and state. Use `Tab` and `Shift+Tab` to move between controls, `Enter` or `Space` to activate buttons, and arrow keys where the pattern expects them, such as radio groups or menus.

Never remove the visible focus indicator without providing a stronger replacement. Focus should follow a logical reading order and should not become trapped outside a dialog. When a modal opens, move focus into it; when it closes, return focus to the control that opened it, unless the completed action makes that control unavailable. Ant Design's Modal handles common focus behavior, but test custom wrappers and nested interactions.

## Communicate validation and dynamic changes

Validation errors need text, not color alone. Connect the message to the field through the form component or relevant ARIA relationships. Explain what needs to be corrected and preserve the user's entered value whenever possible. Use a clear error summary for long forms and move focus to it or the first invalid field after submit when appropriate.

Dynamic content such as a saved confirmation, search result count, or upload status should be announced when people need to know it changed. A visible `Alert`, `Message`, or `Notification` does not automatically guarantee the right announcement timing or context. For custom updates, use a restrained live region, for example:

```jsx
import { useState } from 'react';
import { Button } from 'antd';

export function SaveControl() {
  const [status, setStatus] = useState('');

  function save() {
    setStatus('Draft saved.');
  }

  return (
    <>
      <Button onClick={save}>Save draft</Button>
      <p aria-live="polite" aria-atomic="true">
        {status}
      </p>
    </>
  );
}
```

Do not announce every minor visual update. Keep status text concise and avoid announcing the same information through several overlapping mechanisms.

## Check contrast and non-text information

Text should remain readable against its background in every theme and state. Check disabled, hover, focus, selected, error, and high-contrast modes. Color should not be the only way to distinguish status: pair a color with text, an icon with an accessible name, or another cue. Charts need summaries or data tables so their message is available beyond color and geometry.

If users can select a theme or brand color, test every supported combination. A theme that looks attractive can still make help text, borders, or focus rings difficult to see.

## Test components and pages

Use automated accessibility checks to find common problems, but do not treat a clean scan as proof of accessibility. Also test by keyboard, zoom, a screen reader, and realistic content. Review page headings, landmarks, labels, error messages, dialog focus, and announcements. Check that tables have meaningful headers and that expanded/collapsed controls expose their state.

When customizing an Ant Design component, inspect its documented props and semantic DOM API before reaching for internal class names. A visual customization should preserve the component's roles, names, state, and focus behavior.

### Common questions

**Does using Ant Design make the whole application accessible automatically?** No. Components provide useful semantics and interaction behavior, but page structure, labels, content, color choices, and custom workflows still need review.

**Can I hide an icon button's text visually?** Yes, if the button still has a clear accessible name such as `aria-label` and its meaning is clear in context. Visible text is often easier for everyone, so hide it only when the layout requires it.

**Is color contrast enough to communicate success or an error?** No. Include text or another perceivable cue. Users may not distinguish the color, and assistive technology may not convey it.

**Do automated accessibility tests replace manual testing?** No. Automated tools catch some structural and contrast problems. They cannot decide whether the workflow makes sense or whether spoken instructions are understandable.

## Key takeaways

- Use semantic controls and meaningful labels instead of recreating native behavior with generic elements.
- Keep focus visible and ensure menus, dialogs, and custom controls work with a keyboard.
- Explain errors and dynamic state changes in text that people can perceive.
- Combine automated checks with keyboard, zoom, and assistive technology testing.

## References

- [Ant Design Accessibility](https://ant.design/docs/spec/accessibility)
- [Ant Design Button](https://ant.design/components/button)
- [Ant Design Form](https://ant.design/components/form)
- [W3C WAI: Keyboard Accessibility](https://www.w3.org/WAI/WCAG22/Understanding/keyboard.html)
- [W3C WAI: Labels or Instructions](https://www.w3.org/WAI/WCAG22/Understanding/labels-or-instructions.html)
- [MDN: ARIA live regions](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Guides/Live_regions)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./056-create-responsive-mobile-interactions.md">Previous: Create Responsive Mobile Interactions</a></td>
      <td align="right"><a href="./058-localize-content-and-handle-direction-and-dates.md">Next: Localize Content and Handle Direction and Dates</a></td>
    </tr>
  </tbody>
</table>

<hr>
