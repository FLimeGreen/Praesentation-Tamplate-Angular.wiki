# SlideVideo
 
One video that is fixed to the screen (not part of the text flow), with an optional heading above or below it. The video is scaled to fit its box without distortion, so it never sticks out of the screen. Position and size work exactly like in `SlideImage`.
 
## Parameters
 
| Name | Type | Default | Description |
|---|---|---|---|
| `src` | string | required | Video path or URL |
| `poster` | string | `''` | Preview image shown before the video starts |
| `controls` | flag | `true` | Show the playback controls. Use `controls="false"` to hide them |
| `autoplay` | flag | `false` | Start playing when the slide is shown |
| `loop` | flag | `false` | Repeat the video |
| `muted` | flag | `false` | Play without sound |
| `headingBelow` | flag | `false` | Show the heading below the video instead of above |
| `x` | number (%) | `60` | Distance of the left edge from the screen's left |
| `y` | number (%) | `7.5` | Distance of the top edge from the screen's top |
| `width` | number (%) | `40` | Box width in % of the screen width |
| `height` | number (%) | `85` | Box height in % of the screen height |
 
The box size includes the heading. The video takes whatever space the heading leaves.
 
## Heading slot
 
Any element with the attribute `heading` placed inside the tags is shown as the heading. It can contain HTML.
 
## Layout modes
 
- **Default mode:** none of `x`, `y`, `width`, `height` is set. The video sits on the right edge (right aligned, heading right aligned). The slide text automatically leaves space on the right.
- **Custom mode:** at least one of the four values is set. Values that are not set keep their defaults, so set `x` and `width` together and keep `x + width <= 100` (same for `y + height`). The automatic text spacing is off, so give your text its own padding, for example `class="pr-[50vw]"`.
## Examples
 
```html
<!-- Default: right side, 40% wide, with controls -->
<app-slide-video src="videos/demo.mp4" />
 
<!-- With heading, autoplay and loop (muted) -->
<app-slide-video src="videos/demo.mp4" autoplay loop muted>
  <h3 heading>Combat system in action</h3>
</app-slide-video>
 
<!-- Custom position, heading below, no controls -->
<app-slide-video src="videos/demo.mp4" x="5" y="20" width="50" height="60"
                 headingBelow controls="false" autoplay muted>
  <p heading class="text-muted">Clip 1</p>
</app-slide-video>
```
 
## Video paths
 
- Put videos in `public/videos/` (Angular 18 and newer) or `src/assets/videos/` (older versions).
- Do not include the folder `public/` in the path: use `videos/demo.mp4`, or `assets/videos/demo.mp4` for older versions.
- Use lowercase file names without spaces or special characters.
- If a video does not show up, open `http://localhost:4200/videos/demo.mp4` directly. The dev server may return `index.html` with status 200 for a wrong path.
## Video format
 
Browsers do not reliably play `.MOV` files from phones or cameras. Convert them once to MP4 (H.264, 8-bit):
 
```bash
ffmpeg -i demo.MOV -c:v libx264 -pix_fmt yuv420p -profile:v high -level 4.1 -crf 23 -preset medium -c:a aac -movflags +faststart demo.mp4
```
 
- `-pix_fmt yuv420p` forces 8-bit. Without it, 10-bit sources (new iPhones, HDR) end up as H.264 "High 10", which browsers cannot play. Firefox then reports the file as corrupt even though a desktop player plays it.
- `+faststart` lets the video start before it is fully loaded.
- Add `-an` instead of `-c:a aac` to remove the sound.
- HDR sources look a bit pale after the conversion because the HDR data is not tone-mapped.
Check the result:
 
```bash
ffprobe -v error -select_streams v:0 -show_entries stream=codec_name,profile,pix_fmt -of default=nw=1 demo.mp4
```
 
Expected: `profile=High` and `pix_fmt=yuv420p`.

## Notes
 
- The video uses `position: fixed`, so it stays in place relative to the screen.
- **Slide overview (`#`):** In the thumbnails no video starts and the controls are hidden. Only the metadata is loaded, which keeps the overview fast.
- **Autoplay with sound:** Browsers may block autoplay with sound, for example after reloading the page directly on this slide. Use `muted` to make autoplay work reliably.
- **Keyboard:** After a click the video gives up the focus, so Space and the arrow keys keep changing slides. Press `p` to play or pause the first video on the slide.
- The video restarts from the beginning each time the slide is shown again.
- Only one `app-slide-video` per slide is intended. Multiple videos or a video together with an image need explicit `x`, `y`, `width` and `height` to avoid overlapping.
- **Repository size:** Videos make the repository large quickly. Keep them in the presentation repo, not in the template, and consider Git LFS or adding `public/videos/` to `.gitignore`.

---
