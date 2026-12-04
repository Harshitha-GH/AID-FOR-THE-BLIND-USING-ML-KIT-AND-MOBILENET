# Aid for the Blind Using ML Kit and MobileNet

An AI-powered Android application designed to assist visually impaired individuals by identifying objects in their surroundings and converting visual information into audio feedback.

## 📌 Overview

Visual impairment can make everyday activities such as identifying objects, reading printed information, and understanding one's surroundings challenging.

**Aid for the Blind** aims to address these challenges through an accessible mobile application that uses machine learning and speech technologies to help visually impaired individuals interact with their environment more independently.

The application uses the device's camera to capture real-time images, applies object detection and text recognition techniques, and converts the identified information into speech, providing users with immediate auditory feedback.

## 🎯 Objectives

- Enable real-time object detection using the device's camera.
- Identify and recognize objects in the user's surroundings.
- Convert detected information into speech using Text-to-Speech (TTS).
- Provide an accessible and user-friendly interface.
- Support hands-free interaction through voice commands.
- Improve independence, accessibility, and awareness of the surrounding environment.

## ✨ Key Features

### 1. Real-Time Object Detection
- Uses the device camera to capture images of the surroundings.
- Integrates Google ML Kit for machine learning-based object detection.
- Incorporates MobileNet to improve object detection performance.
- Identifies everyday objects and provides information about them.

### 2. Text Recognition
- Extracts textual information from the camera's field of view.
- Makes printed information more accessible through speech output.

### 3. Text-to-Speech Conversion
- Converts detected object labels and recognized information into speech.
- Uses Flutter TTS to provide auditory feedback.
- Helps users understand their surroundings without relying entirely on visual information.

### 4. Accessibility-Focused Interface
- Designed with visually impaired users in mind.
- Incorporates voice assistance and accessibility considerations.
- Includes camera and microphone permission handling.

### 5. Voice-Based Interaction
- Supports voice command functionality for hands-free interaction.
- Aims to make application navigation easier and more intuitive.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Flutter | Mobile application development |
| Dart | Application programming language |
| Google ML Kit | Object detection and text recognition |
| MobileNet | Deep learning-based object recognition |
| Flutter TTS | Text-to-Speech conversion |
| Android Studio | Development and debugging environment |
| Android SDK | Android application development |
| Camera API | Capturing real-time images |

## ⚙️ System Workflow

The application follows this general processing workflow:

1. **Camera Input:** The device camera captures images of the user's surroundings.
2. **Image Processing:** Captured frames are processed by the machine learning components.
3. **Object Detection:** Google ML Kit and MobileNet are used for object detection.
4. **Text Recognition:** Relevant textual information is extracted from the camera input.
5. **Text Processing:** The detected labels and recognized information are prepared for speech conversion.
6. **Audio Output:** Flutter TTS converts the information into speech.
7. **User Feedback:** The user receives auditory descriptions of the surrounding environment.

## 🧪 Implementation and Testing

The application was tested using different everyday objects to evaluate object detection and speech output.

Some of the objects used during testing included:

- Remote control
- Water bottle
- Flower vase
- Wallet
- Laptop
- Coffee mug
- Switchboard
- Computer mouse
- Watch
- Analogue clock
- Banana

Testing focused on image recognition, object detection, text-to-speech conversion, interface usability, and voice command responsiveness.

During testing, limitations in Google ML Kit's object detection accuracy were observed. MobileNet was subsequently integrated to improve detection accuracy and efficiency.

## 🚀 Getting Started

### Prerequisites

Ensure that the following tools are installed:

- Flutter SDK
- Dart SDK
- Android Studio
- Android SDK
- Flutter and Dart plugins for Android Studio
- An Android device or emulator

A physical Android device with a working camera and speaker is recommended for testing real-time functionality.

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/Harshitha-GH/AID-FOR-THE-BLIND-USING-ML-KIT-AND-MOBILENET.git
```

**2. Navigate to the project directory**

```bash
cd AID-FOR-THE-BLIND-USING-ML-KIT-AND-MOBILENET
```

**3. Install dependencies**

```bash
flutter pub get
```

**4. Connect an Android device or start an emulator.**

**5. Run the application**

```bash
flutter run
```

Note: The exact setup may depend on the Android SDK configuration, Flutter version, and dependencies used in the project. Refer to the project configuration files for additional requirements.

## 🔮 Future Enhancements

The project can be extended through the following enhancements:

- **AI Voice Processing:** Improve voice recognition and natural language understanding for more intuitive interaction.
- **Advanced Navigation Assistance:** Integrate GPS and indoor positioning technologies to provide turn-by-turn navigation.
- **Multi-Modal Feedback:** Incorporate haptic feedback, such as vibration and tactile cues, alongside auditory notifications.
- **Improved Recognition:** Further enhance object detection and recognition capabilities.
- **Enhanced Accessibility:** Expand accessibility features to support a wider range of user requirements.

## 💡 Project Impact

This project demonstrates how machine learning and mobile application development can be combined to address real-world accessibility challenges.

By providing real-time object detection, text recognition, and auditory feedback, the application aims to help visually impaired individuals access visual information more independently and improve their everyday experiences.

## 👩‍💻 Author

**Harshitha**

B.Tech – Computer Science and Engineering  
Specialization: Artificial Intelligence and Machine Learning  

## 📚 Project Information

- **Project Type:** Final Year Major Project
- **Academic Year:** 2023–2024
- **Domain:** Artificial Intelligence, Machine Learning, Computer Vision, Assistive Technology

---

*Developed with the aim of making technology more accessible and inclusive.*
