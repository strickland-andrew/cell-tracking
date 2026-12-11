# Cell Tracking Challenge - Drew Strickland

This project is the final project for the DSC-456 Scientific Machine Learning & Computer Vision independent study under Dr. Julie Butler.

## Project Overview

[**Cell Tracking Challenge**](https://celltrackingchallenge.net)

* The CTC hosts a collection of datasets, second- and third-dimensional microscopy imaging of various cell from different organisms
* The downloaded dataset is **Fluo-N2DH-GOWT1** and contains 2D microscopy of mice stem cells
  - `cell-tracking` is the project root
  - The dataset is located in `cell-tracking/data/raw/Fluo-N2DH-GOWT1`
* The CTC's goal is to find/identify cells and track them across frames
* CTC uses various metrics to determine success and performance of submissions and are defined below
  - **DET (Detection)**: 
    * *Did the algorithm find the right cell(s)?*
    * How many changes to the algorithm's cell list are needed to convert it to the reference list (correct)?
  - **SEG (Segmentation)**:
    * *How well can the algorithm determine what pixels belong to each cell?*
    * Measured with the Jaccard Index
  - **TRA (Tracking)**: 
    * *Are cells identified and able to be followed from frame to frame?*
    * Score for TRA is the cost to fix the algorithm tracking graph into the reference graph
  - **LNK (Linking)**:
    * Similar to TRA, but assumes the cells were identified correctly
    * Does not penalize detection mistakes

## Repo Information

* The original data from the CTC can be found [here](https://celltrackingchallenge.net/2d-datasets/)

* `data/processed` will contain configurations of the data processed for model training
* `notebooks` contains the initial data analysis after downloading from CTC and testing notebooks
* `outputs` will contain figures, images, and tables generated throughout the semester for this project
* `scripts` will contain `.sh` and `.py` scripts that are used for model testing/training/analysis
* `src` will contain source code used in model building, data preparation, and analysis tools
* `experiments` will contain various preprocessing configurations and model training configurations

## Next Steps:
1. Create `src/cell_tracking/data` to easily handle sequences and pair masks with their images.
2. Setup experiment logging and tracking for baseline/CNN configs.
3. Baseline testing against already existing algorithms.
4. Preprocessing package in `src/cell_tracking/data/preprocessing`
