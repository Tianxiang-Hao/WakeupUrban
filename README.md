<h1 align="center">WakeupUrban</h1>

<p align="center">
  <strong>Unsupervised Semantic Segmentation of Mid-20th-Century Urban Landscapes with Satellite Imagery</strong><br>
  ACM SIGKDD 2027 · Datasets and Benchmarks
</p>

<p align="center">
  <a href="https://arxiv.org/abs/2506.09476"><strong>Paper on arXiv</strong></a> ·
  <a href="https://huggingface.co/datasets/Txhao/WakeupUrban"><strong>Hugging Face</strong></a> ·
  <a href="https://doi.org/10.57967/hf/12575"><strong>Dataset DOI</strong></a>
</p>

**WakeupUrbanBench** pairs satellite imagery with pixel-level annotations for semantic segmentation and impervious surface mapping. It covers approximately 1,000 km² across four cities. Declassified Keyhole images show Xi’an, Beijing, Athens and Macau in the 1960s. A fifth subset revisits Macau in the 2020s.

**WakeupUSM** learns to segment these landscapes without semantic labels during training. This repository provides the benchmark documentation and two PyTorch dataset examples.

![A Keyhole satellite captures an urban scene for segmentation. The radar chart compares WakeupUSM with other methods across the five WakeupUrbanBench subsets and Potsdam.](pictures/head.png)

*Figure 1. Historical satellite image segmentation and mIoU on the five WakeupUrbanBench subsets and Potsdam.*

## Download WakeupUrbanBench

