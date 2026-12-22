# 032 - Use Slider, Rate, ColorPicker, and Upload

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./031-choose-hierarchical-and-multiple-values.md">Previous: Choose Hierarchical and Multiple Values</a></td>
      <td align="right"><a href="./033-build-forms-with-form-and-formitem.md">Next: Build Forms with Form and Form.Item</a></td>
    </tr>
  </tbody>
</table>

<hr>



This chapter covers four controls that let people set a value, give a rating, choose a color, or select files. They look different, but each one benefits from the same form design habits: explain the value, show the current selection, validate early, and make the result useful to the person filling out the form.

## Learning goals

By the end, you can:

- Choose Slider for a bounded numeric value and keep it in sync with another control.
- Use Rate for editable feedback or a read-only score.
- Read and store a ColorPicker selection without accidentally losing its color format.
- Configure Upload for file selection, validation, progress, and a clear server boundary.
- Decide when each control needs a visible label, help text, or an accessible name.

## 1. Use Slider for a bounded value

Slider is useful when a value has a meaningful minimum and maximum and the user benefits from seeing the range. Examples include volume, budget, image quality, or a date range. If someone needs an exact value, pair it with `InputNumber` or show the selected value beside the slider.

```jsx
import { InputNumber, Slider, Space } from 'antd';
import { useState } from 'react';

export function BudgetControl() {
  const [budget, setBudget] = useState(500);

  return (
    <Space direction="vertical" style={{ width: 320 }}>
      <label htmlFor="monthly-budget">Monthly budget</label>
      <Slider
        id="monthly-budget"
        min={0}
        max={2000}
        step={50}
        value={budget}
        onChange={setBudget}
        aria-label="Monthly budget in dollars"
      />
      <InputNumber
        min={0}
        max={2000}
        step={50}
        value={budget}
        onChange={(nextValue) => setBudget(nextValue ?? 0)}
        addonAfter="USD"
      />
    </Space>
  );
}
```

`value` makes the slider controlled. Both controls read and update the same state, so they cannot drift apart. `defaultValue` is appropriate when the component can own its initial value. Do not supply `value` and `defaultValue` together.

Useful Slider options include:

- `min` and `max`: define the allowed range.
- `step`: define normal increments. Set `step={null}` when users should stop only at configured marks.
- `marks`: show meaningful points such as low, medium, and high.
- `range`: use two handles for a lower and upper bound.
- `disabled`: show a value that cannot currently be changed.
- `tooltip`: configure the value tooltip where supported by the installed Ant Design version.

For a two-sided filter, `range` uses an array value:

```jsx
<Slider
  range
  min={0}
  max={500}
  value={priceRange}
  onChange={setPriceRange}
  aria-label="Price range"
/>
```

Initialize `priceRange` as a pair, for example `useState([50, 250])`. Check the installed version's API when using newer props because component APIs can evolve.

## 2. Use Rate for feedback or a score

`Rate` provides a compact star rating. It can collect a rating or display one that already exists. When used as input, label what is being rated and, where useful, show a text equivalent.

```jsx
import { Rate, Space, Typography } from 'antd';
import { useState } from 'react';

export function CourseRating() {
  const [rating, setRating] = useState(0);

  return (
    <Space direction="vertical">
      <label id="course-rating-label">How useful was this lesson?</label>
      <Rate
        aria-labelledby="course-rating-label"
        value={rating}
        onChange={setRating}
        tooltips={['Poor', 'Fair', 'Good', 'Very good', 'Excellent']}
      />
      <Typography.Text aria-live="polite">
        {rating === 0 ? 'Choose a rating' : `${rating} out of 5`}
      </Typography.Text>
    </Space>
  );
}
```

For a saved score, use a read-only value and prevent clearing when that matches the display:

```jsx
<Rate disabled allowClear={false} value={4.5} />
```

Half-star values can be enabled with `allowHalf`. Use `character` only when a different symbol genuinely communicates the rating. A five-star scale should have a clear meaning; do not rely on color or star shape alone to explain it.

## 3. Use ColorPicker and preserve the selected value

`ColorPicker` is for choosing a color, such as a chart series or a user-selected accent. A color chip by itself is hard to interpret, so show a text or hex value as well. A controlled picker receives the selected color and updates application state through `onChange`.

```jsx
import { ColorPicker, Space, Typography } from 'antd';
import { useState } from 'react';

export function AccentColorField() {
  const [color, setColor] = useState('#3157d5');

  return (
    <Space>
      <label htmlFor="accent-color">Accent color</label>
      <ColorPicker
        value={color}
        onChangeComplete={(nextColor) => setColor(nextColor.toHexString())}
        presets={[
          {
            label: 'Brand colors',
            colors: ['#3157d5', '#087e8b', '#d1495b', '#f4b942'],
          },
        ]}
      />
      <Typography.Text code id="accent-color">
        {color}
      </Typography.Text>
    </Space>
  );
}
```

The color object exposes conversion methods such as `toHexString()`. Store a deliberate string representation if the rest of the app expects a string. `onChange` is useful for live updates while the picker changes; `onChangeComplete` can be better when work should happen after the user finishes choosing. The exact callback details are documented in the versioned API.

Use preset colors to make a small approved palette easy to pick. If color is used to communicate status, also show text or an icon so the meaning is not color-only. For saved design tokens, validate contrast after selection rather than assuming every chosen color is readable.

## 4. Use Upload with explicit file behavior

