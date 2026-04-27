# Raw Datasets

This directory contains raw dataset files for the ACE-Net prototype. Due to the large file sizes, the actual dataset files are **not stored in this repository** and must be downloaded separately from their original sources.

## Required Datasets

### 1. CREMA-D
**Description:** Crowd-sourced Emotional Multimodal Actors Dataset  
**Source:** [GitHub - CREMA-D](https://github.com/CheyneyComputerScience/CREMA-D)  
**Instructions:** Download the dataset from the repository and place the files in a subdirectory named `CREMA-D/`

### 2. MELD
**Description:** Multimodal Emotion Lines Dataset  
**Source:** [Kaggle - MELD Dataset](https://www.kaggle.com/datasets/zaber666/meld-dataset)  
**Instructions:** Download the dataset from Kaggle (requires Kaggle account) and place the files in a subdirectory named `MELD/`

### 3. SAVEE
**Description:** Surrey Audio-Visual Expressed Emotion Database  
**Source:** [Kaggle - SAVEE](https://www.kaggle.com/datasets/ejlok1/surrey-audiovisual-expressed-emotion-savee)  
**Instructions:** Download the dataset from Kaggle (requires Kaggle account) and place the files in a subdirectory named `SAVEE/`

## Setup Instructions

1. Clone or download this repository
2. Navigate to the `raw/` directory
3. For each dataset listed above:
   - Follow the source link
   - Download the dataset
   - Extract and organize into the corresponding subdirectory

## Directory Structure

After downloading all datasets, your `raw/` directory should look like:
```
raw/
├── CREMA-D/
│   └── [CREMA-D dataset files]
├── MELD/
│   └── [MELD dataset files]
├── SAVEE/
│   └── [SAVEE dataset files]
└── README.md
```

## Notes

- Large dataset files are excluded from version control to keep the repository size manageable
- Ensure you have sufficient disk space before downloading all datasets
- Refer to each dataset's documentation for specific file formats and structure details