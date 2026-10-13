# SlideImage
 
One image that is fixed to the screen (not part of the text flow), with an optional heading above or below it. The image is scaled to fit its box without distortion, so it never sticks out of the screen.
 
## Parameters
 
| Name | Type | Default | Description |
|---|---|---|---|
| `src` | string | required | Image path or URL |
| `alt` | string | `''` | Alternative text |
| `headingBelow` | flag | `false` | Show the heading below the image instead of above |
| `x` | number (%) | `60` | Distance of the left edge from the screen's left |
| `y` | number (%) | `7.5` | Distance of the top edge from the screen's top |
| `width` | number (%) | `40` | Box width in % of the screen width |
| `height` | number (%) | `85` | Box height in % of the screen height |
 
The box size includes the heading. The image takes whatever space the heading leaves.
 
## Heading slot
 
Any element with the attribute `heading` placed inside the tags is shown as the heading. It can contain HTML.
 
## Layout modes
 
- **Default mode:** none of `x`, `y`, `width`, `height` is set. The image sits on the right edge (right aligned, heading right aligned). The slide text automatically leaves space on the right.
- **Custom mode:** at least one of the four values is set. Values that are not set keep their defaults, so set `x` and `width` together and keep `x + width <= 100` (same for `y + height`). The automatic text spacing is off, so give your text its own padding, for example `class="pr-[50vw]"`.

## Examples
 
```html
<!-- Default: right side, 40% wide, 85% high -->
<app-slide-image src="images/photo.jpg" alt="Photo" />
 
<!-- Heading above (default) -->
<app-slide-image src="images/photo.jpg" alt="Photo">
  <h3 heading>My <em>title</em></h3>
</app-slide-image>
 
<!-- Heading below -->
<app-slide-image src="images/photo.jpg" alt="Photo" headingBelow>
  <p heading class="text-muted">Fig. 1: Description</p>
</app-slide-image>
 
<!-- Custom position and size -->
<app-slide-image src="images/photo.jpg" x="5" y="20" width="30" height="50" />
```
 
## Image paths
 
- Put images in `public/images/` (Angular 18 and newer) or `src/assets/images/` (older versions).
- Do not include the folder `public/` in the path: use `images/photo.jpg`, or `assets/images/photo.jpg` for older versions.
- Use lowercase file names without spaces or special characters.
- If an image does not show up, open `http://localhost:4200/images/photo.jpg` directly. The dev server may return `index.html` with status 200 for a wrong path.

## Notes
 
- The image uses `position: fixed`, so it stays in place relative to the screen, in the slide overview thumbnails as well.
- Only one `app-slide-image` per slide is intended. Multiple images need explicit `x`, `y`, `width` and `height` to avoid overlapping.

---
