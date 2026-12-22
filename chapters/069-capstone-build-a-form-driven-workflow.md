# 069 - Capstone: Build a Form-Driven Workflow

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./068-capstone-build-a-responsive-admin-dashboard.md">Previous: Capstone: Build a Responsive Admin Dashboard</a></td>
      <td align="right"><a href="./070-practice-exercises-and-solutions.md">Next: Practice Exercises and Solutions</a></td>
    </tr>
  </tbody>
</table>

<hr>



This capstone builds a four-step onboarding and plan selection flow using Ant Design Form, Steps, Radio, Select, Alert, and Result. It demonstrates client-side interaction only. No account is created, no payment is taken, and no information is sent to a server.

## Learning goals

- Model a multi-step workflow with one clear form state.
- Validate fields before advancing between steps.
- Review and edit values without losing entered data.
- Make the demo completion state and limitations explicit.

## Define the user journey and data

Create four steps:

1. Account: name and email.
2. Team: organization name, team size, and invite email addresses.
3. Plan: select a demo plan and billing period.
4. Review: inspect the values and make corrections.

Decide which data is required, what can be skipped, and how users return to earlier steps. Keep the form values in one `Form` instance so changing steps does not create separate competing state stores. If data should survive a refresh, explain the storage choice and avoid storing sensitive payment data in browser storage.

## Build a responsive page shell

Use a centered content container, a clear heading, a short explanation, and a progress indicator. At narrow widths, stack the step labels and form content instead of squeezing text into a horizontal row. Give the form a visible title and preserve a predictable place for validation feedback.

Use Ant Design `Steps` to show the current stage. For step descriptions, keep labels short and do not rely on color alone. Consider whether completed steps can be clicked directly. If earlier data must be valid first, expose only the navigation that the workflow can safely support.

## Model form fields and validation

Use one Ant Design `Form` and place fields in step-specific components. Give each `Form.Item` a stable `name`, visible label, and useful rule. Browser-level validation can improve guidance, but the server must validate again in a real application.

```jsx
import { Form, Input } from 'antd';

export function AccountStep() {
  return (
    <>
      <Form.Item
        label="Full name"
        name="fullName"
        rules={[{ required: true, message: 'Enter your full name.' }]}
      >
        <Input autoComplete="name" />
      </Form.Item>
      <Form.Item
        label="Work email"
        name="email"
        rules={[
          { required: true, message: 'Enter your email address.' },
          { type: 'email', message: 'Enter a valid email address.' },
        ]}
      >
        <Input autoComplete="email" type="email" />
      </Form.Item>
    </>
  );
}
```

Avoid custom validation that gives a different answer than the visible instructions. Preserve field values when users move between steps. For optional team invitations, use `Form.List` and explain how to add or remove an address.

## Validate before moving forward

When Continue is selected, validate only the fields for the current step. `form.validateFields` can receive the current step's field names. If validation fails, remain on the same step and let Form show the relevant errors. Focus the first invalid field or otherwise make the error location clear.

```jsx
const stepFields = [
  ['fullName', 'email'],
  ['organization', 'teamSize'],
  ['plan', 'billingPeriod'],
];

async function continueToNextStep() {
  try {
    await form.validateFields(stepFields[currentStep]);
    setCurrentStep((step) => Math.min(step + 1, stepFields.length));
  } catch {
    // Form displays field feedback; stay on the current step.
  }
}
```

Keep navigation disabled or guarded while a real save request is pending. A Back action should not erase valid data. On the final Review step, display a summary from the same Form instance and provide an edit action that returns to the relevant step.

## Select a plan and calculate a demonstration total

Use Radio cards or `Radio.Group` for a small set of mutually exclusive plans. Add a clearly labeled monthly/yearly control. Derive the displayed total from the plan and billing period instead of storing both a selection and a separately synchronized total. State the currency and billing interval. If the price is sample content, label it as a demo.

Do not call a button "Pay" when it does not process a payment. Use a truthful final action such as "Complete demo setup". Never collect real card numbers in a static portfolio flow.

## Review and completion

Show the exact values users entered, formatting dates and plan details consistently. Use a heading for the review section and make each edit action descriptive, such as "Edit team details". On completion, show a confirmation that says the demonstration is finished and explicitly says no account or payment was created.

If the user chooses Edit from the review page, keep the previous values and return to that step. After returning to review, the summary should reflect the changed values. Add a start-over action only if its destructive effect is clear.

## Make the workflow accessible and responsive

Associate labels with inputs, announce validation errors, keep focus visible, and ensure Back and Continue work with a keyboard. Do not communicate progress by color alone. Test long names, narrow screens, zoom, and browser autofill. Ensure mobile buttons are large enough to activate and the review content wraps without horizontal overflow.

## Test the journey

- Continue with missing required fields and confirm the step does not advance.
- Enter invalid and valid email values.
- Complete each step and confirm values persist when navigating Back.
- Change plan and billing period and verify the calculated demo amount.
- Edit each review section and confirm the summary updates.
- Complete the flow and verify the no-account/no-payment explanation.
- Test keyboard operation, narrow layout, refresh behavior, and any chosen persistence.

### Common questions

**Should I use one Form or one Form per step?** One Form instance is often simplest when values must persist across steps and appear together in the review. Separate forms can work, but require deliberate state transfer and validation coordination.

**Should Continue validate every field in the workflow?** Usually validate the current step first. Validate the complete form again before a real submission because data may have changed or server rules may differ.

**Should the demo save onboarding information to local storage?** Only if persistence is a requirement and clearly explained. Avoid storing sensitive information. An in-memory demo is safer and simpler for a portfolio flow.

**Can the review screen be edited directly?** It can, but dedicated edit actions that return to the source step are easier to understand and preserve the same validation flow.

## Completion checklist

- Four steps have clear progress and truthful labels.
- Each step validates the fields it owns and preserves entered values.
- Review content is accurate and offers clear edit actions.
- The final confirmation explains that no real account or payment was created.
- Keyboard, focus, zoom, responsive layout, and errors are tested.

## References

- [Ant Design Form](https://ant.design/components/form)
- [Ant Design Steps](https://ant.design/components/steps)
- [Ant Design Radio](https://ant.design/components/radio)
- [Ant Design Result](https://ant.design/components/result)
- [W3C WAI: Forms Tutorial](https://www.w3.org/WAI/tutorials/forms/)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./068-capstone-build-a-responsive-admin-dashboard.md">Previous: Capstone: Build a Responsive Admin Dashboard</a></td>
      <td align="right"><a href="./070-practice-exercises-and-solutions.md">Next: Practice Exercises and Solutions</a></td>
    </tr>
  </tbody>
</table>

<hr>
