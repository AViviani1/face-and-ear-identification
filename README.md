# Face and Ear Verification Project

This repository contains code and resources for face and ear identification using deep learning techniques. The project compares the effectiveness of ArcFace loss versus cross-entropy loss for face recognition, and also implements an ear recognition pipeline using the IITD-II dataset.

---

## Project Overview

### Face Identification
The objective is to demonstrate that, for the face identification task, training a model using the ArcFace loss yields better results than using cross-entropy loss. The pipeline uses the MTCNN algorithm for face detection and alignment, and ArcFace for feature extraction and classification.

### Ear Identification
This part focuses on identifying individuals by their ear profiles utilizing deep learning. The IITD-II dataset is used to evaluate the performance of the developed deep neural network.

---

## Pipeline Overview

![Pipeline](images/pipeline.png)

---

## Methods and Algorithms

### Face Recognition
- **MTCNN** for face detection and alignment  
  ![MTCNN](images/MTCNN.png)
- **ArcFace** for feature extraction and classification  
  ![ArcFace](images/ArcFace.png)

### Ear Recognition
- Deep CNN trained on the IITD-II ear dataset

---

## Datasets
- **Face Dataset:** A standard face dataset (e.g., LFW or similar, as configured in the code)
- **Ear Dataset:** [IIT Delhi Ear Database - IITD-II](https://www4.comp.polyu.edu.hk/~csajaykr/IITD/Database_Ear.htm)

---

## How to Run

1. Clone this repository.
2. Install the required dependencies (see below).
3. Run the Jupyter notebooks:
    - `Face_identification.ipynb` for face recognition experiments
    - `Ear_identification.ipynb` for ear recognition experiments

---

## Requirements
- Python 3.8+
- Jupyter Notebook
- PyTorch, torchvision
- facenet-pytorch
- Keras, TensorFlow
- numpy, matplotlib, seaborn, scikit-learn, Pillow

You can install the dependencies with:
```bash
pip install -r requirements.txt
```

---

## Results (Summary)
- ArcFace loss improves face identification accuracy compared to cross-entropy loss.
- The ear recognition model achieves strong performance on the IITD-II dataset.

---

## References
- [ArcFace: Additive Angular Margin Loss for Deep Face Recognition](https://arxiv.org/abs/1801.07698)
- [Joint Face Detection and Alignment using Multi-task Cascaded Convolutional Networks (MTCNN)](https://arxiv.org/abs/1604.02878)
- [IIT Delhi Ear Database](https://www4.comp.polyu.edu.hk/~csajaykr/IITD/Database_Ear.htm)


---

## Acknowledgements
- This project was developed as part of the ICT course.
- Special thanks to the creators of the referenced papers and datasets.
