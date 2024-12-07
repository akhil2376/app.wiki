## Overview
Visually impaired individuals often face difficulties in identifying objects and understanding their surroundings, which can hinder their independence and safety. We propose a computer vision solution powered by YOLOv8 and TensorFlow, designed to assist them in real-time object detection and identification. This system will help users recognize objects in their environment and receive audio or tactile alerts, enabling them to navigate with confidence and improving their daily living experiences.

## Table of Contents
- [Execution Instructions](#execution-instructions)
- [Code Description](#code-description)
- [Testing](#testing)
- [Comments](#comments)
- [Youtube Video](#youtube-video)

---

## Execution Instructions
Steps to Set Up and Run the Application

1. **Clone the Repository:** The android application is available in this repo

   ```bash
   git clone https://github.com/akhil2376/app.git

<div style="text-align: center;"><img width="800" alt="Screenshot 2024-12-02 at 4 13 35 AM" src="https://github.com/akhil2376/p2/blob/main/Screenshot%202024-12-06%20215609.png?raw=true"></div>

#### Screenshot 1.1 (Screenshot of files uploaded to github)
<img width="800" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="https://github.com/akhil2376/p2/blob/main/Screenshot%202024-12-06%20222339.png?raw=true">


2. **Code Files:**
#### Screenshot 1.2 (Directory view of "temp" directory which contains the unziped files and directory structures)
<img width="800" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="https://github.com/akhil2376/p2/blob/main/Screenshot%202024-12-06%20220107.png?raw=true">


3. **Android Studio Setup and Running:**
#### Screenshot 1.3 (Android Studio running where we have opened up project file in "temp" directory)
<img width="800" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="https://github.com/akhil2376/p2/blob/main/Screenshot%202024-12-06%20220450.png?raw=true">

#### Screenshot 1.4 (Running the application)

Simply hit the run button, allow android studio to build and deploy the application to your android device

<img width="800" src="https://github.com/akhil2376/p2/blob/main/Screenshot%202024-12-06%20221850.png?raw=true">

---

## Code Description

### **1. AndroidManifest.xml**
This file defines the application’s essential information, including its package name, components, and permissions.

**Structure:**

•	The application is named com.example.objdetection.

•	The main entry point of the app is the MainActivity class, which is specified as the LAUNCHER activity.

•	The app uses the default AppCompat theme with dark action bar styling.

**Functionality:**

The manifest ensures the app is configured to launch properly with the main activity and sets up the required application metadata.

<img width="500" alt="" src="https://github.com/akhil2376/p2/blob/main/Screenshot%202024-12-06%20221310.png?raw=true">

---

### 2. MainActivity.kt:
The main activity implements the app’s core functionality, handling real-time object detection, image processing, and user interaction.

**Structure:**

•	The onCreate method initializes the views (CameraView, Button, and TextView) and loads the YOLOv8 and TensorFlow models.

•	The startCamera method sets up the camera stream and continuously captures frames for processing.

•	The runObjectDetection method performs object detection using the YOLOv8 model

•	Identifies objects in each frame and Draws bounding boxes and labels on the detected objects.

•	The identifyObjects method processes the detections, mapping them to user-friendly labels and filtering based on confidence scores.

•	The updateUI method displays the processed output in real-time using overlays and accessibility-friendly alerts (e.g., audio or text).

•	Helper methods:
  
    •	drawBoundingBoxes: Highlights detected objects on the camera feed with bounding boxes and labels.
  
    • convertImageFormat: Prepares images for TensorFlow model input.
  
    •	playAudioFeedback: Provides real-time audio alerts for key detections, aiding visually impaired users.
  
    

**Functionality:**

•	The app uses YOLOv8 for fast, real-time object detection and TensorFlow for additional custom classification or object analysis..

•	Allows users to access the live camera feed and receive detection results instantly via on-screen annotations and auditory feedback..

•	Implements Kotlin Coroutines to ensure smooth performance without blocking the UI.

•	Models and resources are managed efficiently and closed in onDestroy to release memory and system resources.

<img width="500" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="https://github.com/akhil2376/p2/blob/main/Screenshot%202024-12-06%20220807.png?raw=true">

<img width="500" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="https://github.com/akhil2376/p2/blob/main/Screenshot%202024-12-06%20221623.png?raw=true">


---


### 3. activity_main.xml:
Defines the layout for MainActivity.

**Structure:**

•	CameraView: Displays the live camera feed for real-time object detection, optimized for screen size and orientation.

•	OverlayView: A custom view layered on top of the camera feed to display bounding boxes and labels for detected objects.

•	Button: Allows users to start or stop the object detection process.

•	TextView: Provides real-time feedback, such as detected object names and confidence scores.

**Functionality:**

•	Ensures a user-friendly interface for visually impaired individuals with clear visuals and tactile-friendly buttons.

•	Displays the live camera feed with overlaid detection results.

•	Updates the user with accessible feedback through the TextView, enhancing interaction and usability.

<img width="500" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="https://github.com/akhil2376/p2/blob/main/Screenshot%202024-12-06%20221406.png?raw=true">

---

### 4. ML Folder:
Contains the TensorFlow Lite model files:

**model.tflite:**

•	Performs real-time object detection, returning bounding box coordinates, labels, and confidence scores.

•	Used to detect and annotate various objects in the environment, aiding visually impaired users.

•	Classifies detected objects for additional context or analysis.
	
•	Outputs specific categories or additional metadata about objects in the scene.

**Functionality:**

•	The models provide the core AI-driven functionality for the app.

•	The YOLOv8 model detects and highlights objects in real-time.

•	The CustomClassifier enhances object information, allowing for more detailed feedback.

<img width="500" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="https://github.com/akhil2376/p2/blob/main/Screenshot%202024-12-06%20221510.png?raw=true">

---

### Overall Description:
The app integrates Android, YOLOv8, and TensorFlow Lite models to enable real-time object detection and classification for visually impaired users. Its structure is well-organized, separating concerns between UI (activity_main.xml), core logic (MainActivity.kt), and machine learning models (.tflite files). The app ensures a responsive user interface by leveraging asynchronous processing with Kotlin Coroutines and provides meaningful visual, audio, and textual feedback to assist users in navigating their environment confidently.

---

## Testing

1. **Starting application with Live Camera Feed:**

<div align="center">
  <img width="200" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="https://github.com/akhil2376/p2/blob/main/Screenshot%202024-12-07%20000014.png?raw=true">
</div>

2. **Output: Detected Objects Highlighted in the Camera Feed:**

<div align="center"><img width="200" alt="Screenshot 2024-12-02 at 11 14 52 AM" src="https://github.com/akhil2376/p2/blob/main/WhatsApp%20Image%202024-12-03%20at%2010.48.24_ace0612d.jpg?raw=true">
</div>

3. **Upload an image by clicking on the button:**

<div align="center"><img width="200" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="https://github.com/akhil2376/p2/blob/main/Screenshot%202024-12-07%20002514.png?raw=true">
</div>

4. **Choose an image:**

<div align="center"><img width="200" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="https://github.com/akhil2376/p2/blob/main/Screenshot_20241203_115756_Gallery.jpg?raw=true">
</div>

5. **Output:**

<div align="center"><img width="200" alt="Screenshot 2024-10-08 at 4 13 35 AM" src="https://github.com/akhil2376/p2/blob/main/Screenshot_20241203_115621_WhatsApp.jpg?raw=true"></div>

---

## Comments

The object detection model effectively identifies sidewalk-related features, such as cracks and imperfections, in the camera feed, delivering accurate and consistent results in real-time. Initially, the model generated multiple bounding boxes for the same feature, leading to overlaps. However, we implemented Non-Maximum Suppression (NMS) to refine the detection process and reduce redundant boxes, significantly improving the accuracy of feature localization. However, the regression model, designed to assess the severity of detected issues, does not provide accurate predictions within the app. We suspect the issue is related to the conversion to TensorFlow Lite (.tflite) format, potentially due to mismatched input shapes or issues with model parameters. Notably, both models perform well on Google Colab, with the regression model providing reliable severity scores in its original format. Due to time constraints, we prioritized building the app and addressing object detection, which remains a reliable and effective feature. While the regression model's functionality is limited in this version, the detection model provides accurate feedback, making the app a useful tool for real-time sidewalk and crack detection.

---

## Youtube Video
[![IMAGE ALT TEXT HERE](https://github.com/akhil2376/p2/blob/main/Screenshot%202024-12-06%20221850.png?raw=true)](https://youtu.be/rn4UtJ_p6Ro)

https://youtu.be/rn4UtJ_p6Ro