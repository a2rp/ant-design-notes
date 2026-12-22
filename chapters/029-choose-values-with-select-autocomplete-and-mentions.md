# Chapter 029: Choose Values with Select, AutoComplete, and Mentions

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./028-collect-choices-with-checkbox-radio-and-switch.md">Previous: Collect Choices with Checkbox, Radio, and Switch</a></td>
      <td align="right"><a href="./030-collect-dates-and-times.md">Next: Collect Dates and Times</a></td>
    </tr>
  </tbody>
</table>

<hr>



Select, AutoComplete, and Mentions all show suggestions, but they collect different kinds of values. Select chooses from a known set. AutoComplete is a text input with suggestions, so users can usually enter their own text. Mentions suggests people or tags when a trigger character such as `@` or `#` appears in a text field.

## Learning goals

- Choose between Select, AutoComplete, and Mentions.
- Use Select for single and multiple known options.
- Filter Select options with search.
- Manage AutoComplete text with `onChange` and suggestions with `onSearch`.
- Configure Mentions triggers and suggestion options.
- Keep labels, empty states, and asynchronous results clear.

## 1. Use Select for a known choice

Select is appropriate when the user must choose one value from a known set:

```jsx
import { Select } from 'antd';

const statusOptions = [
  { value: 'draft', label: 'Draft' },
  { value: 'review', label: 'In review' },
  { value: 'published', label: 'Published' },
];

function StatusSelect() {
  return (
    <Select
      aria-label="Publication status"
      allowClear
      options={statusOptions}
      placeholder="Choose a status"
    />
  );
}
```

Use a visible field label in a full form. A placeholder is not a replacement for a label.

## 2. Search options in Select

Enable `showSearch` when the set is large enough to benefit from typing. With the `options` prop, filter against the option label:

```jsx
<Select
  aria-label="Choose a team member"
  filterOption={(input, option) =>
    option.label.toLowerCase().includes(input.toLowerCase())
  }
  options={memberOptions}
  placeholder="Search members"
  showSearch
/>
```

For a very small group of choices, Radio can make all options visible and easier to compare. For a huge list or remote directory, use remote search and provide loading and empty states.

## 3. Select multiple known values

Use `mode="multiple"` when several values can be selected from the defined options:

```jsx
<Select
  aria-label="Project labels"
  mode="multiple"
  options={labelOptions}
  placeholder="Select labels"
/>
```

Use `mode="tags"` only when users are allowed to create values that are not already in the list. Keep the number of selected tags manageable and explain any limit.

## 4. Use AutoComplete when users may type freely

AutoComplete provides suggestions while retaining text-entry behavior. Keep the current text in state with `onChange`, and update suggestion options from `onSearch`:

```jsx
import { useState } from 'react';
import { AutoComplete, Input } from 'antd';

const allProjects = ['Atlas', 'Beacon', 'Northstar'];

function ProjectNameInput() {
  const [value, setValue] = useState('');

  const options = allProjects
    .filter((project) => project.toLowerCase().includes(value.toLowerCase()))
    .map((project) => ({ value: project }));

  return (
    <AutoComplete
      options={options}
      value={value}
      onChange={setValue}
      onSearch={setValue}
    >
      <Input aria-label="Project name" placeholder="Type a project name" />
    </AutoComplete>
  );
}
```

In a controlled AutoComplete, `onChange` is the main value update. `onSearch` is for reacting to search text and can behave differently when a suggestion is selected. For remote suggestions, debounce requests and handle stale responses so an older result does not replace newer suggestions.

If the value must be one of a fixed set, use Select instead. AutoComplete is intended for free-form text assisted by hints.

## 5. Use Mentions for `@` and `#` suggestions

Mentions is a text area that offers suggestions after a configured prefix. Use it for messages where selecting a person or topic inserts a mention token:

```jsx
import { useState } from 'react';
import { Mentions } from 'antd';

const people = ['Asha', 'Dev', 'Mira'];

function CommentField() {
  const [value, setValue] = useState('');
  const [options, setOptions] = useState([]);

  function handleSearch(searchText, prefix) {
    if (prefix !== '@') return;

    setOptions(
      people
        .filter((person) => person.toLowerCase().includes(searchText.toLowerCase()))
        .map((person) => ({ key: person, value: person, label: person })),
    );
  }

  return (
    <Mentions
      aria-label="Comment"
      options={options}
      placeholder="Write a comment and type @ to mention someone"
      prefix="@"
      value={value}
      onChange={setValue}
      onSearch={handleSearch}
    />
  );
}
```

The example is for a small local list. A remote directory should debounce lookups, indicate loading, handle errors, and avoid leaking or exposing records the user cannot mention. The exact Mentions options API can differ across Ant Design versions, so check the installed version.

## 6. Add clear empty and loading states

When a searchable Select has no results, show a helpful message rather than an unexplained blank popup. For remote options, set the loading state while a request is pending and tell users when no matches exist.

For AutoComplete, an empty options array can mean that the user may continue typing. It should not imply that typing is disabled. Provide suggestion text only when useful.

## 7. Keep selected value shape predictable

By default, Select returns selected value or values through `onChange`. Store stable IDs or strings in application state. Avoid storing entire option objects unless the application has a clear need for their labels too. If the label is needed, consider whether `labelInValue` is appropriate and understand that it changes the callback value shape.

## Common questions

### What is the main difference between Select and AutoComplete?

Select chooses from known options. AutoComplete is an input with suggestions and generally allows free text.

### Which callback updates the controlled AutoComplete text?

Use `onChange` to update the value. Use `onSearch` to react to the search query and produce suggestions. Selecting an option may not behave like typing, so do not use only `onSearch` to control the input.

### Should I use Select or Radio for three choices?

If the choices should be compared at a glance and there are only a few, Radio is often clearer. Select is useful when space is limited or the list is longer.

### What should happen when an asynchronous search fails?

Keep the field usable, show a clear error or retry message, and do not present stale results as if they match the latest query.

## Practice questions with answers

1. **A category must be selected from a fixed set. Which control fits?**
   **Answer:** Use Select, or Radio when the set is small and visible comparison is helpful.
2. **A user can type any project name but wants matching suggestions. Which control fits?**
   **Answer:** Use AutoComplete because it assists free-form text rather than restricting the value to a fixed list.
3. **A comment field suggests teammates after `@`. Which control fits?**
   **Answer:** Use Mentions and provide filtered teammate options from its search callback.

## Key takeaways

- Select chooses known values, AutoComplete assists free text, and Mentions inserts triggered references in text.
- Use `onChange` for controlled values and `onSearch` for suggestion lookup.
- Searchable and remote controls need clear loading, no-result, and error behavior.
- Check callback value shapes and APIs against the installed Ant Design version.

## References

- [Ant Design: Select](https://ant.design/components/select/) - known choices, search, and multiple selection.
- [Ant Design: AutoComplete](https://ant.design/components/auto-complete/) - free-form text and suggestions.
- [Ant Design: Mentions](https://ant.design/components/mentions/) - triggered mention options and text value.

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./028-collect-choices-with-checkbox-radio-and-switch.md">Previous: Collect Choices with Checkbox, Radio, and Switch</a></td>
      <td align="right"><a href="./030-collect-dates-and-times.md">Next: Collect Dates and Times</a></td>
    </tr>
  </tbody>
</table>

<hr>
