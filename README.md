
# 🐍 Django Snake Game

A simple Snake Game built using Django, Python, HTML, CSS and JavaScript and deployed on AWS EC2 Ubuntu Server.

## 🚀 Technologies Used

- Python
- Django
- HTML
- CSS
- JavaScript
- AWS EC2
- Ubuntu Linux
- Git & GitHub

## 📁 Project Structure

```text
snake-game/
│
├── config/
│   ├── settings.py
│   └── urls.py
│
├── game/
│   ├── views.py
│   ├── urls.py
│   └── templates/
│       └── game/
│           └── index.html
│
├── manage.py
├── db.sqlite3
├── README.md
└── .gitignore
```

## ⚙️ Installation and Setup

### 1. Clone Repository

```bash
git clone https://github.com/om-cloudy/Game.git
cd Game
```

### 2. Create Virtual Environment

```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Install Django

```bash
pip install django
```

### 4. Run Database Migrations

```bash
python manage.py migrate
```

### 5. Start Django Server

```bash
python manage.py runserver 0.0.0.0:8000
```

### 6. Open in Browser

```text
http://YOUR-EC2-PUBLIC-IP:8000
```

## 🎮 Game Features

- Snake movement using arrow keys
- Food collection
- Score system
- High score
- Collision detection
- Game restart option

## ☁️ AWS Deployment

The application was deployed on an AWS EC2 Ubuntu instance.

Deployment steps:

1. Launch AWS EC2 Ubuntu instance.
2. Connect using SSH.
3. Install Python and Django.
4. Configure the Django project.
5. Configure Security Group port 8000.
6. Start the Django server.
7. Access the game using the EC2 public IP.

## 🔧 Git Commands

```bash
git init
git add .
git status
git commit -m "Initial commit - Django Snake Game"
git branch -M main
git remote add origin https://github.com/om-cloudy/Game.git
git push -u origin main
```

## 👨‍💻 Author

Om Thorat

GitHub: https://github.com/om-cloudy

