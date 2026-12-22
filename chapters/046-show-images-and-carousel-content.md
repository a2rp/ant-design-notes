# 046 - Show Images and Carousel Content

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./045-explain-records-with-descriptions-and-timeline.md">Previous: Explain Records with Descriptions and Timeline</a></td>
      <td align="right"><a href="./047-organize-content-with-collapse-and-calendar.md">Next: Organize Content with Collapse and Calendar</a></td>
    </tr>
  </tbody>
</table>

<hr>



`Image` displays a picture and can provide a preview interaction. `Carousel` cycles through a small set of related slides. Both can save space, but they need accessible descriptions and predictable controls. A carousel should not hide important content behind automatic movement.

## Learning goals

- Display an image with useful alternative text and dimensions.
- Configure preview, preview groups, and fallback behavior.
- Compose a Carousel with slides, indicators, and controls.
- Decide whether autoplay is appropriate and how users can pause it.
- Keep image loading and failure states understandable.
- Avoid using a carousel as a substitute for clear content hierarchy.

## 1. Display and preview an image

```jsx
import { Image } from 'antd';

<Image
  width={320}
  height={220}
  src="/media/team-workshop.webp"
  alt="Four teammates reviewing a project plan around a table"
  style={{ objectFit: 'cover' }}
/>
```

Use meaningful alternative text when the image communicates information. If it is decorative and the nearby text already provides the same information, use an empty alt. Define dimensions or aspect ratio to reduce layout shift while the image loads. Keep image sources local or hosted by a service that is part of the app's deployment plan.

Image preview is enabled by default. Disable it for decorative or non-interactive pictures:

```jsx
<Image src={avatarUrl} alt="" preview={false} />
```

For related images, `Image.PreviewGroup` provides navigation through a collection:

```jsx
<Image.PreviewGroup>
  {photos.map((photo) => (
    <Image key={photo.id} src={photo.src} alt={photo.alt} width={160} />
  ))}
</Image.PreviewGroup>
```

Keep each image's alternative text specific. A group preview does not remove the need for useful descriptions.

## 2. Loading and image failures

Use a placeholder for slow-loading images and a fallback for a failed source where supported by the installed version. Do not render a broken image icon with no explanation.

```jsx
<Image
  src={article.cover}
  alt={article.coverAlt}
  placeholder
  fallback="/images/image-unavailable.svg"
/>
```

The fallback should be available in the deployed app and should not recursively point to the same broken URL. If an image is important to the task, provide a textual equivalent or a retry action.

## 3. Build a small Carousel

```jsx
import { Carousel, Image, Typography } from 'antd';

<Carousel arrows dots autoplay={false}>
  {stories.map((story) => (
    <article key={story.id}>
      <Image
        src={story.image}
        alt={story.imageAlt}
        preview={false}
        width="100%"
      />
      <Typography.Title level={3}>{story.title}</Typography.Title>
      <Typography.Paragraph>{story.summary}</Typography.Paragraph>
    </article>
  ))}
</Carousel>
```

Keep slides at the same content level. Use arrows and dots when the number of slides is small enough to understand. The current API includes `arrows`, `dots`, `autoplay`, `autoplaySpeed`, `fade`, and `infinite`; check exact support in the installed version.

## 4. Use autoplay with care

Autoplay can move content before a person has finished reading it. If it is not essential, turn it off. If it is used, provide visible previous and next controls and a pause or stop mechanism, respect reduced-motion preferences, and avoid moving focus when the slide changes. Keep the interval long enough to read the slide.

