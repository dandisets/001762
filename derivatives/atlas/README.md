# Region maps for the sections of MR243

**No person drew or checked these regions.** They come from public atlases and were placed on the sections by automatic registration. Have an anatomist check them before you rely on them.

205 of the 253 images have maps. The others show the lower medulla, which lies below the template, loose pieces of tissue, or a torn hemisphere.

## Files

- `*_seg-CHARMSARM_dseg.ome.zarr`: borders from the atlases CHARM and SARM.
- `*_seg-HOMBA_dseg.ome.zarr`: names, numbers and colors from HOMBA, the ontology of BICAN. Caudate and putamen have the borders of the HOMBA map; the other regions have the borders of CHARM and SARM.
- In each of them, `labels/regions` holds the regions and `labels/side` the left (1) and right (2) half of the brain.
- `*_from-image_to-LINCtemplate_mode-points_xfm.nii.gz`: for points of the image, the matching point in the LINC macaque template, in mm. It is a map of points, not an affine transform, and it is empty where no region is assigned, so the metadata of the images do not have it.
- `*_desc-area_stats.tsv`: area of each region.
- `seg-CHARMSARM_dseg.tsv` and `seg-HOMBA_dseg.tsv`: number, name, color, HOMBA and UBERON id, and test result of each region.
- `stack.tsv`: position of each section and quality of its fit, one line for each piece of a section. `stack.json` explains the columns.

One label pixel covers 32 x 32 image pixels, about 14 µm. The labels lie on the image as it is stored. Where a bright-field image holds a transform to its dark-field image, its region maps hold the same one, so both open in the same place.

## What the values mean

- 0: no tissue.
- **9999: not assigned.** The place is not sure enough, or the region was not tested. It does not mean that the atlas has no name for it.
- All other values: see the two tables.

A narrow strip along most borders is not assigned, because the borders are not known better than the tests below show. The areas in the tables are therefore smaller than the true areas, often much smaller: for the internal division of the globus pallidus, about a quarter of the outlined area. **Do not use them as sizes of the regions.**

## How right are they?

Outlines were drawn by eye by Claude, an AI model, not by an anatomist, before the final alignment was chosen. Most of them were also used to choose it, so the error on other sections may be larger. The table shows how far the atlas borders lie from these outlines (median), and how much of the published area lies inside them.

| Region | Outlines | Border, CHARM and SARM | Border, HOMBA map | Published area inside the outline (median, CHARM and SARM map) |
|---|---|---|---|---|
| caudate nucleus (head and body) | 18 | 0.25 mm | 0.22 mm | 99 % |
| putamen | 14 | 0.25 mm | 0.31 mm | 98 % |
| globus pallidus, both divisions | 6 | 0.28 mm | uses the CHARM and SARM border | 100 % |
| internal division of the globus pallidus | 4 | 0.39 mm | uses the CHARM and SARM border | 100 % |
| thalamus | 2 | 0.38 mm | uses the CHARM and SARM border | 97 % |
| lateral geniculate nucleus | 8 | 0.46 mm | uses the CHARM and SARM border | 92 % |

The last column uses only outlines where the region was published. The lowest single value is 77 % (lateral geniculate nucleus); in the HOMBA map it is 61 % (caudate nucleus).

Cerebral cortex, cerebral white matter, cerebellum and brainstem are also given. Their borders were not tested.

The border of the primary visual cortex around the calcarine sulcus was compared with the cell layers in Nissl at 20 points: median 0.49 mm, 90 % within 0.98 mm. On the outer surface of the occipital lobe it is 0.6 to 2.7 mm off, so the name is not given there.

Lobes and other cortical areas are not given: there was no test that they passed. Amygdala, hippocampus, substantia nigra and subthalamic nucleus were tested, did not pass, and are not given.

**Left and right are not confirmed.** We inferred them from marker holes in the tissue, which a published description places in the left hemisphere. If this is right, the left side of the brain is on the right in the images as stored. `labels/side` and the column `side` use this.

The LINC template also has a blockface channel, which was built from photographs of 21 brains, one of them this animal. We did not use that channel. The MRI channels come from four other brains.

## Sources and licenses

- Template: LINC macaque template (Gonzales et al., "A multimodal macaque template for aligning ex vivo MRI and microscopy"), DANDI:001372 (draft), CC BY 4.0.
- CHARM, SARM and tissue classes: NMT v2.0 symmetric (Jung et al. 2021, doi:10.1016/j.neuroimage.2021.117997; Hartig et al. 2021, doi:10.1016/j.neuroimage.2021.117996). TemplateFlow distributes them under CC0 1.0; AFNI states no license.
- HOMBA map on the Mac25Rhesus template and HOMBA terms, version 2025: Allen Institute for Brain Science and BICAN (Ding et al. 2026, doi:10.64898/2026.07.30.741796). The files of the Allen Institute state CC BY 4.0; the BALSA page for the same maps lists the WU-Minn HCP terms.

Rules, scripts and versions: https://github.com/sensein/dandi-001762, folder atlas.
