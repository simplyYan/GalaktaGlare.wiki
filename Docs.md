![GalaktaGlare](https://raw.githubusercontent.com/simplyYan/GalaktaGlare/main/gglare.gif)

***To use speech recognition and TTS, you must have the corresponding ZIP of GalaktaGlare's TTS API in the directory where you are working. You can get it by [clicking here](https://drive.google.com/drive/folders/13t8Pl92VqwpebzR169P75DWdh1lhj_rX?usp=sharing) (Google Drive).**
Alternatively, you can download it using Mediafire by [clicking here](https://www.mediafire.com/folder/xu3k3hmyylnc4/GalaktaGlare).

### Effectiveness warning
For image recognition to be more effective, it is recommended that you choose images of the same resolution (both those in the database and those to be analyzed). Another important factor is that you make several images available in the database, to make recognition more effective. About 5-9 images in the database is enough, they should be varied images of what you want to recognize, if possible from different positions and backgrounds.


# General documentation


## Function: New()
- Description:
The "New()" function is responsible for creating a new instance of GalaktaGlare, i.e. it is the basis of the framework, and you can do everything with it. An instance, in short, is a keyword (variable) that when used will refer to the library (framework), in this case, GalaktaGlare. So, to use any function offered by our framework, you need to have an initialized instance. This function does not accept arguments.
### Example:
```go
glare := galaktaglare.New()
```

## Function: ImageDB(folder string)
- Description:
This function should be used in the ImageScan function. In short, it is used to define a folder where images should be stored. It then creates a database that can be used for image recognition. It accepts a folder as arguments.

### Example:
```go
ImageScan("./example.png", ImageDB("./images/db1"))
```

## Function: ImageScan(file string, imagedb func)
- Description:
This function is used to recognize images (PNG). As arguments, it accepts the image directory and the ImageDB() call.
### Example:
```go
	gg := galaktaglare.New()
	err := gg.ImageDB("./db/img")
	if err != nil {
		fmt.Println("Error loading the image database:", err)
		return
	}
	similarity, err := gg.ImageScan("./test.png")
	if err != nil {
		fmt.Println("Error when comparing images:", err)
		return
	}

	fmt.Println("Image similarity:", similarity)
```

## Function: TextClassifier(text string, config string)
- Description:
This function is used to classify texts based on references. The first argument must be the text, and the second must be the TOML configuration.
### Example:
```go
TextClassifier("Hello World", "textcls.toml")
//textcls.toml:
//[sentiment]
//words = ["happy", "fun", "friendly"]

//[programming]
//words = ["printf", "func"]
```

## Function: Speech()
- Description:
This function provides accurate, fast and easy-to-use TTS (Text To Speech). Simply call the Speech() function and pass it first the text to be spoken and then the language.
### Example:
```go
Speech("Hello World", "en") //English - USA
```
The accepted languages are:
- English = "en" // English US
- EnglishUK = "en-UK"
- EnglishAU = "en-AU"
- Japanese = "ja"
- German = "de"
- Spanish = "es"
- Russian = "ru"
- Arabic = "ar"
- Czech = "cs"
- Danish     = "da"
- Dutch = "nl"
- Finnish = "fi"
- Greek = "el"
- Hindi = "hi"
- Hungarian = "hu"
- Indonesian = "id"
- Khmer = "km"
- Latin = "la"
- Italian = "it"
- Norwegian = "no" // nb
- Polish = "pl"
- Slovak = "sk"
- Swedish = "sv"
- Thai = "th"
- Turkish = "tr"
- Ukrainian = "uk"
- Vietnamese = "vi"
- Afrikaans = "af"
- Bulgarian = "bg"
- Catalan = "ca"
- Welsh = "cy"
- Estonian = "et"
- French = "fr"
- Gujarati = "gu"
- Icelandic = "is"
- Javanese = "jv"
- Kannada = "kn"
- Korean = "ko"
- Latvian = "lv"
- Malayalam = "ml"
- Marathi = "mr"
- Malay = "ms"
- Nepali = "ne"
- Portuguese = "pt"
- Romanian = "ro"
- Sinhala = "si"
- Serbian = "sr"
- Sundanese = "su"
- Tamil = "ta"
- Telugu = "te"
- Tagalog = "tl"
- Urdu = "ur"
- Chinese = "zh"
- Swahili = "sw"
- Albanian = "sq"
- Burmese = "my" //not with english
- Macedonian = "mk"
- Armenian = "hy"
- Croatian = "hr"
- Esperanto = "eo"
- Bosnian = "bs"


## Function: Speech(toml string)
- Description:
This function is used for TTS (Text To Speech). It only accepts TOML as an argument, which must contain the "lang" and "text" fields. It can also be used to recognize speech, but for this it must also contain the "reco" field, with the value "true" followed by the number of seconds of the recording.
### Example:
```go
Speech(`
lang = "en"
text = "Hello World"
`)
SpeechCfg()
cmd := exec.Command("/bin/sh", "runner.sh")
out, err := cmd.CombinedOutput()
if err != nil {
  panic(err)
}

fmt.Println(string(out))

//runner.sh:
//chmod 777 galakatts
//./galaktatts

```

## Function: ExtractEntities(text string, customStopwords map[string]bool)
- Description:
This function is used to extract (get) entities/characters from a text, based on stopwords. It is very efficient, and accepts only 2 arguments, which are the text, and a customized stopwords map.
### Example:
```go
stopwords := map[string]bool{
	"important": true,
	"about":     true,
}

entities := gg.ExtractEntities("The president made an important announcement about the economy.", stopwords)
fmt.Println("Entities:", entities)

```

## Function: AnomalyDetector(data []float64, threshold float64)
- Description:

### Example:
```go
data := []float64{1.0, 1.2, 1.1, 1.5, 1.3, 1.4, 10.0, 1.2, 1.3, 1.1}
threshold := 2.0

anomalies := AnomalyDetector(data, threshold)

fmt.Println("Index anomalies:", anomalies)

```
In this example, the value 10.0 is considered an anomaly because it is beyond the limit set by the standard deviation multiplied by the threshold.

# Data analysis

## Function: Mean(data []float64)
- Description:
This function is used to calculate the mean. It only accepts float as an argument.
### Example:
```go
data := []float64{1.0, 2.0, 2.0, 3.0, 4.0, 5.0, 5.0, 6.0}
analysis := &DataAnalysis{}

mean := analysis.Mean(data)

fmt.Println("Mean:", mean)

```

## Function: Median(data []float64)
- Description:
This function is used to calculate the median. It only accepts float as an argument.
### Example:
```go
data := []float64{1.0, 2.0, 2.0, 3.0, 4.0, 5.0, 5.0, 6.0}
analysis := &DataAnalysis{}

median := analysis.Median(data)

fmt.Println("Median:", median)
```

## Function: Mode(data []float64)
- Description:
This function is used to calculate the mode. It only accepts float as an argument.
### Example:
```go
data := []float64{1.0, 2.0, 2.0, 3.0, 4.0, 5.0, 5.0, 6.0}
analysis := &DataAnalysis{}

mode := analysis.Mode(data)

fmt.Println("Mode:", mode)
```

# GalaktaGlare Tensor Module Documentation

This is a basic tensor library in Go, similar to PyTorch. The library provides a simple way to create tensors and perform basic operations on them.

## Usage

### Creating a Tensor

To create a new tensor, use the `NewTensor` function, specifying the shape as an array of integers.

```go
tensor := galaktaglare.NewTensor([]int{2, 3}) // Creates a tensor with shape 2x3
```

### Setting Values

Use the Set function to assign values to specific positions in the tensor. Provide the value and the indices for the position.
```go
tensor.Set(1.0, 0, 0)
tensor.Set(2.0, 0, 1)
tensor.Set(3.0, 0, 2)
tensor.Set(4.0, 1, 0)
tensor.Set(5.0, 1, 1)
tensor.Set(6.0, 1, 2)
```
### Getting Values
Retrieve values from the tensor using the Get function and providing the indices.
```go
value := tensor.Get(0, 0) // Retrieves the value at position (0, 0)
```

### Note

- Indices start from 0.
- Make sure to provide the correct number of indices based on the tensor's shape.

```go
package main

import (
	"fmt"
	"github.com/simplyYan/GalaktaGlare"
)

func main() {
    tensor := galaktaglare.NewTensor([]int{2, 3})

    tensor.Set(1.0, 0, 0)
    tensor.Set(2.0, 0, 1)
    tensor.Set(3.0, 0, 2)
    tensor.Set(4.0, 1, 0)
    tensor.Set(5.0, 1, 1)
    tensor.Set(6.0, 1, 2)

    fmt.Println(tensor.Get(0, 0)) // Output: 1.0
    fmt.Println(tensor.Get(1, 1)) // Output: 5.0
}

```

## GalaktaGlare DT (Decision Tree)
### Example Usage
```go
package main

import (
	"fmt"

	"github.com/simplyYan/GalaktaGlare"
)

func main() {
	// Example training data
	trainingData := []galaktaglare.Example{
		{Features: []float64{1.0, 2.0}, Label: "A"},
		{Features: []float64{2.0, 3.0}, Label: "B"},
		{Features: []float64{3.0, 4.0}, Label: "A"},
	}

	// Create and train the decision tree
	tree := galaktaglare.DecisionTree{}
	tree.Train(trainingData, 3, 2)  // Specify maxDepth and minSamplesSplit

	// Make a prediction for new features
	newFeatures := []float64{2.5, 3.5}
	prediction := tree.Predict(newFeatures)

	fmt.Printf("Prediction for %v: %s\n", newFeatures, prediction)
}

```
#### DecisionTree Struct

The DecisionTree struct represents the decision tree. It has the following methods:

- Train(data []Example): Builds the decision tree based on the provided training data.
- Predict(features []float64): Makes a prediction for the given input features.

#### Example Struct

The Example struct represents a single data example with features and a corresponding label.
Training a Decision Tree

To train a decision tree, create an instance of the DecisionTree struct and use the Train method with your training data.
Making Predictions

Once the tree is trained, you can use the Predict method to make predictions for new input features.
Example Dataset

The example dataset in this documentation consists of simple numeric features and class labels ("A" or "B"). In a real-world scenario, your dataset might have more features and different types of data.

# GalaktaGlare NN
GalaktaGlare NN is a simple neural network library written in Go, designed to facilitate the creation, training, and utilization of neural networks. Below is a guide on how to use the library.

## Usage

### Creating a Neural Network

To create a neural network, you need to define the layers and the activation functions for each layer.
```go
activationFunc := galaktaglare.Sigmoid // or galaktaglare.ReLU, or any custom function of type ActivationFunc
inputSize := 784 // for example, for MNIST dataset
outputSize := 10 // for example, for MNIST dataset which has 10 classes
learningRateSchedule := galaktaglare.LearningRateSchedule{InitialRate: 0.1, Decay: 0.01}

layer := galaktaglare.NewDenseLayer(inputSize, outputSize, activationFunc, 0.01, 0.01, 0.5, learningRateSchedule)
nn := galaktaglare.NewNeuralNetwork(layer)
```

### Training the Neural Network

To train the neural network, you need to provide input data and corresponding target data, along with the initial learning rate and the number of epochs to train for.
```go
inputs := [][]float64{ /* your input data */}
targets := [][]float64{ /* your target data */}
initialLearningRate := 0.1
epochs := 100

galaktaglare.Train(nn, inputs, targets, initialLearningRate, epochs)
```

### Making Predictions

Once the network is trained, you can use it to make predictions on new data.
```go
newInput := []float64{ /* new input data */}
prediction := galaktaglare.Predict(nn, newInput)
```

### Saving and Loading Models

You can save the trained model to a file and load it later for further use.
```go
// Save the model
err := galaktaglare.SaveModel(nn, "model_filename.gob")
if err != nil {
    log.Fatal(err)
}

// Load the model
loadedNN, err := galaktaglare.LoadModel("model_filename.gob")
if err != nil {
    log.Fatal(err)
}
```

### Monitoring Training

You can monitor the training process to check the performance of the neural network at certain intervals.
```go
displayPeriod := 10 // Display metrics every 10 epochs
tm := galaktaglare.NewTrainingMonitor(epochs, displayPeriod)
tm.MonitorTraining(nn, inputs, targets, initialLearningRate)
```

### Advanced Usage

#### Batch Normalization

You can add batch normalization to a layer to normalize its inputs and improve training stability.
```go
gamma := 1.0
beta := 0.0
epsilon := 1e-5
batchNorm := galaktaglare.NewBatchNormalization(gamma, beta, epsilon)
layer.BatchNorm = batchNorm
```

#### Dropout

To reduce overfitting, you can add dropout to a layer.
```go
dropoutRate := 0.5 // 50% dropout rate
layer.DropoutRate = dropoutRate
```

#### Custom Activation Functions

You can define custom activation functions and use them in your layers.
```go
func CustomActivation(x float64) float64 {
    // Define your custom activation function here
    return x // Placeholder
}
layer.Activation = CustomActivation
```

#### Automatic Differentiation

The library also supports automatic differentiation for custom operations.
```go
a := galaktaglare.NewVariable(2.0, "")
b := galaktaglare.NewVariable(3.0, "")
c := galaktaglare.Add(a, b)
d := galaktaglare.Mul(c, a)
galaktaglare.Backward(d) // Automatically computes gradients
```

## Conclusion

GalaktaGlare NN is a flexible library for building and training neural networks in Go. With its simple API, you can quickly set up a neural network, train it, and make predictions.