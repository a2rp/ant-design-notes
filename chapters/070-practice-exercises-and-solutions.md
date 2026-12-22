# 070 - Practice Exercises and Solutions

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./069-capstone-build-a-form-driven-workflow.md">Previous: Capstone: Build a Form-Driven Workflow</a></td>
      <td align="right"><a href="./071-glossary-troubleshooting-and-next-steps.md">Next: Glossary, Troubleshooting, and Next Steps</a></td>
    </tr>
  </tbody>
</table>

<hr>



Use these exercises to review the course. Every problem includes an answer in this chapter. Check the installed Ant Design version if an API has changed.

## Learning goals

- Apply responsive layout, URL state, and form patterns.
- Use dynamic fields and destructive confirmations.
- Test validation through observable user behavior.
- Explain accessibility and empty versus error states.

## Exercise 1: Build a responsive KPI row

Show three metric cards, one per row on a phone, two on a tablet, and three on a large screen.

### Solution

```jsx
import { Card, Col, Row, Typography } from 'antd';

const metrics = [
  { key: 'revenue', label: 'Revenue', value: '$8,420', change: 'Up 4.2%' },
  { key: 'orders', label: 'Orders', value: '326', change: 'Up 2.1%' },
  { key: 'returns', label: 'Returns', value: '8', change: 'Down 1.0%' },
];

export function MetricRow() {
  return (
    <Row gutter={[16, 16]}>
      {metrics.map((metric) => (
        <Col key={metric.key} xs={24} sm={12} lg={8}>
          <Card>
            <Typography.Text type="secondary">{metric.label}</Typography.Text>
            <Typography.Title level={3}>{metric.value}</Typography.Title>
            <Typography.Text>{metric.change} from last month</Typography.Text>
          </Card>
        </Col>
      ))}
    </Row>
  );
}
```

The grid uses 24 units per row. Text describes the change so color is not the only status cue.

## Exercise 2: Keep a status filter in the URL

Create All, Active, and Archived options. Selecting All removes the status query parameter.

### Solution

```jsx
import { Select } from 'antd';
import { useSearchParams } from 'react-router-dom';

export function StatusSelect() {
  const [params, setParams] = useSearchParams();
  const value = params.get('status') ?? 'all';

  function changeStatus(nextValue) {
    const next = new URLSearchParams(params);
    if (nextValue === 'all') next.delete('status');
    else next.set('status', nextValue);
    next.delete('page');
    setParams(next);
  }

  return (
    <Select
      aria-label="Status"
      onChange={changeStatus}
      value={value}
      options={[
        { value: 'all', label: 'All' },
        { value: 'active', label: 'Active' },
        { value: 'archived', label: 'Archived' },
      ]}
    />
  );
}
```

The URL is the source of truth, so refresh and browser history restore the selection. Reset the page after a filter change to avoid an out-of-range result.

## Exercise 3: Validate a form and preserve values after failure

Create a name and email form. Show an error when the request fails and retain entered data.

### Solution

```jsx
import { useState } from 'react';
import { Alert, Button, Form, Input } from 'antd';

export function InviteForm({ sendInvite }) {
  const [form] = Form.useForm();
  const [error, setError] = useState('');
  const [saving, setSaving] = useState(false);

  async function submit(values) {
    setError('');
    setSaving(true);
    try {
      await sendInvite(values);
      form.resetFields();
    } catch {
      setError('The invitation could not be sent. Check your connection and try again.');
    } finally {
      setSaving(false);
    }
  }

  return (
    <Form form={form} layout="vertical" onFinish={submit}>
      {error && <Alert message={error} type="error" showIcon />}
      <Form.Item label="Name" name="name" rules={[{ required: true, message: 'Enter a name.' }]}>
        <Input autoComplete="name" />
      </Form.Item>
      <Form.Item
        label="Email"
        name="email"
        rules={[
          { required: true, message: 'Enter an email address.' },
          { type: 'email', message: 'Enter a valid email address.' },
        ]}
      >
        <Input autoComplete="email" type="email" />
      </Form.Item>
      <Button htmlType="submit" loading={saving} type="primary">Send invitation</Button>
    </Form>
  );
}
```

Only success resets the form. Failure leaves values available for retry.

## Exercise 4: Add and remove dynamic email fields

Let a user enter multiple invite addresses and remove one without losing others.

### Solution

