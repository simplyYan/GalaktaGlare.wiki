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

## Function: SpeechCfg()
- Description:
This function is responsible for configuring Speech(). It must be called after Speech(), and takes no arguments.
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

## Installation

There is no need for installation, as this is a standalone code snippet. Simply copy and paste the code into your Go project.

## Usage

### Creating a Tensor

To create a new tensor, use the `NewTensor` function, specifying the shape as an array of integers.

```go
tensor := NewTensor([]int{2, 3}) // Creates a tensor with shape 2x3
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

import "fmt"

func main() {
    tensor := NewTensor([]int{2, 3})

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