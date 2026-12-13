# Theory Questions: Deep Learning (BAIEAI6111), Unit 1

## Activation Functions

### 1. Why is ReLU commonly used in CNN hidden layers?
- **Cheap to compute:** `max(0, z)` is a single comparison, which matters because a CNN evaluates it millions of times per image.
- **No saturation for positive inputs:** its gradient is exactly 1 when `z > 0`, so gradients pass back through many layers without shrinking, which helps deep CNNs train.
- **Sparse activations:** negative inputs give exactly 0, so only part of the neurons are active for a given input.
- **Trade-off:** a neuron whose input stays negative gets zero gradient and can stop learning ("dying ReLU"). Leaky ReLU and ELU reduce this risk.

### 2. What causes vanishing gradients?
Backpropagation multiplies one derivative per layer (chain rule). When these derivatives are smaller than 1, the product shrinks exponentially with depth. The derivative of sigmoid is at most 0.25, so across 10 sigmoid layers the activation derivatives alone contribute a factor of at most 0.25¹⁰ ≈ 0.000001. Saturation makes it worse: for large |z|, sigmoid and tanh are almost flat, so their derivatives are close to 0. The early layers then receive almost no gradient and learn very slowly.

Common remedies: ReLU-family activations, suitable weight initialization (Xavier/He), batch normalization and residual connections.

### 3. Why is Softmax appropriate for multi-class output?
- It turns the output scores (logits) into a probability distribution: every value lies between 0 and 1 and all values sum to 1, which matches problems where exactly one class is correct.
- It keeps the order of the logits, so the class with the largest score gets the largest probability and `argmax` gives the prediction.
- Combined with categorical cross-entropy, the gradient at the output simplifies to `p − y`. The Iris notebook uses exactly this: `dZ3 = (A3 - Y_train) / m`.
- When several classes can be true at once (multi-label), a sigmoid per output is used instead.

## Zero Lecture: Quick Challenge

| Scenario | Task | Covered in |
|---|---|---|
| Decide whether an image contains a cat or a dog | Image classification | Unit 2 |
| Find the locations of multiple cars | Object detection | Unit 3 |
| Mark every pixel that belongs to an organ in a scan | Semantic segmentation | Unit 4 |
| Follow a moving face during a video call | Face detection + tracking | Unit 5 |

**Can one application combine all four?**
Yes. A self-driving car classifies the state of a traffic light, detects cars and pedestrians with bounding boxes, segments the drivable road pixel by pixel, and tracks every moving object across video frames.