```jsx
function StoryCarousel() {
  const [reducedMotion, setReducedMotion] = useState(false);
  const [autoplayEnabled, setAutoplayEnabled] = useState(false);

  useEffect(() => {
    const preference = window.matchMedia('(prefers-reduced-motion: reduce)');
    const updatePreference = () => setReducedMotion(preference.matches);
    updatePreference();
    preference.addEventListener('change', updatePreference);
    return () => preference.removeEventListener('change', updatePreference);
  }, []);

  return (
    <>
      <Button
        aria-pressed={autoplayEnabled}
        onClick={() => setAutoplayEnabled((enabled) => !enabled)}
      >
        {autoplayEnabled ? 'Pause slides' : 'Play slides'}
      </Button>
      <Carousel
        autoplay={!reducedMotion && autoplayEnabled}
        arrows
        dots
        autoplaySpeed={7000}
      >
        {/* related slides */}
      </Carousel>
    </>
  );
}
```

This example reads the browser preference after mount and responds if it changes. Autoplay remains off until the user asks for it. Autoplay should not be the only way to discover content.

## 5. Provide slide context

Indicators should communicate position or a title where possible. If several slides are important, make them available as a list of links or cards elsewhere on the page too. A carousel can be hard to scan and may hide content from people who do not use its controls.

Give meaningful headings inside each slide. Avoid duplicate announcements from the active slide and hidden slides. Test keyboard navigation and screen reader behavior with the actual component version.

## 6. Choose Image, Carousel, or a gallery

- Use a single Image for one important picture.
- Use PreviewGroup for a set of related images with a lightbox.
- Use Carousel for a small sequence where one slide at a time makes sense.
- Use a gallery grid when people need to scan or compare many images at once.

Do not place dozens of unrelated items in a carousel just to reduce page length.

## Common questions

### Is `alt` required on every image?

Every image needs an appropriate alternative. Informative images need a concise description. Decorative images should have empty alternative text so they do not create noise.

### Does Image PreviewGroup automatically describe images?

No. It provides preview navigation, but each image still needs a meaningful alternative and the collection should have context.

### Should a Carousel autoplay by default?

Usually not unless automatic movement clearly serves the task. If enabled, provide a way to pause it and respect reduced-motion preferences.

### What if an image fails to load?

Show a useful fallback and keep any important information available as text. For critical media, provide a retry path.

### When is a gallery better than a carousel?

Use a gallery when people need to scan, compare, or choose among many images at once. A carousel suits a short sequence of related content.

## Practice questions with answers

1. **An article cover communicates the subject of the story. What should its alt text contain?**  
   A concise description of the visual information relevant to the story, rather than a file name or generic phrase such as “image.”

2. **A carousel rotates every two seconds and has no pause button. What should be improved?**  
   Disable autoplay or add a visible pause control, increase the interval, provide manual navigation, and respect reduced-motion preference.

3. **A decorative background image sits beside an identical heading. What alt is suitable?**  
   An empty alt, `alt=""`, because the image adds no separate information.

4. **Users need to compare eight product photos. Which presentation is more suitable?**  
   A gallery grid with preview controls is usually clearer than hiding seven photos behind a carousel.

5. **A preview image fails after deployment. What should be checked?**  
   Confirm the asset path and case match the deployed files, provide a valid fallback, and make sure the important content remains available as text.

## Key takeaways

- Provide an appropriate alternative for every image.
- Image can preview one picture or a related group.
- A Carousel should be small, manually controllable, and considered carefully before autoplay.
- Loading and failure states need a useful fallback.
- Choose a gallery when simultaneous scanning matters more than one-at-a-time presentation.

## References

- [Ant Design Image](https://ant.design/components/image/)
- [Ant Design Carousel](https://ant.design/components/carousel/)
- [W3C WAI: Images tutorial](https://www.w3.org/WAI/tutorials/images/)
- [W3C WAI: Carousels tutorial](https://www.w3.org/WAI/tutorials/carousels/)

<hr>

<table>
  <tbody>
    <tr>
      <td><a href="./045-explain-records-with-descriptions-and-timeline.md">Previous: Explain Records with Descriptions and Timeline</a></td>
      <td align="right"><a href="./047-organize-content-with-collapse-and-calendar.md">Next: Organize Content with Collapse and Calendar</a></td>
    </tr>
  </tbody>
</table>

<hr>
