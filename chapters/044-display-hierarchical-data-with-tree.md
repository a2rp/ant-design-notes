# 044 - Display Hierarchical Data with Tree

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./043-make-data-tables-responsive.md">Previous: Make Data Tables Responsive</a></td>
      <td align="right"><a href="./045-explain-records-with-descriptions-and-timeline.md">Next: Explain Records with Descriptions and Timeline</a></td>
    </tr>
  </tbody>
</table>

<hr>



Tree presents parent and child relationships such as folders, organization structures, product categories, and permission groups. It supports expanding nodes, selecting nodes, checking nodes, and loading children asynchronously. Decide which of those interactions users need before making the whole tree interactive.

## Learning goals

- Represent nested records with unique keys and child arrays.
- Control expanded, selected, and checked state.
- Distinguish selecting a node from checking it.
- Configure check propagation and disabled nodes.
- Load children asynchronously and support search.
- Make a large hierarchy understandable and keyboard operable.

## 1. Define nested tree data

```jsx
const treeData = [
  {
    key: 'engineering',
    title: 'Engineering',
    children: [
      { key: 'frontend', title: 'Frontend' },
      { key: 'platform', title: 'Platform' },
    ],
  },
  {
    key: 'design',
    title: 'Design',
    children: [{ key: 'product-design', title: 'Product design' }],
  },
];
```

Every `key` must be unique throughout the tree. Keys identify nodes for expansion, selection, checking, and React updates. Titles should be concise and distinguish sibling nodes.

## 2. Select and expand nodes

```jsx
const [expandedKeys, setExpandedKeys] = useState(['engineering']);
const [selectedKeys, setSelectedKeys] = useState([]);

<Tree
  treeData={treeData}
  expandedKeys={expandedKeys}
  selectedKeys={selectedKeys}
  onExpand={setExpandedKeys}
  onSelect={(keys, info) => {
    setSelectedKeys(keys);
    if (info.node.isLeaf) openTeam(info.node.key);
  }}
  blockNode
/>
```

`expandedKeys` controls which branches are open. `selectedKeys` controls the selected node highlight. In a controlled tree, update state from the callbacks or the interface can appear frozen. Use a selected node to show details or choose a single item.

If the tree is only navigation, use a navigation landmark with clear links. Do not use selection styling alone to imply that a node navigates.

## 3. Check nodes and choose propagation behavior

Checkable trees are useful for permission selection, category inclusion, or selecting a group of related items. By default, parent and child checks are associated. With `checkStrictly`, selection is controlled independently and the check callback uses an object with checked and half-checked keys.

```jsx
const [checkedKeys, setCheckedKeys] = useState([]);

<Tree
  checkable
  treeData={treeData}
  checkedKeys={checkedKeys}
  onCheck={(nextKeys) => setCheckedKeys(nextKeys)}
/>
```

If permissions inherit from a parent, describe that clearly. If a checked parent should not grant every child permission, use strict checking and implement explicit business rules. Disabled nodes and `disableCheckbox` can prevent selection of protected items.

## 4. Lazy-load child nodes

For large hierarchies, fetch children only when a user expands a branch. The `loadData` callback returns a promise. Mark a node `isLeaf: false` when it can have children even if its children have not arrived yet.

```jsx
const [treeData, setTreeData] = useState(initialTree);

const loadData = (node) => fetchChildren(node.key).then((children) => {
  setTreeData((current) => addChildren(current, node.key, children));
});

<Tree treeData={treeData} loadData={loadData} />
```

Update the node immutably and make sure a successfully loaded empty branch becomes a leaf. Handle request failures so a user can retry. Cache loaded children if revisiting the same branches should not repeat requests.

## 5. Add search carefully

Tree search can match node titles and expand ancestor branches so a result is visible. Keep the original hierarchy and derive a filtered or highlighted view rather than mutating source data. Tell users whether the query searches names only or also metadata.

When using controlled `expandedKeys`, search should add required ancestors to the expanded set. Clearing a query can restore the expansion state that existed before search. For very large datasets, server-side search may be more appropriate than rendering every node.

## 6. Choose Tree or TreeSelect

Use Tree when users need to browse a hierarchy in place. Use TreeSelect when they need to choose a hierarchical value inside a form field. A tree picker can take less space, but selected paths should still be clear and keyboard-accessible.

## 7. Support accessibility and large trees

- Give nodes clear, unique labels and avoid using icons as the only distinction.
- Keep expand, select, and check actions distinct.
- Preserve keyboard navigation and visible focus.
- Explain whether parent checks affect children.
- Use virtual scrolling or lazy loading for large trees where supported by the installed version.
- Test long labels, deep levels, empty branches, and failed child loads.

## Common questions

### What is the difference between selecting and checking a node?

Selection usually identifies one node for focus, navigation, or detail display. Checking marks nodes as included in a set, often allowing multiple choices and parent-child rules.

### Why must node keys be unique?

Tree uses keys to track each node across expansion, selection, checks, and updates. Duplicate keys make state ambiguous.

### Why does a branch not show an expand control before data arrives?

Mark a lazy-loadable node as non-leaf, then provide `loadData`. Update it to a leaf after a successful empty response.

### Should parent and child checks always be linked?

No. Use linked checks when hierarchy means inheritance or grouping. Use strict checking when every node has independent meaning and implement the required policy explicitly.

### How should failed lazy loading behave?

Keep the parent branch available for retry, show a clear error or retry affordance, and avoid marking the branch permanently loaded if the request failed.

## Practice questions with answers

1. **A folder tree node has no children loaded yet but may contain files. Which property communicates that it is expandable?**  
   Set `isLeaf: false` while using `loadData` so Tree treats it as a parent before its children arrive.

2. **A permission tree checks every child when its parent is checked, but this is not the product rule. What should change?**  
   Use strict checking and implement explicit parent and child permission rules rather than relying on the default conduction behavior.

3. **A selected node should open its details. Which callback can provide the selected keys and node information?**  
   Use `onSelect` and update controlled `selectedKeys` state.

4. **A tree shows a folder after loading, but no children exist. What should happen to it?**  
   Update it to a leaf after the successful empty response so users do not see an expand control that cannot reveal anything.

5. **A tree search finds a deep child but leaves its parents collapsed. What is missing?**  
   Expand the matching node's ancestor keys while search is active, then restore or recompute expansion when the query clears.

## Key takeaways

- Unique node keys are the foundation of Tree state.
- Expansion, selection, and checking represent different interactions.
- Parent-child check behavior must match the domain rule.
- Lazy loading requires immutable updates, retry handling, and leaf-state updates.
- Use Tree for browsing and TreeSelect for form selection.

## References

- [Ant Design Tree](https://ant.design/components/tree/)
- [Ant Design TreeSelect](https://ant.design/components/tree-select/)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./043-make-data-tables-responsive.md">Previous: Make Data Tables Responsive</a></td>
      <td align="right"><a href="./045-explain-records-with-descriptions-and-timeline.md">Next: Explain Records with Descriptions and Timeline</a></td>
    </tr>
  </tbody>
</table>

<hr>
