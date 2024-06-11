# GalaktaGlareNN Package Documentation

## Overview

The `galaktaglarenn` package provides a simple implementation of a feedforward neural network in Go. This neural network consists of an input layer, a hidden layer, and an output layer. It is designed for educational purposes and small-scale applications.

## Installation

To use the `galaktaglarenn` package, you need to have Go installed. You can install it via:

```
go get github.com/simplyYan/GalaktaGlare/src/GalaktaGlareNN
```

## Usage

```go
package main

import (
    "fmt"
    "github.com/simplyYan/GalaktaGlare/src/GalaktaGlareNN"
)

func main() {
    // Define the neural network architecture
    inputSize := 2
    hiddenSize := 3
    outputSize := 1

    // Create a new neural network
    nn := galaktaglarenn.New(inputSize, hiddenSize, outputSize)

    // Define training data
    inputs := [][]float64{{0, 0}, {0, 1}, {1, 0}, {1, 1}}
    targets := [][]float64{{0}, {1}, {1}, {0}}

    // Train the neural network
    iterations := 10000
    learningRate := 0.1
    nn.Train(inputs, targets, iterations, learningRate)

    // Test the neural network
    testInput := []float64{1, 0}
    prediction := nn.Predict(testInput)
    fmt.Println("Prediction:", prediction)
}
```

## Explanation

### NeuralNetwork Struct

The `NeuralNetwork` struct represents a neural network with input, hidden, and output layers. It contains the following fields:

- `inputNeurons`: Number of neurons in the input layer.
- `hiddenNeurons`: Number of neurons in the hidden layer.
- `outputNeurons`: Number of neurons in the output layer.
- `weightsInput`: Weight matrix connecting the input layer to the hidden layer.
- `weightsOutput`: Weight matrix connecting the hidden layer to the output layer.

### New Function

The `New` function initializes a new neural network with random weights. It takes three arguments:

- `input`: Number of neurons in the input layer.
- `hidden`: Number of neurons in the hidden layer.
- `output`: Number of neurons in the output layer.

### Train Method

The `Train` method trains the neural network using backpropagation. It takes the following arguments:

- `inputs`: Input data for training, a 2D slice where each row represents an input vector.
- `targets`: Target outputs for training, a 2D slice where each row represents a target vector.
- `iterations`: Number of training iterations.
- `learningRate`: Learning rate for adjusting weights during training.

### Predict Method

The `Predict` method makes predictions using the trained neural network. It takes an input vector and returns the corresponding output vector.

### sigmoid Function

The `sigmoid` function calculates the sigmoid activation function for a given input.

### sigmoidDerivative Function

The `sigmoidDerivative` function calculates the derivative of the sigmoid activation function for a given input.

## Example

Consider training a neural network to perform the XOR operation. We define the input data and corresponding target outputs. After training the neural network, we can test its performance by making predictions on new data.

## Conclusion

The `galaktaglarenn` package provides a simple yet effective implementation of a neural network in Go. It can be used for various tasks such as classification, regression, and pattern recognition. Experiment with different architectures, training parameters, and datasets to optimize its performance for your specific application.