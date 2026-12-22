# 002 - Understand Ant Design and Ant Design of React

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./001-follow-the-ant-design-learning-roadmap.md">Previous: Follow the Ant Design Learning Roadmap</a></td>
      <td align="right"><a href="./003-explore-ant-design-language-and-design-principles.md">Next: Explore Ant Design Language and Design Principles</a></td>
    </tr>
  </tbody>
</table>

<hr>



## What you will learn

After this chapter, you can:

- Separate the design system from its React implementation.
- Explain what the `antd` and `@ant-design/icons` packages provide.
- Understand how a component library, a design system, and an application work together.
- Decide when Ant Design is a reasonable choice and when another approach may fit better.
- Read the names of common Ant Design components and understand their role.

## 1. Three layers that are easy to mix up

The phrase "Ant Design" is used for related things. Keeping three layers separate makes documentation, package installation, and project decisions easier.

### Layer 1: The design system

A design system describes how an interface should be designed and how repeated problems can be solved consistently. It may define visual foundations, component behavior, content guidance, and common patterns. It helps a product team make related pages feel like parts of the same product.

For example, a design system can help answer questions like these:

- Which color should indicate a destructive action?
- How should a form tell a person that an email address is invalid?
- How should a long data table behave on a narrow screen?
- What should a confirmation dialog say before deleting a record?

The design system is the set of shared decisions and guidance. It is not itself a React component in your application.

### Layer 2: Ant Design of React

Ant Design of React is the official implementation of Ant Design for React applications. It includes components that developers can import and use. The official site keeps component APIs, examples, installation instructions, and design guidance together.

### Layer 3: The npm package named `antd`

`antd` is the package name used by the official React implementation. You install it in a project, then import the components your React code needs.

```jsx
import { Alert, Button } from 'antd';

function SaveNotice() {
  return (
    <section>
      <Alert
        type="info"
        title="Draft saved"
        description="You can continue editing this page."
      />
      <Button type="primary">Continue</Button>
    </section>
  );
}

export default SaveNotice;
```

In this example, `Alert` and `Button` are exported from the installed package. The application still decides what the alert means, when it appears, and what the button does.

## 2. What is a component library?

A component library is a collection of reusable interface components. A component usually has a clear responsibility and accepts properties, often called props, to customize its content or behavior.

Consider a text input. A usable input may need a label, help text, disabled state, error message, and keyboard support. A library component can provide common pieces of this behavior and presentation. Your application supplies the value, label, validation rule, and response to a change.

```jsx
import { Input } from 'antd';

function SearchBox() {
  return <Input aria-label="Search orders" placeholder="Search orders" />;
}
```

The `Input` component draws the control. The `placeholder` is a hint inside it, and the accessible label gives the field a name for assistive technology. The application still needs to store the search text and use it to filter orders. Chapter 027 covers text inputs and Chapter 057 returns to accessibility.

## 3. What is a design pattern?

A design pattern is a reusable solution to a recurring interface problem. It is broader than one component.

For instance, "delete a project" is a user task. A sensible flow could be:

1. The user chooses Delete.
2. The interface identifies the project that will be deleted.
3. The interface explains whether the action can be undone.
4. The user confirms or cancels.
5. The interface reports success or an error.

The flow may use a `Button`, `Modal`, and `Message`, but choosing components alone does not define a good pattern. The wording, focus behavior, data update, and feedback are part of the solution too. Later lessons discuss individual components and then combine them into complete patterns.

## 4. Where icons fit

Ant Design icons are published separately from the core component package as `@ant-design/icons`. This separation allows a project to install and import the icon package when it needs those icons.

```jsx
import { DeleteOutlined } from '@ant-design/icons';
import { Button } from 'antd';

function DeleteButton() {
  return (
    <Button danger icon={<DeleteOutlined />}>
      Delete project
    </Button>
  );
}
```

The visible word `Delete` makes the action clear. An icon can reinforce the meaning, but an icon by itself may be ambiguous. For an icon-only control, add an accessible name and make the action understandable in context. The icon chapter covers this in detail.

## 5. How the pieces fit in a React application

The relationship can be pictured as three levels:

```text
Design system
    ↓ informs
React component library: antd
    ↓ is composed by
Your React application
```

Your application contains product-specific pages and behavior. It composes library components and follows design-system guidance when that guidance fits the task.

For example, a team directory might be assembled like this:

```jsx
import { Avatar, Card, Space, Typography } from 'antd';

const teammates = [
  { id: 1, name: 'Mina Shah', role: 'Product designer' },
  { id: 2, name: 'Arun Das', role: 'Frontend developer' },
];

function TeamDirectory() {
  return (
    <Space direction="vertical" size="middle" style={{ width: '100%' }}>
      <Typography.Title level={2}>Team</Typography.Title>

      {teammates.map((person) => (
        <Card key={person.id}>
          <Space>
            <Avatar>{person.name.charAt(0)}</Avatar>
            <div>
              <Typography.Text strong>{person.name}</Typography.Text>
              <br />
              <Typography.Text type="secondary">{person.role}</Typography.Text>
            </div>
          </Space>
        </Card>
      ))}
    </Space>
  );
}

export default TeamDirectory;
```

