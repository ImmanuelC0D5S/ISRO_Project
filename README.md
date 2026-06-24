# Cross-Modal Satellite Image Retrieval

## 🌍 Overview
This project is an AI-powered retrieval system (like "Google Images") designed specifically for multi-sensor satellite imagery. It bridges the gap between different satellite sensors, allowing a user to search using an image from one modality (e.g., a cloudy Synthetic Aperture Radar / SAR image) and retrieve matching images from another modality (e.g., clear Optical/RGB images) of the same geographic or semantic type.

## ✨ Key Features
*   **Cross-Modal Retrieval:** Search Optical $\leftrightarrow$ SAR, or Multispectral $\leftrightarrow$ Optical.
*   **Same-Modal Retrieval:** Search Optical $\rightarrow$ Optical, SAR $\rightarrow$ SAR.
*   **Dual-Encoder Architecture:** Uses independent neural network backbones (ResNet/ViT) to extract features from different sensor types.
*   **Contrastive Learning:** Maps different modalities into a shared, universal 512-D mathematical space.
*   **High-Speed Search:** Uses FAISS (Facebook AI Similarity Search) to retrieve Top-5 and Top-10 results in milliseconds.

## 📂 Recommended Project Structure
```text
├── data/                   # Place datasets (e.g., SEN12MS) here
├── models/                 # Model architectures (Encoders, Projection Heads)
├── notebooks/              # Jupyter notebooks for data exploration
├── utils/                  # Helper scripts (metrics, image processing)
├── train.py                # Script to train the contrastive model
├── index_gallery.py        # Script to create the FAISS vector database
├── retrieve.py             # Script to run queries and test speed/accuracy
├── requirements.txt        # Dependencies
└── README.md               # Project documentation