# 🤖 JARVIS — Face Verification & AI Assistant

A **face verification and AI assistant system** that combines computer vision, biometric authentication, speech interaction, and AI-powered chat into a single web-based platform.

The system verifies a user's identity through their face before providing access to an interactive assistant console.

🏆 **Top 9 Teams out of 50 Teams in Jordan**

> This project was developed as part of a competitive hackathon, where our team was selected among the **Top 9 teams out of 50 participating teams across Jordan**.

---

## 📌 Project Overview

JARVIS is designed as a secure and interactive AI assistant platform with **face verification as the authentication layer**.

Instead of relying only on traditional username/password authentication, the system allows users to provide their name and a photo, then verifies their identity by comparing the submitted face against a stored gallery.

After successful verification, the user gains access to an AI-powered console with additional interaction capabilities.

### 🔐 Core Concept

```text
User
  ↓
Name + Face Image
  ↓
Face Detection & Processing
  ↓
Face Embedding
  ↓
Cosine Similarity Matching
  ↓
Identity Verification
  ↓
┌───────────────┐
│   Verified    │
└───────┬───────┘
        ↓
   JARVIS Console
        ↓
 AI Chat + Speech Interaction
```

---

## 🏆 Hackathon Achievement

### 🥇 Top 9 Teams in Jordan

Our team successfully reached the **Top 9 teams out of 50 participating teams in Jordan** during the hackathon.

This achievement reflects our ability to develop and present an AI-powered solution under a competitive environment and within the constraints of a hackathon.

---

## ✨ Features

### 🔐 Face Verification

The system uses facial information to verify the user's identity.

The authentication flow includes:

* User name input
* Image capture/upload
* Face processing
* Face embedding generation
* Gallery comparison
* Cosine similarity matching
* Verification result

Only successfully verified users can proceed to the main JARVIS console.

---

### 🤖 AI Assistant

After successful authentication, users can interact with the JARVIS assistant.

The system integrates **Groq-powered AI chat** to provide an interactive conversational experience.

---

### 🎙️ Speech-to-Text

JARVIS also supports **speech interaction**, allowing users to communicate with the assistant using voice input.

```text
Voice Input
    ↓
Speech-to-Text
    ↓
User Query
    ↓
AI Assistant
    ↓
Response
```

---

### 📧 Email / SMTP Alerts

The project includes SMTP-based functionality for sending email notifications and alerts when required.

This can be used to notify users or administrators about relevant authentication or system events.

---

## 🧠 Face Verification Approach

The face verification component uses a similarity-based approach.

The general process is:

```text
Input Image
     ↓
Face Detection
     ↓
Face Representation
     ↓
Feature / Embedding Vector
     ↓
Compare with Stored Gallery
     ↓
Cosine Similarity
     ↓
Similarity Threshold
     ↓
Verified / Not Verified
```

### Why Cosine Similarity?

Cosine similarity measures the similarity between two vectors by comparing their orientation rather than their absolute magnitude.

This makes it useful for comparing facial feature representations.

Conceptually:

```text
                 A · B
Similarity =  -----------
              ||A|| ||B||
```

A higher similarity indicates that the two representations are more alike according to the chosen representation and threshold.

---

## 🖥️ System Architecture

```text
                    ┌──────────────────┐
                    │      User        │
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │ Face Verification│
                    └────────┬─────────┘
                             │
                             ▼
                    ┌──────────────────┐
                    │ Face Processing  │
                    │   & Matching     │
                    └────────┬─────────┘
                             │
                    ┌────────┴─────────┐
                    │                  │
                  FAIL               PASS
                    │                  │
                    ▼                  ▼
               Access Denied     JARVIS Console
                                       │
                            ┌──────────┴──────────┐
                            │                     │
                            ▼                     ▼
                       Groq AI Chat        Speech-to-Text
                            │                     │
                            └──────────┬──────────┘
                                       ▼
                                  AI Response
```

