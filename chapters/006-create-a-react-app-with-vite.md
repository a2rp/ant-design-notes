# 006 - Create a React App with Vite

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./005-prepare-the-development-environment.md">Previous: Prepare the Development Environment</a></td>
      <td align="right"><a href="./007-install-ant-design-and-the-icon-package.md">Next: Install Ant Design and the Icon Package</a></td>
    </tr>
  </tbody>
</table>

<hr>



## What you will learn

In this chapter, you will:

- Create a React project with Vite.
- Understand the commands that create, install, and run the project.
- Recognize the important files in the generated project.
- Start and stop the local development server.
- Make a small React change and see it update in the browser.
- Build and preview the project for production.

This chapter uses JavaScript. A TypeScript variant is explained near the end.

## 1. What are Vite and a scaffold?

Vite is a development server and build tool for modern web projects. During development it serves files and updates the browser as you edit. It also provides a build command that prepares files for deployment.

A scaffold is a starter project generated with a standard set of files and scripts. The React template gives you a working starting point so you do not have to create every configuration file by hand.

The scaffold is not your finished application. It contains starter content that you will replace or extend as you learn.

## 2. Create the project

First, open a terminal in the parent folder where you want the project to live. For example, if you want a folder named `ant-design-practice` inside `D:\projects`, move to the parent folder:

```powershell
Set-Location 'D:\projects'
```

Use npm to create a Vite React project:

```powershell
npm create vite@latest ant-design-practice -- --template react
```

Read the command in parts:

- `npm create` runs a project generator package.
- `vite@latest` asks npm to use the latest Vite scaffolding tool available at the time.
- `ant-design-practice` is the new project folder name.
- `--` passes the following options to the Vite generator.
- `--template react` selects the JavaScript React template.

When npm asks permission to install the project generator, confirm if you want to continue. The generator may also show prompts for options. Follow them and keep the React JavaScript template selected.

You can also use the interactive generator:

```powershell
npm create vite@latest
```

Then enter a project name and select **React** and **JavaScript** from the menus.

### Use a name that is safe for package tooling

Project folder names should be simple, lowercase, and use hyphens instead of spaces. For example, `ant-design-practice` is easier to use in terminal commands and package metadata than `My Ant Design Project`.

## 3. Install the project dependencies

Move into the new project folder and install the packages listed in `package.json`:

```powershell
Set-Location '.\ant-design-practice'
npm install
```

The first command changes the terminal's current folder. The second downloads and installs the dependencies into `node_modules`. It also creates or updates `package-lock.json` so the selected dependency versions are recorded.

Do not run `npm install` from the parent folder by accident. Confirm the current location if you are unsure:

```powershell
Get-Location
Get-ChildItem
```

You should see `package.json` in the current folder.

## 4. Start the development server

Run the development script:

```powershell
npm run dev
```

Vite prints a local address in the terminal, usually similar to:

```text
Local: http://localhost:5173/
```

Open the displayed address in a browser. The exact port can change if the default port is already in use, so use the address printed by Vite.

Keep the terminal running while you work. When you edit a project file and save it, Vite updates the browser. This development behavior is commonly called hot module replacement. To stop the server, return to the terminal and press `Ctrl+C`.

## 5. Understand the generated files

The exact template can change, but a JavaScript React project commonly includes files like these:

```text
ant-design-practice/
├── node_modules/
├── public/
├── src/
│   ├── assets/
│   ├── App.css
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── .gitignore
├── index.html
├── package-lock.json
├── package.json
└── vite.config.js
```

| File or folder | What it is for |
| --- | --- |
| `src/App.jsx` | The starter React application component |
| `src/main.jsx` | The browser entry file that mounts the React app |
| `src/index.css` | Starter global CSS, if included by this template |
| `src/App.css` | Starter component styles, if included |
| `src/assets/` | Source assets imported into the application |
| `public/` | Static files copied or served without a source import |
| `index.html` | The document that contains the application mount point |
| `package.json` | Project scripts and declared dependencies |
| `package-lock.json` | Exact dependency resolution for npm |
| `vite.config.js` | Optional configuration for Vite |
| `node_modules/` | Locally installed package contents |

Some Vite versions or template updates may change the file names, sample assets, or configuration format. The key idea stays the same: `index.html` provides the page document, `main.jsx` starts React, and `App.jsx` describes the application interface.

## 6. Follow how React starts

Open `index.html`. It contains an element where the application is mounted and a script reference to the source entry file. A simplified version looks like this:

```html
<div id="root"></div>
<script type="module" src="/src/main.jsx"></script>
```

The `main.jsx` file finds the element with the id `root` and asks React to render the `App` component into it. A typical entry file looks like:

```jsx
import { createRoot } from 'react-dom/client';
import App from './App.jsx';

createRoot(document.getElementById('root')).render(<App />);
```

The actual starter may import a stylesheet or wrap `<App />` in `StrictMode`. The important sequence is:

1. The browser loads `index.html`.
2. The module script loads `src/main.jsx`.
3. `main.jsx` imports the root React component.
4. React renders the component inside `#root`.

## 7. Make a small change

Open `src/App.jsx` and replace its starter content with a simple component:

