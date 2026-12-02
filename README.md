# Synthetic EBSD Dataset for the 6D Restormer

This repository contains the synthetic dataset used in our paper:

**Joint Denoising and Inpainting of Electron Backscatter Diffraction Orientation Maps with a Symmetry-Aware Loss**

The dataset contains 45,000 clean synthetic Electron Backscatter Diffraction (EBSD) orientation maps of a single-phase material with hexagonal crystal symmetry. We used these maps to train, validate, and test the 6D Restormer.

Each map stores the crystal orientation at every pixel as Bunge Euler angles. The IPF images in this repository are included only for viewing the maps.

<p align="center">
  <img src="test_maps/ipf_maps/test0001.png" width="32%" alt="Clean synthetic EBSD map test0001">
  <img src="test_maps/ipf_maps/test0002.png" width="32%" alt="Clean synthetic EBSD map test0002">
  <img src="test_maps/ipf_maps/test0003.png" width="32%" alt="Clean synthetic EBSD map test0003">
</p>
<p align="center">
  <em>Three clean synthetic maps from the test set (test0001, test0002, and test0003), shown with IPF-Z colouring. Each map is 256 × 256 pixels.</em>
</p>


## Contents

- [Download the dataset](#1-download-the-dataset)
- [Example maps in this repository](#2-example-maps-in-this-repository)
- [Data format](#3-data-format)
- [How the maps were generated](#4-how-the-maps-were-generated)
- [How the maps are used in the paper](#5-how-the-maps-are-used-in-the-paper)

---

## 1. Download the dataset

The dataset is available on [Google Drive](https://drive.google.com/drive/folders/1NzL_b9_CkXRQ0NPT7uGsqw4-hmKVP_GF?usp=sharing).

| File | Split | Number of maps |
|---|---|---|
| `training_data.zip` | Training | 36,000 |
| `validation_data.zip` | Validation | 4,500 |
| `test_data.zip` | Test | 4,500 |
| **Total** | | **45,000** |

The 45,000 maps were split into training (80%), validation (10%), and test (10%) sets. Each map appears in only one split.

Each zip file contains one folder (`training_data/`, `validation_data/`, or `test_data/`). Inside it, each map is stored as a separate `.npy` file. The test maps are named `test0001.npy`, `test0002.npy`, and so on.

---

## 2. Example maps in this repository

The `test_maps/` folder contains 10 maps from the test set, so you can look at the data without downloading the full dataset:

```text
test_maps/
├── test0001.npy        # orientation map (Bunge Euler angles, radians)
├── ...
├── test0010.npy
└── ipf_maps/
    ├── test0001.png    # IPF-Z image of test0001.npy, for viewing only
    ├── ...
    └── test0010.png
```

The `.npy` files contain the orientation data, which is what we used in the paper. Each `.png` file in `ipf_maps/` shows the map with the same name with IPF-Z colouring and is not used by the model.

---

## 3. Data format

Each map is a NumPy array saved as a `.npy` file:

| Property | Value |
|---|---|
| Array shape | `256 × 256 × 3` (height × width × Euler angles) |
| Data type | `float32` |
| Orientation | Bunge Euler angles (φ1, Φ, φ2), ZXZ convention in radians|
| Crystal symmetry | Hexagonal (6/mmm), single phase |
| Missing pixels | None. Every pixel in these clean maps is indexed. |

You can load a map in Python with NumPy:

---

## 4. How the maps were generated

We generated the maps with the synthetic microstructure builder in DREAM.3D. Each map comes from a separate DREAM.3D run with the following settings:

| Setting | Value |
|---|---|
| Phase | One primary phase, hexagonal (6/mmm) crystal symmetry |
| Grain size | Log-normal distribution of equivalent sphere diameter, μ = 3, σ = 0.3 (voxel units) |
| Grain shape | Near-equiaxed |
| Texture | Random |
| Volume | 256 × 256 × 30 voxels, voxel size 1 |
| 2D map | The slice at z = 15 |

After generation, we converted each slice into a `256 × 256 × 3` array of Bunge Euler angles in radians.

---

## 5. How the maps are used in the paper

The files in this repository are the **clean** ground-truth maps. In the paper, we add the following corruptions to these maps to create the noisy and incomplete inputs for the model:

- **Orientation noise** from the de la Vallée Poussin (DVP) distribution with halfwidths of 2°, 4°, 8°, and 12°.
- **Misindexed pixels**: pixels that are assigned a random orientation.
- **Missing data**: randomly missing pixels, missing pixels along grain boundaries, missing square blocks, and missing strips.

The training and validation inputs are random 128 × 128 crops of the maps. The test inputs use the full 256 × 256 maps. The exact settings for each experiment are described in the paper.

---

## Citation

If you use this dataset in your research, please cite our paper:

```bibtex
<BibTeX of the paper>
```

---

## License

This dataset is released under the Creative Commons Attribution 4.0 International License (CC BY 4.0). See [`LICENSE`](LICENSE) for details.
