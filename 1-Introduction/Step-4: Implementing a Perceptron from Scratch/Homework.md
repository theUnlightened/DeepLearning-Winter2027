# Step 04 | HW 1A: Implementing a Perceptron from Scratch

**Required · Independent Implementation**

This assignment prepares you for the CMU MyTorch assignment by developing your understanding of perceptrons, linear separability, and decision boundaries.

## Learning Objectives

- Implement a perceptron using NumPy.
- Understand weights, biases, and activation functions.
- Implement basic Boolean logic gates.
- Understand the mathematical limitations of a single perceptron.
- Visualize decision boundaries using Matplotlib.

## Environment

- Python 3
- NumPy
- Matplotlib
- Google Colab or Jupyter Notebook

Google Colab is recommended. A CPU runtime is sufficient.

## Q1 | A Single Neuron

Implement the following model from scratch.

\[
f(x)=
\begin{cases}
1 & w^Tx+b\geq 0\\
0 & w^Tx+b<0
\end{cases}
\]

Where

- \(x\) is the input vector.
- \(w\) is the weight vector.
- \(b\) is the bias.

### Requirements

- Support arbitrary input dimensions.
- Use NumPy for vector operations.
- Verify the output with several inputs.

## Q2 | Logic Gates

Implement the following logical operations by manually choosing weights and biases.

| Input | AND | OR | NAND | XOR |
|-------|-----|----|------|-----|
| 00 | 0 | 0 | 1 | 0 |
| 01 | 0 | 1 | 1 | 1 |
| 10 | 0 | 1 | 1 | 1 |
| 11 | 1 | 1 | 0 | 0 |

### Requirements

- Implement AND, OR, and NAND using a single perceptron for each gate.
- Verify your implementation against the truth table.
- Explain why XOR cannot be implemented using a single perceptron.

## Q3 | Mathematical Proof

Prove that XOR is not linearly separable.

### Requirements

- Construct the four inequalities corresponding to the XOR truth table.
- Derive a contradiction.
- Explain the geometric meaning of the result.

## Q4 | Decision Boundaries(Optional)

Use Matplotlib to visualize the following logic gates.

- AND
- OR
- XOR

### Requirements

- Plot all four input points for each gate.
- Use different colors to distinguish the two classes.
- Draw the decision boundaries for AND and OR.
- Explain why a single straight line cannot separate the XOR classes.

## Implementation Rules

- Use Python, NumPy, and Matplotlib.
- Implement the perceptron from scratch.
- Do not use existing neural network implementations.
- Do not use prebuilt classifiers or training APIs.
- AI coding assistants may be used to help write, debug, and review code.
- You should be able to explain your implementation and mathematical proof.

## Submission

Submit the following file.

`HW1A_Perceptron.ipynb`

The notebook must include

- [ ] Perceptron implementation
- [ ] AND, OR, and NAND implementations
- [ ] Truth-table verification
- [ ] Mathematical proof of XOR linear inseparability
- [ ] Decision boundary visualizations
- [ ] A brief experimental conclusion

Ensure that all code cells run successfully in order.
