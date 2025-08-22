# Camera Test Tool
A comprehensive web application for testing your webcam's resolution, frame rate, and overall performance directly in your browser.
```
+---------------------------------------------------------------------------------+
|                                                                                 |
|    ____                                 _____         _     _____           _   |
|   / ___|__ _ _ __ ___   ___ _ __ __ _  |_   _|__  ___| |_  |_   _|__   ___ | |  |
|  | |   / _` | '_ ` _ \ / _ \ '__/ _` |   | |/ _ \/ __| __|   | |/ _ \ / _ \| |  |
|  | |__| (_| | | | | | |  __/ | | (_| |   | |  __/\__ \ |_    | | (_) | (_) | |  |
|   \____\__,_|_| |_| |_|\___|_|  \__,_|   |_|\___||___/\__|   |_|\___/ \___/|_|  |
|                                                                 adnans.website  |
+---------------------------------------------------------------------------------+
```
Preview:
![Preview](website.png)

---

## Features

* **Resolution Test**: Measures your camera's maximum resolution capabilities
* **Frame Rate Test**: Evaluates how many frames per second your camera can capture
* **Low Light Performance**: Tests how well your camera works in dim environments
* **Autofocus Test**: Checks how quickly and accurately your camera can focus
* **Quality Scoring**: Provides an overall performance score for your webcam
* **Detailed Test Results**: Displays resolution, FPS, focus speed, and quality score
* **Troubleshooting Guide**: Step-by-step help for common camera issues

## How to Use

1. Open the `index.html` file in your web browser
2. Allow camera access when prompted
3. Click **"Start Camera Test"** ▶ to begin evaluation
4. Wait for the tool to measure resolution, frame rate, and other performance metrics
5. View your test results including resolution, FPS, focus speed, and quality score
6. Click **"Stop Test"** ⏹ to end the evaluation

## Technical Requirements

* Modern web browser with MediaDevices API support
* Webcam connected to your computer or built-in camera
* Display device for viewing video and results

## Troubleshooting Common Issues

### What to do if you can't see video

* Make sure that your camera is properly connected to your computer.
* Check that your browser has permission to access your camera.
* Ensure no other application is using your camera.
* Check that the correct camera is selected in your browser settings.

### Camera access denied?

* Check your browser's permission settings for camera access.
* Make sure your browser is updated to the latest version.

### Poor test results?

* Clean your camera lens with a soft, dry cloth.
* Ensure you have adequate lighting in your environment.
* Check if your camera drivers need updating.
* Test your camera with another application to verify if it's working properly.

## Technical Details

This tool uses the **MediaDevices.getUserMedia API** to capture video input and analyze its resolution, frame rate, focus, and low-light performance. Results are displayed in real time with an overall quality score.

## License

This project is provided as-is for personal and educational use.

## Contributing

To report issues or suggest improvements, please open an issue in the project repository.

> **Note**: Browsers may require user interaction before allowing camera access. Be sure to grant permissions when prompted.