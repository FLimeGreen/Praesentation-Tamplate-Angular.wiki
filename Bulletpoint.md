# Bulletpoint
 
A single list item with a square marker. Put several in a row to get a list. No wrapper element is needed.
 
## Parameters
 
None. The content between the tags is the text. HTML inside is allowed.
 
## Example
 
```html
<app-bulletpoint>Gathering fight data</app-bulletpoint>
<app-bulletpoint>Updating attack moves to <code>IK</code></app-bulletpoint>
```
 
## Notes
 
- The component renders a `<li>` without a surrounding `<ul>`. Visually this is identical to a normal list.
- The spacing between items comes from a rule in `styles.css`: `app-bulletpoint + app-bulletpoint > li`.
- To change the marker, edit `list-[square]` in `bulletpoint.html` (for example `list-disc` or `list-none`).
---
