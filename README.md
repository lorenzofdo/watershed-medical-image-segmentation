<a id="readme-top"></a>

# Watershed Segmentation of Chest X-rays

![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-classical%20CV-5C3EE8?logo=opencv&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green)

A threshold gives you a mask, but regions that touch come out as a single blob. This project builds a
**marker-controlled watershed** pipeline in OpenCV that divides the mask into separate, closed regions, and compares it
visually with **Otsu, adaptive thresholding, Canny and K-means** on chest X-rays from PneumoniaMNIST.

It is a study of classical segmentation, not a diagnostic tool.

**Authors:** Lorenzo Ferrer de Oya · Ariel Núñez Valencia. Artificial Vision course, Universidad Alfonso X el Sabio.

![Each method applied to one normal and one pneumonia X-ray](docs/pipeline.png)

*Each method on one normal and one pneumonia image. Red lines are watershed boundaries; colours in the last column only
tell regions apart.*

## Approach

```mermaid
flowchart LR
    A[X-ray 28×28] --> B[CLAHE + median 3×3]
    B --> C[Otsu mask]
    C --> D[Morphological opening]
    D --> E[Distance transform]
    E --> F[Markers: above 40% of peak distance]
    F --> G[Watershed]
    G --> H[Closed regions]
```

1. **Preprocessing.** CLAHE raises local contrast and a median filter removes isolated noisy pixels.
2. **Baselines.** Otsu, adaptive thresholding, Canny and K-means (k = 3) run on the same preprocessed images.
3. **Markers.** The distance transform of the cleaned Otsu mask peaks at the centre of each compact area. Those peaks
   become the seeds, which avoids the over-segmentation of a watershed without markers.
4. **Watershed.** Flooding starts from the seeds and draws a boundary where two fronts meet.

**Data:** [PneumoniaMNIST](https://medmnist.com/) (MedMNIST v2), 5,856 grayscale X-rays of 28×28 pixels. The notebook
works on 10 training images: the first 5 normal and the first 5 pneumonia.

## Results

Labels produced by the marker step for each image:

| Class | Labels per image | Mean |
|---|---|---|
| Normal | 6, 5, 3, 6, 4 | **4.8** |
| Pneumonia | 3, 3, 6, 2, 4 | **3.6** |

The count includes the background as one label, so subtract 1 to get the number of foreground seeds.

The normal images were split into more regions on average, but the ranges overlap (3–6 against 2–6) and there are only
5 images per class. This is **not evidence that region count separates the two classes**.

| Method | Output | Main limitation |
|---|---|---|
| Otsu | Binary mask | One threshold for the whole image; touching regions merge |
| Adaptive | Binary mask | Follows local variation, so it is noisier |
| Canny | Edges | Contours can stay open, so there are no regions to measure |
| K-means | Intensity groups | Ignores position; k is chosen by hand |
| **Watershed** | **Labelled, closed regions** | Depends on the quality of the markers |

### Limitations

- PneumoniaMNIST has class labels but no segmentation masks, so the comparison is visual. There is no Dice or IoU.
- Otsu selects bright pixels, which include bone and soft tissue. The regions are not lesions.
- At 28×28 pixels, anatomical detail is mostly lost.

## Getting started

```bash
git clone https://github.com/lorenzofdo/watershed-medical-image-segmentation.git
cd watershed-medical-image-segmentation
pip install -r requirements.txt
jupyter notebook watershed_segmentation_medical.ipynb
```

The dataset is included. If you delete it, the notebook downloads it again from Zenodo.

## Project structure

```
├── watershed_segmentation_medical.ipynb   # full pipeline with outputs
├── pneumoniamnist.npz                     # dataset
├── ud2_outputs/                           # images exported by the notebook
├── docs/pipeline.png                      # figure used in this README
├── requirements.txt
└── LICENSE
```

## Tech stack

Python · OpenCV · NumPy · Matplotlib · Jupyter

## What I learned

- Watershed is only as good as its markers. The distance threshold decides how many regions appear.
- Check what a function counts: `cv2.connectedComponents` includes the background in its total.
- Without ground-truth masks you can describe a segmentation, but you cannot score it. The next step would be a dataset
  with masks and a U-Net as the reference.

## License

Code under the [MIT License](LICENSE). PneumoniaMNIST belongs to its authors (MedMNIST) and keeps its own license.

<p align="right">(<a href="#readme-top">back to top</a>)</p>
