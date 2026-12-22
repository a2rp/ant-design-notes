# 005 - Prepare the Development Environment

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./004-review-html-css-javascript-and-react-foundations.md">Previous: Review HTML, CSS, JavaScript, and React Foundations</a></td>
      <td align="right"><a href="./006-create-a-react-app-with-vite.md">Next: Create a React App with Vite</a></td>
    </tr>
  </tbody>
</table>

<hr>



## What you will learn

After this chapter, you will know how to prepare a computer for the React and Ant Design examples. You will be able to:

- Identify the tools needed for the course.
- Install or check Node.js and npm.
- Open a terminal in the correct project folder.
- Verify the tools from the command line.
- Recognize common setup problems and fix the simple ones.
- Keep project dependencies local to the project.

The instructions use Windows examples because the commands are common on Windows, but the main ideas apply to macOS and Linux too.

## 1. Tools you need

### A code editor

Use an editor that can open a project folder, edit JavaScript and JSX, and show a built-in terminal. A code editor is where you write and inspect files such as `src/App.jsx` and `package.json`.

### A modern web browser

The browser displays your application. Its developer tools help inspect the page, view console errors, check network requests, and test screen sizes.

### Node.js

Node.js is a JavaScript runtime. It lets your computer run JavaScript tools used during development, including Vite and npm. Node.js is not the same thing as the browser. Your React application is normally displayed in the browser, while Node.js runs the development tooling.

### npm

npm is the package manager normally installed with Node.js. It can install project packages, update the dependency record, and run scripts declared in `package.json`.

### A terminal

A terminal accepts commands such as `node --version` and `npm install`. On Windows, you can use PowerShell, Windows Terminal, or an editor's integrated terminal. The commands in this lesson work in PowerShell.

## 2. Install Node.js and npm

