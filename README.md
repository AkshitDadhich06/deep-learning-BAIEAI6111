# Deep Learning (BAIEAI6111): Neural Network Notebooks

Neural networks built from scratch with NumPy (and one with TensorFlow/Keras) for the Deep Learning course at JIET Jodhpur, taught by Dr. Rajendra Kachhwaha. Each notebook shows forward propagation, backpropagation and gradient descent step by step.

## Notebooks

| # | Notebook | What it covers |
|---|---|---|
| 1 | [AND / OR Gates](01_AND_OR_Gates.ipynb) | A 2-3-1 network learns linearly separable logic gates |
| 2 | [XOR Problem](02_XOR_Problem.ipynb) | Why XOR needs a hidden layer, plus 5 experiments: hidden size, learning rate, epochs, no hidden layer, tanh |
| 3 | [Iris Classification](03_Iris_Classification.ipynb) | 3-class classification, from scratch in NumPy vs. TensorFlow/Keras |

Answers to the theory questions (activation functions, computer vision tasks): [Theory_QA.md](Theory_QA.md)

## Concepts covered
- Artificial neuron: weighted sum + activation
- Activation functions: Sigmoid, Tanh, ReLU, Softmax
- Loss functions: MSE, binary and categorical cross-entropy
- Backpropagation (chain rule) and gradient descent
- Linear separability and why hidden layers are needed

## How to run
**Google Colab:** File → Upload notebook, then Runtime → Run all. For the Iris notebook, upload `Iris.csv` when asked.

**Locally:** install the packages below, then open the notebooks in Jupyter.

`pip install numpy pandas matplotlib scikit-learn tensorflow`

## Credits
- Course material and original notebooks: Dr. Rajendra Kachhwaha, JIET Jodhpur
- Dataset: Iris flower dataset (R. A. Fisher, 1936)
- Fixes, experiments and answers: Akshit Dadhich
