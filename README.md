# Coursera-Developing-AI-Applications-with-Python-and-Flask
Developing AI Applications with Python and Flask
# Emotion Detector Application

An AI-based web application developed in Python using the Flask framework and the IBM Watson NLP library. This application analyzes user-provided text to detect underlying emotions (anger, disgust, fear, joy, and sadness) and highlights the dominant emotion.

## Table of Contents
- [Project Overview](#project-overview)
- [Features](#features)
- [Project Structure](#project-structure)
- [Installation & Setup](#installation--setup)
- [Usage](#usage)
- [Running Unit Tests](#running-unit-tests)
- [Static Code Analysis](#static-code-analysis)

## Project Overview
This project demonstrates the complete lifecycle of developing and deploying an AI application:
1. Connecting to an external NLP API service (IBM Watson NLP).
2. Creating a modular Python package (`EmotionDetection`).
3. Developing a robust web interface using Flask.
4. Implementing strict error handling for bad or empty requests.
5. Verifying code quality with automated unit testing and static code analysis (`pylint`).

## Features
- **Real-time Emotion Analysis**: Detects score values for multiple emotions from input text strings.
- **Dominant Emotion Identification**: Automatically isolates and reports the emotion with the highest score.
- **Error Handling**: Gracefully handles empty inputs or client-side errors by returning structured `None` notifications.
- **RESTful API Endpoint**: Accessible web route `/emotionDetector` for easy integration.

## Project Structure
```text
EmotionDetector/
│
├── EmotionDetection/
│   ├── __init__.py
│   └── emotion_detection.py
│
├── templates/
│   └── index.html
│
├── static/
│   └── mywebscript.js
│
├── test_emotion_detection.py
├── server.py
├── README.md
└── requirements.txt
```

## Installation & Setup

1. **Clone the repository:**
   ```bash
   git clone https://github.com
   cd EmotionDetector
   ```

2. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

## Usage

1. **Start the Flask server:**
   ```bash
   python3 server.py
   ```
2. **Access the application:** Open your web browser and navigate to `http://localhost:5000`.

## Running Unit Tests
Execute the unit tests to validate the application's response accuracy:
```bash
python3 test_emotion_detection.py
```

## Static Code Analysis
Check for code quality and style standard compliance using `pylint`:
```bash
pylint server.py
```
