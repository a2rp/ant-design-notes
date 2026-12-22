# 001 - Follow the Ant Design Learning Roadmap

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="../README.md">All chapters</a></td>
      <td align="right"><a href="./002-understand-ant-design-and-ant-design-of-react.md">Next: Understand Ant Design and Ant Design of React</a></td>
    </tr>
  </tbody>
</table>

<hr>



## What you will learn

By the end of this chapter, you will be able to:

- Explain what this course means by Ant Design.
- Tell the difference between a design system and a React component library.
- Describe what the `antd` package does in a React application.
- See how the 71 chapters fit together and choose a sensible study order.
- Know what to do when a lesson, example, or API is unfamiliar.
- Set up a small practice routine that turns reading into usable skill.

## 1. What is Ant Design?

Ant Design is a design system for creating interfaces. A design system is a shared set of decisions and reusable tools for making a product look and behave consistently. It includes more than a collection of buttons. It can include visual rules, reusable components, interaction patterns, guidance for common tasks, and implementation tools.

For example, imagine an admin application with several pages. If every page invents its own button shape, spacing, form errors, and dialog behavior, the application feels inconsistent and takes longer to build. A design system gives the team shared patterns so that a button or form behaves in a familiar way across the product.

Ant Design also has an official React implementation. Its package is named `antd`. It provides React components such as `Button`, `Input`, `Form`, `Table`, `Modal`, and `DatePicker`. These components implement parts of the design system so a React developer can assemble interfaces without rebuilding every common interaction from scratch. Ant Design's official documentation describes `antd` as its React component library and documents its components, setup, and theme customization.

The name can therefore refer to two related things:

| Name | Meaning |
| --- | --- |
| Ant Design | The design language and system of principles, patterns, and resources |
| Ant Design of React | The official React implementation of that system |
| `antd` | The npm package installed in a React project to use the React components |
| `@ant-design/icons` | The separate package containing icons commonly used with Ant Design components |

When someone says, "I am using Ant Design," they often mean that their React app uses the `antd` package. Context tells you whether they mean the whole design system or the React library.

## 2. What problem does a component library solve?

A component library provides reusable interface building blocks. A component accepts inputs, displays something, and may handle user interaction.

For example, a button needs to support more than a colored rectangle. Depending on the interface, it may need to:

- Show a label or icon.
- Be disabled while an action is unavailable.
- Indicate that a request is loading.
- Work with a keyboard as well as a mouse.
- Communicate its purpose to assistive technology.
- Use the same visual language as other buttons in the product.

You could build all of this yourself. A library lets you start from a maintained, reusable component and focus your time on the product-specific behavior. You still need to choose the correct component, provide meaningful content, connect it to application state, and check that it works in your interface.

Here is a tiny React example using a component from Ant Design:

```jsx
import { Button } from 'antd';

function SaveButton() {
  return <Button type="primary">Save changes</Button>;
}

export default SaveButton;
```

Read the example from top to bottom:

1. `import { Button } from 'antd'` asks the package for its `Button` component.
2. `SaveButton` is an ordinary React component written by the application developer.
3. `<Button>` is the Ant Design component being used inside that React component.
4. The text between the opening and closing tags becomes the button label.
5. `type="primary"` asks the button to use the primary visual treatment.

This snippet assumes a React project already exists and has installed a compatible version of `antd`. It is not a complete application by itself. Chapters 004 through 008 build up the needed foundations and setup.

## 3. What Ant Design does not do for you

Using a component library does not automatically create a finished product. The application still needs its own:

- Page structure and navigation.
- Data and business rules.
- Text, labels, and instructions.
- State management and event handling.
- Loading, empty, success, and error states.
- Decisions about responsive behavior.
- Testing and accessibility checks.

For example, a `Form` can help display fields and validate values, but you must decide which information the form collects, what counts as valid, and what should happen after submission. A `Table` can render rows and columns, but you must supply data and decide what search, sorting, selection, and pagination mean for your product.

Think of Ant Design as a set of useful building blocks and shared rules. Your React application connects those blocks to solve a real user problem.

## 4. How this course is organized

The chapters are ordered so that later topics build on earlier ones. You can use the outline as a course map.

