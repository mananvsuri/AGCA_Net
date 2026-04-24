# AGCA-Net: Attention-based Convolutional Autoencoder for Intrusion Detection (base paper link : https://bit.ly/4vLIDpK)

## Project Overview

This project implements an **Attention-based Convolutional Autoencoder (AGCA-Net)** for anomaly detection within intrusion detection systems. Our goal is to identify malicious network traffic (attacks) by learning the patterns of normal traffic. The model operates in a **semi-supervised** manner, which is a significant advantage in real-world scenarios where labeled attack data is often scarce.

## How it Works

AGCA-Net is trained exclusively on data representing normal network behavior. During this training phase, the autoencoder learns to reconstruct normal traffic with high fidelity. When presented with new, unseen traffic, it attempts to reconstruct it. If the reconstruction error for a given data point is unusually high, it indicates that the input deviates significantly from what the model considers 'normal'—thus signaling a potential anomaly or attack.

## Performance Highlights

Using the UNSW-NB15 dataset, our AGCA-Net achieved the following performance metrics:

*   **Accuracy: 95.23%**
*   **F1-Score: 95.53%**

## Comparison with Base Paper

The base paper (https://bit.ly/4vLIDpK) reports a CNN+Self Attention model achieving **99.27% accuracy** and **99.27% F1-score**. While these numbers are impressive, it's crucial to highlight a fundamental difference in approach:

*   **Base Paper's Model:** Employs **supervised learning**, meaning it was trained on a dataset that included both normal and labeled attack traffic. This setup often leads to higher performance metrics but requires comprehensive labeling of attacks, which is resource-intensive and often impractical for emerging threats.

*   **Our AGCA-Net:** Utilizes **semi-supervised learning**, trained *only* on normal traffic. This makes our model highly adaptable to detecting novel or unknown attack patterns without prior knowledge of their signatures. Although our overall accuracy is slightly lower than the supervised baseline, the semi-supervised nature offers a more robust and practical solution for real-world intrusion detection, especially given the dynamic nature of cyber threats. We effectively trade a small percentage of accuracy for a model that can generalize better to unseen attack types by focusing purely on what 'normal' looks like.
