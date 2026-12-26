# CSTSD: Traffic Sign Detection Dataset

This repository distributes the frozen CSTSD v1.0 release used for traffic-sign detection experiments: the formal training, validation and test images together with their YOLO-format annotations. The separate exploratory `数据增强` working directory is intentionally excluded from the public release. The formal splits are published unchanged from the local dataset used by the training configuration; the identities of individual augmented images within those formal splits are not separately labeled by the source files.

## Release contents

| Split | Images | Label files | Format |
|---|---:|---:|---|
| `traffic-sign-train` | 2,167 | 2,167 | JPG + YOLO TXT |
| `traffic-sign-val` | 619 | 619 | JPG + YOLO TXT |
| `traffic-sign-test` | 310 | 310 | JPG + YOLO TXT |
| **Total** | **3,096** | **3,096** | **6,192 files** |

Each split has `images/` and `labels/` subdirectories. A label file has the same stem as its image. Each annotation row is:

```text
class_id x_center y_center width height
```

Coordinates are normalized to the interval `[0, 1]`. There are 22 classes indexed from 0 to 21. Exact class names and instance counts are listed in [`class_names.csv`](class_names.csv) and [`statistics.json`](statistics.json).

The public archive contains no `labels.cache` files and no images from the local `数据增强` working directory. The training split itself is released unchanged.

## Download

Open the repository's **Releases** page and download every `CSTSD-v1.0.tar` part attached to release `v1.0`. All parts are required. The archive is split only because GitHub limits the size of one release asset.

On Linux or macOS, place all parts in one directory and run:

```bash
cat CSTSD-v1.0.tar.part-* > CSTSD-v1.0.tar
tar -xf CSTSD-v1.0.tar
```

On Windows, concatenate the parts in numerical order from Command Prompt:

```bat
copy /b CSTSD-v1.0.tar.part-01+CSTSD-v1.0.tar.part-02+CSTSD-v1.0.tar.part-03+CSTSD-v1.0.tar.part-04+CSTSD-v1.0.tar.part-05 CSTSD-v1.0.tar
tar -xf CSTSD-v1.0.tar
```

Verify each downloaded part against [`SHA256SUMS.txt`](SHA256SUMS.txt) before extraction. Extraction creates `traffic-sign-train`, `traffic-sign-val`, and `traffic-sign-test` directories.

## Dataset statistics

[`statistics.json`](statistics.json) records the verified counts of images, annotations, and object instances per split and class. All counts were computed from the released files, without reading `labels.cache` or the excluded augmentation directory.

[`scale_statistics.csv`](scale_statistics.csv) reports object-scale counts overall and for every class and split. Bounding-box width and height are scaled to the 640×640 network input. Object area is `(normalized_width × 640) × (normalized_height × 640)`. The bins are small: area < 1,024 px² (32²); medium: 1,024 ≤ area < 9,216 px²; and large: area ≥ 9,216 px² (96²). Across all 12,041 instances, 10,647 are small (88.42%), 1,258 are medium (10.45%), and 136 are large (1.13%). The exact area definition and thresholds are also stored in [`scale_statistics_metadata.json`](scale_statistics_metadata.json).

## Intended use

The release is intended for non-commercial research reproducibility and comparative evaluation of traffic-sign detection methods. Please cite the associated SG-YOLO manuscript when it becomes available.

## Licensing and redistribution

No open-data license is asserted by this repository. Public read access does not by itself grant redistribution or commercial-use rights. Persons intending to redistribute the images or use them commercially should obtain the applicable permission from the dataset authors and rightsholders.