`Upload` wraps file selection and can show a file list. It does not itself provide an application backend. The `action` property sends files to a configured endpoint; without a real endpoint, do not imply that a file was uploaded. A front-end-only screen can validate and preview local files, then say clearly that the file has not been sent.

This example allows PDF selection, checks the file size, and keeps accepted files in the list without starting a network upload:

```jsx
import { Button, Upload, message } from 'antd';
import { UploadOutlined } from '@ant-design/icons';

const MAX_SIZE_BYTES = 5 * 1024 * 1024;

export function LocalDocumentPicker() {
  const beforeUpload = (file) => {
    if (file.type !== 'application/pdf') {
      message.error('Choose a PDF file.');
      return Upload.LIST_IGNORE;
    }

    if (file.size > MAX_SIZE_BYTES) {
      message.error('The PDF must be 5 MB or smaller.');
      return Upload.LIST_IGNORE;
    }

    message.info('File selected locally. It has not been uploaded.');
    return false;
  };

  return (
    <Upload
      accept="application/pdf,.pdf"
      maxCount={1}
      beforeUpload={beforeUpload}
      onRemove={() => true}
    >
      <Button icon={<UploadOutlined />}>Choose a PDF</Button>
    </Upload>
  );
}
```

Returning `false` prevents automatic upload but the item may remain in the list. Returning `Upload.LIST_IGNORE` also prevents the rejected item from being added. The browser's `accept` attribute is a picker hint, not security validation. Validate file type and size on the server too before trusting or storing a real upload.

For a real upload, configure `action` with a real endpoint or provide `customRequest`. Track `file.status` and `fileList` in controlled state when the interface needs custom progress or removal behavior. Handle network errors and explain retry options. Avoid uploading sensitive files without an explicit user action and an appropriate privacy flow.

## 5. Accessibility and form design checklist

- Give each control an understandable visible label. Use `aria-label` or `aria-labelledby` when the visible relationship is not clear to assistive technology.
- State the allowed range and units for Slider, such as `0 to 2,000 USD`.
- Explain the rating scale and show the selected numeric rating when helpful.
- Show a color value in text and do not make color the only status signal.
- Tell users what file types and size limits are accepted before they open the picker.
- Preserve keyboard operation and verify focus visibility for the controls in the actual app.
- Announce meaningful status changes, such as a selected file or upload error, without flooding screen readers.
- Keep the form value in one source of truth when a control is controlled.

## Common questions

### Should I use Slider or InputNumber?

Use Slider when seeing the range helps someone choose. Use InputNumber when the exact number matters most. Pair them when both visual range and precise entry are valuable.

### What is the difference between `value` and `defaultValue`?

`defaultValue` sets the starting value while the component manages later changes internally. `value` makes the component controlled by React state. Use controlled state when another control, validation, or the rest of the page must stay synchronized.

### Does `beforeUpload={() => false}` upload the file?

No. It prevents the normal upload request. The chosen file may still appear in the Upload list. Use `Upload.LIST_IGNORE` when a rejected file should not appear there either.

### Does `accept` guarantee that a file is safe?

No. It guides the browser's file picker. A user or client can still provide unexpected data, so a real service must validate file contents, size, and permissions on the server.

### Which ColorPicker callback should I choose?

Use `onChange` when the interface needs to react continuously while a color changes. Use `onChangeComplete` when updating after the interaction is complete is enough. Check the API for the Ant Design version installed in your project.

## Practice questions with answers

1. **A user adjusts a price filter from $20 to $400. Which control setup is appropriate?**  
   Use `Slider` with `range`, `min={0}`, `max={500}`, and a controlled two-number value. Add visible labels or paired number inputs so the boundaries can be set precisely.

2. **A product page displays an existing rating of 4.5 stars. Should the stars be interactive?**  
   No. Render `Rate` with `disabled` and `value={4.5}`. If visitors can submit a rating, provide a separate clearly labeled interactive control.

3. **A PDF is rejected because it is too large. How can the user understand why?**  
   Show a specific message such as “The PDF must be 5 MB or smaller,” return `Upload.LIST_IGNORE`, and state the accepted limit beside the picker.

4. **The selected color is stored as an Ant Design color object, but the chart expects a hex string. What should the app do?**  
   Convert the selected object with `toHexString()` in the handler and store that string as the chart color value.

5. **Can a front-end-only Upload preview honestly say “Upload complete”?**  
   No. It can say the file is selected or previewed locally. “Upload complete” implies a successful transfer to a service.

## Key takeaways

- Slider is best for choosing within a visible range; pair it with a numeric input when exact entry matters.
- Rate can collect a rating or display one, so make the interaction state clear.
- Convert ColorPicker values to the format the rest of the application expects.
- Upload selection, local preview, and server upload are different states. Label them accurately.
- Validate values and files on the server whenever data is sent to a real service.

## References

- [Ant Design Slider](https://ant.design/components/slider/)
- [Ant Design Rate](https://ant.design/components/rate/)
- [Ant Design ColorPicker](https://ant.design/components/color-picker/)
- [Ant Design Upload](https://ant.design/components/upload/)
- [Ant Design Data Entry design guidance](https://ant.design/docs/spec/data-entry/)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./031-choose-hierarchical-and-multiple-values.md">Previous: Choose Hierarchical and Multiple Values</a></td>
      <td align="right"><a href="./033-build-forms-with-form-and-formitem.md">Next: Build Forms with Form and Form.Item</a></td>
    </tr>
  </tbody>
</table>

<hr>
