# Neural Network Architecture Analysis

## Model Architecture Summary

This document provides a comprehensive analysis of the neural network model architecture used in Assignment 5.

## Analysis Results

### Quick Summary
| Metric | Value |
|--------|-------|
| **Parameters** | 17,988 |
| **Epochs** | 20 |
| **Best Achieved Accuracy** | 99.4% (Epoch 16) |

### 1. Total Parameter Count Test
- **Total Parameters**: 17,988
- **Status**:  PASSED - Model has 17,988 total parameters

### 2. Use of Batch Normalization
- **Batch Normalization Layers Found**: 5
- **Status**:  PASSED
- **Details**:
  - layer1.2: BatchNorm2d (features: 16)
  - layer2.2: BatchNorm2d (features: 32)
  - layer4.2: BatchNorm2d (features: 16)
  - layer5.2: BatchNorm2d (features: 16)
  - layer6.2: BatchNorm2d (features: 16)

### 3. Use of Dropout
- **Dropout Layers Found**: 5
- **Status**:  PASSED
- **Details**:
  - layer1.3: Dropout (p=0.2)
  - layer2.3: Dropout (p=0.3)
  - layer4.3: Dropout (p=0.3)
  - layer5.3: Dropout (p=0.3)
  - layer6.3: Dropout (p=0.4)



## Training Results

### Target Achievement: 99.4% Validation Accuracy
- **Target**: 99.4% validation accuracy
- **Achieved**: ✅ **99.4% at Epoch 16**
- **Final Result**: 99.4% validation accuracy (Epoch 20)
- **Dataset Split**: 50k training / 10k validation (MNIST standard split)
- **Note**: The validation dataset is used as the test dataset in this implementation

### Training Progress Summary
- **Epoch 16**: Val Accu: 0.994 (99.4%) - **TARGET ACHIEVED**
- **Epoch 20**: Val Accu: 0.994 (99.4%) - Final result
- **Training Accuracy**: 97.9% (Epoch 20)
- **Total Training Time**: ~20 epochs

## Complete Model Summary

```
----------------------------------------------------------------
        Layer (type)               Output Shape         Param #
================================================================
            Conv2d-1           [-1, 16, 26, 26]             160
              ReLU-2           [-1, 16, 26, 26]               0
       BatchNorm2d-3           [-1, 16, 26, 26]              32
           Dropout-4           [-1, 16, 26, 26]               0
            Conv2d-5           [-1, 32, 24, 24]           4,640
              ReLU-6           [-1, 32, 24, 24]               0
       BatchNorm2d-7           [-1, 32, 24, 24]              64
           Dropout-8           [-1, 32, 24, 24]               0
            Conv2d-9           [-1, 10, 22, 22]           2,890
        MaxPool2d-10           [-1, 10, 11, 11]               0
           Conv2d-11             [-1, 16, 9, 9]           1,456
             ReLU-12             [-1, 16, 9, 9]               0
      BatchNorm2d-13             [-1, 16, 9, 9]              32
          Dropout-14             [-1, 16, 9, 9]               0
           Conv2d-15             [-1, 16, 7, 7]           2,320
             ReLU-16             [-1, 16, 7, 7]               0
      BatchNorm2d-17             [-1, 16, 7, 7]              32
          Dropout-18             [-1, 16, 7, 7]               0
           Conv2d-19             [-1, 16, 5, 5]           2,320
             ReLU-20             [-1, 16, 5, 5]               0
      BatchNorm2d-21             [-1, 16, 5, 5]              32
          Dropout-22             [-1, 16, 5, 5]               0
          Flatten-23                  [-1, 400]               0
           Linear-24                   [-1, 10]           4,010
================================================================
Total params: 17,988
Trainable params: 17,988
Non-trainable params: 0
----------------------------------------
```

## Summary

- **Total Parameters**: 17,988
- **Batch Normalization**: ✅ Used (5 layers)
- **Dropout**: ✅ Used (5 layers)
- **Fully Connected**: ✅ Used (1 FC layer)
- **Target Accuracy**: ✅ **99.4% achieved at Epoch 16**

