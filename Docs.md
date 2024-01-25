***To use speech recognition and TTS, you must have the corresponding ZIP of GalaktaGlare's TTS API in the directory where you are working. You can get it by [clicking here](https://drive.google.com/drive/folders/13t8Pl92VqwpebzR169P75DWdh1lhj_rX?usp=sharing).**

# General documentation


## Function: New()
- Description:
The "New()" function is responsible for creating a new instance of GalaktaGlare, i.e. it is the basis of the framework, and you can do everything with it. An instance, in short, is a keyword (variable) that when used will refer to the library (framework), in this case, GalaktaGlare. So, to use any function offered by our framework, you need to have an initialized instance. This function does not accept arguments.
### Example:
```
glare := galaktaglare.New()
```

## Function: ImageDB(folder string)
- Description:
This function should be used in the ImageScan function. In short, it is used to define a folder where images should be stored. It then creates a database that can be used for image recognition. It accepts a folder as arguments.

### Example:
```
ImageScan("./example.png", ImageDB("./images/db1"))
```

## Function: ImageScan(file string, imagedb func)
- Description:
This function is used to recognize images (PNG). As arguments, it accepts the image directory and the ImageDB() call.
### Example:
```
ImageScan("./example.png", ImageDB("./images/db1"))
```

## Function: TextClassifier(text string, config string)
- Description:
This function is used to classify texts based on references. The first argument must be the text, and the second must be the TOML configuration.
### Example:
```
TextClassifier("Hello World", "textcls.toml")
//textcls.toml:
//[sentiment]
//words = ["happy", "fun", "friendly"]

//[programming]
//words = ["printf", "func"]
```

## Function: SpeechCfg()
- Description:

### Example:
```

```

## Function: Speech()
- Description:

### Example:
```

```

## Function: ExtractEntities()
- Description:

### Example:
```

```

## Function: AnomalyDetector()
- Description:

### Example:
```

```

# Data analysis

## Function: Mean()
- Description:

### Example:
```

## Function: Median()
- Description:

### Example:
```

## Function: Mode()
- Description:

### Example:
```
