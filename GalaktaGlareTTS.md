# GalaktaGlareTTS (BETA)

GalaktaGlareTTS is a Go library designed to provide Text-To-Speech (TTS) and voice recognition functionalities, compatible with Windows, Linux, and macOS. This library leverages external scripts written in Bash and BatchScript to handle the underlying TTS and voice recognition operations.

## Installation

To install the GalaktaGlareTTS library, you can use the `go get` command:

```bash
go get github.com/simplyYan/GalaktaGlare/src/GalaktaGlareTTS
```

Ensure you have the required dependencies installed on your system:

- `espeak` for Linux (for TTS)
- `say` for macOS (for TTS)
- `sox` for audio recording
- `deepspeech` and pretrained models for voice recognition

## Project Structure

The project is structured as follows:

```
GalaktaGlareTTS/
├── scripts/
│   ├── tts_linux.sh
│   ├── tts_macos.sh
│   ├── tts_windows.bat
│   ├── recognize_linux.sh
│   ├── recognize_macos.sh
│   └── recognize_windows.bat
├── tts.go
├── recognize.go
├── go.mod
└── README.md
```

## Usage

### Text-To-Speech (TTS)

The `TextToSpeech` function converts text to speech. It selects the appropriate script based on the operating system.

#### Example Usage

```go
package main

import (
    "log"
    "github.com/simplyYan/GalaktaGlare/src/GalaktaGlareTTS"
)

func main() {
    err := galaktaglaretts.TextToSpeech("Hello, this is an example of text-to-speech.")
    if err != nil {
        log.Fatalf("Error executing TTS: %v", err)
    }
}
```

#### How It Works

1. **Linux**: Uses `espeak` to convert text to speech.
2. **macOS**: Uses the built-in `say` command.
3. **Windows**: Uses Microsoft SAPI via a VBScript.

The function detects the OS at runtime and executes the corresponding script with the provided text.

### Voice Recognition

The `RecognizeSpeech` function records audio from the microphone and uses DeepSpeech to recognize the spoken words.

#### Example Usage

```go
package main

import (
    "log"
    "github.com/simplyYan/GalaktaGlare/src/GalaktaGlareTTS"
)

func main() {
    text, err := galaktaglaretts.RecognizeSpeech()
    if err != nil {
        log.Fatalf("Error recognizing speech: %v", err)
    }
    log.Printf("Recognized text: %s", text)
}
```

#### How It Works

1. **Linux and macOS**: Uses `sox` to record audio and DeepSpeech for recognition.
2. **Windows**: Assumes you have a tool like `ffmpeg` for recording audio and uses a VBScript for recognition.

The function runs the appropriate script based on the OS, recording the audio, and then processes it using DeepSpeech.

## Scripts

### TTS Scripts

#### `tts_linux.sh`

```bash
#!/bin/bash

text=$1

if command -v espeak &> /dev/null; then
    espeak "$text"
else
    echo "Please install espeak."
    exit 1
fi
```

#### `tts_macos.sh`

```bash
#!/bin/bash

text=$1
say "$text"
```

#### `tts_windows.bat`

```batch
@echo off
setlocal

set text=%1
echo Dim Speaker > "%temp%\speak.vbs"
echo Set Speaker=CreateObject("SAPI.SpVoice") >> "%temp%\speak.vbs"
echo Speaker.Speak "%text%" >> "%temp%\speak.vbs"
cscript //nologo "%temp%\speak.vbs"
del "%temp%\speak.vbs"

endlocal
```

### Voice Recognition Scripts

#### `recognize_linux.sh`

```bash
#!/bin/bash

audio_file="output.wav"

# Record audio (using sox for Linux/macOS)
if ! command -v rec &> /dev/null; then
    echo "Please install sox."
    exit 1
fi

echo "Recording... Press Ctrl+C to stop."
rec -r 16000 -c 1 -b 16 $audio_file

# Recognize audio using DeepSpeech
if ! command -v deepspeech &> /dev/null; then
    echo "Please install deepspeech."
    exit 1
fi

deepspeech --model deepspeech-0.9.3-models.pbmm --scorer deepspeech-0.9.3-models.scorer --audio $audio_file
rm $audio_file
```

