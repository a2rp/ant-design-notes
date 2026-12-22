# 062 - Connect Forms to APIs and Asynchronous Data

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./061-use-ant-design-with-react-router.md">Previous: Use Ant Design with React Router</a></td>
      <td align="right"><a href="./063-test-components-and-user-flows.md">Next: Test Components and User Flows</a></td>
    </tr>
  </tbody>
</table>

<hr>



Ant Design Form manages field values, validation, and form interaction. It does not decide how an application calls a server, authenticates a request, handles a network failure, or reconciles stale data. Keep those responsibilities explicit so the UI tells users what is happening and preserves their work.

## Learning goals

- Separate API requests from form presentation.
- Model loading, success, empty, and error states.
- Preserve form values and show server validation feedback.
- Prevent duplicate submissions and stale responses.

## Separate the API function from the component

Put request construction in a small API module. Parse responses and check HTTP status because `fetch` does not reject automatically for responses such as 400 or 500:

```js
export async function createProject(values, signal) {
  const response = await fetch('/api/projects', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify(values),
    signal,
  });

  if (!response.ok) {
    const body = await response.json().catch(() => ({}));
    throw new Error(body.message ?? 'The project could not be created.');
  }

  return response.json();
}
```

Production applications may need credentials, CSRF protection, request identifiers, or a shared HTTP client. Never put secret API keys in browser code. Validate and authorize requests on the server even when the client validates fields first.

## Submit an Ant Design Form

`onFinish` runs after the Form's rules pass. Use a loading state, guard duplicate submissions, show a useful error, and report success only after the server confirms it:

```jsx
import { useState } from 'react';
import { Alert, Button, Form, Input, message } from 'antd';
import { createProject } from '../api/projects';

export function CreateProjectForm({ onCreated }) {
  const [form] = Form.useForm();
  const [saving, setSaving] = useState(false);
  const [error, setError] = useState('');

  async function submit(values) {
    if (saving) return;
    setSaving(true);
    setError('');

    try {
      const project = await createProject(values);
      message.success('Project created.');
      form.resetFields();
      onCreated(project);
    } catch (requestError) {
      setError(requestError.message ?? 'Try again in a moment.');
    } finally {
      setSaving(false);
    }
  }

  return (
    <Form form={form} layout="vertical" onFinish={submit}>
      {error && <Alert message={error} showIcon type="error" />}
      <Form.Item
        label="Project name"
        name="name"
        rules={[{ required: true, message: 'Enter a project name.' }]}
      >
        <Input maxLength={80} />
      </Form.Item>
      <Button htmlType="submit" loading={saving} type="primary">
        Create project
      </Button>
    </Form>
  );
}
```

Do not clear the form on failure. Preserve values so users can correct or retry. A `message` is useful for brief confirmation, while a persistent `Alert` near the form is better for an error that needs action. Avoid showing sensitive server details directly.

## Handle server-side field errors

Client rules improve feedback but cannot replace server validation. A server may reject a name that was taken after the form opened. Map known field errors to `form.setFields` so the message appears beside the right control. Keep a general error for failures that do not map to one field. Do not assume every response has the same shape; validate the response schema before using it.

For asynchronous validation, define whether a rule calls an endpoint and how network failures differ from a confirmed invalid value. If the server cannot be reached, do not tell the user their value is invalid. Show a retryable service error instead.

## Fetch data with loading, error, and empty states

Every data view should distinguish loading, failure, no records, and a successful result. Ant Design `Skeleton`, `Spin`, `Alert`, `Empty`, and `Result` provide presentation options. Use them based on the state, not as decoration. A failed request is not an empty result.

For a simple effect-based request, cancel work when the component unmounts or the query changes:

```jsx
import { useEffect, useState } from 'react';

export function useProjects(query) {
  const [state, setState] = useState({ status: 'loading', data: [], error: '' });

  useEffect(() => {
    const controller = new AbortController();

    async function load() {
      setState({ status: 'loading', data: [], error: '' });
      try {
        const response = await fetch(`/api/projects?q=${encodeURIComponent(query)}`, {
          signal: controller.signal,
        });
        if (!response.ok) throw new Error('Projects could not be loaded.');
        const data = await response.json();
        setState({ status: 'success', data, error: '' });
      } catch (error) {
        if (error.name !== 'AbortError') {
          setState({ status: 'error', data: [], error: error.message });
        }
      }
    }

    load();
    return () => controller.abort();
  }, [query]);

  return state;
}
```

For larger apps, use the established data-fetching approach already present in the project, such as route loaders or a query cache. Such tools can coordinate caching, retries, deduplication, invalidation, and background refresh more reliably than copying request effects into many components.

## Protect against stale and duplicate operations

Search requests may finish out of order. Cancel obsolete work where possible or associate each response with the query that created it. A request for an old search term must not overwrite newer results. Disable or guard a submit button while its request is pending, and make retry behavior clear after a failure.

After a successful mutation, decide how related views update. Update local state with the server response, invalidate a cached query, or navigate to the created record. Do not assume the submitted values exactly match server-normalized values.

## Handle slow networks accessibly

Use a loading label or `aria-busy` on the relevant region when appropriate. Keep focus stable while a request is pending, then communicate completion or failure. Do not make a screen reader user wait through a long sequence of decorative loading announcements. For long-running operations, provide progress only when it can be measured and explain how to cancel if that is supported.

### Common questions

**Should the submit button remain enabled while saving?** Usually disable it or otherwise prevent duplicate submission, and show a loading state. Ensure users still know what is happening and can recover from failure.

**Should an API failure reset the form?** No. Preserve entered data so the user can retry. Clear or reset only after confirmed success or an explicit user action.

**Is client-side validation enough?** No. The server must validate and authorize every operation because browser code can be bypassed.

**Should a network error appear as an empty state?** No. Empty means a successful request returned no matching data. A network or server failure needs a retryable error state.

## Key takeaways

- Keep request logic separate from visual form code and check HTTP response status.
- Model loading, success, empty, and error as distinct states.
- Preserve form values on failure and map server validation errors to fields when possible.
- Prevent duplicate or stale operations, and never rely on client validation for security.

## References

- [Ant Design Form](https://ant.design/components/form)
- [Ant Design Alert](https://ant.design/components/alert)
- [Ant Design Skeleton](https://ant.design/components/skeleton)
- [MDN: Using Fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)
- [React: Synchronizing with Effects](https://react.dev/learn/synchronizing-with-effects)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./061-use-ant-design-with-react-router.md">Previous: Use Ant Design with React Router</a></td>
      <td align="right"><a href="./063-test-components-and-user-flows.md">Next: Test Components and User Flows</a></td>
    </tr>
  </tbody>
</table>

<hr>
