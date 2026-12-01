# Logo and icon guidelines

Which forms of the project's logos and icons exist, the space, size and color each one may be used
in, and the uses that are permitted or forbidden.

The permission to use a name or a mark is granted by the [trademark policy](../../TRADEMARKS.md);
this document covers the artwork and how it is placed. A permitted use is made in one of the forms
described here and in no other.

## The marks

Every product has a symbol and a wordmark; the suite has a symbol, a wordmark and a lockup of the
two. A wordmark reads exactly as the name is written in the [trademark
policy](../../TRADEMARKS.md#the-marks). The wordmarks are drawn as artwork rather than set in a live
font, so using them needs no font license.

| Mark | Composition |
|---|---|
| Suite symbol | The Arc symbol alone |
| Suite wordmark | The word "Arc" alone |
| Suite lockup | Suite symbol left of the suite wordmark, on one baseline, at fixed spacing |
| Product symbol | One symbol per product, drawn on the same grid as the suite symbol |
| Product wordmark | One product name alone |
| Product lockup | Product symbol above the product wordmark, centered on it |
| Application tile | Square tile carrying a product symbol inside its safe area |

A product symbol is never paired with another product's wordmark, and the suite lockup never stands
in for a product lockup in an application's about box or launcher.

## Variants

Each mark exists in these variants and in no others.

| Variant | Drawing | Use |
|---|---|---|
| Color | The mark in the brand colorway | Screens, packaging and process color print |
| Black | Solid black silhouette | Single-color print, engraving, stamps and forms |
| White | Solid white silhouette | Dark backgrounds and photographs |
| Reduced | The same drawing with the small details removed | Any placement where the mark is smaller than 24 px |

The reduced variant exists because the fine details of the color drawing close up at small sizes. It
keeps the silhouette of the mark, so a reader recognizes it beside the larger variants.

## Clear space

Clear space is the empty area the mark keeps around itself. Its unit is one quarter of the height of
the symbol in that placement; the unit is never zero, and it is applied on all four sides.

- Nothing enters the clear space: no text, no second mark, no rule, no border, no photograph edge
  and no other graphic element.
- Clear space is measured from the outermost point of the drawing, not from the edge of the file. An
  exported file carries the canvas that holds the clear space, and no file is cropped into it.
- On a photograph or an illustration, the clear space holds a plain part of the image, and the mark
  still meets the contrast rule below.

## Minimum size

A mark is not placed below the size at which its drawing stays legible. The limits apply to the
exported artwork at its natural proportions; a mark is never enlarged or reduced to fit a box that
breaks them.

| Mark | Screen | Print |
|---|---|---|
| Suite symbol | 16 px high | 6 mm high |
| Suite lockup | 88 px wide | 25 mm wide |
| Product symbol | 20 px high | 7 mm high |
| Product lockup | 104 px wide | 30 mm wide |
| Application tile | 32 px square | 10 mm square |

Below 24 px the reduced variant is used. A lockup that cannot reach its minimum width becomes a
symbol, or the name is written in text beside it.

## Color

Each mark appears in one of three colorways and no other:

- **Brand colorway.** The symbol in the brand color, the wordmark in the text color of its
  surroundings.
- **Black.** One solid color, for single-color reproduction.
- **White.** One solid color, for dark or saturated backgrounds.

The rules for placing them:

- The black form and the brand colorway go on light backgrounds; the white form goes on dark
  backgrounds and on images whose local area is dark.
- The mark keeps a contrast ratio of at least 3:1 against what is directly behind it, by the measure
  the [accessibility baseline](../architecture/user-experience.md#accessibility-baseline) states.
  Where a background cannot meet it, the mark is placed on a plain field of its own inside the clear
  space.
- No gradient, drop shadow, bevel, glow, outline, transparency or other effect is added to a mark,
  and no mark is recolored to match a third party's palette.
- Exact color values are properties of the artwork files, not of this document. A mark is placed
  from the artwork and never rebuilt from approximate values.

## Use by the project

Official builds, repositories and project material use the marks as follows.

| Placement | Mark |
|---|---|
| Repository header in a `README.md` | Suite lockup at the top; product lockup in a product repository |
| Organization and repository avatar | Suite symbol, color variant |
| Application launcher and window icon | Application tile of that product |
| About box, installer and signing identity | Product lockup, then the suite lockup and the copyright line of the `NOTICE` file |
| Documentation, presentations and conference material | Suite lockup, color variant |
| Command line and headless output | No mark; the name is written in text |

An official build carries no other project's mark, and a project page carries no mark of a product
that the page does not describe.

## Use by community and third parties

The [trademark policy](../../TRADEMARKS.md) states which uses need no permission. These are the
visual forms of those uses.

| Use | Form |
|---|---|
| An article, book, course, review, comparison or talk about a product | Any variant of the mark it describes, as an illustration of the subject |
| A user group, community forum or meetup | The relevant lockup, with the community's own name in the same banner and the word "community" where the policy requires it |
| A plug-in, extension, script or node-graph package | The name in text in the form the policy states; the product symbol is not used as the plug-in's icon |
| A website linking to the project | The suite symbol, unaltered, as the link graphic |
| Teaching material and templates | The mark of the product the material covers, with the author's name in the same document |

These uses are not permitted:

1. As the icon, favicon, avatar or store listing of anything the project does not publish.
2. In a build made from modified source code, or packaged differently from the official builds,
   unless the trademark policy permits it.
3. Combined with another mark to make a new mark, a badge or a lockup.
4. Redrawn, recolored, rotated, skewed, stretched, cropped, or given text, effects or an enclosing
   shape.
5. As the largest element of a commercial page or package, so that it reads as a product of that
   page.
6. In a way that suggests the project endorses, sponsors, certifies or is affiliated with the use.
7. As the first word of a plug-in, module, service, company, domain, account handle or package name.

## Files and formats

- Each mark is kept as an SVG master, one file per variant, in this repository under
  `assets/brand/<mark>/`. Its origin and license are recorded, as the [agent rules](../engineering/agent-rules.md) require
  for every asset.
- Screen bitmaps are generated from the master at 16, 20, 24, 32, 48, 64, 128, 256, 512 and 1024 px.
  A bitmap is never enlarged to reach a size; the size is generated again.
- Application tiles are delivered as square PNG files with opaque edges, and the platform icon
  containers are built from those files.
- A file carries the mark, the variant and the size in its name, so that a replacement is
  unambiguous. No export is edited by hand.

## Questions

A use that these guidelines do not cover is decided by the suite maintainers, as the [trademark
policy](../../TRADEMARKS.md#questions) states. Ask by opening an issue in
[arc-suite](https://github.com/ACKaraca/arc-suite).
