# 004 - Review HTML, CSS, JavaScript, and React Foundations

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./003-explore-ant-design-language-and-design-principles.md">Previous: Explore Ant Design Language and Design Principles</a></td>
      <td align="right"><a href="./005-prepare-the-development-environment.md">Next: Prepare the Development Environment</a></td>
    </tr>
  </tbody>
</table>

<hr>



## What you will learn

This chapter gives you the foundation needed to follow the rest of the course. You will learn:

- How HTML, CSS, JavaScript, and React contribute to a web page.
- The difference between an HTML element, a CSS class, and a React component.
- How JSX, props, state, events, and arrays appear in a simple React example.
- How to read a package import without confusing a package with a built-in browser feature.
- What to review if one of these concepts is still unfamiliar.

This is a focused refresher, not a full course in web development. The example is explained line by line and the common questions have answers here.

## 1. Four layers in a React page

### HTML gives content structure and meaning

HTML is the markup language used to describe page content. It contains elements such as headings, paragraphs, buttons, lists, forms, and links.

```html
<main>
  <h1>Team settings</h1>
  <p>Manage who can access this workspace.</p>
  <button type="button">Invite a teammate</button>
</main>
```

The browser can understand that this is a main section, a heading, supporting text, and a button. Choosing meaningful HTML matters because browsers, keyboards, search tools, and assistive technology use the structure.

### CSS controls presentation and layout

CSS describes how content should look and how it should be arranged. For example, it can set colors, spacing, widths, borders, typography, and responsive layouts.

```css
.settings-page {
  max-width: 48rem;
  margin-inline: auto;
  padding: 1.5rem;
}

.settings-page h1 {
  margin-bottom: 0.5rem;
}
```

The selector `.settings-page` matches an element with the class name `settings-page`. The rules inside the braces apply styles to that element. A CSS class is a reusable label for selecting elements. It is not the same thing as a React component.

### JavaScript controls behavior and data

JavaScript is a programming language used in the browser and in development tools. In a web page, it can respond to events, transform data, and update the interface.

```js
const names = ['Mina', 'Arun'];
const greeting = `Hello, ${names[0]}`;

console.log(greeting);
```

`const` creates a variable binding, the array stores two names, and the template string combines text with the first name. The browser console displays `Hello, Mina`.

### React organizes an interface into components

React is a JavaScript library for building user interfaces. You write components, which are reusable functions that describe interface output. React updates the displayed interface when the inputs or state used by those components change.

## 2. JSX and components

JSX looks similar to HTML, but it is written inside JavaScript files and follows JavaScript expression rules. A React component often returns JSX.

```jsx
function WelcomeHeading() {
  return <h1>Welcome back</h1>;
}

export default WelcomeHeading;
```

This defines a component named `WelcomeHeading`. It returns one heading. `export default` makes the component available for a default import from another file.

You can use the component like this:

```jsx
import WelcomeHeading from './WelcomeHeading.jsx';

function App() {
  return (
    <main>
      <WelcomeHeading />
      <p>Choose a section to continue.</p>
    </main>
  );
}

export default App;
```

The capital letter at the start of `WelcomeHeading` tells JSX that this is a React component. Lowercase names such as `main` and `p` refer to HTML elements. A component can contain other components, which is how a larger page can be assembled from smaller parts.

### A few JSX differences from HTML

- Use `className` instead of `class` for a CSS class.
- Close elements that have no children, such as `<input />`.
- Put JavaScript expressions inside braces, such as `<p>{userName}</p>`.
- Return one parent element, or use a Fragment written as `<>...</>`.
- Use camelCase for many event and property names, such as `onClick`.

Example:

```jsx
function ProfileCard() {
  const userName = 'Mina Shah';

  return (
    <article className="profile-card">
      <h2>{userName}</h2>
      <button type="button" onClick={() => console.log(userName)}>
        View profile
      </button>
    </article>
  );
}
```

## 3. Props pass information into components

Props are values passed from a parent component to a child component. They let the same component display different content.

```jsx
function Greeting({ name }) {
  return <p>Hello, {name}!</p>;
}

function App() {
  return (
    <section>
      <Greeting name="Mina" />
      <Greeting name="Arun" />
    </section>
  );
}
```

