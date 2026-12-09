# Automatic Road Extraction and New-Road Change Alerting from Satellite Imagery using Deep Learning

Final-year project, B.Tech Computer Science Engineering, KL University.

## Problem

Map apps show road layouts, but not temporary disruptions such as floods or
construction, so people still choose blocked routes. Roads also change over time,
and new roads are often missing from maps. This project uses satellite imagery
and deep learning to extract roads, detect changes between images, and alert
users to affected routes.

## What the project does

- Extracts roads from satellite images using a deep-learning model.
- Compares images of the same area taken at different times to detect road changes.
- Flags affected roads and shows the results on a dashboard.
- [Suggests an alternative route when a road is affected, if you have built this.]

## Tech stack

Python, [PyTorch / TensorFlow], [OpenCV], NumPy, Pandas, [dashboard tool, for example Streamlit]

## Repository structure

| Folder / file | Purpose |
|---|---|
| `preprocessing/` | Cleaning, resizing, normalising and preparing the satellite images |
| `training/` | Model training scripts |
| `models/` | Model definitions and saved weights |
| `change_detection/` | Detecting road changes between images |
| `dashboard/` | Dashboard to view results and alerts |
| `outputs/` | Sample predictions and results |
| `Project Report/` | Project report |
| `main.py` | Entry point to run the project |
| `requirements.txt` | Python dependencies |

## Dataset
[DeepGlobe Dataset, https://www.kaggle.com/datasets/balraj98/deepglobe-land-cover-classification-dataset, 6,226 images.]

## Method

1. **Preprocessing:** data cleaning, resizing, normalisation, labelling, train / validation / test split.
2. **Road extraction:** [model name] trained to segment roads from satellite images.
3. **Change detection:** comparing predictions for the same area across time to find new or changed roads.
4. **Alerting:** marking affected roads and showing alerts in the dashboard.

## How to run

```bash
git clone https://github.com/NagaVarsha/<repo-name>.git
cd <repo-name>
pip install -r requirements.txt
python main.py
```
