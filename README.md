# Visualising Convolutional Neural Networks (VGG16)

A visual study into the internal representations of deep Convolutional Neural Networks using **VGG16** pre-trained on ImageNet.

---

## What is Visualized?

1. **Convolutional Filters / Weights**: Inspecting the learned $3 \times 3$ filter weights of the first convolutional layer (`block1_conv1`) to understand low-level edge and color contrast detectors.
2. **Intermediate Activation Feature Maps**: Passing an input image through an intermediate multi-output model to view the 2D feature activations produced at successive convolutional stages:
   - `block1_conv2` (Layer 2)
   - `block2_conv2` (Layer 5)
   - `block3_conv3` (Layer 9)
   - `block4_conv3` (Layer 13)
   - `block5_conv3` (Layer 17)

---

## Key Concepts

- **Hierarchical Feature Learning**: Shallow layers capture fine-grained pixel patterns (edges, color boundaries); deeper layers aggregate these into abstract semantic components (shapes, textures, object parts).
- **Spatial Downsampling**: As an image progresses through max-pooling stages, spatial dimensions contract while feature channel depth expands ($64 \to 128 \to 256 \to 512$).

---

## Dependencies

```bash
pip install tensorflow keras matplotlib pillow
```
