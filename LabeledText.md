# LabeledText
 
A line with a label on the left and a value on the right. If the value is long and wraps, the new lines stay next to the value instead of going under the label.
 
## Parameters
 
| Name | Type | Required | Description |
|---|---|---|---|
| `label` | string | yes | Text on the left. The colon is part of the label. |
 
The content between the tags is the value. HTML inside is allowed.
 
## Example
 
```html
<app-labeled-text label="Info:">Text</app-labeled-text>
<app-labeled-text label="Info">With <code>wild</code> Text</app-labeled-text>
```
 
## Notes
 
- The label never shrinks or wraps (`shrink-0`), only the value does.
- For several entries whose values should line up in one column, use a `<dl>` with `grid grid-cols-[max-content_1fr]` instead.
---
