# Machine learning for thermal image recognition of volcanic cracks and hydrothermal features

Code accompanying the manuscript *[manuscript title]*, submitted to *Volcanica*.

This repository contains the Google Colab notebooks used to train and evaluate five machine learning models on thermal images of volcanic cracks and hydrothermal features collected at four volcanoes in West Java, Indonesia (Tangkuban Parahu, Guntur, Papandayan, and Galunggung).

| Model | Notebook |
|---|---|
| YOLOv8n | `models/Yolo_train_volcano.ipynb` |
| ResNet18 CNN | `models/CNN_train_volcano.ipynb` |
| Random Forest (RF) | `models/RF_train_volcano.ipynb` |
| Support vector machine (SVM) | `models/SVM_train_volcano.ipynb` |
| k-nearest neighbors (KNN) | `models/KNN_train_volcano.ipynb` |

Each model was trained on six per-type datasets (fissure, rift, radial, concentric, and thermal cracks, and hydrothermal features; 23 sub-classes in total). The models were evaluated on held-out test splits and on live thermal-camera frames in the field.

## Data

The thermal images, the Roboflow dataset exports, the trained model weights, and the field-scoring tables are archived on Zenodo: [Zenodo DOI to be added].

## Note on interpretation

The five notebooks were run separately and their training protocols are not identical. Please read the *Known limitations* section below before comparing the models.