#### `recognize_macos.sh`

```bash
#!/bin/bash

audio_file="output.wav"

# Record audio (using sox for Linux/macOS)
if ! command -v rec &> /dev/null; then
    echo "Please install sox."
    exit 1
fi

echo "Recording... Press Ctrl+C to stop."
rec -r 16000 -c 1 -b 16 $audio_file

# Recognize audio using DeepSpeech
if ! command -v deepspeech &> /dev/null; then
    echo "Please install deepspeech."
    exit 1
fi

deepspeech --model deepspeech-0.9.3-models.pbmm --scorer deepspeech-0.9.3-models.scorer --audio $audio_file
rm $audio_file
```

#### `recognize_windows.bat`

```batch
@echo off
setlocal

set audioFile=output.wav

:: Record audio (assuming you have a tool to record audio, like 'ffmpeg')
:: ffmpeg -f dshow -i audio="Microphone (Realtek High Definition Audio)" -t 5 -y %audioFile%

:: Call VBS script to send audio to a speech recognition service
echo CreateObject("WScript.Shell").Run "cmd /c recognize.vbs", 0, True > recognize.vbs
echo Set objHTTP = CreateObject("MSXML2.ServerXMLHTTP") >> recognize.vbs
echo objHTTP.open "POST", "https://api.example.com/speech-to-text", False >> recognize.vbs
echo objHTTP.setRequestHeader "Content-Type", "audio/wav" >> recognize.vbs
echo objHTTP.send ReadBinary("%audioFile%") >> recognize.vbs
echo responseText = objHTTP.responseText >> recognize.vbs
echo Set objFSO = CreateObject("Scripting.FileSystemObject") >> recognize.vbs
echo Set objFile = objFSO.CreateTextFile("response.txt", True) >> recognize.vbs
echo objFile.WriteLine responseText >> recognize.vbs
echo objFile.Close >> recognize.vbs
echo Function ReadBinary(filePath) >> recognize.vbs
echo   Set objFSO = CreateObject("Scripting.FileSystemObject") >> recognize.vbs
echo   Set objFile = objFSO.OpenTextFile(filePath, 1) >> recognize.vbs
echo   ReadBinary = objFile.ReadAll >> recognize.vbs
echo   objFile.Close >> recognize.vbs
echo End Function >> recognize.vbs

:: Execute the VBS script
cscript //nologo recognize.vbs

:: Read the response from the text file generated by VBS
set /p command=<response.txt

:: Display the recognized command
echo Recognized command: %command%

:: Cleanup
del recognize.vbs
del response.txt
del %audioFile%

endlocal
```

## Additional Information

### Requirements

1. **TTS**:
    - Linux: `espeak`
    - macOS: `say`
    - Windows: Microsoft SAPI

2. **Voice Recognition**:
    - `sox` for audio recording on Linux and macOS
    - `ffmpeg` or similar tool for audio recording on Windows
    - `deepspeech` for offline voice recognition, including pretrained models (`.pbmm` and `.scorer` files)

### Installation of Dependencies

#### Linux

```bash
sudo apt-get install espeak sox
pip install deepspeech
```

#### macOS

```bash
brew install sox
pip install deepspeech
```

#### Windows

1. Install `ffmpeg` from the [official site](https://ffmpeg.org/download.html).
2. Install `deepspeech` using pip:

```bash
pip install deepspeech
```

3. Download pretrained models from [DeepSpeech releases](https://github.com/mozilla/DeepSpeech/releases).

## Conclusion

GalaktaGlareTTS provides a simple and cross-platform solution for text-to-speech and voice recognition in Go. By leveraging external scripts and widely used tools, it ensures compatibility across different operating systems, making it a versatile choice for developers.