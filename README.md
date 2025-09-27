# micrograd

This project implements micrograd from scratch step by step with explainations. The micrograd module has been designed to closely resemble pytorch for local application with scalar values. 

## Project steps

### 1. Numerical derivarives
   - Builds notion about gradients
### 2. Value() class
   - Data structure to represent scalars with gradients and parents which suppors backpropagation
### 3. Two-input neuron
   - Implements a two input neuron with forward and backward passes
### 4. Defining tanh manually
   - Definines tanh() manually for Value objects
### 5. Pytorch comparision
   - Comparing equivalent tasks in micrograd and python
### 6. Multi-layer Perceptron from scratch
Built with Value() objects, which consists of the following classes: 
- Neuron: To represent a single n-input neuron which uses tanh as a non linear function.
- Layer: To represent a single layer of neuron
- MLP: To implement a Multi-layer Perceptron on top of layers.
  
### 7. Training on a toy dataset
   - The network is then trained on a dataset of 4 data points
   - Loss function: Mean squared error
