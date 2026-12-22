# 063 - Test Components and User Flows

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./062-connect-forms-to-apis-and-asynchronous-data.md">Previous: Connect Forms to APIs and Asynchronous Data</a></td>
      <td align="right"><a href="./064-improve-performance-and-bundle-size.md">Next: Improve Performance and Bundle Size</a></td>
    </tr>
  </tbody>
</table>

<hr>



Component tests should verify what a person can observe and do, not Ant Design's private DOM structure. A useful test checks the accessible interface, the user's action, and the resulting outcome. This keeps tests meaningful when internal markup changes during a library update.

## Learning goals

- Query controls by accessible role and name.
- Test form validation, pending, success, and failure behavior.
- Test overlays without depending on private DOM structure.
- Combine component tests with browser and manual checks.

## Choose a test setup

For a Vite React project, Vitest can run tests and use `jsdom` for browser-like DOM behavior. React Testing Library renders components and provides queries that follow accessibility semantics. `user-event` simulates higher-level user interactions. Install the tools as development dependencies and follow their current setup instructions for your project.

Configure the test environment and a setup file that imports `@testing-library/jest-dom/vitest` so assertions such as `toBeInTheDocument` are available. Keep tests close to the component or in a dedicated tests directory according to the repository's convention.

## Test through roles and names

Prefer `getByRole`, `getByLabelText`, and visible text over implementation-specific class selectors. For example, an Ant Design form can be tested by its label and button name:

```jsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { describe, expect, it, vi } from 'vitest';
import { ProjectForm } from './ProjectForm';

describe('ProjectForm', () => {
  it('submits a project name', async () => {
    const user = userEvent.setup();
    const onSubmit = vi.fn();

    render(<ProjectForm onSubmit={onSubmit} />);

    await user.type(screen.getByRole('textbox', { name: 'Project name' }), 'Northstar');
    await user.click(screen.getByRole('button', { name: 'Create project' }));

    expect(onSubmit).toHaveBeenCalledWith({ name: 'Northstar' });
  });
});
```

Use `findBy...` when content appears asynchronously, and `queryBy...` when asserting an element is absent. Avoid arbitrary sleeps; wait for the observable condition instead.

## Test validation and error recovery

Test required and invalid input, successful submission, pending state, and request failure. Verify the user sees a useful message and entered values remain after failure. If validation focuses an invalid field or shows a summary, test that behavior. Avoid checking internal Form store fields unless they are part of a deliberate public contract.

Mock the API boundary rather than mocking Ant Design internals. A deferred promise can let a test assert the loading state before resolving. Always await user interactions and asynchronous assertions.

## Test overlays and portals

Modal, Drawer, Dropdown, Tooltip, and some menus may render in a portal outside the component's immediate DOM subtree. Testing Library's `screen` queries search the document, making them suitable for these components. Open the overlay by an actual user action, then test its accessible dialog or menu behavior. Verify close behavior, focus return, and the action that should occur on confirmation.

Do not assert generated class names or exact wrapper nesting. For a confirmation dialog, test that clicking Cancel keeps the record and clicking the named destructive confirmation removes it. For a menu, test menu items by role and visible name.

## Test route flows and tables

For routing, render the app with an in-memory router and navigate through links as a user would. Verify the destination heading and selected navigation state. Test query-driven filters by changing the control and checking both the visible results and the URL where that is part of the contract.

For a table, test column headings, visible records, sorting or filtering actions, pagination, and empty results. Avoid snapshotting the whole table if one small behavior is the real requirement. Add a small number of focused tests around the user's core tasks.

## Know what unit tests cannot prove

JSDOM does not reproduce every browser behavior. It cannot reliably verify actual responsive layout, pointer geometry, all focus behavior, browser date pickers, or screen reader output. Use browser-level tests for critical end-to-end flows, and manual review for layout and assistive technology. Keep a sensible testing pyramid: many focused component tests, fewer end-to-end scenarios for important journeys.

Ant Design may emit warnings when a test omits a required provider or renders a component in an unsupported context. Add the real provider needed by the component, such as `ConfigProvider`, or mock only external services. Do not silence warnings globally until you understand them.

### Common questions

**Should I test Ant Design's generated CSS classes?** Usually no. Test roles, labels, visible content, and outcomes. Class names and internal markup can change without changing user behavior.

**How should I test a modal that renders outside its parent?** Query with Testing Library's `screen` after opening it. Portals still render in the document.

**Are snapshots enough?** No. A snapshot can show broad markup changes but does not prove that a user can complete an action. Prefer focused behavioral assertions.

**Do component tests prove mobile responsiveness?** No. Use real browser viewport tests or manual checks to verify layout at mobile widths.

## Key takeaways

- Query controls by accessible role, label, and name, then interact with them as users do.
- Cover success, validation, loading, failure, empty, and recovery states that matter.
- Test portal-based overlays through the document and avoid private DOM assertions.
- Combine component tests with browser and manual checks for layout and assistive technology.

## References

- [Testing Library: Guiding Principles](https://testing-library.com/docs/guiding-principles/)
- [Testing Library: React Testing Library](https://testing-library.com/docs/react-testing-library/intro/)
- [Testing Library: user-event](https://testing-library.com/docs/user-event/intro/)
- [Vitest: Testing React](https://vitest.dev/guide/)
- [Ant Design Testing](https://ant.design/docs/blog/testing)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./062-connect-forms-to-apis-and-asynchronous-data.md">Previous: Connect Forms to APIs and Asynchronous Data</a></td>
      <td align="right"><a href="./064-improve-performance-and-bundle-size.md">Next: Improve Performance and Bundle Size</a></td>
    </tr>
  </tbody>
</table>

<hr>
