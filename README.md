# Haber Lab Connectome: public data

**WORK IN PROGRESS.** Files, names and region maps may still change.

Present content: Nissl and tracer sections of one rhesus macaque, MR243.

- `rawbids/`: the images. **Start with its README**: names, limits of the data, and how to open the files.
- `derivatives/stack/`: a table with the best known order and position of the sections.
- `derivatives/bfdf/`: transforms that bring bright field and dark field of the same section into register. They were computed from the images. The images hold the main transform too.
- `derivatives/atlas/`: maps of a few brain regions, for most of the sections. **Nobody drew these regions on the sections.** They come from public atlases, placed by automatic registration, and no person checked them. Its README names the atlases and their licenses.

The scripts are at https://github.com/sensein/dandi-001762, version 0.2.1.