Get Node.js from the official [Node.js download page](https://nodejs.org/en/download). For a learning project, choose a currently supported LTS release unless the project or tool specifically requires another release. The Node.js installer includes npm.

The best installation method can depend on your operating system and whether you need to switch Node.js versions between projects. A version manager is useful when different projects require different versions. On Windows, npm's installation guide lists options such as a Windows version manager. If you only need one system-wide version, the official installer is a straightforward choice.

After installation, close old terminal windows and open a fresh one. This allows the terminal to reload its environment and find the new commands.

Check both tools:

```powershell
node --version
npm --version
```

You should see a version number for each command, for example `v24.24.0` and a version number for npm. The exact output changes over time. It does not need to match this example exactly. Use versions supported by the tools in your project.

### Check a tool requirement

Build tools publish their supported Node.js ranges. At the time these notes were checked, Vite's getting-started guide required Node.js `20.19+` or `22.12+`. A newer Vite release or a React template may require a higher version. Always check the current Vite guide and the terminal warning instead of assuming an old version still works.

To compare your version with a tool requirement:

1. Run `node --version` in the project terminal.
2. Open the current tool's official installation guide.
3. Check the required version range.
4. If the version is too old, install a supported version and restart the terminal.

## 3. Open the correct project folder

Commands such as `npm install` read files from the current folder. Before running a project command, confirm that the terminal is inside the project root, the folder containing `package.json`.

In PowerShell, move into a folder with `Set-Location` or `cd`:

```powershell
Set-Location 'D:\projects\ant-design-practice'
```

Check your current folder:

```powershell
Get-Location
```

List the folder contents:

```powershell
Get-ChildItem
```

After the Vite project is created in Chapter 006, you should see files such as `package.json`, `index.html`, and a `src` folder. If `package.json` is not present, you may be in the wrong folder.

## 4. Understand the project files you will see

| Item | Purpose |
| --- | --- |
| `package.json` | Project name, scripts, and declared packages |
| `package-lock.json` | The exact npm dependency tree chosen for this project |
| `node_modules/` | Installed package files on your computer |
| `index.html` | The browser document used by the Vite app |
| `src/` | React application source files |
| `public/` | Files served as static assets, such as a favicon |
| `vite.config.js` | Optional Vite configuration |

Usually, `node_modules/` is not committed to Git because it can be recreated from the package files with `npm install`. The lock file should usually be committed so other machines can reproduce the dependency versions selected for the project.

## 5. Learn the basic npm workflow

In a project folder, common npm commands include:

```powershell
npm install
npm run dev
npm run build
```

- `npm install` installs the packages declared for the project and updates the dependency lock when needed.
- `npm run dev` runs the project script named `dev`, usually starting a local development server.
- `npm run build` runs the script named `build`, usually creating optimized output for deployment.

The scripts are not magic commands built into every folder. They are entries in that project's `package.json`. To see which scripts exist, open the file and look for a `scripts` object, or run:

```powershell
npm run
```

## 6. Avoid installing every package globally

For a project dependency such as Ant Design, install the package in the project folder. A local dependency is recorded in `package.json` and can be installed again on another computer.

```powershell
npm install antd
```

Do not install `antd` globally to use it in the React app. Global packages are not the normal way to manage application libraries and can make one project depend on packages that are not recorded with it.

There are two common dependency types:

- **Dependencies** are packages the application needs to build or run.
- **Development dependencies** are packages used for development tasks, such as a build tool or linter.

npm records these groups separately in `package.json`. Chapters 006 and 007 will install project packages in the proper project folder.

## 7. Basic environment checks

Before starting a project, run these commands:

```powershell
node --version
npm --version
```

After creating or opening a Vite project, run:

```powershell
npm install
npm run
```

Confirm that:

- Node.js and npm both print version numbers.
- The terminal is in the project root.
- The project contains `package.json`.
- The scripts you need are listed by `npm run`.
- The installed Node.js version satisfies the build tool's requirements.

## 8. Troubleshooting common setup problems

### `node` or `npm` is not recognized

The terminal cannot find the command. First close and reopen the terminal. If the error remains, check that Node.js was installed and that its installation folder is on the system `PATH`. Reinstalling from the official installer can repair a missing installation. Avoid copying random executable files into the project folder as a workaround.

### The version shown is old after an upgrade

An old terminal may still have the previous environment. Open a new terminal and run the version command again. If several Node.js installations exist, the first matching folder on `PATH` may be selected. A version manager can help make the active version clear.

### npm commands run in the wrong folder

Run `Get-Location`, then `Get-ChildItem`. Move to the folder containing the intended `package.json` and retry the command. The command acts on the current folder, so do not run `npm install` from a parent folder by mistake.

### A package install reports a version conflict

Read the full error and identify which packages and versions it names. Check the compatibility notes in the relevant official documentation. Do not immediately delete the lock file or force an installation. First determine whether Node.js, React, and the component library versions are compatible.

### A command is still running

Some commands download and install many files. Give them time to finish and watch for the final success or error message. Do not start a second install in the same project folder while the first install is still changing its files.

### The terminal is unfamiliar

Use the editor's integrated terminal if that is easier. It is still a terminal and follows the same working-directory rules. You can also open PowerShell from the Start menu and navigate to the project folder with `Set-Location`.

## 9. Questions and answers

### Do I need Node.js to write React code?

You can write JavaScript without Node.js, but this course uses a build tool and npm packages. Node.js is needed to run that development tooling on your computer.

### Does Node.js display my React page?

Normally, your browser displays the page. Node.js runs development tools such as Vite, which serve and transform the application files during development.

### Is npm the same thing as Node.js?

No. Node.js is a JavaScript runtime. npm is a package manager distributed with the standard Node.js installation. They are related tools with different jobs.

### Should I use the newest version number I can find?

Use a currently supported release that satisfies your project's tool requirements. The newest release is not automatically the best choice for every project. Check the official Node.js and tool documentation.

### Is it safe to remove `package-lock.json` when installation fails?

Do not remove it as a first troubleshooting step. The lock file records the dependency tree. Inspect the error and package compatibility first. If a deliberate dependency change requires updating the lock, let npm regenerate it and review the change.

### Can two projects use different Node.js versions?

Yes. A version manager can select a version per project or terminal. This is useful when projects have different requirements. The project should document its required version when the team needs a specific one.

### Why do I need to know the current folder?

Commands that install packages or run project scripts act on the current folder. Knowing the folder prevents installing or changing packages in the wrong project.

## 10. Practice with answers

### Exercise 1: Check the tools

Run `node --version` and `npm --version`. What should happen?

**Answer:** Each command should print a version number. If the command is not found, install or repair Node.js, reopen the terminal, and check again.

### Exercise 2: Find the project root

You opened a terminal and see a `src` folder, but no `package.json`. Is that definitely the project root?

**Answer:** Probably not. Vite projects normally keep `package.json` in the project root. Move up or into the correct folder and inspect its contents before running npm commands.

### Exercise 3: Choose a package location

Should `antd` be installed globally or in the React project's folder?

**Answer:** Install it in the React project's folder with npm. This records it as a project dependency so the project can be installed elsewhere.

### Exercise 4: Interpret the tools

Which tool runs the JavaScript development command, and which tool shows the page?

**Answer:** Node.js runs the development tooling, such as Vite. The browser shows the React page served by that tooling.

### Exercise 5: Check a Vite requirement

Your Vite guide says your Node.js version is too old. What is the safe sequence?

**Answer:** Read the current official requirement, install a supported Node.js version using an appropriate installer or version manager, open a fresh terminal, confirm `node --version`, then return to the project and retry the command.

## Chapter recap

- The editor, browser, terminal, Node.js, and npm each have different roles.
- Check Node.js and npm versions before working on a project.
- Run npm commands from the folder containing the intended `package.json`.
- Install application packages locally in the project.
- Use the current tool documentation for version requirements because requirements can change.
- Diagnose the error before deleting lock files or forcing an installation.

## References

- [Node.js downloads](https://nodejs.org/en/download)
- [npm: Downloading and installing Node.js and npm](https://docs.npmjs.com/downloading-and-installing-node-js-and-npm)
- [npm: Try the latest stable version of Node.js](https://docs.npmjs.com/try-the-latest-stable-version-of-node/)
- [Vite: Getting started and requirements](https://vite.dev/guide/)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./004-review-html-css-javascript-and-react-foundations.md">Previous: Review HTML, CSS, JavaScript, and React Foundations</a></td>
      <td align="right"><a href="./006-create-a-react-app-with-vite.md">Next: Create a React App with Vite</a></td>
    </tr>
  </tbody>
</table>

<hr>
