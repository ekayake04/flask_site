# Flask Items Manager

A lightweight web application built with **Flask** and **Jinja2** for managing an items list with a SQLite backend. This project was developed as part of a Web Development course to demonstrate CRUD (Create, Read, Update, Delete) operations and template inheritance.

## 🚀 Features
- **Template Inheritance:** Uses a `base.html` layout with Jinja2 blocks.
- **SQLite Integration:** Persistent storage for item data.
- **Bootstrap Styling:** (Optional/Setup) Basic CSS integration for a clean UI.
- **Responsive Design:** Works across different screen sizes.

## 🛠️ Tech Stack
- **Backend:** Python 3.12 + Flask
- **Frontend:** HTML5, Jinja2, Bootstrap 5
- **Environment:** Ubuntu (WSL) / Linux
- **Database:** SQLite

## 📥 Installation & Setup

Follow these steps to get the project running locally on your machine.

### 1. Clone the repository
    git clone <YOUR_GITHUB_REPO_URL>
    cd flask_site

### 2. Create a Virtual Environment
    python3 -m venv flaskENV
    source flaskENV/bin/activate

### 3. Install Dependencies
    pip install -r requirements.txt

## 🏃 How to Run
Ensure your virtual environment is active, then run:

    flask --app flask_site run --debug

The application will be available at http://127.0.0.1:5000.

## 📂 Project Structure
- **flask_site.py**: The main entry point and routes for the application.
- **templates/**: Contains Jinja2 HTML templates (base.html, home.html).
- **requirements.txt**: List of Python packages required.
- **.gitignore**: Files and folders to be excluded from Version Control.