```jsx
import { Button, Form, Input, Space } from 'antd';
import { MinusCircleOutlined, PlusOutlined } from '@ant-design/icons';

export function InviteEmails() {
  return (
    <Form.List name="emails">
      {(fields, { add, remove }) => (
        <>
          {fields.map((field) => (
            <Space key={field.key} align="baseline">
              <Form.Item {...field} rules={[{ type: 'email', message: 'Enter a valid email.' }]}>
                <Input aria-label={'Invite email ' + (field.name + 1)} />
              </Form.Item>
              <Button
                aria-label={'Remove invite email ' + (field.name + 1)}
                icon={<MinusCircleOutlined />}
                onClick={() => remove(field.name)}
              />
            </Space>
          ))}
          <Button icon={<PlusOutlined />} onClick={() => add()}>Add email</Button>
        </>
      )}
    </Form.List>
  );
}
```

Place this list inside its parent Form. The accessible names distinguish the icon-only remove buttons.

## Exercise 5: Confirm before deleting

Only invoke a delete callback after confirmation.

### Solution

```jsx
import { Button, Popconfirm } from 'antd';

export function DeleteProjectButton({ projectName, onDelete }) {
  return (
    <Popconfirm
      cancelText="Keep project"
      okButtonProps={{ danger: true }}
      okText="Delete project"
      onConfirm={onDelete}
      title={'Delete ' + projectName + '?'}
      description="This demo removes the project from the current view."
    >
      <Button danger>Delete</Button>
    </Popconfirm>
  );
}
```

For complex consequences, use a Modal with a full explanation and a clear cancel action.

## Exercise 6: Test required field validation

Verify that an empty project name blocks submission and valid input is submitted.

### Solution

```jsx
import { render, screen } from '@testing-library/react';
import userEvent from '@testing-library/user-event';
import { expect, it, vi } from 'vitest';
import { ProjectForm } from './ProjectForm';

it('requires a project name before submitting', async () => {
  const user = userEvent.setup();
  const onSubmit = vi.fn();
  render(<ProjectForm onSubmit={onSubmit} />);
  await user.click(screen.getByRole('button', { name: 'Create project' }));
  expect(await screen.findByText('Enter a project name.')).toBeInTheDocument();
  expect(onSubmit).not.toHaveBeenCalled();
  await user.type(screen.getByRole('textbox', { name: 'Project name' }), 'Northstar');
  await user.click(screen.getByRole('button', { name: 'Create project' }));
  expect(onSubmit).toHaveBeenCalledWith({ name: 'Northstar' });
});
```

This checks visible feedback and the submission contract, not private component markup.

## Exercise 7: Fix a card row that overflows on phones

Three cards fit on desktop but overflow a phone. What should be checked?

### Solution

Use responsive spans such as xs 24 and md 8, then inspect each card's minimum width and long content. Do not hide horizontal overflow first, because that can conceal controls. Resize to narrow widths and confirm labels wrap.

## Exercise 8: Distinguish empty data from request failure

What should the interface show when a successful request returns no records, and when the network fails?

### Solution

Show an Empty component or no-matches message for a successful response with zero rows. Show an error Alert or Result with retry guidance for failure. Empty means the request succeeded and found nothing; failure means data could not be obtained.

## Exercise 9: Make a chart understandable without color

What context should accompany a revenue chart?

### Solution

Provide a title, period, units, and text summary. Use labels or patterns in addition to color and provide an accessible table or equivalent values when the chart informs decisions. Make tooltip information available to keyboard and touch users.

## Exercise 10: Choose where state belongs

The selected theme is used across routes. A table search term is only needed on its page. Where should each value live?

### Solution

Keep the theme in an application-level provider or shared preference. Keep the table query local unless the view should be shareable or bookmarkable, in which case use URL search parameters. Avoid duplicating the same value in unrelated components.

## Review routine

For each solution, explain the data flow, name the accessible control, and describe the failure state. Test a long label, resize the layout, and add a focused behavior test. These checks show whether an example works beyond the ideal case.

## References

- [Ant Design Form](https://ant.design/components/form)
- [Ant Design Grid](https://ant.design/components/grid)
- [Ant Design Popconfirm](https://ant.design/components/popconfirm)
- [React Router useSearchParams](https://reactrouter.com/api/hooks/useSearchParams)
- [Testing Library user-event](https://testing-library.com/docs/user-event/intro/)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./069-capstone-build-a-form-driven-workflow.md">Previous: Capstone: Build a Form-Driven Workflow</a></td>
      <td align="right"><a href="./071-glossary-troubleshooting-and-next-steps.md">Next: Glossary, Troubleshooting, and Next Steps</a></td>
    </tr>
  </tbody>
</table>

<hr>
