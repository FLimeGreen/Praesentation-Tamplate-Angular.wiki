# Welcome 
Welcome to the Praesentation-Tamplate-Angular wiki!
In this wiki I will give an explantaion for the build in components.


## Component List

| Component | Selector | Purpose |
|---|---|---|
| Bulletpoint | `<app-bp>` | One bullet list item |
| LabeledText | `<app-labeled-text>` | A "Label: value" line that wraps cleanly |
| SlideImage | `<app-slide-image>` | One image with optional heading, anchored to the screen |


## Slide Naming Convention
 
I recommend naming the slides **numerically from left to right** and **alphabetically from top to bottom**. The number is the topic (a column in the overview), the letter is a sub-slide of that topic (a row below it).
 
```
Slide1    Slide2     Slide3     Slide4
          Slide2a    Slide3a
                     Slide3b
```
 
| Column 1 | Column 2 | Column 3 | Column 4 |
|---|---|---|---|
| `Slide1` | `Slide2` | `Slide3` | `Slide4` |
|  | `Slide2a` | `Slide3a` |  |
|  |  | `Slide3b` |  |
 
- The topic slide has no letter (`Slide2`). Its sub-slides get `a`, `b`, `c`, and so on, in the order they are shown.
- A slide without sub-slides (`Slide1`, `Slide4`) is a column with one entry.
### Presentation order
 
With the arrow keys Left/Right the slides are shown one after another, **including** the sub-slides:
 
`Slide1` → `Slide2` → `Slide2a` → `Slide3` → `Slide3a` → `Slide3b` → `Slide4`
 
In the overview (`#`) the arrow keys move through the grid: Left/Right switches the topic, Up/Down switches the sub-slide.
 
### Registering the slides
 
Each inner list in `src/app/slides/slides.ts` is one column. The first entry is the topic slide, the following entries are its sub-slides.
 
```ts
export const SLIDE_GROUPS: Type<unknown>[][] = [
  [Slide1],
  [Slide2, Slide2a],
  [Slide3, Slide3a, Slide3b],
  [Slide4],
];
```
 
### Creating the components
 
The names are only a convention for keeping the files in order. The actual position of a slide is defined by `SLIDE_GROUPS`, not by its name. If you insert a new topic between 2 and 3, either renumber the following files or accept that the numbers no longer match the position.

---