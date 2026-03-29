# Face Recognition Attendance System

**Developer:** Mustad Afin Shimanto  
**Created using VIBE Coding**  
**IDE Used:** Anti-gravity

---

## About the Project
This project is an end-to-end employee attendance solution that utilizes facial recognition to track check-in and check-out times. The system captures live video from a connected camera, detects human faces, and compares them against known encodings of registered employees. Upon successful identification, it logs the employee's entry and exit times automatically. 

It provides a modern, touchless, and highly efficient alternative to traditional sign-in methods (like punch cards or manual registers) and completely eliminates the risk of buddy-punching or proxy attendance.

<img src="./screenshot.png" alt="Application Screenshot" width="800"/>

---

## Technology & Languages Used

This project involves a stack spanning web development, database management, and computer vision:

### Programming Languages
* **Python (3.x):** The core programming language used to build the entire backend, handle computer vision tasks, and process the logic.
* **HTML/CSS:** Used to design the frontend web interface, creating a responsive and intuitive UI for managers to see attendance logs.
* **JavaScript:** Handles client-side interactivity and asynchronous requests in the frontend.

### Frameworks & Libraries
* **Django:** The core Web Framework that provides the robust backend infrastructure, URL routing, server-side processing, and API management.
* **Django ORM (SQLite):** Used to define database schemas as Python models, enabling the storage of employee profiles, face encodings, and attendance logs. SQLite is the default database used for development.
* **`face_recognition`:** A powerful Python library built on top of dlib, used to identify and manipulate human faces with state-of-the-art accuracy.
* **`dlib`:** A modern C++ toolkit containing machine learning algorithms and tools for creating complex software in C++ to solve real-world problems.
* **OpenCV (`opencv-python`):** Used heavily for image processing, computer vision tasks, and handling the camera input stream.

### Key Functionality
1. **Employee Onboarding/Registration:** Securely trains the system on new employee faces. A set of photos is taken and encoded into mathematical representations.
2. **Real-Time Live Facial Detection:** The system processes video frames one by one through the camera to detect faces in motion.
3. **Automatic Log Entry:** Instead of manual input, faces matching a registered candidate automatically ping the backend and create an attendance row featuring Name, Status, and Event Time.
4. **Web-Based Analytics:** Administrators can log into the Django frontend to visualize "Present", "Absent", and "History" tabs to track workforce metrics efficiently.

---

## Quick Start Installation

Follow these steps to get the system running on your local machine.

### 1. Prerequisites
Ensure you have the following installed:
* **Python 3.x**
* **C/C++ Build Tools:** Needed to compile the `dlib` library (Visual Studio Build Tools and CMake for Windows, or `build-essential` for Linux).

### 2. Setup Guide

1. Clone or download this repository.
2. Open your terminal in the downloaded project folder.
3. Establish a Python virtual environment to isolate the dependencies:
   ```bash
   python -m venv venv
   ```
4. Activate the virtual environment:
   * **Windows:** `.\venv\Scripts\activate`
   * **macOS/Linux:** `source venv/bin/activate`
5. Install the required libraries using pip (ensure your pip is updated):
   ```bash
   pip install django opencv-python numpy Pillow
   pip install cmake dlib
   pip install face-recognition playsound==1.2.2
   ```
   *(Note: The exact versions inside `requirements.txt` may be outdated depending on your modern Python version, installing the latest modules manually ensures better compatibility).*
6. Apply any pending database migrations:
   ```bash
   python manage.py migrate
   ```

### 3. Running the Server

You can launch the web application server by either using the pre-configured batch script (Windows) or executing the command directly:

* **Using the Batch File:**
  Double-click `run_server.bat` in the project root folder.
* **Manually via Command Line:**
  ```bash
  python manage.py runserver 8080
  ```

Open your browser and navigate to `http://127.0.0.1:8080/` to test out the application!
