# Sign Language Recognition System (Final Year Project)

A real-time deep learning-based Sign Language Recognition system built using an **LSTM (Long Short-Term Memory)** neural network. The model is trained to detect and classify **5 distinct sign language gestures** with **95% accuracy**.

## Key Highlights
* **Model Architecture:** Sequential LSTM Neural Network (`Sign Detection.ipynb`)
* **Dataset:** Custom-recorded gesture dataset with 200 training sequences per sign
* **Performance:** Achieved 95% recognition accuracy across all 5 sign classes
* **Real-Time Detection:** Live webcam feed processing with visual prediction overlay

## Tech Stack
* **Language:** Python
* **Deep Learning & Computer Vision:** TensorFlow / Keras, OpenCV, MediaPipe
* **Data Processing:** NumPy, Scikit-learn

## How It Works
1. **Landmark Extraction:** Captures hand and pose keypoints from video frames in real time.
2. **Sequence Modeling:** Feeds frame sequences into a trained LSTM network to recognize dynamic gestures.
3. **Live Classification:** Displays predicted sign labels on screen with confidence thresholds.

## Team & Contributors
* **Aditya** ([@adityaexe2398](https://github.com/adityaexe2398)) – LSTM Model Architecture, Core Notebook Implementation
* **Pranali** ([@pranali-23](https://github.com)) – Dataset Collection & Preprocessing, Model Training & Testing, Real-Time UI & Webcam Integration 
