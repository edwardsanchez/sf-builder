# Arrows

Read this for any arrow or arrowhead.

## Name and build arrows by family

Three native families differ by head and by cut ([arrow reference](../../guide/MANUAL.md#draw-arrows)). Tell them apart by the head:

- `arrow.*`: a stroked shaft with an open 90° chevron head and round caps. One cut.
- `arrow.trianglehead.*`: a stroked shaft with a solid triangular head of 74–80°, rounded at the tip and back corners. One cut. Use `shape = "arrowhead"` with `family = "triangle"` for a straight head. Link curved heads from `gobackward` or `arrow.trianglehead.clockwise`.
- `arrowshape.*`: a broad enclosed silhouette with an outline and a fill.

## Choose the family by the space

Use the trianglehead when the arrow is small, curved or squeezed beside another object, and the chevron when it stands alone or has room. A request that names `arrow.trianglehead` means it.

- **Standing alone**, straight arrows use the chevron: 109 of 119 measured symbols. The other 10 are the small `arrow.trianglehead.*.viewfinder` arrows.
- **In a combined name** the chevron still leads (68 symbols with open heads against 26 with solid heads among combined names spelled `arrow`). The trianglehead takes the tight spots: two arrows beside a device or a person (`iphone.and.arrow.left.and.arrow.right.inward`, `person.and.arrow.left.and.arrow.right`), a joystick (`arcade.stick.and.arrow.up`), water (`water.waves.and.arrow.up`). Its heads are smaller (median span 530 against 659 at Regular) on shorter arrows (median 727 against 869).
- **Circular and rotating arrows** are triangleheads, in `arrow.clockwise`, sync and refresh forms (137 trianglehead names against 60 plain legacy spellings).
- **Entering a container**, a regular arrow keeps the chevron: `square.and.arrow.down`. Badges keep it too (17 of 18).

## Link or build the head

`arrowtriangle` (a 52° triangle) is a separate symbol, not a head. For a small head, link a miniature: `rotate.right#1`, `gobackward` or `arrow.trianglehead.down.viewfinder#1` with `contour = 0`. For an authored curved shaft, squiggle or turn, use `shape = "arrowhead"` at the shaft's end; `sfbuilder arrows NAME --recipes DIR` prints each stroked part's end tangent. A linear arrow is one cut unless it is attached to a fillable shape (`attached`). Declare `[[arrow]]` so the name, head, alignment, proportions and mirrored variants are checked. A declared head drawn as a path, or `shape = "arrowhead"` on a straight shaft, is a design deviation that names the native source to link (`arrow.down`, `arrowshape.down`).
