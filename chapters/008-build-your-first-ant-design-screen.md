# 008 - Build Your First Ant Design Screen

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./007-install-ant-design-and-the-icon-package.md">Previous: Install Ant Design and the Icon Package</a></td>
      <td align="right"><a href="./009-structure-an-ant-design-react-application.md">Next: Structure an Ant Design React Application</a></td>
    </tr>
  </tbody>
</table>

<hr>



## What you will learn

In this chapter, you will turn the Vite starter into a small, useful React screen. You will learn to:

- Import and compose Ant Design components.
- Use headings, paragraphs, cards, tags, buttons, and spacing.
- Give one action clear visual priority.
- Add a small interaction with React state.
- Check that the screen has a useful structure before adding more features.

This lesson builds on Chapters 004 through 007. It assumes that you have a Vite React project and have installed `antd`.

## 1. Choose a small screen goal

Do not begin by placing random components on a page. Start with a simple goal. In this lesson, the screen will introduce a workspace and let a person mark an onboarding task as complete.

The screen needs:

- A page title.
- One sentence of context.
- A card containing the task.
- A status label.
- A primary action to complete the task.
- Feedback after the action.

This scope is small enough to understand, but it uses common interface pieces that appear in larger products.

## 2. Replace the starter `App.jsx`

Open `src/App.jsx` and use this code:

```jsx
import { useState } from 'react';
import { Button, Card, Space, Tag, Typography } from 'antd';

function App() {
  const [isComplete, setIsComplete] = useState(false);

  function handleComplete() {
    setIsComplete(true);
  }

  return (
    <main style={{ maxWidth: 720, margin: '48px auto', padding: '0 16px' }}>
      <Space direction="vertical" size="large" style={{ width: '100%' }}>
        <header>
          <Typography.Title level={1}>Welcome to Northstar</Typography.Title>
          <Typography.Paragraph type="secondary">
            A simple workspace to help your team plan and finish meaningful work.
          </Typography.Paragraph>
        </header>

        <Card title="Your first step">
          <Space direction="vertical" size="middle" style={{ width: '100%' }}>
            <Typography.Paragraph>
              Review the workspace details and mark this setup task complete.
            </Typography.Paragraph>

            <div>
              <Typography.Text strong>Status: </Typography.Text>
              <Tag color={isComplete ? 'success' : 'processing'}>
                {isComplete ? 'Complete' : 'In progress'}
              </Tag>
            </div>

            <Button
              type="primary"
              disabled={isComplete}
              onClick={handleComplete}
            >
              {isComplete ? 'Task completed' : 'Mark task complete'}
            </Button>
          </Space>
        </Card>
      </Space>
    </main>
  );
}

export default App;
```

Save the file. If the Vite server is running, the browser should update to show the screen.

## 3. Read the screen from the outside inward

### The root page and its spacing

```jsx
<main style={{ maxWidth: 720, margin: '48px auto', padding: '0 16px' }}>
```

`main` is a semantic HTML landmark for the primary content of the page. The inline style keeps the example short:

- `maxWidth` stops the content from becoming too wide.
- `margin: '48px auto'` adds space above and below and centers the content horizontally.
- `padding: '0 16px'` keeps text away from the left and right edges on narrow screens.

The width is in pixels and the values are only a starting point. A real layout should be checked at more than one viewport size. Later chapters cover layout and responsive patterns in more depth.

### `Space` arranges related content

```jsx
<Space direction="vertical" size="large" style={{ width: '100%' }}>
```

`Space` places its children with consistent spacing. `direction="vertical"` stacks them from top to bottom. `size="large"` selects a larger gap. `width: '100%'` lets the container use the available width.

The first `Space` contains the page header and card. A second `Space` inside the card arranges the description, status, and button. Nesting is useful when the groups have different spacing needs.

### `Typography` supplies text components

```jsx
<Typography.Title level={1}>Welcome to Northstar</Typography.Title>
<Typography.Paragraph type="secondary">...</Typography.Paragraph>
```

`Typography.Title` renders a heading with the requested level. `Typography.Paragraph` is for body copy. The `secondary` type gives the supporting sentence less visual emphasis than the title.

Choose heading levels based on the document outline. A page should have a clear main heading, followed by section headings in a logical order. Do not choose a level only because its font size looks right.

### `Card` groups content about one subject

```jsx
<Card title="Your first step">...</Card>
```

The card groups information related to the setup task. The title tells the reader what the content is about. A card is useful when it helps identify a group. Adding card boundaries around every paragraph can make a page noisy, so use cards selectively.

### `Tag` shows a compact status

```jsx
<Tag color={isComplete ? 'success' : 'processing'}>
  {isComplete ? 'Complete' : 'In progress'}
</Tag>
```

The color and text both change with `isComplete`. The word matters because color alone does not explain the status. The conditional expression before the question mark means: if `isComplete` is true, use the first value; otherwise use the value after the colon.

### `Button` marks the main action

```jsx
<Button type="primary" onClick={handleComplete}>
  Mark task complete
</Button>
```

