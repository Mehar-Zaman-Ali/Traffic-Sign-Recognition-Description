## Dataset Download

The German Traffic Sign Recognition Benchmark (GTSRB) dataset used in this project can be downloaded directly from the following Google Drive link:

**Download the dataset**: [Dataset.zip](https://drive.google.com/file/d/1Tzw4hHHRIhkJpCeFye5kafD_Go7A4vNv/view)

**Setup Instructions:**

1. Click on the link above.
2. Sign in with your Google account if prompted.
3. Click the **Download** button to save `Dataset.zip` to your local machine.
4. Unzip the file so that the workspace has this structure:

    ```
    traffic-sign-recognition/
    ├── Dataset/
    │   ├── 0/
    │   ├── 1/
    │   └── ... up to 42/
    ├── Traffic-Sign-Recognition-Description.py
    ├── labels.csv
    ├── model.h5  (optional)
    ├── requirements.txt
    └── README.md
    ```

5. Confirm that the `Dataset/` directory outlines each class folder (from `0` to `42`) containing the respective sign images.

You are now ready to train or run the model.

---

### Full README.md Outline (With Proposed Edits)

```markdown
# Traffic Sign Recognition (GTSRB Dataset)

This project trains a Convolutional Neural Network (CNN) to classify German traffic signs using the GTSRB dataset.

## Features
- Data preprocessing (grayscale, histogram equalization, normalization)
- Data augmentation for better generalization
- CNN model built with Keras/TensorFlow
- Real-time prediction on user-supplied images

## Dataset Download

The dataset is available via Google Drive:

**Download the dataset**: [Dataset.zip](https://drive.google.com/file/d/1Tzw4hHHRIhkJpCeFye5kafD_Go7A4vNv/view)

**Setup Instructions:**

1. Click the link above and download `Dataset.zip`.
2. Extract it into your project directory so that the folder structure is as follows:

    ```
    traffic-sign-recognition/
    ├── Dataset/
    │   ├── 0/
    │   ├── 1/
    │   └── ... up to 42/
    └── (other project files)
    ```

3. Ensure each class folder contains images of its traffic sign category.

## Project Files
- `Traffic-Sign-Recognition-Description.py` — Full training and prediction script.
- `labels.csv` — Mapping of class IDs to human-readable sign names.
- `model.h5` — Pre-trained model (optional; use if included).
- `requirements.txt` — Python package dependencies.

## Setup & Requirements

Install the required packages:

```bash
pip install -r requirements.txt