This example combines data and library components. The data array belongs to the application. `map` is JavaScript that creates one card for each person. `key` gives React a stable identity for each rendered item. Ant Design supplies the presentation and interaction behavior for `Space`, `Typography`, `Avatar`, and `Card`.

The example is illustrative. A real directory might need loading, empty, error, search, responsive, and accessibility states. Do not assume that a visually complete example covers every production need.

## 6. Similar names that do not mean the same package

There are other projects and products in the Ant Design ecosystem. The official React library is the topic of this course. If you find a package or example with a similar name, check its documentation and package name before installing it. A library made for another framework does not become a React component merely because it follows a similar design language.

The same caution applies to examples from old tutorials. Ant Design has had multiple major versions. A tutorial can explain an idea correctly while using an API that is no longer current. Always compare its imports and component props with the docs for your installed version.

## 7. When should you choose Ant Design?

Ant Design can be a good fit when:

- You are building with React and need common interface components.
- Your application has forms, tables, filters, navigation, or other data-rich screens.
- Your team wants shared visual and interaction patterns.
- You need built-in support for many common interface tasks and will adapt the components to your product.

It may be a less suitable fit when:

- Your project does not use React and you need a library made for another framework.
- The product requires a very different visual language and adapting the library would be more work than building a small set of custom components.
- The project needs only a few simple elements and a full component library would add unnecessary concepts or dependencies.
- A product or organization has already selected a different design system.

These are decision prompts, not strict rules. A team can customize a library, combine it with custom components, or select a different approach after comparing the product's needs.

## 8. Common questions

### Is Ant Design the same as `antd`?

They are related, but not identical. Ant Design is the design system. `antd` is the npm package for the official React component implementation.

### Is every Ant Design component a design pattern?

No. A component is a reusable building block. A pattern is usually a larger solution that may combine several components with content and behavior.

### Does the `Button` component know what my application should do?

No. It renders a button and supports its component-level behavior. Your application connects its click handler to an action such as saving or navigating.

### Does Ant Design include icons?

The commonly used React icon set is provided by the separate `@ant-design/icons` package. Install it when your project needs it and check that its major version is compatible with `antd`.

### Can I use Ant Design components inside my own React components?

Yes. This is a normal way to use a component library. Your components can combine Ant Design components with your own data and logic. The team directory example above demonstrates this composition.

### Will Ant Design automatically make every page accessible and responsive?

No library can determine every product-specific need. Components provide useful behavior, but you must still use clear labels, choose suitable layouts, test keyboard interaction, and check the page at different viewport sizes.

### Can I follow an older tutorial?

Yes, to learn the underlying concept, but compare its code with your installed version's official documentation. If the API differs, use the current docs and migration guidance to adapt it.

## 9. Practice with answers

### Exercise 1: Sort the items by layer

Place each item under design system, React library, or application code:

- `antd` package
- A shared rule for destructive-action color
- A page that lists this product's orders
- `Table` component
- A confirmation flow for deleting an order

**Answer:** `antd` and `Table` belong to the React library. The shared color rule belongs to the design system. The orders page belongs to application code. The delete confirmation flow is an application pattern. It may use library components and follow design-system guidance.

### Exercise 2: Find the application responsibility

In the team directory example, what decides how many cards are rendered?

**Answer:** The application data array named `teammates` and the JavaScript `map` call decide how many cards are rendered. Ant Design's `Card` component displays each card but does not provide the product's teammate data.

### Exercise 3: Improve an icon-only action

You have a trash icon button with no visible text. Name two improvements.

**Answer:** Give the button an accessible name such as `aria-label="Delete project"`, and provide context that makes it clear which project will be deleted. Depending on the screen, visible text or a tooltip may also help. Before performing a destructive action, a confirmation flow may be appropriate.

### Exercise 4: Decide whether a library is needed

Your page contains one heading and one paragraph. Is a component library automatically required?

**Answer:** No. A library is a choice, not a requirement. If the project already uses Ant Design, its typography components may keep the page consistent. For a tiny independent page, plain semantic HTML may be enough.

## Chapter recap

- Ant Design is the design system, while `antd` is its official React component package.
- The icon package is separately named `@ant-design/icons`.
- Components are building blocks. Patterns solve broader recurring tasks.
- The application owns its data and product behavior, even when it uses a library component to render the interface.
- Choose a component library based on the framework, product needs, design direction, and team context.
- Check the official documentation for the version installed in your project.

## References

- [Ant Design design specification: introduction](https://ant.design/docs/spec/introduce/)
- [Ant Design of React: introduction and installation](https://ant.design/docs/react/introduce/)
- [Ant Design component overview](https://ant.design/components/overview/)
- [Ant Design React: getting started](https://ant.design/docs/react/getting-started/)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./001-follow-the-ant-design-learning-roadmap.md">Previous: Follow the Ant Design Learning Roadmap</a></td>
      <td align="right"><a href="./003-explore-ant-design-language-and-design-principles.md">Next: Explore Ant Design Language and Design Principles</a></td>
    </tr>
  </tbody>
</table>

<hr>
