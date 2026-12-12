# ResNet on CIFAR-10 (PyTorch)

A convolutional neural network with residual blocks (a simplified ResNet) for classifying
color images (RGB, 3 channels) from the CIFAR-10 dataset.

This project complements my previous CNN, which used 1-channel (grayscale) images,
and now covers working with 3-channel images.

## Architecture
- Initial layer (stem): Conv 3→32 + BatchNorm + ReLU
- 3 residual blocks: 32→32, 32→64 (stride 2), 64→64 (stride 2)
- Global average pooling + linear layer (10 classes)

## Configuration
- Dataset: CIFAR-10 (32x32, RGB, 10 classes)
- Optimizer: Adam (lr = 0.001)
- Batch size: 64
- Epochs: 10
- Loss function: CrossEntropyLoss

## How to Run
pip install -r requirements.txt
python file_name.py
python CIFAR_10.py

The dataset is downloaded automatically to the `dados/` folder.

## Result
Test accuracy: 75.87%
