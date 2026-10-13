# Bulletpoint
 
A single list item with a square marker. Put several in a row to get a list. No wrapper element is needed.
 
## Parameters
 
None. The content between the tags is the text. HTML inside is allowed.
 
## Example
 
```html
<app-bp>Wild Point 1</app-bp>
<app-bp>Point to <code>no where</code></app-bp>
```
 
## Notes
 
- The component renders a `<li>` without a surrounding `<ul>`. Visually this is identical to a normal list.
- The spacing between items comes from a rule in `styles.css`: `app-bulletpoint + app-bulletpoint > li`.
- To change the marker, edit `list-[square]` in `bulletpoint.html` (for example `list-disc` or `list-none`).
---