---

## 🛠️ Technologies Used

### Backend

* **Python**
* **Flask**
* **FastAPI** *(optional)*

### Computer Vision

* **OpenCV**
* Face verification / facial feature processing
* **Cosine Similarity**

### Artificial Intelligence

* **Groq API**
* AI-powered conversational interaction

### Speech

* **Speech-to-Text**

### Communication

* **SMTP**
* Email notifications and alerts

### Data

* **Excel Dataset**

### Development

* **Jupyter Notebook**
* Python-based application development

---

## 📂 Project Structure

The repository currently contains the following main components:

```text
jarvis-face-verification/
│
├── app.py
│   └── Main Flask application
│
├── model.ipynb
│   └── Face verification / model experimentation
│
├── dataset.xlsx
│   └── Project dataset
│
└── README.md
```

---

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/ghena03/jarvis-face-verification.git
```

### 2. Navigate to the Project

```bash
cd jarvis-face-verification
```

### 3. Install Dependencies

Install the required Python packages used by the project.

```bash
pip install flask opencv-python fastapi
```

Additional packages may be required depending on the enabled AI, speech, and email functionality.

### 4. Configure API Credentials

If using the Groq API or SMTP functionality, configure the required credentials using environment variables.

**Do not commit API keys, passwords, or other sensitive credentials to GitHub.**

### 5. Run the Application

```bash
python app.py
```

Then open the local application in your browser.

---

## 🔄 User Flow

### Step 1 — Authentication

The user provides their name and face image.

### Step 2 — Face Verification

The system processes the image and compares the facial representation with the stored gallery.

### Step 3 — Identity Decision

The similarity score is compared against the configured verification threshold.

### Step 4 — Access

If the verification succeeds, the user is granted access to the JARVIS console.

### Step 5 — AI Interaction

The authenticated user can interact with the AI assistant through text or speech.

---

## 🎯 Project Goals

The project was developed with several goals in mind:

* Explore practical applications of **Computer Vision**
* Implement **face-based authentication**
* Understand facial feature representation and similarity matching
* Integrate AI into a real application
* Combine authentication with an interactive AI assistant
* Build a functional prototype under hackathon constraints
* Explore the integration of multiple technologies into one system

---

## 💡 What I Learned

Working on JARVIS provided practical experience in:

* Computer Vision
* Face verification
* Image processing
* Feature representation
* Similarity metrics
* AI API integration
* Speech-to-Text
* Flask web applications
* FastAPI
* SMTP communication
* Connecting multiple components into one system
* Developing and presenting a project under hackathon conditions

Most importantly, the project taught me how different AI technologies can be combined to create a complete, user-facing application rather than building each component in isolation.

---

## 🚀 Future Improvements

Possible improvements include:

* Improving face verification accuracy
* Adding stronger anti-spoofing / liveness detection
* Supporting multiple registered users
* Improving authentication security
* Adding a database for user management
* Improving the speech interaction experience
* Adding more JARVIS capabilities
* Deploying the application to a production environment
* Improving the UI/UX
* Adding comprehensive authentication and audit logging

---

## 🏅 Achievement

**🏆 Top 9 Teams out of 50 Teams — Jordan Hackathon**

Our team reached the **Top 9 out of 50 participating teams across Jordan** with this project.

---

## 👩‍💻 Author

### Ghena Ali

**Computer Engineering Graduate**

GitHub: [@ghena03](https://github.com/ghena03)

---

## ⭐ Project Highlights

* 🔐 Face-based verification
* 👁️ Computer Vision
* 🤖 AI-powered assistant
* 🎙️ Speech-to-Text interaction
* 🧠 Groq AI integration
* 🌐 Flask web application
* ⚡ Optional FastAPI backend
* 📧 SMTP notifications
* 🏆 **Top 9 / 50 teams in Jordan**

---

## 📄 License

This project is available for educational and portfolio purposes.
