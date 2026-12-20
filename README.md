# Labeled Validation Test Set

This workbook (`test_set_labeled_validation.xlsx`) contains the manually visually interpreted reference annotations for a 500-photo validation test set. These annotations are the ground truth used to assess crop identification and rapeseed phenology predictions.

## Ground-truth annotations

Each image was visually interpreted to determine its crop identity and, for rapeseed images, its principal BBCH growth stage. The principal BBCH stage and pod stage of each rapeseed image were independently annotated by three annotators, recorded in the columns suffixed `_annotator_1`, `_annotator_2`, and `_annotator_3`.

- **`label`** is the manually assigned crop label: 305 rapeseed and 195 non-rapeseed images.
- **`bbch_principal_annotator_1`**, **`_2`**, **`_3`** are the principal BBCH stages assigned by the three annotators. The available stage groups are `1`, `2`, `3`, `5`, `6`, `7-8`, and `9`. `na` means that no stage applies (non-rapeseed images) or that the stage could not be determined (one rapeseed image, `2022_3949906211_1_39926c41e731.jpg`).
- **`pod_stage_annotator_1`**, **`_2`**, **`_3`** refine the BBCH `7-8` group only and are empty for all other stages. Within BBCH `7-8`, `0` indicates **green pods (GP)** and `1` indicates **non-green pods (NP)**.

The reference stage of each rapeseed image is the majority vote of the three annotators. Crop classification is evaluated on all 500 images, and stage classification on the 304 rapeseed images with a valid stage.

## Image files

The image files are included in this directory and are organized by the crop class assigned before annotation:

- `Rapeseed/` contains 307 photos.
- `Non-rapeseed/` contains 193 photos.

Two photos in `Rapeseed/` (`2021_3949072611_1_9f502756707f.jpg` and `2021_3949133341_1_5a6ddd50eed3.jpg`) were identified as non-rapeseed during annotation. The `label` column gives the final crop class.

The value in **`photo_filename`** is the exact image filename. It can be joined with the appropriate directory above to locate the corresponding image. **`photo_link`** is a clickable link to the original GBIF occurrence record in spreadsheet applications that preserve hyperlinks.

## Other columns

| Column | Description |
| --- | --- |
| `gbifID` | Identifier of the associated GBIF occurrence record. |
| `photo_filename` | Filename of the local image file. |
| `photo_link` | Hyperlink to the GBIF occurrence record. |
