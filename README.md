# LinkedIn Clone

A LinkedIn Clone web application built using Python (Django), HTML, CSS, and Bootstrap.  
This project replicates key LinkedIn features such as user authentication, profile management, post creation, and news feed — allowing users to connect and share updates in a professional network-like environment.

---

## Features

### User Management
- User Registration & Login (Django Authentication)
- Profile creation and editing
- Upload profile photo and cover image

### Posts & Feed
- Create, edit, and delete posts
- Like and comment on posts
- View all user posts in a news feed

### Connections
- Send and accept connection requests
- View connected users' profiles and posts

###  Messaging *(Optional / Future enhancement)*
- One-to-one private chat using Django Channels (future update)

### Admin Panel
- Admin dashboard for managing users and posts

---

## Tech Stack

| Category | Technology |
|-----------|-------------|
| Backend | Python, Django |
| Frontend | HTML5, CSS3, Bootstrap 5 |
| Database | SQLite (default) |
| Tools | VS Code, Git, GitHub |

---

## 📂 Project Structure

linkedin_clone/
│
├── accounts/ # User authentication & profiles
├── posts/ # Posts, likes, and comments
├── templates/ # HTML templates
├── static/ # CSS, JS, images
├── linkedin_clone/ # Project settings
├── db.sqlite3 # Database
└── manage.py # Django project manager


## ⚙️ Installation & Setup

Follow these steps to run the project locally:

### 1️⃣ Clone the repository
```bash
git clone https://github.com/YOUR_USERNAME/linkedin-clone.git
cd linkedin-clone

python -m venv venv
venv\Scripts\activate        # On Windows
source venv/bin/activate     # On Mac/Linux

pip install -r requirements.txt

python manage.py makemigrations
python manage.py migrate

python manage.py createsuperuser

python manage.py runserver



