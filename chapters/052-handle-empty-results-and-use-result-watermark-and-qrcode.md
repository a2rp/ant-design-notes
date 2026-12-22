# 052 - Handle Empty Results and Use Result, Watermark, and QRCode

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./051-show-progress-loading-and-skeleton-states.md">Previous: Show Progress, Loading, and Skeleton States</a></td>
      <td align="right"><a href="./053-guide-users-with-tour.md">Next: Guide Users with Tour</a></td>
    </tr>
  </tbody>
</table>

<hr>



Empty, Result, Watermark, and QRCode solve different needs. Empty explains that a collection has no content. Result summarizes an important operation outcome. Watermark marks a region. QRCode encodes a value that can be scanned. Each needs clear context and should not replace the underlying meaning with decoration.

## Learning goals

- Distinguish an empty state from loading and failure.
- Show a useful Empty description and next action.
- Present operation completion with Result.
- Add a Watermark while understanding its limits.
- Create a QRCode with a concise, correct value.
- Handle expired, scanned, or unavailable QR states.

## 1. Explain an empty collection

```jsx
import { Button, Empty } from 'antd';

<Empty
  description="No projects match these filters."
  image={Empty.PRESENTED_IMAGE_SIMPLE}
>
  <Button type="primary" onClick={clearFilters}>Clear filters</Button>
</Empty>
```

An empty state should explain the reason when known and offer a useful next step. “No projects match these filters” is different from “No projects yet.” For a first-use state, a Create action may be appropriate. For a search with no match, suggest adjusting or clearing the query.

Do not show Empty while a request is pending. Show a loading state until it completes. If the request fails, show an error and retry path rather than saying there is no data.

## 2. Use Result for an important operation outcome

```jsx
<Result
  status="success"
  title="Workspace created"
  subTitle="Your workspace is ready. Invite teammates to start collaborating."
  extra={[
    <Button type="primary" key="open" href="/workspace">
      Open workspace
    </Button>,
    <Button key="invite" href="/workspace/members/invite">Invite teammates</Button>,
  ]}
/>
```

Result is a stronger feedback pattern than a temporary toast. Use it when the operation's outcome deserves a complete screen or a focused result area. Include the outcome, relevant identifier or next step, and actions that follow naturally.

Use the appropriate status such as `success`, `error`, `info`, `warning`, or a supported HTTP status. Avoid displaying an operation as successful until it is actually confirmed.

## 3. Add a Watermark for identification

```jsx
<Watermark content="Confidential · Northstar Workspace">
  <section className="report-preview">
    <ReportDetails report={report} />
  </section>
</Watermark>
```

Watermark is a visual label for a page region. Keep it subtle enough to preserve readability. It can help identify copied or displayed content, but it cannot prevent screenshots, downloads, or data access. Never treat a client-rendered watermark as a security control. Apply authorization and data protection on the server.

If the watermark image fails, text content can provide a fallback in supported versions. Consider overlays such as Modal and Drawer and check whether the watermark should inherit into them.

## 4. Generate a QR code

```jsx
<QRCode
  value="https://example.com/invite/abc123"
  size={192}
  type="svg"
  errorLevel="M"
  aria-label="QR code for the workspace invitation"
/>
```

Use a short, valid value. Long URLs create denser codes that are harder to scan. A short URL can improve reliability, but it must be managed by a service you trust. Show the destination as readable text and provide a Copy link action as an alternative to scanning.

Do not encode sensitive data directly in a QR code. A photographed code can be copied. For invitations or access links, use a revocable token with limited scope and an expiration policy on the service.

## 5. Communicate QR lifecycle states

QRCode supports status states such as active, expired, loading, and scanned in versions that provide them. Give each state a clear label and an action when appropriate.

```jsx
<QRCode
  value={inviteUrl}
  status={expired ? 'expired' : 'active'}
  onRefresh={refreshInvite}
  statusRender={(status) => {
    if (status === 'expired') {
      return <Button onClick={refreshInvite}>Create a new invite code</Button>;
    }
    return <Typography.Text>Scan to join the workspace</Typography.Text>;
  }}
/>
```

Verify status and callback names against the installed component version. Make the URL available as text because scanning may not be possible for every user or device.

## 6. Test QR readability and value safety

Test codes at the actual rendered size on common mobile devices and with lower-quality displays. Use adequate contrast and a quiet zone. If adding a logo in the center, test scan reliability and choose an error correction level appropriate to the design.

Never include passwords, private keys, or permanent credentials in an encoded string. QR codes are visible content and can be copied or retained.

## Common questions

### Is “no data” an acceptable message for every empty state?

It is too generic in most cases. Say whether the collection is new, filtered, or empty and offer a relevant action.

### Is Result always a full page?

No. It can be used in a focused page or region. Use it when the outcome deserves clear attention, not for every minor save.

### Does Watermark stop someone from taking a screenshot?

No. It is a visual identification mark, not access control or copy protection.

### Can a QR code contain a private invitation token?

It can contain a short-lived, revocable token if the service enforces its scope and expiration. Treat the code as public once displayed or shared.

### What can someone do if they cannot scan the QR code?

Provide the destination or invitation URL as readable text with a Copy action, and explain whether the code has expired.

## Practice questions with answers

1. **A filter returned no matching records. What should Empty say?**  
   State that no records match the current filters and provide a way to clear or change them.

2. **A payment request failed, and the current list is empty because it did not load. Should the page show Empty?**  
   No. Show the request error and a retry action. Empty is for a successful result with no records.

3. **A dashboard watermark is removed by a user with browser tools. Was the security boundary defeated?**  
   No security boundary should rely on the watermark. Access control and protection of the data must be enforced by the service.

4. **An invite QR code expires. What should the interface provide?**  
   Explain that it expired and let an authorized user create a new code. Keep a readable link option when safe and useful.

5. **Why include a Copy link button beside a QR code?**  
   It provides an alternative for users who cannot scan, are on the same device, or prefer keyboard interaction.

## Key takeaways

- Empty explains a successful zero-result state; loading and failure need different interfaces.
- Result gives important operation outcomes a clear next step.
- Watermark identifies content but does not secure it.
- QRCode values should be short, readable, revocable when sensitive, and available as text too.
- Test scanning and lifecycle states with the actual deployed size and contrast.

## References

- [Ant Design Empty](https://ant.design/components/empty/)
- [Ant Design Result](https://ant.design/components/result/)
- [Ant Design Watermark](https://ant.design/components/watermark/)
- [Ant Design QRCode](https://ant.design/components/qr-code/)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./051-show-progress-loading-and-skeleton-states.md">Previous: Show Progress, Loading, and Skeleton States</a></td>
      <td align="right"><a href="./053-guide-users-with-tour.md">Next: Guide Users with Tour</a></td>
    </tr>
  </tbody>
</table>

<hr>
