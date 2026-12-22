# 003 - Explore Ant Design Language and Design Principles

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./002-understand-ant-design-and-ant-design-of-react.md">Previous: Understand Ant Design and Ant Design of React</a></td>
      <td align="right"><a href="./004-review-html-css-javascript-and-react-foundations.md">Next: Review HTML, CSS, JavaScript, and React Foundations</a></td>
    </tr>
  </tbody>
</table>

<hr>



## What you will learn

After this chapter, you will be able to:

- Explain what a design language contributes to an application.
- Describe Ant Design's four stated design values: Natural, Certain, Meaningful, and Growing.
- Apply those values to a practical interface decision.
- Distinguish a design principle from a fixed visual rule.
- Review an interface for clarity, consistency, feedback, and room to grow.

## 1. What is a design language?

A design language is a shared way to make interface decisions. It includes repeated visual choices, behavior, and patterns that make different screens feel related. A design language helps a user recognize familiar actions and helps a team build and maintain a product consistently.

Consider a project management application. If every screen invents a different style for primary actions, status colors, menus, and form errors, users must relearn the interface and developers must maintain repeated code. A shared design language gives these screens common rules and components.

Ant Design's design specification describes four design values: **Natural**, **Certain**, **Meaningful**, and **Growing**. These values are not props you add to a component. They are principles that can guide choices about layout, content, interaction, and consistency.

## 2. Natural

Natural design works with people's expectations, attention, and task context. It organizes information so that the next action is understandable and unnecessary mental effort is reduced.

Imagine a page for creating a support ticket. A natural flow might:

1. Ask for a short subject before requesting optional details.
2. Group fields that belong together.
3. Put the submit action where users expect to find it.
4. Explain what will happen after submission.

Natural does not mean that every interface should imitate physical objects. It means the interface should be understandable in its context and should support the user's goal.

Questions to ask:

- Does the page use terms the intended users understand?
- Are related items grouped together?
- Is the likely next step easy to find?
- Does the order of controls match the user's task?
- Is the screen asking for information it does not need yet?

### Example: make an unfamiliar action easier to understand

Suppose a button is labeled **Process**. That word does not say what will happen. If it sends an invoice to a customer, a more natural label could be **Send invoice**. The new wording reduces guesswork and names the result.

## 3. Certain

Certain design aims for predictable behavior. Users should be able to build confidence in how controls work, and teams should be able to reuse consistent patterns instead of inventing a new interaction on each page.

Consistency includes:

- Similar controls behaving similarly.
- The same status using the same label and visual treatment.
- Actions having clear consequences.
- Navigation and page structure staying recognizable.
- Reusable components having focused, understandable responsibilities.

Consistency does not mean every screen must look identical. Different tasks need different layouts. The goal is to preserve useful familiarity while adapting the page to its content.

### Example: predictable save behavior

If a primary button labeled **Save changes** appears on multiple settings pages, users expect it to save the current form. One page should not use the same label to navigate away without saving. If saving is unavailable because a required field is invalid, the interface should explain what needs attention.

Questions to ask:

- Does this control behave as its label suggests?
- Is this interaction consistent with similar parts of the application?
- Can the user tell which item or page the action affects?
- Are reusable patterns helping or hiding important differences?

## 4. Meaningful

Meaningful design keeps the user's goal at the center. Every control should support a task, and an interaction should give enough feedback for the user to understand its result.

For example, after a user archives a message, the application should not silently do nothing visible. It could remove the message from the current list and show **Message archived**. If the action can be reversed, it could also offer an **Undo** action for a short time.

Meaningful interfaces usually have:

- Clear purpose for each section and control.
- Useful feedback after important actions.
- Errors that explain how to recover.
- An appropriate level of detail for the current task.
- Fewer distractions during focused work.

### Example: give an error a useful next step

Weak feedback: **Invalid input**.

More useful feedback: **Enter a valid email address, for example name@example.com.**

The second message identifies the problem and shows how to fix it. Error text should be accurate, specific, and placed near the field when possible.

Questions to ask:

- What is the user's goal on this screen?
- Does each visible control help accomplish that goal?
- Does the interface explain what happened after an action?
- If something fails, does the user know what to do next?

## 5. Growing

Growing design accounts for a product, its users, and their tasks changing over time. A small feature can later gain more data, roles, or actions. A design should be understandable now and should have a sensible path for future changes.

This does not mean building every possible feature in advance. It means making deliberate boundaries and avoiding choices that make ordinary growth unnecessarily difficult.

### Example: status labels in a request list

A prototype may initially support three statuses: **New**, **In progress**, and **Done**. Later it may add **Waiting for customer**. If the interface uses a text label and a consistent status treatment, adding a fourth status is straightforward. If status is communicated only through an unexplained color, the new state may be difficult to distinguish and inaccessible to some users.

Questions to ask:

- Could this list or form become larger?
- What happens when a person has a different role or permission?
- Can another status or field be added without changing unrelated behavior?
- Can users discover additional capability when they need it?

## 6. Put the values together

The four values are most useful when considered together. A design may be consistent but still confusing. It may be clear today but impossible to adapt. Use the values as prompts, not as a score where every page must show an obvious feature for each one.

### Worked example: a delete-project dialog

Suppose a user chooses to delete a project. Review the flow with the four values:

| Value | Design question | Example decision |
| --- | --- | --- |
| Natural | Can the user understand the action and its context? | Name the project in the dialog. |
| Certain | Is the interaction predictable? | Use a clear cancel action and a clearly destructive confirm action. |
| Meaningful | Does the result and consequence make sense? | Explain whether deletion is permanent or recoverable. |
| Growing | Can the pattern support future differences? | Keep the confirmation logic reusable if different records have different consequences. |

A possible dialog could say:

```text
Delete "Website redesign"?
This project and its tasks will be permanently deleted.

[Cancel] [Delete project]
```

The wording names the object and consequence. The destructive action has a specific label. The dialog still needs implementation details such as focus handling, keyboard behavior, and what feedback appears after deletion. Those topics are covered in later chapters.

## 7. Principles are guidance, not automatic answers

A design principle helps you reason about a choice. It does not automatically decide the exact layout, component, or text. For example, Natural may encourage a familiar flow, but users in different roles can have different expectations. You need to understand the task and choose an appropriate solution.

Use this decision process:

1. State what the user is trying to accomplish.
2. Identify the point of confusion or friction.
3. Consider which design value is relevant.
4. Make the smallest change that addresses the issue.
5. Check the result with realistic content and interaction.
6. Review it for consistency, accessibility, and future changes.

This process keeps principles connected to actual interface problems.

## 8. Review checklist

Before calling an interface ready, ask:

- **Purpose:** Can someone tell what this page is for?
- **Hierarchy:** Are the most important information and actions easy to find?
- **Language:** Are labels specific and familiar to the intended users?
- **Consistency:** Do related controls and states behave alike?
- **Feedback:** Does the interface respond after important actions?
- **Recovery:** Can someone understand and correct an error?
- **Scope:** Are there controls that do not help with the current task?
- **Growth:** Can the interface handle more data, roles, or states without becoming confusing?
- **Access:** Can the key task be completed with a keyboard and assistive technology?
- **Small screens:** Does the task remain possible at a narrow viewport?

This checklist is a reasoning aid, not a guarantee. The application still needs to be tested with its real content and users.

## 9. Questions and answers

### Are Natural, Certain, Meaningful, and Growing component types?

No. They are design values. Components such as Button, Form, and Table are implementation building blocks that can be used in a way that supports or undermines those values.

### Does Certain mean that every page must be identical?

No. It means that useful behavior and visual meaning should be predictable. Pages can have different layouts when their tasks differ.

### Does Natural mean copying a physical object on screen?

No. It means designing around human understanding, attention, and task context. A physical metaphor is only one possible design choice and may not be the clearest one.

### Does Growing mean designing every future feature now?

No. It means making thoughtful choices that can accommodate likely change. It does not justify adding speculative features or complexity before a need exists.

### Which value should I use when a user needs feedback after saving?

Meaningful is especially relevant because the interface should communicate the result. Certain is also relevant because save behavior and feedback should be predictable across the application.

### Can one design decision support more than one value?

Yes. Clear, consistent status labels can help users understand the interface, make the system more predictable, and make new statuses easier to add later.

## 10. Practice with answers

### Exercise 1: Improve an unclear label

A form button says **Do it**. The form creates a new support ticket. Suggest a better label and explain why.

**Answer:** **Create ticket** is clearer because it names the result. **Submit support request** is another good answer if that wording matches the product's terminology.

### Exercise 2: Identify the main design value

After a user changes a notification setting, the page displays no visible response. Which value is most directly involved?

**Answer:** Meaningful is most directly involved because feedback helps the user understand whether the change took effect. Certain also applies if the same settings interaction should behave consistently across pages.

### Exercise 3: Review a status indicator

A task list uses only red, yellow, and green dots. What could make the statuses clearer?

**Answer:** Add text labels such as **Blocked**, **In progress**, and **Complete**. The text provides meaning without relying only on color and helps users who cannot distinguish the colors.

### Exercise 4: Apply all four values

You are designing a **Cancel subscription** action. Give one question for each value.

**Sample answer:**

- Natural: Does the user know which subscription will be canceled?
- Certain: Does the action behave like other cancellation actions in the product?
- Meaningful: Does the interface explain when cancellation takes effect and what changes?
- Growing: Can the flow handle subscriptions with different renewal dates or terms?

Other clear questions are valid. Each should relate the value to a real user task.

## Chapter recap

- A design language creates shared ways to make visual and interaction decisions.
- Ant Design describes four design values: Natural, Certain, Meaningful, and Growing.
- Natural considers human understanding and task context.
- Certain supports predictable, consistent behavior.
- Meaningful connects each control and response to a user goal.
- Growing allows a product and its users to change without unnecessary complexity.
- Use the values to ask better questions. They guide design decisions but do not replace understanding the task or testing the result.

## References

- [Ant Design design specification: introduction](https://ant.design/docs/spec/introduce/)
- [Ant Design design values](https://ant.design/docs/spec/values/)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./002-understand-ant-design-and-ant-design-of-react.md">Previous: Understand Ant Design and Ant Design of React</a></td>
      <td align="right"><a href="./004-review-html-css-javascript-and-react-foundations.md">Next: Review HTML, CSS, JavaScript, and React Foundations</a></td>
    </tr>
  </tbody>
</table>

<hr>
