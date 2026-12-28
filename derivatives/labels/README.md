# Region labels on the sections of MR243

**Made by software, not checked by an anatomist.** Nobody drew these regions on the sections. They come from public atlases that were fitted to the sections. Have an anatomist check them before you rely on them.

**The order of 27 images is in question.** All sections follow their sample numbers, Nissl before tracer at the same number. This is not a strict way from front to back: from section 40 on, hindbrain and cerebrum are separate pieces. Tracer 40 and 41 show only the hindbrain, and the hindbrain sections from 56 on begin further forward than the last sections of the cerebrum. `position_mm` in `sections.tsv` says where each section lies. In ten groups the images suggest another order. The labels of these sections carry a warning, and their names may be off by one level or more. The people who cut the brain will be asked.

All labels are in one file, OME-Zarr 0.6: `sub-MR243/micr/sub-MR243_desc-labels_dseg.ome.zarr`.

```
sample-c19s50/labels/ARM               regions of CHARM and SARM; opens first
sample-c19s50/labels/D99               regions of D99 v2
sample-c19s32/labels/HOMBA             basal ganglia of HOMBA; only sections that have them
sample-c19s50/labels/certainty-ARM     how far to trust each place, one for each atlas
sample-c19s50/distance/ARM             distance to the nearest border, um
sample-c19s50/coordinateTransformations/template   the matching point in the LINC template, um
OME/segment_properties/ARM             names for Neuroglancer
```

`c19` are the tracer sections, `c09` the Nissl sections. An `a` or `b` at the end means that the section was scanned in parts. The root lists all sections and their images. One label pixel is about 14 um. The labels lie on the dark-field image of a tracer section and on the Nissl image. The `scene` of a tracer section holds the way to its bright-field images.

Exceptions:

- Tracer 29: the labels lie on the bright-field image. There is no dark-field image.
- Tracer 23, tracer 73a, tracer 73b and tracer 74a: no way to a bright-field image.
- Tracer 13 and tracer 24: two bright-field images each.
- Tracer 53: the way to the bright-field image is a coarser fit of ours, not the one in `derivatives/bfdf`.
- Nissl 75a and Nissl 75b: the image file has no pixel size. The size of the other sections is assumed.
- Nissl 40, Nissl 42 and Nissl 63: `not_assigned_note` says which parts have no name, and why.

## Atlases

| Set | Atlas | Source | Please cite | Terms |
|---|---|---|---|---|
| `ARM` | CHARM and SARM, level 6, from the NMT v2.1 symmetric package | AFNI | Jung et al. 2021, doi:10.1016/j.neuroimage.2021.117997; Hartig et al. 2021, doi:10.1016/j.neuroimage.2021.117996 | AFNI states no license |
| `D99` | D99 v2.0 | AFNI | Saleem et al. 2021, doi:10.1016/j.neuroimage.2021.118759 | No license stated. AFNI asks to cite the paper and not to modify the labels |
| `HOMBA` | HOMBA, basal ganglia, 2025, on Mac25Rhesus | Allen Institute for Brain Science and BICAN | Ding et al. 2026, doi:10.64898/2026.07.30.741796 | CC BY 4.0 in the files |

- **Template of all sets:** LINC macaque template (Gonzales et al.), DANDI:001372, draft, CC BY 4.0.
- Names and numbers are those of the atlases. We only fitted the atlases to the sections. 9998 (white matter of the cerebrum) and 9999 (not assigned) are ours.
- Our part of the work is CC BY 4.0. The terms of the atlases above stay as they are.

## Certainty

| Value | Meaning |
|---|---|
| 1 | tested on this section |
| 2 | tested within 3 levels |
| 3 | not tested |
| 4 | near a border: closer than the border error |
| 5 | near a border between cortical areas: from the atlas only, not seen in the section |
| 6 | white matter |
| 7 | not assigned |
| 8 | gray and white matter of the image do not match the atlas here |
| 9 | the order of this section is in question |

"Tested" means that the border was compared with outlines drawn by eye by Claude, an AI model, not by an anatomist. It is agreement, not proof.

## Know before use

- **Most regions were not tested.** `regions_by_section.tsv` says it for each region on each section.
- Borders between cortical areas come from the atlas alone.
- **After the fit, no border was moved to follow the image.** Where gray and white matter of the image do not match the atlas, the place has certainty 8.
- Tissue up to 1.25 mm outside the labels of the atlas has the nearest label.
- The 3-D warp to the template was computed while eight of the ten groups stood at the place that the images suggest. After they were moved to number order, only their depth and their fit in the plane were computed again.
- The lower medulla lies below the template, and loose pieces have no place in it. In these sections all tissue is "not assigned": tracer 68, tracer 69, tracer 70, tracer 71, tracer 72, tracer 73a, tracer 73b, tracer 74a, Nissl 72, Nissl 73, Nissl 74, Nissl 75a and Nissl 75b.
- **Weak places:** in Nissl 40, borders cross white matter at the side of the cortex, beside the hippocampus and at the outer edge of the thalamus. The ten groups with the order in question are the other weak place.
- Missing tissue is not filled.
- **Left and right are not confirmed.** They were inferred from marker holes in the tissue.

## Tables

- `seg-<set>_dseg.tsv`: number, name, abbreviation and color of each region. `mapping` is the general tissue class of BIDS (2 white matter, 8 cortex, 9 deep gray matter, 10 brainstem, 11 cerebellum), taken from the groups in the atlas. `uberon_id` is only in the HOMBA table, from the HOMBA ontology. We made no links between atlases of our own.
- `sections.tsv`: order, position, main regions and warning of each section.
- `regions_by_section.tsv`: area and certainty of each region on each section.

## Where they come from

`prov/` holds the steps, programs and source files, with checksums. It follows the draft of BIDS for provenance (BEP028, bids-specification pull request 2099, commit 404588085e38f83bac9fb758be9fab8978cbef57). This is a draft, so the released BIDS validator does not know these files yet. The names of the images of each section are in the store, with their DANDI checksums.

Scripts: https://github.com/sensein/dandi-001762, folder atlas, commit a2a394a992c0f995f771c335592063cece388fb7.

## A new run

A new run gives nearly the same labels, not exactly the same ones. Two runs were compared, on all 152 sections.

| Set | Tissue pixels that differ | Median Dice per region | Regions with Dice under 0.9 |
|---|---|---|---|
| `ARM` | 1.4 % | 0.985 | 30 of 672 |
| `D99` | 1.5 % | 0.983 | 16 of 361 |
| `HOMBA` | 0.06 % | 0.992 | 0 of 18 |

- The share of pixels leaves out Nissl 40 and tracer 42. There the first run had another cut of Nissl 40, and 12 % and 20 % of the pixels differ. This cut also changed the sections next to it a little. The other two columns hold all sections.
- A few small regions can appear or be gone: regions 1800 and 1821 of `ARM` and region 231 of `D99` were only in one of the two runs.
- These labels are from the second run. It used files made earlier for three parts: the small copies of the images (`reduce.py`), the downloaded atlases and templates, and the comparison with the depth of the template (`depth2.py`).
- The labels were made with the scripts of the commit above. This text was written with a later version of `dataset21.py`.
- This is agreement between two runs, not accuracy.
