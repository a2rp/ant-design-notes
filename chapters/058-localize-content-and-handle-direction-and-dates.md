# 058 - Localize Content and Handle Direction and Dates

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./057-support-accessibility-keyboard-and-semantic-dom.md">Previous: Support Accessibility, Keyboard Use, and Semantic DOM</a></td>
      <td align="right"><a href="./059-customize-brand-styles-safely.md">Next: Customize Brand Styles Safely</a></td>
    </tr>
  </tbody>
</table>

<hr>



Localization means adapting an interface for a language, region, writing direction, and local conventions. Translating button labels is only one part. Dates, numbers, currency, plural forms, validation messages, time zones, and layout direction can also change. Ant Design can localize component-provided text, while application content still needs a localization strategy.

## Learning goals

- Configure Ant Design locale and application-owned translations.
- Format numbers, currency, and timestamps by locale.
- Distinguish date-only values from timestamps.
- Test right-to-left and mixed-direction content.

## Set the Ant Design locale

`ConfigProvider` supplies locale settings to Ant Design components. Import the locale object supported by the installed Ant Design release and place the provider around the interface:

```jsx
import { ConfigProvider, DatePicker, Pagination } from 'antd';
import enUS from 'antd/locale/en_US';

export function LocalizedControls() {
  return (
    <ConfigProvider locale={enUS}>
      <DatePicker />
      <Pagination defaultCurrent={1} total={80} />
    </ConfigProvider>
  );
}
```

The locale changes built-in strings and conventions for supported components. It does not translate your headings, custom error messages, product names, or dates that you formatted yourself. Keep application translations in your own message catalog or internationalization library. Select the locale from application state and update both your messages and `ConfigProvider` together.

For date controls, Ant Design may also need the relevant date library adapter and locale configuration for the installed version. Check the DatePicker documentation for the date library in use. A locale object alone does not decide how the server stores dates or which time zone a date-time represents.

## Format numbers and currency with Intl

JavaScript's `Intl` APIs provide locale-aware formatting without hardcoding punctuation:

```js
export function formatCurrency(amount, locale, currency) {
  return new Intl.NumberFormat(locale, {
    style: 'currency',
    currency,
    maximumFractionDigits: 2,
  }).format(amount);
}

formatCurrency(1234.5, 'en-IN', 'INR');
formatCurrency(1234.5, 'de-DE', 'EUR');
```

Different locales can place the currency symbol differently and group digits differently. Store numeric values and currency codes in data, then format them for display. Do not store a formatted string and later try to parse it as a number.

## Treat dates, times, and time zones as distinct

A date such as a birthday or booking day may be a calendar date with no time zone. A meeting timestamp is an instant that needs a time zone when shown. Decide which one your data represents before formatting it. A string such as `2026-12-22` parsed as a date-time can shift calendar day in some time zones. For date-only data, preserve the date parts or use a date-only type in the data layer rather than casually converting it to midnight UTC.

For an actual timestamp, format with an explicit locale and time zone when the product requires consistent results:

```js
const formatter = new Intl.DateTimeFormat('en-IN', {
  dateStyle: 'medium',
  timeStyle: 'short',
  timeZone: 'Asia/Kolkata',
});

formatter.format(new Date('2026-12-22T09:30:00Z'));
```

If users choose their own time zone, represent that choice explicitly and test daylight-saving transitions. Never assume the browser's time zone is the business's time zone.

## Support right-to-left interfaces

For a right-to-left language, set the document direction at the appropriate application boundary, usually on the `html` element or a clearly scoped root. Ant Design's `ConfigProvider` supports RTL mode:

```jsx
import { ConfigProvider, DatePicker, Layout } from 'antd';
import arEG from 'antd/locale/ar_EG';

export function ArabicWorkspace() {
  return (
    <ConfigProvider direction="rtl" locale={arEG}>
      <Layout>
        <Layout.Content>
          <DatePicker />
        </Layout.Content>
      </Layout>
    </ConfigProvider>
  );
}
```

RTL affects more than text alignment. Check navigation order, icons that imply direction, charts, tables, forms, pagination, popovers, and mixed-language content. Use CSS logical properties such as `margin-inline-start` and `padding-inline` for custom styles instead of assuming left always means start. Keep directional icons meaningful: a back arrow may need to mirror, while a play icon may not.

Mixed scripts need particular care. A user name, URL, or code sample may be left-to-right inside an RTL page. Use suitable direction handling on the specific content and avoid forcing the whole page direction onto every string.

## Build language switching as an application feature

Store the selected language in a clear source of truth. When it changes, update the message catalog, Ant Design locale, document language, direction, date/number formatting, and any persisted preference together. Set the document's `lang` attribute so browsers and assistive technology can pronounce content appropriately. If the language choice changes the layout direction, update `dir` too.

Translation keys should describe meaning rather than screen position. Provide complete sentences to translators, support plural rules, and allow labels to expand. Avoid concatenating fragments such as `Hello, ` plus a person's name when grammar varies by language.

### Common questions

**Does `ConfigProvider locale` translate the whole app?** No. It localizes supported Ant Design component text. Your own content and messages still need translations.

**Should dates be saved as localized strings?** Usually no. Store a well-defined date or timestamp representation, then format it for the user's locale and time zone at the presentation boundary.

**Is RTL just right-aligned text?** No. Direction affects reading order, component behavior, icon meaning, and the placement of controls. Test the full interaction in RTL.

**Can I use `Intl` if the app has a translation package?** Yes. Translation and formatting are related but distinct. Many internationalization libraries wrap `Intl` and help keep messages, dates, and numbers consistent.

## Key takeaways

- Use `ConfigProvider` for Ant Design's built-in locale and direction support, and translate application-owned content separately.
- Format numbers, currencies, and timestamps with explicit locale and time-zone decisions.
- Distinguish calendar dates from instants to prevent off-by-one-day bugs.
- Test RTL layout and mixed-direction content across the complete workflow.

## References

- [Ant Design ConfigProvider](https://ant.design/components/config-provider)
- [Ant Design DatePicker](https://ant.design/components/date-picker)
- [Ant Design Internationalization](https://ant.design/docs/react/i18n)
- [MDN: Intl.DateTimeFormat](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat)
- [MDN: Intl.NumberFormat](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat)
- [W3C: HTML dir global attribute](https://www.w3.org/International/questions/qa-html-dir)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./057-support-accessibility-keyboard-and-semantic-dom.md">Previous: Support Accessibility, Keyboard Use, and Semantic DOM</a></td>
      <td align="right"><a href="./059-customize-brand-styles-safely.md">Next: Customize Brand Styles Safely</a></td>
    </tr>
  </tbody>
</table>

<hr>
