# Order and position of the sections

`stack.tsv` has one line for each image: section, stain, order and position along the cutting direction. `stack.json` explains the columns.

- **`order` follows the sample numbers,** Nissl before tracer at the same number. Before version 0.3.1 it followed the images.
- **In ten groups the images suggest another order** (36 images). `order_by_images` holds that order and `order_group` names the group. The people who cut the brain will be asked.
- The positions come from an automatic fit of the sections to a macaque template. **No person checked them.**
- They are places in the template, not distances measured in this brain.
- Sections without a position have n/a there. They stand at their number, like all others.
