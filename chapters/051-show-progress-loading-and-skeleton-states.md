# 051 - Show Progress, Loading, and Skeleton States

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./050-give-feedback-with-alert-message-and-notification.md">Previous: Give Feedback with Alert, Message, and Notification</a></td>
      <td align="right"><a href="./052-handle-empty-results-and-use-result-watermark-and-qrcode.md">Next: Handle Empty Results and Use Result, Watermark, and QRCode</a></td>
    </tr>
  </tbody>
</table>

<hr>



Progress, Spin, and Skeleton tell users that work is happening, but each communicates a different state. Progress is useful when completion can be measured. Spin indicates ongoing work when the duration or percentage is unknown. Skeleton reserves the shape of content while it loads, especially on a first visit.

## Learning goals

- Choose Progress, Spin, or Skeleton based on what is known.
- Show determinate progress only when the percentage is meaningful.
- Use Spin for local or page-level waits without blocking unnecessarily.
- Match Skeleton to the content that will replace it.
- Separate initial loading, refresh, empty, and error states.
- Avoid indefinite or misleading loading indicators.

## 1. Use Progress for measurable work

```jsx
<Progress percent={uploadPercent} status={uploadStatus} />
```

Use Progress when the application can report a meaningful amount completed, such as bytes uploaded or a known number of steps. Common line statuses include normal, active, exception, and success depending on the component type and version.

```jsx
<Progress
  percent={completedTasks / totalTasks * 100}
  format={() => `${completedTasks} of ${totalTasks} tasks`}
/>
```

Guard the calculation when `totalTasks` is zero. Do not show a percentage derived from an arbitrary timer when the actual work may take longer or finish earlier. If the total is unknown, use an indeterminate indicator rather than inventing precision.

## 2. Use Spin for an unknown-duration wait

```jsx
<Spin spinning={isLoading} delay={250}>
  <section aria-busy={isLoading}>
    <Typography.Title level={2}>Recent activity</Typography.Title>
    <ActivityList items={items} />
  </section>
</Spin>
```

Spin can wrap content or appear by itself. A short delay avoids flashing a spinner for requests that finish quickly. Prefer a local spinner around the region being updated rather than blocking the entire page when the rest of the page remains usable.

Use a full-page loading state only when the entire view is unavailable. Keep its accessible announcement concise. When updating existing data, retaining old content with a subtle refresh indicator may be less disruptive than replacing everything with a spinner.

## 3. Use Skeleton for the expected content shape

```jsx
function ArticlePanel({ loading, article }) {
  if (loading) {
    return <Skeleton active avatar paragraph={{ rows: 4 }} />;
  }

  return <ArticleContent article={article} />;
}
```

Skeleton works best when it resembles the content that will replace it. It is useful on first load of cards, lists, or profile sections. It should not remain after a successful empty response. Use the real empty state then.

Skeleton is a placeholder, not a completion estimate. Provide an accessible loading status around it when assistive technology needs to know that content is being fetched.

## 4. Keep loading, empty, and error distinct

```jsx
if (isLoading && !data) return <ActivitySkeleton />;
if (error && !data) return <LoadError onRetry={reload} />;
if (!data?.length) return <Empty description="No activity yet." />;

return <ActivityList items={data} refreshing={isRefreshing} />;
```

An empty result means the request succeeded and returned no records. An error means the request did not succeed. A refresh can keep the previous data visible while showing a non-blocking indicator. Do not use an endless spinner for a failed request.

## 5. Report progress honestly

For operations with stages, show meaningful stage names or `Steps`. For operations with a reliable byte count, calculate actual percentage. Include a cancel action only when cancellation is supported. If cancellation is requested, report whether the operation stopped or is still cleaning up.

For background work, show progress near the initiating context and provide a way to find the result later. Avoid changing the progress backwards unless the operation genuinely recalculates total work, and explain recalculation if it could surprise people.

## 6. Respect motion and announcements

Loading animations should be subtle and not flicker. Respect reduced-motion preferences for custom animation. Use `aria-busy` on a region whose content is being updated and an appropriate status announcement when a wait begins or ends. Do not announce every small progress tick to a screen reader; expose meaningful milestone updates.

## 7. Prevent duplicate submissions

When a form is saving, disable or mark the submit action as loading to prevent duplicate requests. Keep the state local to the operation. If the request fails, restore the action and preserve values.

```jsx
<Button type="primary" htmlType="submit" loading={saving}>
  Save changes
</Button>
```

For actions where duplicate requests are harmful, the service should also use idempotency or deduplication. A disabled button alone is not a data-integrity guarantee.

## Common questions

### When should I show a percentage?

Show it only when the percentage measures actual work and can be calculated reliably. Use an indeterminate spinner when the amount or duration is unknown.

### Why use a delay on Spin?

A short delay prevents a brief request from flashing a spinner that distracts from the content.

### Should Skeleton be used for every load?

No. Skeleton is helpful for initial loading when the content shape is known. For a small action or refresh, a local Spin or button loading state may be better.

### Should old content disappear while refreshing?

Not necessarily. If old content is still useful, keep it visible and indicate that it is refreshing. Replace it only when showing stale information could mislead users.

### Is a loading spinner an empty state?

No. Loading means work is pending. Empty means the request succeeded and there is no content to show.

## Practice questions with answers

1. **A file upload reports bytes sent and total bytes. Which component can show the percentage?**  
   Use Progress and calculate `percent` from actual transferred and total bytes.

2. **A fast search often finishes in 80 milliseconds. How can the UI avoid a spinner flash?**  
   Use a short `delay` on Spin or avoid showing a loading indicator for such a brief operation.

3. **A first load will show a profile card. What can reserve the card's layout?**  
   Use a Skeleton with avatar and text placeholders that approximate the card's shape.

4. **The request failed and no previous data exists. Should the interface keep spinning?**  
   No. Show an error state with a retry action.

5. **The app shows 83% based only on elapsed time, but the work can stall. Is that honest progress?**  
   No. Use an indeterminate state or report only real measured progress and stages.

## Key takeaways

- Progress is for measurable completion, Spin for an unknown wait, and Skeleton for expected content shape.
- Do not confuse loading, empty, refresh, and error states.
- Keep useful old data visible during refresh when it remains trustworthy.
- Avoid fake percentages and endless spinners.
- Use loading states to prevent duplicate actions while preserving a retry path.

## References

- [Ant Design Progress](https://ant.design/components/progress/)
- [Ant Design Spin](https://ant.design/components/spin/)
- [Ant Design Skeleton](https://ant.design/components/skeleton/)
- [WAI-ARIA: `aria-busy`](https://www.w3.org/TR/wai-aria-1.2/#aria-busy)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./050-give-feedback-with-alert-message-and-notification.md">Previous: Give Feedback with Alert, Message, and Notification</a></td>
      <td align="right"><a href="./052-handle-empty-results-and-use-result-watermark-and-qrcode.md">Next: Handle Empty Results and Use Result, Watermark, and QRCode</a></td>
    </tr>
  </tbody>
</table>

<hr>
