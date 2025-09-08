# ATML_PA0

This repository contains my experiments and implementations for the **Advanced Topics in ML (Fall 2025)** course.  
The work explores several deep learning models including **ResNet**, **Vision Transformers (ViTs)**, **Generative Adversarial Networks (GANs)**, and **Variational Autoencoders (VAEs)**.  

---

## 📂 Repository Structure
## 🔍 Tasks

### Task 1: ResNet
- Trained ResNet models on image data.
- Compared training vs validation loss/accuracy.
- Observed improvements in generalization with deeper architectures.

### Task 2: Vision Transformers (ViTs)
- Used `google/vit-large-patch32-384` pre-trained model.
- Classified sample images (cat and bee).
- Visualized attention heatmaps; found strong focus on target objects but some irrelevant high-attention regions.

### Task 3: GANs
- Implemented DCGAN training on image dataset.
- Experiments included:
  - Varying learning rates between Generator and Discriminator.
  - Label smoothing and non-saturating generator loss.
  - Overfitting on small subsets of data.
  - Regularization (dropout in the Discriminator).
- Key observation: balancing training between Generator and Discriminator is crucial to avoid collapse.

### Task 4: Variational Autoencoders (VAEs)
- Implemented a VAE with different KL strategies:
  - Vanilla training (KL collapse observed).
  - KL annealing (gradual β warm-up).
  - Free-bits technique to prevent KL vanishing.
- Results show improved latent space usage with KL scheduling.