The primary type emphasizes the key action in this small task group. The click handler connects the button to the React state update. The button label explains what will happen.

## 4. Understand the interaction

The component stores one Boolean value:

```jsx
const [isComplete, setIsComplete] = useState(false);
```

`false` means the task starts incomplete. Clicking the button runs:

```jsx
function handleComplete() {
  setIsComplete(true);
}
```

React re-renders `App` with `isComplete` set to `true`. The tag says `Complete`, the button says `Task completed`, and the button becomes disabled. The three visible updates communicate that the action took effect and prevent this one-way demo action from being repeated.

This state exists only while the page is open. Refreshing the page resets it to `false`. Chapters later in the course show how application data can be saved or loaded.

## 5. Make the action more robust

The example models a local state change, not a real server operation. In a real application, completing a task may involve a request that can fail. The interface would need to represent at least:

1. The initial incomplete state.
2. A loading state while the request runs.
3. A completed state after success.
4. An error state if the request fails.

Do not show a success state before a real operation succeeds. The current example does not make a network request, so its immediate state update is appropriate for a demonstration.

## 6. Adjust the content to make it your own

Try changing the example in small ways:

- Replace the workspace name and setup task with your own product idea.
- Change the description to explain the task's outcome.
- Add a non-primary action, such as a text button labeled **View details**.
- Add an owner name or due date using another text component.
- Change the page width and test it on a narrow browser window.

When you add an action, give it real or clearly demo behavior. A button that appears clickable but does nothing creates a confusing screen.

## 7. Common questions

### Why use Ant Design Typography instead of a plain `h1`?

Both can be appropriate. `Typography.Title` provides Ant Design's title styling and related component options. A plain semantic `h1` is also valid. Choose one approach and use heading levels logically.

### Is `Space` required to add space between elements?

No. CSS layout can also create spacing. `Space` is a convenient component for a repeated gap between related children. Use the method that keeps the layout clear and consistent.

### Why does the `Tag` include text if it has a color?

The text explains the status. Color is supplemental and should not be the only way to identify meaning.

### Why does clicking the button update the tag too?

Both the tag and the button label are calculated from the same React state value. When state changes, React renders both with the new value.

### Why is the button disabled after completion?

This example models a one-time completion action. Disabling it communicates that the action is no longer available and prevents repeated clicks. If a user should be able to undo completion, the screen should instead provide a clear reverse action.

### Why is the status not saved after refresh?

The example only uses in-memory component state. The browser reload starts a new React app and initializes `isComplete` to `false` again. Persistence requires a storage or server strategy, which is outside this chapter.

### Is the inline style a complete layout system?

No. It is used here to keep the first screen in one file. Larger apps should have an intentional layout approach and reusable style rules.

### Does Ant Design decide the task wording?

No. The application author writes the content. Components help present it, but clear product-specific labels and instructions remain your responsibility.

## 8. Practice with answers

### Exercise 1: Trace the state update

What changes after the user selects **Mark task complete**?

**Answer:** `handleComplete` sets `isComplete` to `true`. React renders the `Tag` as **Complete**, changes the button label to **Task completed**, and disables the button.

### Exercise 2: Choose a primary action

A card has **Save changes**, **Cancel**, and **Delete record** actions. Which action should usually receive primary emphasis, and what should happen to Delete?

**Answer:** If saving is the main task, **Save changes** usually receives primary emphasis. **Delete record** is destructive and should have clear destructive treatment and an appropriate confirmation flow. The exact design depends on the product's context.

### Exercise 3: Improve the status

The task status appears as a green dot with no text. What should you change?

**Answer:** Add a visible text status such as **Complete**. Do not rely on green alone to communicate meaning.

### Exercise 4: Add one more state

What should you add if completion can fail because the server is unavailable?

**Answer:** Add an error state that tells the user the task was not completed and what to do next. If the request is in progress, also show a loading state and prevent duplicate submission when appropriate.

## Chapter recap

- Begin a screen with a user goal and only the content and actions needed for it.
- Compose Ant Design components inside ordinary React components.
- Use `Typography`, `Space`, `Card`, `Tag`, and `Button` to build a clear starter screen.
- Use state to control related content consistently.
- Give actions specific labels and provide text for status, not only color.
- The example is a local interaction. It is not persistent and does not call a server.

## References

- [Ant Design Button](https://ant.design/components/button/)
- [Ant Design Card](https://ant.design/components/card/)
- [Ant Design Space](https://ant.design/components/space/)
- [Ant Design Tag](https://ant.design/components/tag/)
- [Ant Design Typography](https://ant.design/components/typography/)
- [React: Adding interactivity](https://react.dev/learn/adding-interactivity)
- [React: Managing state](https://react.dev/learn/managing-state)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./007-install-ant-design-and-the-icon-package.md">Previous: Install Ant Design and the Icon Package</a></td>
      <td align="right"><a href="./009-structure-an-ant-design-react-application.md">Next: Structure an Ant Design React Application</a></td>
    </tr>
  </tbody>
</table>

<hr>