The [full dataset](https://doi.org/10.57967/hf/12575) contains **2,630 unique tiles** of **256 × 256 pixels**. Each archive includes the same images and split lists, along with the masks and color previews for one task. Download either archive on its own or both for paired annotations.

| Task | Download | Ground-truth directory |
|:---|:---|:---|
| Semantic segmentation | [SS.zip](https://huggingface.co/datasets/Txhao/WakeupUrban/resolve/main/SS.zip?download=true) · 182 MB | `SS/<subset>/mask_gt/` |
| Impervious surface mapping | [ISP.zip](https://huggingface.co/datasets/Txhao/WakeupUrban/resolve/main/ISP.zip?download=true) · 178 MB | `ISP/<subset>/mask_gt_ISP/` |

[SHA-256 checksums](https://huggingface.co/datasets/Txhao/WakeupUrban/resolve/main/SHA256SUMS.txt?download=true) · [Read a tile directly from either ZIP](https://huggingface.co/datasets/Txhao/WakeupUrban#read-a-tile)

<p align="center">
  <img src="pictures/related_work.png" width="660" alt="WakeupUrban extends the comparison back to the 1960s. Each bubble represents a dataset, with observation year on the horizontal axis, spatial resolution on the vertical axis and coverage encoded by bubble size.">
</p>

*Figure 2. Observation year, spatial resolution and coverage of remote sensing datasets.*

## Subsets and evaluation

| City | Period | Subset folder | Train | Validation | Test | Total |
|:---|:---|:---|---:|---:|---:|---:|
| Xi’an | 1960s | `xian` | 614 | 153 | 257 | 1,024 |
| Beijing | 1960s | `beijing` | 124 | 31 | 53 | 208 |
| Athens | 1960s | `athens` | 69 | 17 | 29 | 115 |
| Macau | 1960s | `macau` | 105 | 26 | 45 | 176 |
| Macau | 2020s | `macau2020` | 664 | 166 | 277 | 1,107 |
| **Total** | | | **1,576** | **393** | **661** | **2,630** |

The semantic masks use five IDs. The four-class evaluation covers over 100 million pixels labeled as **buildings (0), roads (1), water bodies (2) or green spaces (3)**. Exclude pixels with ground-truth ID **4 (others)** when computing mean intersection over union (mIoU) and pixel accuracy. The ISP task uses separate binary masks.

![A map links the four study cities to historical and modern satellite views. Insets show landmarks, semantic and impervious surface masks, and examples of image degradation.](pictures/dataset.png)

*Figure 3. WakeupUrbanBench locations, image examples and annotations for both tasks.*

## Using the data

Extract the ZIP files into the same parent directory. For each subset, `labelled_train.txt`, `labelled_val.txt` and `labelled_test.txt` list tile IDs without the `.png` extension. Pair files by **subset and tile ID**, since different subsets can reuse a filename.

For example, the first tile in `SS/xian/labelled_test.txt` has the following files.

```text
SS/xian/image/image_5_12.png          Input tile
SS/xian/mask_gt/image_5_12.png        Semantic class IDs
ISP/xian/mask_gt_ISP/image_5_12.png   Binary ISP labels
```

The `mask_look/` folders contain color previews. Use the single-channel ground-truth PNGs for evaluation.

### PyTorch examples

For the published train, validation and test splits, use the three lists above or the [archive reader](https://huggingface.co/datasets/Txhao/WakeupUrban#read-a-tile). It requires only Pillow and NumPy.

The [semantic segmentation loader](datasets/wakeupurban.py) and [impervious surface loader](datasets/wakeupurbanisp.py) use the following conventions.

- `train` combines the training and validation lists. Both `val` and `test` read the test list.
- Both loaders require precomputed masks in `SAMoutput_gts_base/`. These auxiliary masks are outside the two benchmark archives.

## WakeupUSM

WakeupUSM builds a contextual urban atlas from local patterns in frozen DINO or DINOv2 features. A second representation captures patterns that recur across tiles. During training, the model learns to label regions in one image using predictions from other images. At inference, it uses the frozen backbone and a single segmentation head.

![Frozen features from two views feed the contextual urban atlas and recurrent urban topics. The two training phases share a segmentation head. Inference uses only the frozen backbone and the trained head.](pictures/model.png)

*Figure 4. WakeupUSM architecture, two-phase training and inference.*

### Results on WakeupUrbanBench

Table 1 of the KDD 2027 paper reports the following four-class results for WakeupUSM. Each of the five city–period subsets receives equal weight in the averages.

| Backbone | Average mIoU (%) | Average pixel accuracy (%) |
|:---|---:|---:|
| DINO ViT-S/8 | 34.09 | 77.09 |
| **DINO ViT-B/8** | **43.55** | **78.52** |
| DINOv2 ViT-S/14 | 42.78 | 74.97 |
| DINOv2 ViT-B/14 | 37.33 | 75.02 |

On the Xi’an 1960s subset, WakeupUSM with DINO ViT-B/8 achieves **56.49% mIoU** and **87.24% pixel accuracy**.

## Historical image preparation

![The left panel shows streets lining up across the boundary between two registered images. The right panels show a visible seam in the mosaic before color balancing and more uniform brightness afterward.](pictures/process.png)

*Figure 5. Image registration (a) and the effect of color balancing on the mosaic (b).*

## Dataset license

The authors’ annotations, dataset organization and documentation are available under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). Third-party imagery remains subject to the terms of its original providers.

## Citation

If you use WakeupUrbanBench, please cite the [dataset DOI **10.57967/hf/12575**](https://doi.org/10.57967/hf/12575) and the accompanying paper.

```bibtex
@misc{hao2025wakeupurbanunsupervisedsemanticsegmentation,
  title         = {{WakeupUrban}: Unsupervised Semantic Segmentation of Mid-20$^{th}$ century Urban Landscapes with Satellite Imagery},
  author        = {Tianxiang Hao and Lixian Zhang and Yingjia Zhang and Mengxuan Chen and Jinxiao Zhang and Runmin Dong and Haohuan Fu},
  year          = {2025},
  eprint        = {2506.09476},
  archivePrefix = {arXiv},
  primaryClass  = {cs.CV},
  url           = {https://arxiv.org/abs/2506.09476}
}
```
