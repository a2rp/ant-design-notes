# 007 - Install Ant Design and the Icon Package

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./006-create-a-react-app-with-vite.md">Previous: Create a React App with Vite</a></td>
      <td align="right"><a href="./008-build-your-first-ant-design-screen.md">Next: Build Your First Ant Design Screen</a></td>
    </tr>
  </tbody>
</table>

<hr>



## What you will learn

By the end of this chapter, you will be able to:

- Install Ant Design in the Vite React project created in Chapter 006.
- Install the separate Ant Design icon package when it is needed.
- Read the dependency entries in `package.json`.
- Understand why `package-lock.json` should be kept with dependency changes.
- Import and render a basic Ant Design component.
- Check the installed versions and troubleshoot common install problems.

## 1. Confirm the project folder

Open a terminal in the React project created in Chapter 006. The folder should contain `package.json`.

```powershell
Get-Location
Get-ChildItem package.json
```

If PowerShell says that `package.json` does not exist, move to the project folder before installing packages. Installing in the wrong folder can change the wrong project or create a separate package file.

## 2. Install the component library

The React component package is named `antd`. Install it with npm:

```powershell
npm install antd
```

npm downloads the package and its dependencies into `node_modules`. It also records the dependency in `package.json` and updates `package-lock.json`.

The install command does not create any page by itself. It makes the library available for imports in your React source files.

## 3. Install the icon package when needed

Ant Design's common React icon package is named `@ant-design/icons`. Install it if you plan to use its icons:

```powershell
npm install @ant-design/icons
```

You can install both packages together:

```powershell
npm install antd @ant-design/icons
```

Installing both is a convenient starting point for this course because many interface examples use icons. In a small project that does not need icons, the core component package can be installed on its own.

## 4. Keep package versions compatible

The main package and icon package are versioned independently. The major versions should be checked together. The official migration guidance for Ant Design 6 states that `antd` 6 requires `@ant-design/icons` 6 or later, and that icon version 6 is not compatible with Ant Design 5.

For a new project, the ordinary install command lets npm resolve the package versions and their dependency constraints:

```powershell
npm install antd @ant-design/icons
```

If a tutorial or project requires a specific major version, specify compatible majors deliberately. For example, when a project is intentionally using Ant Design 6:

```powershell
npm install antd@6 @ant-design/icons@6
```

Do not copy a version number from a different major-version tutorial without checking compatibility. Before installing a version explicitly, check the official documentation and migration notes for that version.

## 5. Understand the dependency files

After installation, `package.json` contains entries similar to these. The exact versions will vary:

```json
{
  "dependencies": {
    "@ant-design/icons": "^6.0.0",
    "antd": "^6.0.0"
  }
}
```

This is an illustrative fragment, not a recommendation to manually type those versions. Use npm to install packages so it writes the correct entries and updates the lock file.

`package.json` states which packages the project depends on. `package-lock.json` records the resolved package tree used by npm. When the project is shared or committed to a repository, keep both files together after an install or update. Another developer can then run `npm install` to reconstruct the dependencies described by the project.

Do not manually edit `package-lock.json`. It is generated and maintained by npm.

## 6. Check what is installed

Ask npm to display the project package versions:

```powershell
npm list antd @ant-design/icons
```

You can also inspect the relevant entries in `package.json`. If npm reports a version mismatch or invalid dependency tree, read the complete message and check the installed major versions against the official compatibility and migration documentation.

## 7. Import the first component

Open `src/App.jsx` and replace the starter markup with this small example:

```jsx
import { Button, Card, Typography } from 'antd';

function App() {
  return (
    <main style={{ maxWidth: 640, margin: '48px auto', padding: 16 }}>
      <Card>
        <Typography.Title level={2}>Ant Design is ready</Typography.Title>
        <Typography.Paragraph>
          This card and button come from the Ant Design React library.
        </Typography.Paragraph>
        <Button type="primary">Continue learning</Button>
      </Card>
    </main>
  );
}

export default App;
```

Save the file while the Vite development server is running. The browser should show a card, a heading, a paragraph, and a primary button.

What is happening:

1. `import { Button, Card, Typography } from 'antd'` imports three library exports.
2. `App` is a React component written for this project.
3. `Card`, `Typography.Title`, and `Typography.Paragraph` are library components.
4. `type="primary"` is a prop that selects a button style.
5. The inline style on `main` sets a temporary width and spacing for this example.

The inline style keeps the first example self-contained. Larger applications should choose a consistent styling approach and centralize repeated layout rules.

## 8. Add an icon

After installing `@ant-design/icons`, import an icon and render it inside a component:

```jsx
import { ArrowRightOutlined } from '@ant-design/icons';
import { Button } from 'antd';

function ContinueButton() {
  return (
    <Button type="primary" icon={<ArrowRightOutlined />}>
      Continue
    </Button>
  );
}

export default ContinueButton;
```

The icon supplements the visible word. For an icon-only button, supply an accessible name and ensure that the purpose is clear. Chapter 017 explains icon selection and accessible naming in more detail.