`Greeting` receives a prop named `name`. It renders a greeting using that value. The two uses of `Greeting` pass different names, so they display different text.

Ant Design components use props too:

```jsx
<Button type="primary" disabled>
  Saving
</Button>
```

Here `type` and `disabled` are props passed to the `Button` component. The text `Saving` is its child content. A component's documentation describes which props it supports.

## 4. State makes interactive components change

State is information a component remembers between renders. When state changes, React renders the component again using the new state.

```jsx
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);

  return (
    <div>
      <p>Selected items: {count}</p>
      <button type="button" onClick={() => setCount(count + 1)}>
        Add one
      </button>
    </div>
  );
}
```

Read the state line carefully:

- `useState(0)` starts the state at zero.
- `count` is the current state value.
- `setCount` is the function that requests an update.
- Clicking the button calls `setCount` with the next value.
- React renders the paragraph again with the new `count`.

Do not directly assign to state, such as `count = count + 1`. Use the setter so React knows that the value changed.

When the next value depends on the previous value, the updater form is often clearer:

```jsx
setCount((currentCount) => currentCount + 1);
```

This form asks React to calculate the next value from the latest current value.

## 5. Events connect actions to behavior

An event is something that happens, such as a click, typing, or form submission. A component can provide an event handler to decide what to do.

```jsx
function SearchAction() {
  function handleSearchClick() {
    console.log('Search started');
  }

  return (
    <button type="button" onClick={handleSearchClick}>
      Search
    </button>
  );
}
```

Pass the function itself as `onClick={handleSearchClick}`. Do not call it while rendering with `onClick={handleSearchClick()}`, because that would run it immediately instead of waiting for a click.

Ant Design buttons follow the same React event pattern:

```jsx
import { Button } from 'antd';

function SearchAction() {
  function handleSearchClick() {
    console.log('Search started');
  }

  return <Button onClick={handleSearchClick}>Search</Button>;
}
```

The library component changes the presentation and provides component behavior, but the event handler remains ordinary React code.

## 6. Arrays, objects, and rendering a list

Applications often display data stored in arrays of objects. An object groups related values, and an array stores an ordered collection.

```js
const projects = [
  { id: 'p1', name: 'Website refresh', status: 'In progress' },
  { id: 'p2', name: 'Help center', status: 'Planned' },
];
```

Each object represents one project. The array contains two project records. React can turn the records into elements with `map`:

```jsx
function ProjectList() {
  return (
    <ul>
      {projects.map((project) => (
        <li key={project.id}>
          <strong>{project.name}</strong>: {project.status}
        </li>
      ))}
    </ul>
  );
}
```

React uses `key` to match items between renders. Use a stable identifier from the data, such as `project.id`. Avoid using the current array position when items can be inserted, removed, or reordered.

Later, the same data could be shown with an Ant Design `List` or `Table`. The array and its values are still application data. The component controls how the data is presented.

## 7. Package imports and npm

An import tells JavaScript which values a file needs. A relative import starts with `./` or `../` and points to another project file. A package import names a dependency from the project's installed packages.

```jsx
import { Button } from 'antd';
import { formatName } from './utils/formatName.js';
```

`antd` is a package. `./utils/formatName.js` is a relative file path.

npm is a package manager commonly used with Node.js projects. It installs dependencies and records project information. A Vite project commonly has a `package.json` file with scripts and dependency declarations. For example, `npm run dev` runs the project script named `dev` if it is defined in `package.json`.

Node.js is a JavaScript runtime. In this course, Node.js is mainly needed to run tools such as Vite and npm. Your React interface normally runs in a browser. This distinction explains why a browser and a terminal both appear in the development workflow.

## 8. Put the basics together

This complete component shows JSX, props, state, events, and an Ant Design component:

```jsx
import { useState } from 'react';
import { Button, Card, Typography } from 'antd';

function TaskCounter({ taskName }) {
  const [completed, setCompleted] = useState(false);

  function handleToggle() {
    setCompleted((currentValue) => !currentValue);
  }

  return (
    <Card>
      <Typography.Title level={4}>{taskName}</Typography.Title>
      <Typography.Paragraph>
        Status: {completed ? 'Complete' : 'Not complete'}
      </Typography.Paragraph>
      <Button type="primary" onClick={handleToggle}>
        {completed ? 'Mark as not complete' : 'Mark as complete'}
      </Button>
    </Card>
  );
}

export default TaskCounter;
```

