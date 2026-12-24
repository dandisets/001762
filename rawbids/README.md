# Macaque MR243: Nissl and tracer sections

**WORK IN PROGRESS.** Files, names and region maps may still change.

Microscope images of brain sections of one rhesus macaque (*Macaca mulatta*), MR243. Each image is one OME-Zarr file.

| Images | Stain | Mode | Number |
|---|---|---|---|
| `*_stain-nissl_*BF` | Nissl | bright field | 77 |
| `*_stain-FS_*BF` | tracer Fluorescein Dextran | bright field | 102 |
| `*_stain-FS_*DF` | tracer Fluorescein Dextran | dark field | 74 |

## Names

Example: `sub-MR243_sample-c19s13_stain-FS_chunk-02_BF.ome.zarr`

- `sample` is the physical section: series (`c09` Nissl, `c19` tracer) and section number from the old file name. **c09s13 and c19s13 are different sections.**
- Bright field (BF) and dark field (DF) with the same sample show the same section. They are separate images and do not lie on top of each other as stored.
- `chunk` is a piece of a section, a = 01, b = 02 and so on. Bright and dark field count their pieces separately.
- `run` is a second scan. Only c19s24 has two; one of them had the old number 23. So c19s23 has no bright field here, and c19s29 has no dark field.
- **The section number is not the position in the brain.** The best known order is in `derivatives/stack/stack.tsv` of the study.
- The old file name is in `sub-MR243/sub-MR243_scans.tsv` and in `SourceFile` in the JSON file beside each image.

## Before you measure

- **The images were compressed with loss more than once.** Bright field: JPEG XR at quality 85 in the CZI file of the scanner, then JPEG 2000 at 17:1 to 20:1, then JPEG XL here. Dark field: JPEG 2000 at 20:1 to 80:1, then JPEG XL here; what came before is not known. The 7 bright-field images named below are an exception: JPEG 2000 without loss, and what came before is not known. `CompressionHistory` in each JSON file has the steps.
- **The pixel size is assumed for 7 bright-field images**: chunks 01, 05, 06, 09 and 15 of c19s73 and both chunks of c09s75. Their JPEG 2000 files had no metadata. For the 5 pieces of c19s73, the alignment with dark field agrees with the value to 0.1 %; the 2 pieces of c09s75 could not be checked. All other pixel sizes come from the files: 0.438748 µm in bright field, 0.439701 µm in dark field.
- **Left and right are not confirmed.** The images are stored as they came, not turned or mirrored.
- **The dark-field image of c19s16 has a stitching fault.** The block at the top right is 116 pixels (51 µm) too low against the rest. `Remarks` in its JSON file gives the place.
- Dark-field images look almost black until you brighten them.
- Around the tissue, bright-field images are plain white beyond an edge with steps.
- On c19s73 and c19s74 lie loose pieces of tissue. It is not known whether they come from one section.

## To be added or confirmed

Age, sex and weight of the animal; left and right; fixation; section thickness; the dye of the Nissl stain; the place of the tracer injection; how the tracer was made visible; scanner and optics of the dark-field images. These details will be added to the metadata.

## How to read the images

The pixels are compressed with JPEG XL inside Zarr version 3. This codec is proposed for Zarr but was not in its list of registered codecs in December 2026, so the public Neuroglancer, for example, can't show the files yet. To download one image, use the DANDI client (`pip install dandi`):

```bash
dandi download --preserve-tree dandi://dandi/001762/rawbids/sub-MR243/micr/sub-MR243_sample-c19s12_stain-FS_BF.ome.zarr
cd 001762
```

Then, in the folder that holds `rawbids`, with Python 3.12 or later and `pip install zarr imagecodecs`:

```python
import asyncio, imagecodecs, zarr
from zarr.abc.codec import ArrayBytesCodec
from zarr.registry import register_codec

class JpegXL(ArrayBytesCodec):
    is_fixed_size = False
    def __init__(self, configuration=None): self.configuration = configuration or {}
    @classmethod
    def from_dict(cls, data): return cls(data.get("configuration"))
    def to_dict(self): return {"name": "jpegxl", "configuration": self.configuration}
    def compute_encoded_size(self, n, spec): raise NotImplementedError
    async def _decode_single(self, data, spec):
        a = await asyncio.to_thread(imagecodecs.jpegxl_decode, data.as_numpy_array())
        return spec.prototype.nd_buffer.from_numpy_array(a.reshape(spec.shape))

register_codec("jpegxl", JpegXL)

slide = zarr.open_group("rawbids/sub-MR243/micr/sub-MR243_sample-c19s12_stain-FS_BF.ome.zarr", mode="r")
small = slide["5"][:]                               # whole slide, 32 times smaller: color, y, x
detail = slide["0"][:, 20000:21000, 30000:31000]    # full resolution, only this window is read
```

The files are OME-Zarr 0.6. Level 0 is full resolution, and each next level is half as large. Each level is one file of compressed parts of 512 x 512 pixels, with an index at its start. A program reads the index and then only the parts that it needs. The largest file has 1.8 GB. The axes are color (red, green, blue), y and x. Tested with zarr 3.4.2 and imagecodecs 2026.11.11.

## Coordinate systems and transforms

**100 bright-field images open in the position of their dark-field image**, if the viewer uses the transform in the metadata. The two images then lie on top of each other. The code of Neuroglancer of December 2026 does this, but the public Neuroglancer can't read the pixels yet.

These programs ignore the transform without a message, so there the two images do not lie on top of each other: napari with napari-ome-zarr 0.11.0, and `Reader` of ome-zarr 0.21.0 for Python. The Python packages ome-zarr-models 1.9.1 and ome-zarr 0.21.0 (`OMEZarrMultiscale`) give you the transform, but do not apply it. With zarr alone, as in the example above, you get the stored pixels.

In the `zarr.json` of each image:

- `physical`, in every image: pixel number times pixel size, in micrometers. The center of the first pixel is (0, 0).
- A second system in these 100 bright-field images has the name of the dark-field image, for example `sub-MR243_sample-c19s01_stain-FS_DF`. An affine transform goes from `physical` to it.
- The dark-field image has a system with the same name. There it is equal to `physical`.

The transforms were computed from the images, and no person checked them. **Read `derivatives/bfdf/README.md` of the study before you use them at full zoom.** It gives the error of each pair and separate transforms for the two halves of the tissue. In c19s16 the transform does not hold at the scan fault. c19s53 has a transform for its left half only, so its image holds none. c19s29 has no dark-field image.

The sections are not aligned with each other. `derivatives/stack/` gives only their order and position.

## How the files were made

Each image was converted from one JPEG 2000 file. The scripts are at https://github.com/sensein/dandi-001762, version 0.2.1.
