# NeuroSonic : Spiking Neural Networks for Robust Audio Classification

NeuroSonic explores biologically-inspired **Spiking Neural Networks (SNNs)** for environmental sound classification on **ESC-50**.  
The project focuses on spike-based audio representations, LIF neuron dynamics, and robustness testing under noise.

## Why this matters
Traditional CNN/LSTM audio classifiers can be accurate but often degrade under noisy conditions and are computationally heavy.
SNNs process information as **sparse spikes over time**, offering a pathway toward efficient and potentially robust inference.

## Pipeline
1. Audio preprocessing → mel-spectrogram features  
2. Spike encoding (rate / threshold / latency variants)  
3. SNN model (LIF neurons) trained with surrogate gradients  
4. Robustness evaluation under controlled noise

## Results (summary)
- Baseline sanity checks: random guessing vs learned models
- Confusion matrices and feature embeddings (t-SNE/PCA)
- Accuracy vs noise curves to quantify robustness
