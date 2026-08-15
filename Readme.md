Here is your personalized project overview and `README.md` content formatted exactly like the example you provided, tailored specifically for your name, PRN, batch, and your **Iris dataset** implementation:

---

# Neural Network from Scratch — Generative AI Lab
**MIT Academy of Engineering, Alandi, Pune** · **Department of CSE (AIML)** · **Course:** Generative AI Lab · **Class:** T.Y. Tech

## Student Information
* **Name:** Sanika Dhanaji Mane
* **PRN Number:** 202401110047
* **Batch:** A3
* **Date of Submission:** 15th August 2026

## Objective
Implement a feedforward neural network entirely from scratch in Python, using only `numpy` for the model itself — no TensorFlow, PyTorch, or Keras. The implementation covers the forward pass, analytical backpropagation (gradient calculation), and training via gradient descent.

## Dataset
`sklearn.datasets.load_iris` — The classic Iris Flower Dataset:
* **Total Samples:** 150 samples
* **Features (4 numeric):** Sepal Length, Sepal Width, Petal Length, and Petal Width (cm).
* **Target Classes (3 classes):** *Setosa*, *Versicolor*, and *Virginica*.
* The dataset is loaded via `scikit-learn` for convenience (data access only). Feature scaling, one-hot encoding, and train/test splits are implemented manually from scratch.

## Architecture
| Layer | Size | Activation |
| :--- | :---: | :---: |
| **Input** | 4 | — |
| **Hidden** | 8 | ReLU (or Sigmoid for comparison) |
| **Output** | 3 | Softmax |

* **Loss function:** Categorical Cross-Entropy (with stability clipping to prevent \(\log(0)\) errors)
* **Optimizer:** Batch Gradient Descent & Mini-Batch Gradient Descent (manually implemented, no autograd)
* **Weight Init:** He (Kaiming) initialization for the ReLU hidden layer; Xavier (Glorot) initialization for Sigmoid
* **Hyperparameters:** learning rate 0.1, 2000 epochs, full-batch updates (compared against learning rates of 0.01 and 0.5, and mini-batch sizes of 32)

## Files
| File | Description |
| :--- | :--- |
| [`Sanika_Mane_GenerativeAILabAssignment.ipynb`](file:///c:/Users/Sanika/OneDrive/Desktop/3rd%20year/AI/Sanika_Mane_GenerativeAILabAssignment.ipynb) | Full notebook — data loading, preprocessing, from-scratch neural network implementation, training, evaluation, comparative experiments, and visualizations. |
| `README.md` | Project documentation and summary. |
| `loss_curve.png` | Training loss convergence chart over 2000 epochs. |
| `confusion_matrix.png` | Test set confusion matrix heatmap. |
| `learning_rates_comparison.png` | Plot comparing training loss over epochs for learning rates 0.01, 0.1, and 0.5. |
| `activation_comparison.png` | Plot comparing loss convergence for ReLU vs. Sigmoid activations. |
| `optimizer_comparison.png` | Plot comparing convergence speed of Full-Batch vs. Mini-Batch (batch size = 32) gradient descent. |

## How to Run
1. Open [`Sanika_Mane_GenerativeAILabAssignment.ipynb`](file:///c:/Users/Sanika/OneDrive/Desktop/3rd%20year/AI/Sanika_Mane_GenerativeAILabAssignment.ipynb) in Google Colab or Jupyter.
2. Run all cells top to bottom (**Runtime > Run all** in Colab). No external downloads or GPU needed — the whole notebook runs on CPU in under 5 seconds.
3. Results are deterministic (`np.random.seed(42)`), so re-running reproduces the same numbers.

## Results
* **Final test accuracy:** **96.67%** (only 1 sample misclassified)
* **Final test loss:** **~0.0388** (cross-entropy)
* **Classification report:** Perfect precision/recall for *Setosa*, 100% precision for *Versicolor*, and 100% recall for *Virginica*.
* Training loss curves, confusion matrices, and parameter comparisons are all rendered inline in the notebook.

## Repository
* **GitHub Repository Link:** [https://github.com/Sanika13112/your-repository-name](https://github.com/Sanika13112/) *(Replace `your-repository-name` with your actual repository name)*

## Declaration
I, **Sanika Dhanaji Mane**, confirm that the work submitted in this assignment is my own and has been completed following academic integrity guidelines.
