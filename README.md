# Neural Network (PyTorch) — Architecture Walkthrough

This repository contains a Jupyter notebook (`NeuralNetworkfromscratch.ipynb`) that demonstrates how to build a simple fully-connected neural network in **PyTorch** and explains core building blocks such as `nn.Module`, `Flatten`, `Linear`, `ReLU`, `Sequential`, and `Softmax`.

The notebook focuses on **model structure + forward pass behavior** and inspects model parameters (names, shapes, and example values). It references a FashionMNIST-style setup (28×28 images, 10 classes), but the current notebook does **not** include a full training loop.

---

## What’s Inside

✅ Implement a PyTorch model by subclassing `nn.Module`  
✅ Use `nn.Sequential` to stack layers  
✅ Run inference on sample inputs and convert logits → probabilities  
✅ Inspect layer parameters via `model.named_parameters()`  
✅ Device support: runs on **CUDA** if available, otherwise **CPU**

### Model Architecture

- Input: `28 × 28` image
- Flatten → vector of size `784`
- `Linear(784 → 512)` + `ReLU`
- `Linear(512 → 512)` + `ReLU`
- `Linear(512 → 10)` → logits for 10 classes

---

## Repository Structure

├── NeuralNetworkfromscratch.ipynb
└── README.md



---

## Requirements

- Python 3.9+ (works with most modern Python 3 versions)
- PyTorch
- torchvision (imported in notebook)

Install dependencies:

git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
jupyter notebook

---

If you want, paste your GitHub repo name + a 1-line goal (e.g., “learning PyTorch basics” vs “portfolio project”), and I’ll tailor the README’s title, description, and “Next steps” to match your positioning.
