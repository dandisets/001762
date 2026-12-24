# Bright field to dark field

The tracer sections were scanned twice, in bright field and in dark field. Each file here holds the transform that brings the two images of the same tissue together. The pixels of the images are not changed.

- 101 transform files, one for each bright-field image that has a dark-field image. Section 13 and the loose pieces of sections 73 and 74 have several bright-field images for one dark-field image.
- Section 24 has two bright-field scans. Section 29 has no dark-field image, and section 23 has no bright-field image.
- **Error:** checked at places that were not used for the fit. `transforms.tsv` lists it for every pair, with a word for the quality. In the typical good pair, half of these places are within 1.4 pixels (0.6 um). In 96 of the 101 pairs, 90 % are within 5 pixels (2.2 um). In 13 of them this holds only with the transform of each half (`good by halves` in `transforms.tsv`); with the transform of the whole slide it is 5 to 14 pixels. In section 16 it holds only outside the scan fault.
- **Two halves:** in some sections the two hemispheres lie differently in the two scans, by up to about 35 pixels. Those files also have one transform for each half, in `Parts`.
- **What remains** comes in blocks and strips that look like the seams of the scanner. One transform per slide cannot remove it.
- **The transforms are automatic, and no person has checked them.** Pairs that a person checks later will be named here.

## Pairs with a limit

| Transform | Quality | Half within (pixels) | 90 % within (pixels) |
|---|---|---|---|
| `sub-MR243_sample-c19s16_stain-FS` | good outside the scan fault | 2.2 | 3.58 |
| `sub-MR243_sample-c19s24_stain-FS_run-1` | less exact | 3.17 | 6.39 |
| `sub-MR243_sample-c19s33_stain-FS` | less exact | 3.33 | 5.43 |
| `sub-MR243_sample-c19s37_stain-FS` | less exact | 5.0 | 8.16 |
| `sub-MR243_sample-c19s39_stain-FS` | less exact | 3.13 | 5.54 |
| `sub-MR243_sample-c19s53_stain-FS` | left half of the image only | 1.56 | 2.88 |

- **Section 53:** only the left half of the image has a transform. In the right half of the image, a strip along the midline lies differently from the rest in the two scans, so one transform does not fit.
- **Section 16:** the dark-field scan has a fault. The block at the top right is displaced by 116 pixels (51 um), and the transform does not hold there. `ScanFault` in the file gives the area.

## Fields

`AffineMicrometer` and `AffinePixel` go from bright field to dark field, `InverseAffine...` go back. `Direction` and `PixelCenter` say exactly how. `NeuroglancerMatrixDarkFieldSource` is the `matrix` of the source transform (axes c, y, x) that shows the dark-field image on the bright-field image, with the bright-field pixel size as `outputDimensions`. It was made for the files of version 0.1.0. Neuroglancer now takes the transform from the metadata of the bright-field image, so do not use this matrix as well. `OMEZarr06Affine` is the matrix (axes c, y, x, micrometers) that is also in the metadata of the bright-field image and, for the axes y and x, of its region maps.

## What is only here

The images hold one transform for the whole slide. Only this folder has the errors and quality words, the transforms of the two halves (`Parts`), the area of the scan fault in section 16, and the transform of section 53, which holds for the left half only. For work at full zoom use `Parts` where it exists.