## 9. How styles are provided

Ant Design's current React components include their component styles through the library's styling system. In the basic Vite example, the component imports are enough to show the standard component appearance. The exact styling setup can depend on your Ant Design version and project configuration.

Do not add an old stylesheet import from an unrelated tutorial without checking the version. Some older examples use style imports that differ from newer releases. Chapter 011 explains style loading and reset behavior, and Chapter 013 explains design tokens and theme customization.

If a component appears unstyled:

1. Confirm the package installation completed successfully.
2. Check the import path and spelling in `App.jsx`.
3. Check the terminal and browser console for errors.
4. Check the styling guidance for the installed Ant Design version.
5. Confirm that another stylesheet is not overriding component styles.

## 10. Build to verify the imports

Run a production build:

```powershell
npm run build
```

If it succeeds, Vite can resolve the project imports and create a production bundle. If it fails with a missing package message, confirm that you installed the package in this project folder. If it reports an unknown export, check the component name and the API for the installed version.

## 11. Common questions

### Is `antd` the same package as `@ant-design/icons`?

No. `antd` contains the React UI components. `@ant-design/icons` contains the icon components. They are separate packages and can be installed together.

### Do I need to install the icon package if I only use text buttons?

No. Install the icon package when the project needs its icons. You can add it later with npm.

### Does installing the package automatically change my app?

No. Installation makes the package available. You still import and render the components in your React code.

### Should I manually add the dependency to `package.json`?

Use `npm install` for a normal install. npm updates `package.json` and `package-lock.json` consistently.

### Why should `package-lock.json` be committed?

It records the resolved dependency tree, making installs more consistent across machines. Commit it together with the package change.

### Can an Ant Design 5 icon package be combined with Ant Design 6?

Do not assume so. The official migration guide says the icon package major should be upgraded to 6 for `antd` 6 and warns that `@ant-design/icons` 6 is not compatible with `antd` 5. Match versions according to the official guidance.

### Where should the install command be run?

Run it in the React project root, the folder containing the `package.json` that should receive the dependency.

### Why does my browser show a blank page after the import?

Look for the first error in the browser console and Vite terminal. A misspelled component import, incomplete package install, or syntax error can prevent React from rendering.

### Does the icon communicate the button action by itself?

Not always. Use clear visible text when practical. For an icon-only control, add an accessible name such as `aria-label="Open settings"` and make sure the control's purpose is clear in context.

## 12. Practice with answers

### Exercise 1: Install and verify

Install `antd` and `@ant-design/icons`, then run the npm list command. Which files should show the project dependency change?

**Answer:** `package.json` should list the dependencies, and `package-lock.json` should record the resolved packages. `node_modules` contains the installed files locally but is normally not committed.

### Exercise 2: Read an import

What does this line provide to the current file?

```jsx
import { Button } from 'antd';
```

**Answer:** It makes the `Button` export from the installed `antd` package available in this file so JSX can render `<Button>`.

### Exercise 3: Add a useful icon

You add a search icon to a button. The button has no visible text. What additional information should you add?

**Answer:** Give the button an accessible name such as `aria-label="Search projects"`. If the context is not obvious, consider visible text or a tooltip too.

### Exercise 4: Resolve a version mismatch

The project uses `antd` 6, but a tutorial instructs you to install `@ant-design/icons` 5. What should you do?

**Answer:** Do not copy the instruction blindly. Check the official compatibility guidance for the installed `antd` version. The current migration guidance for version 6 calls for `@ant-design/icons` 6 or later and says icons 6 is not compatible with `antd` 5.

### Exercise 5: Diagnose a missing module

Vite reports that it cannot resolve the `antd` import. Name two checks.

**Answer:** Confirm that `antd` is listed in this project's `package.json`, and confirm that `npm install antd` was run from the project root. Then check the exact import spelling and terminal output.

## Chapter recap

- Install `antd` in the React project folder.
- Install `@ant-design/icons` separately when the project needs its icons.
- Let npm update `package.json` and `package-lock.json`.
- Check compatibility when selecting explicit major versions.
- Import components from `antd` and icons from `@ant-design/icons`.
- A package install makes components available, but your React code still needs to render and connect them.
- Check the style setup and API guidance for the installed major version.

## References

- [Ant Design of React: introduction and installation](https://ant.design/docs/react/introduce/)
- [Ant Design React: getting started](https://ant.design/docs/react/getting-started/)
- [Ant Design: customize theme and styling](https://ant.design/docs/react/customize-theme/)
- [Ant Design: migration from version 5 to version 6](https://ant.design/docs/react/migration-v6/)
- [Ant Design icons package](https://github.com/ant-design/ant-design-icons)
- [npm: Installing a package](https://docs.npmjs.com/cli/v11/commands/npm-install)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./006-create-a-react-app-with-vite.md">Previous: Create a React App with Vite</a></td>
      <td align="right"><a href="./008-build-your-first-ant-design-screen.md">Next: Build Your First Ant Design Screen</a></td>
    </tr>
  </tbody>
</table>

<hr>
