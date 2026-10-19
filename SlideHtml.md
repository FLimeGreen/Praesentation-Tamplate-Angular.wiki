# SlideHtml
 
One HTML file (for example an example page of the software you present) shown like an image: fixed to the screen, with an optional heading above or below it. The file is rendered in an `<iframe>`, so it is a separate document. The global CSS of the presentation (dark theme, heading styles, ...) does not leak into the example, and the CSS of the example does not leak into the slide. Position and size work exactly like in `SlideImage`.
 
## Parameters
 
| Name | Type | Default | Description |
|---|---|---|---|
| `src` | string | required | Path to the HTML file |
| `alt` | string | `''` | Title of the iframe (accessibility) |
| `viewWidth` | number (px) | not set | Width in px the page is rendered at, then scaled down to the box |
| `interactive` | flag | `false` | Allow clicking and scrolling inside the example |
| `headingBelow` | flag | `false` | Show the heading below the page instead of above |
| `x` | number (%) | `60` | Distance of the left edge from the screen's left |
| `y` | number (%) | `7.5` | Distance of the top edge from the screen's top |
| `width` | number (%) | `40` | Box width in % of the screen width |
| `height` | number (%) | `85` | Box height in % of the screen height |
 
The box size includes the heading. The page takes whatever space the heading leaves.
 
## Heading slot
 
Any element with the attribute `heading` placed inside the tags is shown as the heading. It can contain HTML.
 
## View width
 
An iframe is a window, not a picture. At 40% of the screen width a software UI would be squeezed into a narrow layout. With `viewWidth="1280"` the page is rendered at 1280 px width and then scaled down to fit the box, like a screenshot. Without `viewWidth` the page is rendered at the real box width, without scaling.
 
Typical values: `1280` for a desktop window, `1440` for a wide layout, `390` for a phone layout.
 
## Layout modes
 
- **Default mode:** none of `x`, `y`, `width`, `height` is set. The page sits on the right edge (heading right aligned). The slide text automatically leaves space on the right.
- **Custom mode:** at least one of the four values is set. Values that are not set keep their defaults, so set `x` and `width` together and keep `x + width <= 100` (same for `y + height`). The automatic text spacing is off, so give your text its own padding, for example `class="pr-[50vw]"`.
## Examples
 
```html
<!-- Default: right side, 40% wide, rendered at 1280 px width -->
<app-slide-html src="examples/login.html" viewWidth="1280" alt="Login form" />
 
<!-- With heading, custom position, clickable -->
<app-slide-html src="examples/dashboard.html" viewWidth="1440" interactive
                x="5" y="15" width="55" height="75" headingBelow>
  <p heading class="text-muted">Dashboard of the application</p>
</app-slide-html>
```
 
## File paths
 
- Put the HTML files in `public/examples/` (Angular 18 and newer) or `src/assets/examples/` (older versions), next to your images and videos.
- Do not include the folder `public/` in the path: use `examples/login.html`, or `assets/examples/login.html` for older versions.
- Files the example needs (CSS, images, scripts) are found automatically if they are referenced with relative paths (`style.css`, `img/logo.png`) and lie next to the HTML file.
- Absolute paths inside the example (such as `/css/app.css`) point to the root of the presentation and find nothing. Change them to relative paths.
- Use lowercase file names without spaces or special characters.
- If an example does not show up, open `http://localhost:4200/examples/login.html` directly. The dev server may return `index.html` with status 200 for a wrong path.
## Notes
 
- **Background:** The box has a white background, because examples without their own background color would otherwise be dark on dark. To change it, edit `bg-white` in `slide-html.html`.
- **Scripts:** Scripts inside the example run normally. Without `interactive` all clicks are blocked, so links and forms in the example cannot navigate away.
- **Keyboard:** Without `interactive` the iframe never gets the focus, so the arrow keys and Space keep changing slides. With `interactive` key presses inside the example are forwarded to the presentation. This only works because the file is served from the same address as the presentation, not for external URLs.
- **Slide overview (`#`):** In the thumbnails the pages cannot be clicked. All iframes load at the same time, so many heavy examples can make the overview open more slowly.
- **Why not paste the HTML directly into the slide?** The global styles of the presentation would change the look of the example, and its own styles would change the slide. An iframe keeps both apart. Shadow DOM would also isolate the styles, but scripts do not run there and many pages expect their own `<html>` and `<body>`.
- Only one `app-slide-html` per slide is intended. Multiple elements need explicit `x`, `y`, `width` and `height` to avoid overlapping.

---