```jsx
function App() {
  return (
    <main>
      <h1>Ant Design practice</h1>
      <p>This React app is running with Vite.</p>
    </main>
  );
}

export default App;
```

Save the file and look at the browser. The heading and paragraph should appear. If the page does not update, confirm that:

- The Vite terminal is still running.
- You edited the file inside this project folder.
- The browser is open at the address printed by Vite.
- The terminal and browser do not show a syntax error.

This simple page does not use Ant Design yet. Chapter 007 installs the library, then Chapter 008 adds its first components.

## 8. Read the scripts in `package.json`

Open `package.json` and find the `scripts` object. A Vite React project commonly includes:

```json
{
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  }
}
```

These script names are used with npm:

```powershell
npm run dev
npm run build
npm run preview
```

- `dev` starts the development server.
- `build` creates a production build, usually in the `dist` folder.
- `preview` serves the built files locally so you can inspect them.

You generally run `npm run preview` after a successful build:

```powershell
npm run build
npm run preview
```

The preview server is for checking the local production build. It does not publish the site on the internet.

## 9. Build the project

To check that the starter can be built, run:

```powershell
npm run build
```

If the command succeeds, Vite prints a summary and creates production files in `dist`. If it fails, read the first useful error and its file location. Common causes include a missing closing JSX tag, a misspelled import path, or a missing package.

Do not copy the `dist` folder into `src`. The source code is maintained in `src`, and `dist` is generated by the build command.

## 10. TypeScript option

If you prefer TypeScript, choose the React TypeScript template when using the interactive generator. The command-line template is commonly selected with:

```powershell
npm create vite@latest ant-design-practice -- --template react-ts
```

The TypeScript template uses `.tsx` for files containing JSX and adds TypeScript configuration. The rest of the Vite workflow is similar. This course's primary examples use JavaScript so that the component behavior is easier to focus on. TypeScript readers can translate the examples into `.tsx` and add types as needed.

## 11. Common questions

### Do I need to install Vite globally?

No. The project generator creates a project that declares Vite as a project dependency. Use the scripts in `package.json` or `npx` for project-local tools.

### Why does the command have two dashes before `--template`?

The first `--` tells npm to pass the rest of the arguments to the Vite generator. The generator then receives `--template react` and selects the React template.

### What is the difference between `npm run dev` and `npm run build`?

`npm run dev` starts a development server for editing and testing. `npm run build` creates optimized files for production. They serve different stages of the workflow.

### Does the local address mean that my app is published online?

No. An address such as `http://localhost:5173/` is available from your computer while the development server is running. It is not a public deployment.

### Why is there a `node_modules` folder?

It contains the files for packages installed in the project. npm can recreate it from the project dependency files. It is normally ignored by Git.

### Should I delete the Vite starter styles now?

Not in this chapter. First understand how the app runs. Later setup chapters decide which starter CSS should be removed or replaced for the Ant Design examples.

### Can the Vite port be different from 5173?

Yes. If the default port is busy, Vite may use another available port. Open the URL printed in the terminal.

### Does `npm run preview` deploy my application?

No. It serves the production build on your local computer for inspection. A separate hosting or deployment step is needed to make the app public.

## 12. Practice with answers

### Exercise 1: Create and run the project

Create the JavaScript React project with the commands from this chapter. Which command starts the browser development workflow?

**Answer:** Run `npm run dev` from the project root. Open the local address shown by Vite.

### Exercise 2: Trace the startup files

Which file does the browser load first, which file starts React, and which file usually contains the root component?

**Answer:** The browser loads `index.html`. Its module script loads `src/main.jsx`, which starts React and renders the root component. The root component is commonly in `src/App.jsx`.

### Exercise 3: Find the development command

Where does npm find the command for `npm run dev`?

**Answer:** npm reads the `dev` entry in the `scripts` object inside the current project's `package.json`.

### Exercise 4: Explain build and preview

What do `npm run build` and `npm run preview` do?

**Answer:** The build command creates production files in `dist`. The preview command serves those built files locally so you can inspect the production output. Preview does not publish the app online.

### Exercise 5: Diagnose a blank page

The terminal says Vite is running, but your browser is blank. What should you check first?

**Answer:** Check that the browser is using Vite's printed URL, the correct project server is running, the edited `App.jsx` exports a component, and the browser console and terminal show no import or syntax errors.

## Chapter recap

- Vite provides the local development server and production build process.
- The React template creates a starter project with files and scripts.
- Run commands from the project root where `package.json` lives.
- `index.html` loads `main.jsx`, and `main.jsx` renders the root React component.
- `npm run dev` starts development, `npm run build` creates output, and `npm run preview` inspects that output locally.
- The Vite starter is a foundation, not a finished Ant Design application.

## References

- [Vite: Getting started](https://vite.dev/guide/)
- [Vite: Using React](https://vite.dev/guide/)
- [React: Quick start](https://react.dev/learn)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./005-prepare-the-development-environment.md">Previous: Prepare the Development Environment</a></td>
      <td align="right"><a href="./007-install-ant-design-and-the-icon-package.md">Next: Install Ant Design and the Icon Package</a></td>
    </tr>
  </tbody>
</table>

<hr>