## Complete Training Log

### Epoch-by-Epoch Results
```
Epoch: 1/20.. Time: 82.45s.. Training Loss: 0.467.. Training Accu: 0.848.. Val Loss: 0.056.. Val Accu: 0.982
Epoch: 2/20.. Time: 82.72s.. Training Loss: 0.162.. Training Accu: 0.950.. Val Loss: 0.039.. Val Accu: 0.988
Epoch: 3/20.. Time: 81.58s.. Training Loss: 0.130.. Training Accu: 0.960.. Val Loss: 0.029.. Val Accu: 0.990
Epoch: 4/20.. Time: 81.75s.. Training Loss: 0.117.. Training Accu: 0.963.. Val Loss: 0.028.. Val Accu: 0.991
Epoch: 5/20.. Time: 82.99s.. Training Loss: 0.106.. Training Accu: 0.967.. Val Loss: 0.027.. Val Accu: 0.991
Epoch: 6/20.. Time: 81.46s.. Training Loss: 0.102.. Training Accu: 0.969.. Val Loss: 0.026.. Val Accu: 0.991
Epoch: 7/20.. Time: 81.79s.. Training Loss: 0.098.. Training Accu: 0.970.. Val Loss: 0.026.. Val Accu: 0.992
Epoch: 8/20.. Time: 82.99s.. Training Loss: 0.092.. Training Accu: 0.972.. Val Loss: 0.026.. Val Accu: 0.992
Epoch: 9/20.. Time: 81.87s.. Training Loss: 0.086.. Training Accu: 0.974.. Val Loss: 0.027.. Val Accu: 0.991
Epoch: 10/20.. Time: 81.57s.. Training Loss: 0.082.. Training Accu: 0.974.. Val Loss: 0.029.. Val Accu: 0.990
Epoch: 11/20.. Time: 83.89s.. Training Loss: 0.079.. Training Accu: 0.975.. Val Loss: 0.024.. Val Accu: 0.993
Epoch: 12/20.. Time: 81.31s.. Training Loss: 0.081.. Training Accu: 0.975.. Val Loss: 0.022.. Val Accu: 0.993
Epoch: 13/20.. Time: 82.33s.. Training Loss: 0.077.. Training Accu: 0.977.. Val Loss: 0.024.. Val Accu: 0.992
Epoch: 14/20.. Time: 82.74s.. Training Loss: 0.076.. Training Accu: 0.977.. Val Loss: 0.023.. Val Accu: 0.992
Epoch: 15/20.. Time: 81.95s.. Training Loss: 0.074.. Training Accu: 0.977.. Val Loss: 0.021.. Val Accu: 0.992
Epoch: 16/20.. Time: 82.44s.. Training Loss: 0.069.. Training Accu: 0.978.. Val Loss: 0.021.. Val Accu: 0.994 ⭐ TARGET ACHIEVED
Epoch: 17/20.. Time: 82.97s.. Training Loss: 0.072.. Training Accu: 0.978.. Val Loss: 0.023.. Val Accu: 0.993
Epoch: 18/20.. Time: 81.34s.. Training Loss: 0.070.. Training Accu: 0.978.. Val Loss: 0.025.. Val Accu: 0.992
Epoch: 19/20.. Time: 83.32s.. Training Loss: 0.068.. Training Accu: 0.979.. Val Loss: 0.022.. Val Accu: 0.993
Epoch: 20/20.. Time: 81.11s.. Training Loss: 0.068.. Training Accu: 0.979.. Val Loss: 0.020.. Val Accu: 0.994
```

### Training Statistics
- **Total Training Time**: ~1,640 seconds (27.3 minutes)
- **Average Time per Epoch**: ~82 seconds
- **Best Validation Accuracy**: 99.4% (Epochs 16, 20)
- **Final Training Accuracy**: 97.9%
- **Final Validation Accuracy**: 99.4%
- **Convergence**: Target achieved at Epoch 16, maintained through Epoch 20

---