### Part A: Foundations and setup, Chapters 001 to 015

You will learn what Ant Design is, review the skills needed for the examples, create a React project, install the packages, and learn how global configuration and themes work.

### Part B: Typography, layout, and navigation, Chapters 016 to 026

You will learn to present text, use icons and buttons, arrange page regions, build responsive grids, and help users move around an application.

### Part C: Data entry and forms, Chapters 027 to 036

You will work with text fields, choice controls, dates, uploads, validation, dynamic fields, and custom controls.

### Part D: Data display, Chapters 037 to 047

You will present summaries, lists, tables, hierarchical information, timelines, images, and other structured content.

### Part E: Feedback and guided interactions, Chapters 048 to 054

You will give users helpful context, show dialogs and notifications, communicate progress, handle empty results, and guide people through an interface.

### Part F: Application patterns and quality, Chapters 055 to 067

You will combine components into application pages and learn about mobile interactions, accessibility, localization, reusable patterns, routing, asynchronous data, testing, performance, troubleshooting, server rendering, and upgrades.

### Part G: Capstones and reference, Chapters 068 to 071

You will apply what you learned in two larger projects, review practice exercises, and finish with a glossary and troubleshooting reference.

## 5. What you should know before you begin

The examples use React and JavaScript. It helps to know the following ideas:

- **HTML** describes page content, such as headings, paragraphs, and buttons.
- **CSS** controls presentation, such as color, spacing, and layout.
- **JavaScript** describes behavior and data transformations.
- **React** builds interfaces from reusable components and updates the interface when state changes.
- **JSX** is the syntax used in React files to describe what the interface should render.
- **npm** installs and manages JavaScript packages for a project.
- **Node.js** lets JavaScript tools run outside the browser. Development tools such as Vite use it.

You do not need to know every React feature before starting. If a term appears before it is explained, use the chapter's explanation and examples. Chapter 004 provides a focused review of the foundations used throughout the course.

## 6. A beginner-friendly way to study each chapter

Use this loop for each lesson:

1. **Read the goal first.** Know what you should be able to explain or build by the end.
2. **Read the explanation before copying code.** Identify what problem the component solves.
3. **Type or adapt the example.** Small changes reveal which values are configurable.
4. **Run the example.** Compare the browser result with the expected behavior.
5. **Try a variation.** Change the label, data, layout, or validation rule.
6. **Answer the questions without looking.** Then check the answer section and correct your understanding.
7. **Keep a working example.** Save useful examples in a practice project so you can return to them.

Reading code is useful, but it does not show whether you can use it. A component often becomes clear only after you change a prop, trigger an event, inspect the result, and explain why it changed.

### Example study loop for a Button lesson

Suppose a later chapter shows a button with a loading state. Do not stop at copying the snippet. Try these questions:

- What action does the button start?
- What changes while the action is running?
- Can the action be started twice by mistake?
- What should the user see if it succeeds or fails?
- Does the button label still make sense while loading?

The component's appearance is only one part of the interaction. Thinking through the state around it makes the example useful in a real application.

## 7. How to read examples in these notes

Examples will identify the important parts of a snippet and explain what should happen. Unless a lesson says otherwise, assume the example belongs in a React project that has the required packages installed.

When you see an import such as:

```jsx
import { Card, Typography } from 'antd';
```

it means the file uses the `Card` and `Typography` exports from the `antd` package. The component page and installed package version determine which properties are supported.

When an example uses a prop such as `title`, the prop is an input to the component:

```jsx
<Card title="Weekly summary">
  <p>Four tasks were completed this week.</p>
</Card>
```

Here the `Card` receives the text `Weekly summary` through its `title` prop and receives the paragraph as its child content. Props are not special to Ant Design. They are a standard React way to configure components.

Code examples in these notes are intended to teach an idea. A production application may need extra details such as error handling, types, localization, tests, or API integration. Later chapters explain those concerns when they are relevant.

## 8. Version awareness

Ant Design changes over time. A component can gain props, change defaults, or have an older API marked for removal. The package installed in your app is the version that determines what code is available.

Before relying on a version-sensitive example:

1. Check the version recorded in your project's `package.json` and lock file.
2. Open the official documentation for the matching major version.
3. Read the component's API and the version notes on its page.
4. Run the example and check the browser console and terminal for warnings.
5. If the example is for another major version, update it using the migration guidance rather than mixing APIs at random.

The current official introduction, getting-started, and component pages are linked in the [Ant Design React documentation](https://ant.design/docs/react/introduce/). The exact version used by a project can differ from the latest version described by the site.

## 9. Questions and answers

### Do I need to learn all 71 chapters before building anything?

No. The chapters form a complete path, but you can start building a small page once Chapters 004 through 008 have given you the foundations and a working project. Return to later chapters when your page needs those components or patterns.

### Is Ant Design only for admin dashboards?

No. It is commonly useful in data-rich and business applications, but its components can be used in many kinds of React interfaces. The best choice depends on the product, its visual direction, its users, and the components it needs.

### Do I have to use every Ant Design component?

No. Use a component when it solves the problem clearly. A small page may need only a few components. Adding components without a user need makes an interface harder to understand.

### Should I learn React before Ant Design?

You should understand basic React concepts first or learn them alongside the setup chapters. Ant Design components are still React components, so you need to understand JSX, props, state, and event handlers to use them well.

### Can I use Ant Design with JavaScript, or do I need TypeScript?

You can use it with JavaScript. TypeScript is optional. Ant Design includes type definitions for TypeScript users, but a beginner can complete these examples with JavaScript.

### Does installing Ant Design create my application pages automatically?

No. Installing the package makes its components available to your app. You still write the React components, data, layout, and behavior for your own pages.

### What should I do if an example does not run?

Check that you are in the correct project folder, that the package is installed, and that the import name matches the example. Read the full error message. Then compare the example with the official documentation for your installed version. The troubleshooting chapter later in this course gives a fuller debugging process.

## 10. Practice

### Exercise 1: Explain the names

In your own words, explain the difference between Ant Design, Ant Design of React, and `antd`.

**Answer:** Ant Design is the broader design system. Ant Design of React is its official React implementation. `antd` is the npm package name used to install and import that implementation in a React project.

### Exercise 2: Trace the button example

In `<Button type="primary">Save changes</Button>`, identify the component, the prop, and the child text.

**Answer:** `Button` is the component, `type="primary"` is a prop, and `Save changes` is the child text that becomes the button label.

### Exercise 3: Find the right part of the course

You need to show a searchable table of orders. Which course sections will help?

**Answer:** Start with the data-display chapters, especially Chapters 040 through 043. Review the application-pattern chapters for responsive behavior, data loading, and testing. The table needs application-specific search and data behavior in addition to the visual component.

### Exercise 4: Make a study plan

Choose three study sessions. For each session, select one chapter, write one question you want answered, and plan one small change to try in the example.

**Sample answer:**

| Session | Chapter | Question | Small experiment |
| --- | --- | --- | --- |
| 1 | 007 | How do I install the component and icon packages? | Install them in a fresh practice project and inspect `package.json`. |
| 2 | 018 | How does a primary button differ from a default button? | Change its type and compare the result. |
| 3 | 033 | How do fields connect to form validation? | Make one required field optional, then compare the behavior. |

Your answers may differ. The important part is to study with a question and test what you learn.

## Chapter recap

- Ant Design is a design system, while `antd` is the package for its official React component library.
- Components provide reusable interface behavior, but they do not supply your application's business rules or page content.
- The course moves from setup to components, forms, data display, interaction patterns, application quality, and capstone projects.
- Read, run, change, and explain each example. Do not rely on copying code alone.
- Check documentation that matches the version installed in your project.
- The question answers and exercise solutions are included here so this chapter can be studied on its own.

## References

- [Ant Design of React: introduction and installation](https://ant.design/docs/react/introduce/)
- [Ant Design design specification: introduction](https://ant.design/docs/spec/introduce/)
- [Ant Design React: getting started](https://ant.design/docs/react/getting-started/)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="../README.md">All chapters</a></td>
      <td align="right"><a href="./002-understand-ant-design-and-ant-design-of-react.md">Next: Understand Ant Design and Ant Design of React</a></td>
    </tr>
  </tbody>
</table>

<hr>
