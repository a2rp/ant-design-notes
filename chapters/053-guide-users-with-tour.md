# 053 - Guide Users with Tour

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./052-handle-empty-results-and-use-result-watermark-and-qrcode.md">Previous: Handle Empty Results and Use Result, Watermark, and QRCode</a></td>
      <td align="right"><a href="./054-design-feedback-and-confirmation-patterns.md">Next: Design Feedback and Confirmation Patterns</a></td>
    </tr>
  </tbody>
</table>

<hr>



Tour places a short sequence of guide cards around interface elements. It can introduce a page or explain a new feature. A tour should help someone complete a task, remain optional, and not replace clear labels or good defaults.

## Learning goals

- Define Tour steps and target elements.
- Control whether the tour is open and which step is active.
- Close or finish the tour and remember the user's choice appropriately.
- Handle missing targets and responsive layouts.
- Keep instructions brief and actions useful.
- Make the walkthrough optional and keyboard accessible.

## 1. Define steps with targets

Each step can have a title, description, target, placement, and optional cover. The target can be an element or a function that returns the element.

```jsx
const steps = [
  {
    title: 'Search your workspace',
    description: 'Find projects and people from one place.',
    target: () => document.querySelector('#workspace-search'),
    placement: 'bottom',
  },
  {
    title: 'Create a project',
    description: 'Start a project and invite your team.',
    target: () => document.querySelector('#create-project'),
    placement: 'left',
  },
  {
    title: 'Review activity',
    description: 'See recent changes across the workspace.',
    target: () => document.querySelector('#recent-activity'),
  },
];
```

Give target elements stable IDs or refs. Ensure every target exists when its step is active. If a target is not available, decide whether to skip the step, use a center step with no target, or wait for the element to render. A tour pointing at `null` can display at the center, but that may not teach the intended interaction.

## 2. Control open state and current step

```jsx
function WorkspacePage() {
  const [tourOpen, setTourOpen] = useState(false);
  const [currentStep, setCurrentStep] = useState(0);

  const finishTour = () => {
    setTourOpen(false);
    setCurrentStep(0);
    localStorage.setItem('workspace-tour-seen', 'true');
  };

  return (
    <>
      <Button onClick={() => setTourOpen(true)}>Show page tour</Button>
      <Tour
        open={tourOpen}
        current={currentStep}
        steps={steps}
        onChange={setCurrentStep}
        onClose={() => setTourOpen(false)}
        onFinish={finishTour}
      />
      <WorkspaceContents />
    </>
  );
}
```

`current` and `open` are controlled here. Keep the state update in the callbacks so the visible step stays synchronized. The documented `onChange` reports a step index; check the callback details for the installed version if customizing navigation.

## 3. Keep the tour optional

Offer a “Show tour” or “Help” action that can reopen the guide. Do not force the tour to open on every visit. If showing it once, remember that choice only where appropriate and provide a way to replay it. For server-rendered apps, read browser storage after mount rather than directly during server rendering.

Store only the minimum preference needed, such as whether the tour was dismissed. Do not infer that the person has learned the feature just because they clicked Finish.

## 4. Write useful step content

Each step should explain one thing and state what a control does. Use short titles and one or two sentences. Keep important instructions on the actual page as labels or help text as well, so they remain available after the tour.

Bad: “This is a button.”  
Better: “Create a project, then invite teammates from its overview.”

Avoid more steps than needed. A short walkthrough for a primary task is usually easier to finish than a tour of every icon on the page.

## 5. Account for responsive layouts and dynamic targets

An element may move or disappear at a breakpoint. Define target functions that resolve the current visible element, or provide a responsive step that does not depend on a hidden control. When a step changes, allow the tour to scroll the target into view if supported.

If routes change during a tour, ensure the next target is mounted before advancing. A tour that moves to a page where its next target is missing will confuse people. It may be better to use one tour per route.

## 6. Interaction and keyboard behavior

Keep the step controls reachable by keyboard. Make the close button clear and ensure Escape behavior matches the expected interaction. If the highlighted area should remain interactive, do not disable interaction on it. `disabledInteraction` can prevent interaction in the highlighted area when appropriate, but it may block users from trying the control being explained.

Do not make the mask impossible to dismiss unless there is a strong, temporary reason. A tour is guidance, not a required wizard.

## 7. Measure usefulness without blocking the user

If measuring completion, treat it as an interaction metric rather than proof that someone understood the interface. Watch for repeated dismissals or users who cannot advance. Keep the product usable when the tour is skipped or disabled.

## Common questions

### What should a Tour target return?

It should return the actual DOM element to highlight, or `null` when a centered step is intended. Use a stable ID or ref and ensure it exists when needed.

### Should the tour open automatically on every page load?

No. If it appears automatically for first use, keep it optional, remember dismissal appropriately, and provide a way to reopen it.

### What if a target is hidden on mobile?

Use a target that resolves to the visible mobile control, create a suitable mobile step, or skip the step. Do not point to a hidden desktop element.

### Should a tour disable the highlighted control?

Only if the user must not operate it before completing the explanation. Otherwise, allowing interaction can help users learn by doing.

### Can a Tour replace labels and help text?

No. Tour content disappears. Keep essential labels and instructions in the regular interface.

## Practice questions with answers

1. **A tour step points to a search box that is conditionally rendered. How can it find the current element?**  
   Use a target function that resolves the visible element when the step activates, and ensure the search control has mounted.

2. **A user dismisses the tour. How should they see it later?**  
   Provide an explicit “Show tour” action in Help or page controls.

3. **A mobile breakpoint replaces a desktop button. What should the corresponding Tour step do?**  
   Resolve the mobile button, show a mobile-specific step, or skip the step. It should not target a hidden element.

4. **A tour has twelve steps covering every icon. What is a better approach?**  
   Keep only the steps needed for a key task and leave secondary controls to persistent labels or help.

5. **Does finishing the tour prove the person understood the workflow?**  
   No. It only records that they reached or chose the finish action. Keep the interface usable and evaluate task success separately.

## Key takeaways

- Tour steps need real, stable targets that exist when shown.
- Keep tours short, optional, dismissible, and replayable.
- Handle responsive and route-specific targets deliberately.
- Let users interact with highlighted controls when that supports learning.
- Keep essential instructions in the interface after the tour ends.

## References

- [Ant Design Tour](https://ant.design/components/tour/)
- [Ant Design Button](https://ant.design/components/button/)
- [MDN: `Element.scrollIntoView`](https://developer.mozilla.org/en-US/docs/Web/API/Element/scrollIntoView)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./052-handle-empty-results-and-use-result-watermark-and-qrcode.md">Previous: Handle Empty Results and Use Result, Watermark, and QRCode</a></td>
      <td align="right"><a href="./054-design-feedback-and-confirmation-patterns.md">Next: Design Feedback and Confirmation Patterns</a></td>
    </tr>
  </tbody>
</table>

<hr>
