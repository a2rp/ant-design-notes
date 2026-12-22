# Chapter 031: Choose Hierarchical and Multiple Values

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./030-collect-dates-and-times.md">Previous: Collect Dates and Times</a></td>
      <td align="right"><a href="./032-use-slider-rate-colorpicker-and-upload.md">Next: Use Slider, Rate, ColorPicker, and Upload</a></td>
    </tr>
  </tbody>
</table>

<hr>



Some choices form a hierarchy, while others require moving many records between two sets. Ant Design provides `Cascader` for choosing a path through related levels, `TreeSelect` for selecting from a tree, and `Transfer` for moving items from a source list to a target list.

## Learning goals

- Choose between Cascader, TreeSelect, and Transfer.
- Shape hierarchical options with stable values and children.
- Control a Cascader or TreeSelect value.
- Configure TreeSelect for multiple or checkable selection.
- Control Transfer with `dataSource` and `targetKeys`.
- Validate selection rules beyond the visual control.

## 1. Use Cascader for a path through categories

Cascader is suitable when a user selects one value through several associated levels, such as region, city, and district:

```jsx
import { Cascader } from 'antd';

const regions = [
  {
    value: 'india',
    label: 'India',
    children: [
      {
        value: 'karnataka',
        label: 'Karnataka',
        children: [
          { value: 'bengaluru', label: 'Bengaluru' },
          { value: 'mysuru', label: 'Mysuru' },
        ],
      },
    ],
  },
];

function RegionPicker() {
  return (
    <Cascader
      aria-label="Choose a region"
      options={regions}
      placeholder="Select country, state, and city"
    />
  );
}
```

By default, a complete path is selected. The returned value is an array of values from each level. Set `changeOnSelect` only if selecting an intermediate parent should itself be a valid choice.

## 2. Use TreeSelect for hierarchical selection

TreeSelect presents a tree inside a select-like control. It is useful for organization structures, folders, and nested categories:

```jsx
import { TreeSelect } from 'antd';

const treeData = [
  {
    value: 'engineering',
    title: 'Engineering',
    children: [
      { value: 'web', title: 'Web platform' },
      { value: 'mobile', title: 'Mobile applications' },
    ],
  },
];

function TeamPicker() {
  return (
    <TreeSelect
      aria-label="Choose a team"
      allowClear
      placeholder="Select a team"
      treeData={treeData}
      treeDefaultExpandAll
    />
  );
}
```

Every value must be unique. The tree data can contain `children` arrays for nested nodes. Use `showSearch` when users need help finding a node in a large structure.

## 3. Select several tree values

Set `multiple` for multiple selected nodes, or `treeCheckable` when checkboxes better communicate selection:

```jsx
<TreeSelect
  aria-label="Choose teams"
  multiple
  placeholder="Select one or more teams"
  treeData={treeData}
/>

<TreeSelect
  aria-label="Choose access scopes"
  treeCheckable
  treeData={scopeTree}
  placeholder="Choose access scopes"
/>
```

The parent-child relationship can affect which values are reported. Review checked strategy and strict selection behavior before relying on a particular output. If a parent should not imply selection of its children, configure the documented strict behavior and test it with real data.

## 4. Use Transfer for assigning items between sets

Transfer displays a source list and a target list. It is controlled, so application state owns the selected target keys:

```jsx
import { useState } from 'react';
import { Transfer } from 'antd';

const dataSource = [
  { key: 'read', title: 'Read reports', description: 'View workspace reports' },
  { key: 'edit', title: 'Edit projects', description: 'Create and update projects' },
  { key: 'billing', title: 'Manage billing', description: 'Change payment settings' },
];

function PermissionTransfer() {
  const [targetKeys, setTargetKeys] = useState(['read']);

  return (
    <Transfer
      dataSource={dataSource}
      render={(item) => item.title}
      targetKeys={targetKeys}
      titles={['Available permissions', 'Assigned permissions']}
      onChange={setTargetKeys}
    />
  );
}
```

Each record needs a unique key. The `targetKeys` array identifies items on the right. When the user transfers records, `onChange` supplies the new target keys. Save those keys with the form or application data when appropriate.

## 5. Add search and item detail to Transfer

Transfer can show more detail than a compact multi-select. Its render callback can display the item title and description:

```jsx
<Transfer
  dataSource={dataSource}
  render={(item) => `${item.title} - ${item.description}`}
  showSearch
  targetKeys={targetKeys}
  onChange={setTargetKeys}
/>
```

For a large data set, decide whether filtering happens locally or through a service. Provide a clear loading state and handle empty results. If the list is small and the user only needs a few selected tags, a multiple Select may be more compact.

## 6. Pick the simplest component that matches the data

| Data and task | Component |
| --- | --- |
| Choose a complete route through category levels | Cascader |
| Select one or more nodes from a tree | TreeSelect |
| Move records between available and assigned sets | Transfer |
| Select several flat values from a small list | Select in multiple mode |

Do not use a hierarchical control for flat data. Nested presentation should reflect real relationships, not just decorate a list.

## 7. Validate hierarchy and permissions

The UI choice is not the authority for business rules. Validate that selected values still exist, belong to the expected parent, and are allowed for the current user. For permissions, verify the selected target keys before saving and on the server.

Keep labels clear. A path like “India / Karnataka / Bengaluru” communicates more than a leaf label alone. For multi-select controls, help users understand whether a parent selection includes descendants.

## Common questions

### What does Cascader return?

It returns the selected path as an array of values by default, and may also provide selected option objects in the callback. Check the current component API for the exact callback signature in the installed version.

### What is the difference between TreeSelect `multiple` and `treeCheckable`?

`multiple` allows selecting several tree nodes. `treeCheckable` displays checkboxes for selection and communicates the tree relationship visually. Parent-child association and returned values depend on the configured strategy.

### Is Transfer uncontrolled?

No. Transfer is a controlled component. The application must provide `targetKeys` and update them from `onChange`.

### Should a user select a parent and its child at the same time?

That depends on the data model. Decide whether selecting a parent includes descendants, whether partial selection is allowed, and how the server interprets those values. Configure TreeSelect accordingly and explain the behavior.

## Practice questions with answers

1. **A user chooses country, state, and city in sequence. Which component fits?**
   **Answer:** Cascader presents a path through associated levels.
2. **A team structure allows checking several nested departments. Which component fits?**
   **Answer:** TreeSelect with `treeCheckable` can represent the hierarchy and multiple selections.
3. **An administrator moves available permission records into an assigned list. Which component fits?**
   **Answer:** Transfer, controlled with a unique-key `dataSource` and `targetKeys` state.

## Key takeaways

- Cascader selects a path, TreeSelect selects tree nodes, and Transfer moves records between sets.
- Stable unique values or keys are essential for reliable state.
- Clarify how parent and child selections relate.
- Transfer requires controlled target state.
- Validate selected values against current data and permission rules.

## References

- [Ant Design: Cascader](https://ant.design/components/cascader/) - hierarchical path selection.
- [Ant Design: TreeSelect](https://ant.design/components/tree-select/) - tree data and single or multiple selection.
- [Ant Design: Transfer](https://ant.design/components/transfer/) - controlled source and target lists.

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./030-collect-dates-and-times.md">Previous: Collect Dates and Times</a></td>
      <td align="right"><a href="./032-use-slider-rate-colorpicker-and-upload.md">Next: Use Slider, Rate, ColorPicker, and Upload</a></td>
    </tr>
  </tbody>
</table>

<hr>
