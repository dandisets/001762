# Haber Lab Connectome: public data

**WORK IN PROGRESS.** Files, names and region maps may still change.

Present content: Nissl and tracer sections of one rhesus macaque, MR243.

- `rawbids/`: the images. **Start with its README**: names, limits of the data, and how to open the files.
- `derivatives/stack/`: a table with the order and position of the sections.
- `derivatives/bfdf/`: transforms that bring bright field and dark field of the same section into register. They were computed from the images. The images hold the main transform too.
- `derivatives/labels/`: regions of three public atlases on the sections, all in one file. **Made by software, not checked by an anatomist.** All sections follow their sample numbers; in ten groups the images suggest another order. Its README names the atlases and their terms.

The scripts are at https://github.com/sensein/dandi-001762, commit a2a394a992c0f995f771c335592063cece388fb7.
