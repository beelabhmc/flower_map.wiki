The pipeline's final output is a map of the plants it detected in your drone images, overlaid on top of the orthomosaic and colored according to the species that the pipeline assigned to them. This file will have the path `<output_dir>/<dataset_ID>/map.tiff`

However, there are several intermediary directories and files that are also output by the pipeline.

## Both strategies
- `benchmark`
- `stitch`
- `stitch-lowQual`

## Traditional strategy

## Experimental strategy
- `features-exp`
- `map-exp-labeled.tiff`
- `map-exp.tiff`
- `results.tsv`
- `rev_transforms`
- `segments`
- `segments-dict-exp.json`
- `segments-exp.json`
- `test-exp`
- `train-exp`
- `transforms`
- `truth_data-exp`
- `truth_data-exp.tsv`
- `truth.tsv`