The parent can use the component like this:

```jsx
<TaskCounter taskName="Review the onboarding flow" />
```

The prop supplies the task name. The `completed` state controls the displayed status and button label. The event handler updates the state. Ant Design's `Card`, `Typography`, and `Button` components render the content.

## 9. Common questions

### Is JSX HTML?

No. JSX is a syntax extension used with JavaScript and React. It resembles HTML but has some different rules, such as `className` and JavaScript expressions inside braces.

### What is the difference between a prop and state?

A prop is input passed into a component by its parent. State is information the component manages over time. Both can affect what the component renders.

### Why does a state setter cause an update?

The setter tells React that the state value should change. React then renders the component again so the visible interface matches the current data.

### Why do list items need keys?

Keys help React identify which item corresponds to which previous item when a list changes. Stable keys make updates more predictable and avoid incorrect reuse of elements.

### Does Ant Design replace React?

No. Ant Design's React components are used inside React applications. React still handles component composition, props, state, and rendering.

### Does npm run my website in the browser?

Not directly. npm runs a script in the project environment. A tool such as Vite can start a development server, and your browser opens the page served by that tool.

### Do I need to memorize every JSX rule before the next chapter?

No. Keep the examples nearby and practise reading them. The key ideas to recognize are components, props, state, event handlers, and how JavaScript values appear in JSX.

## 10. Practice with answers

### Exercise 1: Identify each layer

In this example, identify the prop, state, event handler, and component:

```jsx
<Button disabled={isSaving} onClick={saveProfile}>
  Save profile
</Button>
```

**Answer:** `Button` is the component. `isSaving` is a value passed to the `disabled` prop. `saveProfile` is a function passed to the `onClick` prop. `Save profile` is the child text. State is not shown directly, but `isSaving` could be state or a value derived from state.

### Exercise 2: Fix the event handler

Why can this be a problem, and how should it be written?

```jsx
<button onClick={saveProfile()}>Save</button>
```

**Answer:** `saveProfile()` calls the function immediately during rendering. Pass the function instead: `<button onClick={saveProfile}>Save</button>`. If arguments are needed, pass a wrapper function such as `onClick={() => saveProfile(profileId)}`.

### Exercise 3: Choose a key

An array has records with unique `id` values. Should the `map` output use `record.id` or the array index for its key?

**Answer:** Use `record.id` because it identifies the same record even when the array order changes. The index only describes the record's current position.

### Exercise 4: Explain the small app

In the `TaskCounter` example, what causes the status text and button label to change?

**Answer:** Clicking the button runs `handleToggle`, which updates the `completed` state using its setter. React renders the component again, and the conditional expressions choose new text based on the updated value.

## Chapter recap

- HTML describes semantic content, CSS controls presentation, and JavaScript provides programming behavior.
- React organizes interfaces into components.
- JSX describes component output and can include JavaScript expressions.
- Props pass values into a component. State stores values that can change over time.
- Event handlers connect user actions to code.
- Arrays and `map` are often used to render data-driven lists. Give each item a stable key.
- Ant Design components use the same React fundamentals as components you write yourself.
- The examples and exercise answers are included in this chapter.

## References

- [MDN: Your first website](https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Your_first_website)
- [MDN: HTML content and structure](https://developer.mozilla.org/en-US/docs/Learn_web_development/Getting_started/Your_first_website/Creating_the_content)
- [MDN: CSS styling basics](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Styling_basics)
- [MDN: What is JavaScript?](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting/What_is_JavaScript)
- [React: Describing the UI](https://react.dev/learn/describing-the-ui)
- [React: Passing props to a component](https://react.dev/learn/passing-props-to-a-component)
- [React: State, a component's memory](https://react.dev/learn/state-a-components-memory)
- [Node.js: Introduction](https://nodejs.org/en/learn/getting-started/introduction-to-nodejs)
- [npm documentation](https://docs.npmjs.com/)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./003-explore-ant-design-language-and-design-principles.md">Previous: Explore Ant Design Language and Design Principles</a></td>
      <td align="right"><a href="./005-prepare-the-development-environment.md">Next: Prepare the Development Environment</a></td>
    </tr>
  </tbody>
</table>

<hr>
