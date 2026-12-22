# 009 - Structure an Ant Design React Application

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./008-build-your-first-ant-design-screen.md">Previous: Build Your First Ant Design Screen</a></td>
      <td align="right"><a href="./010-configure-the-application-with-configprovider.md">Next: Configure the Application with ConfigProvider</a></td>
    </tr>
  </tbody>
</table>

<hr>



## What you will learn

This chapter explains how to organize a small React application so that it remains understandable as it grows. You will learn:

- How to divide a screen into a useful component hierarchy.
- What belongs in a component, data, hook, or asset folder.
- How to apply a clear component naming and file convention.
- How data and callbacks flow from parent components to child components.
- How to avoid both one-file applications and unnecessary folder complexity.

React does not require one official folder structure. The structure below is a practical convention for this course and for projects that have several reusable components.

## 1. Start from the interface, not from a folder template

Before creating files, describe the screen and identify the parts that have their own responsibility. The example screen from Chapter 008 can be divided into:

```text
App
├── PageHeader
└── SetupTaskCard
    ├── TaskStatus
    └── CompleteTaskButton
```

This does not mean every line of JSX deserves its own component. A piece is a good component candidate when it has a clear responsibility, is reused, has meaningful inputs, owns a distinct interaction, or makes its parent easier to understand.

For example, a single `<strong>` tag usually does not need a component. A task card that displays task details, status, and actions may deserve one because it represents a meaningful part of the product.

## 2. A practical project structure

As the app grows, a simple structure can look like this:

```text
src/
├── App.jsx
├── main.jsx
├── assets/
├── components/
│   ├── pageHeader/
│   │   └── index.jsx
│   └── setupTaskCard/
│       └── index.jsx
├── data/
│   └── setupTasks.js
├── hooks/
└── pages/
```

The folders have separate jobs:

- `App.jsx` composes the current application view or shared route structure.
- `main.jsx` starts the React application in the browser.
- `assets/` holds images, fonts, or other source assets imported by the app.
- `components/` holds reusable interface parts.
- `data/` holds static example content or data definitions.
- `hooks/` holds reusable React logic when such logic is needed.
- `pages/` can hold route-level screens if the app has multiple routes.

Do not create every folder on day one. Add a folder when there is content for it. A one-screen learning example may need only `App.jsx` and `main.jsx`. If it grows into separate reusable parts, move those parts into `components/`.

## 3. Follow a predictable component file convention

For this course, component folders begin with a lowercase letter and use camelCase for multiple words. Each component's entry file is named `index.jsx`.

```text
components/
├── pageHeader/
│   └── index.jsx
└── setupTaskCard/
    └── index.jsx
```

The folder name identifies the component. Inside `index.jsx`, the exported React component name begins with an uppercase letter:

```jsx
function PageHeader() {
  return <h1>Workspace setup</h1>;
}

export default PageHeader;
```

This follows the usual React convention that component names start with a capital letter. The folder and file names can remain lowercase as specified above.

If a component later needs a dedicated stylesheet or test, it can live beside `index.jsx`:

```text
setupTaskCard/
├── index.jsx
├── setupTaskCard.module.css
└── setupTaskCard.test.jsx
```

Only add these files when the component needs them. This course uses Ant Design for much of the base presentation, but an application can still need local styles and tests.

## 4. Keep components focused

A focused component has a clear purpose and a manageable set of inputs. For example, `PageHeader` displays a title and supporting text:

```jsx
import { Typography } from 'antd';

function PageHeader({ title, description }) {
  return (
    <header>
      <Typography.Title level={1}>{title}</Typography.Title>
      <Typography.Paragraph type="secondary">
        {description}
      </Typography.Paragraph>
    </header>
  );
}

export default PageHeader;
```

This component does not own task completion state because the page header does not need that information. Its job is to display a title and description.

The parent can provide those values:

```jsx
<PageHeader
  title="Workspace setup"
  description="Complete the first steps to prepare your workspace."
/>
```

The component is easier to reuse because its content is not hard-coded.

## 5. Compose the screen in `App.jsx`

The `App` component can coordinate a page and pass content into child components:

```jsx
import { useState } from 'react';
import PageHeader from './components/pageHeader/index.jsx';
import SetupTaskCard from './components/setupTaskCard/index.jsx';

function App() {
  const [isComplete, setIsComplete] = useState(false);

  return (
    <main>
      <PageHeader
        title="Workspace setup"
        description="Complete the first steps to prepare your workspace."
      />
      <SetupTaskCard
        isComplete={isComplete}
        onComplete={() => setIsComplete(true)}
      />
    </main>
  );
}

export default App;
```

The state lives in `App` because both the status and action inside `SetupTaskCard` depend on it. `App` passes the current value through `isComplete` and a callback through `onComplete`.

In a larger app, state should live in the closest component that needs to coordinate the components using that state. This is often called lifting state up. It does not mean all app state belongs in `App`.

## 6. Let a child display data and report an action

Here is the corresponding task card component:

```jsx
import { Button, Card, Space, Tag, Typography } from 'antd';

function SetupTaskCard({ isComplete, onComplete }) {
  return (
    <Card title="Your first step">
      <Space direction="vertical" size="middle">
        <Typography.Paragraph>
          Review the workspace details and mark this task complete.
        </Typography.Paragraph>

        <Tag color={isComplete ? 'success' : 'processing'}>
          {isComplete ? 'Complete' : 'In progress'}
        </Tag>

        <Button
          type="primary"
          disabled={isComplete}
          onClick={onComplete}
        >
          {isComplete ? 'Task completed' : 'Mark task complete'}
        </Button>
      </Space>
    </Card>
  );
}

export default SetupTaskCard;
```

The child does not change the parent's state directly. It calls `onComplete`, a function passed in as a prop. The parent decides what that callback does. This is a simple and common way to keep data flow understandable.

## 7. Keep data separate when it improves clarity

Static content can be moved into a data file when it is large, repeated, or should be reviewed separately from JSX.

```js
export const setupTask = {
  title: 'Your first step',
  description: 'Review the workspace details and mark this task complete.',
};
```

Save it as `src/data/setupTasks.js`, then import it:

```jsx
import { setupTask } from './data/setupTasks.js';

<SetupTaskCard
  title={setupTask.title}
  description={setupTask.description}
  isComplete={isComplete}
  onComplete={() => setIsComplete(true)}
/>
```

For a tiny component with only one short sentence, keeping the text beside the markup may be clearer. Separate data when doing so makes updates and reuse easier.

## 8. Decide when to create a component

Ask these questions before extracting a new component:

1. Does this part have a clear name and responsibility?
2. Does it appear more than once or seem likely to be reused?
3. Does it have its own meaningful behavior or visual states?
4. Would extracting it make the parent easier to read?
5. Can its inputs be described with a small, understandable set of props?

One "yes" can be enough, but extraction is a judgment call. Avoid both extremes:

- **Too little structure:** one very large file that mixes unrelated pages, data, and interactions.
- **Too much structure:** many tiny files and folders that make a simple screen harder to follow.

Start with a clear component tree, then refactor when the code provides a reason.

## 9. Imports and paths

A relative import starts from the current file. For example, from `src/App.jsx`:

```jsx
import PageHeader from './components/pageHeader/index.jsx';
import { setupTask } from './data/setupTasks.js';
```

`./` means the current folder. `../` means one folder above. Import spelling and capitalization must match the real folder and file names, especially when the app is built on a case-sensitive system.

The explicit `index.jsx` path is shown here so a beginner can see exactly which file is being imported. Some project setups allow importing the folder path instead. Use one convention consistently and check the project tool's rules.

## 10. Common questions

### Does React require this exact folder structure?

