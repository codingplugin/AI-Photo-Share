# AI Face Share (FaceRecog)

**AI Face Share** is a comprehensive web application for face recognition, secure photo sharing, and real-time social interaction. Built with Flask and advanced face recognition libraries, it allows users to train their own face models, automatically detect and tag friends in uploaded photos, and share them instantly.

## 🌟 Features

*   **🧑‍💻 Custom Face Training**: Train your own personalized face recognition model by simply uploading a few photos of yourself.
*   **🔍 Smart Prediction**: Upload group photos and the system will automatically identify registered users.
*   **📸 Secure Photo Sharing**:
    *   Automatically tag friends in photos.
    *   Send photos directly to their inbox.
    *   Download received photos individually or as a bulk ZIP file.
*   **👥 Social Network**:
    *   Send and accept friend requests.
    *   Manage your trusted circle.
    *   Real-time Chat system with friends 💬.
*   **🛡️ Admin Panel**: comprehensive admin dashboard to manage users, approve/reject credit requests, and handle password resets.
*   **💳 Credit System**: Limit daily predictions for standard users (Admin gets unlimited access).

## 🛠️ Technology Stack

*   **Backend**: Flask (Python)
*   **Database**: SQLite
*   **Real-time Communication**: Flask-SocketIO
*   **AI/ML**: `face_recognition`, `deepface`, `opencv-python`
*   **Frontend**: HTML5, CSS3, JavaScript

## 🚀 Setup & Installation

### Prerequisites
*   Python 3.8+ installed on your system.
*   Git (optional, for cloning).

### Installation Steps

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/codingplugin/AI-Photo-Send.git
    cd AI-Photo-Send
    ```

2.  **Install Dependencies:**
    It is recommended to use a virtual environment.
    ```bash
    pip install -r requirements.txt
    ```
    *Note: This project relies on `dlib` and `face_recognition`. If you encounter errors installing these on Windows, you may need to install CMake and Visual Studio Build Tools with C++ support first.*

3.  **Run the Application:**
    Navigate to the project root and run the application script.
    ```bash
    python app2/app.py
    ```

4.  **Access the App:**
    Open your browser and go to:
    ```
    http://localhost:5001
    ```

## 📂 Project Structure

*   `app2/app.py`: Main application entry point and logic.
*   `app2/templates/`: HTML templates for the UI.
*   `app2/static/`: Static assets (CSS, JS, images).
*   `app2/face_models/`: Stores trained user face models (Local only, not synced to Git).
*   `app2/users.db`: SQLite database for user data (Local only, not synced to Git).

## 📝 Usage

1.  **Sign Up/Login**: Create a new account.
2.  **Train Model**: Go to the "Train" tab and upload 3-5 clear photos of your face.
3.  **Add Friends**: Search for friends using their Unique ID (found in their profile).
4.  **Upload & Predict**: Go to "Predict", upload a photo. The app will detect faces.
5.  **Share**: If a known friend is detected, you can share the photo with them instantly.

## 👨‍💻 Developer

Developed by **Subhradip Nandi**
*   GitHub: [@codingplugin](https://github.com/codingplugin)
