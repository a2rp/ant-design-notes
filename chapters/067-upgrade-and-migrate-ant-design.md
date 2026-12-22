# 067 - Upgrade and Migrate Ant Design

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./066-use-ant-design-with-nextjs-and-server-rendering.md">Previous: Use Ant Design with Next.js and Server Rendering</a></td>
      <td align="right"><a href="./068-capstone-build-a-responsive-admin-dashboard.md">Next: Capstone: Build a Responsive Admin Dashboard</a></td>
    </tr>
  </tbody>
</table>

<hr>



Upgrading a component library changes a product's dependencies, rendered markup, styling, and sometimes interaction behavior. Treat migration as a planned engineering change with a baseline, a compatibility review, and user-flow validation. Do not update the package version and assume the UI is correct because the build passed.

## Learning goals

- Inventory dependencies and current warnings before upgrading.
- Follow the official guide for the exact version range.
- Replace deprecated APIs and review custom styles.
- Test production behavior and prepare a rollback path.

## Inventory the current application

Before changing dependencies, record the current versions of React, `antd`, `@ant-design/icons`, the framework, and related style or SSR packages. Run the existing checks and save screenshots of high-value screens. List components with deprecated API warnings, custom CSS targeting Ant Design internals, custom theme tokens, and overlays or forms with complex behavior.

This inventory helps separate pre-existing defects from migration regressions. Confirm the target release's supported React and browser versions before starting. If the product has a wide browser support requirement, compatibility may determine whether the upgrade can proceed.

## Read the official migration guide

Read the migration guide for the exact version range. For example, the current Ant Design v5 to v6 guide requires React 18 or later, an `@ant-design/icons` version compatible with Ant Design 6 when directly used, and modern browsers that support CSS variables. The guide also describes changed and deprecated APIs. Requirements for later releases may differ, so always recheck the guide when planning an upgrade.

For v5 to v6, the guide recommends updating to the latest v5 first and addressing deprecation warnings. It lists replacements such as `Button.Group` with `Space.Compact`, older dropdown props with popup APIs, and `Breadcrumb` route props with items. Do not copy a replacement blindly: confirm its behavior and props in the target version's component docs.

## Upgrade in a controlled sequence

1. Create a branch or otherwise establish a reversible checkpoint.
2. Update the current major version to its latest supported patch and resolve deprecation warnings.
3. Confirm React, icon package, framework, and browser compatibility.
4. Upgrade the related packages together as required by the migration guide.
5. Install with the project's package manager and review the lockfile diff.
6. Run type checks, lint, tests, and a production build.
7. Review component warnings and update deprecated props and patterns.
8. Inspect custom styles, theme tokens, server-rendered styles, and screenshots.
9. Test core user journeys in a browser and verify keyboard behavior.
10. Document remaining known differences before release.

Keep each change understandable. If package upgrade and large visual redesign are mixed into one patch, it becomes hard to identify the cause of a regression.

## Understand deprecated and changed APIs

Deprecation warnings indicate an API that should be replaced before removal. Search the codebase for the deprecated prop or component, update usages to the documented replacement, then run the app and inspect behavior. A text search can also find usages hidden behind wrappers or configuration objects.

Ant Design v6 optimizes component DOM structure. Custom styles that rely on internal nesting may need repair. Prefer design tokens, documented component style props, semantic DOM APIs, or scoped classes. A selector based on an internal child structure can break even if the TypeScript API still compiles.

If a migration CLI is available for the target release, use it as an aid. Review every proposed edit. Automated transforms cannot understand product intent, custom wrappers, visual expectations, or accessibility requirements.

## Compare behavior, not only compilation

After the build succeeds, compare representative screens with the baseline: forms and validation, tables and filters, menus and responsive layouts, dialogs and overlays, themes, locale, and custom components. Check focus, keyboard actions, contrast, long labels, mobile widths, and dark mode. Compare screenshots at consistent viewport sizes, but also manually exercise interactions.

Test the production build for CSS-in-JS or SSR applications. Development mode may not expose style collection, chunk, or hydration problems. Review browser console warnings and network failures after a hard refresh.

## Plan rollback and release

Use a lockfile and commit the dependency change so the exact dependency graph can be restored. Keep a rollback path until production checks pass. Release behind a controlled deployment or in stages when the application is large. Monitor errors and user-reported regressions after release.

### Common questions

**Can I skip deprecated API warnings if the build works?** It is safer to resolve them during migration. A deprecated API may be removed in a future release, and the warning identifies work that will otherwise become more urgent.

**Can I upgrade Ant Design without upgrading icons?** Check the migration guide. Some major versions require a matching icon package version, and incompatible versions can cause build or rendering issues.

**Does a successful production build prove the migration is complete?** No. It proves the code can compile. It does not verify visual states, keyboard interaction, server-rendered styles, or product workflows.

**Should a migration tool make all changes automatically?** No. Use it to find or transform mechanical patterns, then review output and test the intended behavior.

## Key takeaways

- Establish versions, checks, screenshots, and known warnings before upgrading.
- Follow the exact migration guide and upgrade interdependent packages together.
- Replace deprecated APIs and review custom CSS that targets internal DOM.
- Validate production behavior, accessibility, responsive layouts, and rollback before release.

## References

- [Ant Design: Migration from v5 to v6](https://ant.design/docs/react/migration-v6)
- [Ant Design: Changelog](https://ant.design/changelog)
- [Ant Design: Customize Theme](https://ant.design/docs/react/customize-theme)
- [Ant Design: Using with Next.js](https://ant.design/docs/react/use-with-next)
- [npm: package-lock.json](https://docs.npmjs.com/cli/configuring-npm/package-lock-json)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./066-use-ant-design-with-nextjs-and-server-rendering.md">Previous: Use Ant Design with Next.js and Server Rendering</a></td>
      <td align="right"><a href="./068-capstone-build-a-responsive-admin-dashboard.md">Next: Capstone: Build a Responsive Admin Dashboard</a></td>
    </tr>
  </tbody>
</table>

<hr>