No. React does not prescribe one folder layout. This is a course convention that keeps components, data, hooks, pages, and assets easy to find.

### Should every visual element become a component?

No. Extract a component when it has a useful responsibility, reuse, interaction, or improves the clarity of its parent. A small element can stay inside the component that owns its context.

### Why does the component folder start lowercase while the component name starts uppercase?

The folder name is a file-system convention. The exported function name follows React's convention for component identifiers. They serve different purposes.

### Why use an `index.jsx` file inside the component folder?

It gives each component a predictable entry file. Related component files can later live in the same folder without making the folder name and main implementation file compete.

### Should all state go in `App.jsx`?

No. Put state in the closest component that can coordinate every part that needs it. A small app may keep some state in `App`, while local state can remain inside a specific form or control.

### Should static text always go in a data file?

No. Move data when it is substantial, repeated, or easier to maintain separately. Keep small, component-specific text close to its JSX when that is clearer.

### Can a child component update parent state?

It cannot directly access state declared in its parent. The parent can pass a callback prop. The child calls that callback, and the parent updates its own state.

### What should `App.jsx` contain?

It commonly composes the main application structure and connects state to child components. It should not become a dumping ground for every component's markup, content, and behavior.

### When should I create a `pages` folder?

Create it when the application has route-level screens or when page organization is useful. A single-screen app does not need a `pages` folder just because a template includes one.

## 11. Practice with answers

### Exercise 1: Choose component boundaries

You have a screen containing a page title, a search box, and a list of customer cards. Propose a component hierarchy.

**Sample answer:**

```text
CustomersPage
├── PageHeader
├── CustomerSearch
└── CustomerList
    └── CustomerCard
```

Other structures can work. Keep the page-level composition clear and extract meaningful repeated cards.

### Exercise 2: Choose where state belongs

Both `CustomerSearch` and `CustomerList` need the current search text. Where should the state live?

**Answer:** Put the search state in their closest common parent, likely `CustomersPage`, then pass the value to the list and a change handler to the search field.

### Exercise 3: Name a component folder

Using this course's convention, what folder and entry file would you use for a task summary?

**Answer:** Use `components/taskSummary/index.jsx`. The folder begins with a lowercase letter and uses camelCase, while the React component exported inside can be named `TaskSummary`.

### Exercise 4: Find unnecessary separation

A page has one hard-coded sentence and no planned reuse. Must it go into a separate data file?

**Answer:** No. Keeping short component-specific content close to the JSX may be clearer. Move it to a data file when separation improves maintenance or reuse.

### Exercise 5: Explain the callback flow

In the example, why does `SetupTaskCard` receive `onComplete`?

**Answer:** It lets the child report that the user clicked the completion action. The parent owns `isComplete`, so the parent passes a callback that updates its state.

## Chapter recap

- Begin with a component hierarchy based on meaningful responsibilities.
- React does not require one folder structure. This course uses a predictable convention.
- Component folders use lowercase camelCase names and contain an `index.jsx` entry file.
- React component identifiers begin with an uppercase letter.
- Keep props, state, data, and behavior in the component that has a clear reason to own them.
- Pass data and callbacks down through props. Lift shared state to the closest common parent.
- Add structure when it improves understanding, not just to create more files.

## References

- [React: Thinking in React](https://react.dev/learn/thinking-in-react)
- [React: Sharing state between components](https://react.dev/learn/sharing-state-between-components)
- [React: Understanding your UI as a tree](https://react.dev/learn/understanding-your-ui-as-a-tree)
- [Vite: Getting started](https://vite.dev/guide/)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./008-build-your-first-ant-design-screen.md">Previous: Build Your First Ant Design Screen</a></td>
      <td align="right"><a href="./010-configure-the-application-with-configprovider.md">Next: Configure the Application with ConfigProvider</a></td>
    </tr>
  </tbody>
</table>

<hr>
