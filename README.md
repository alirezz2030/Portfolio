# 💼 Portfolio Website — Django

A personal portfolio website built with Django to showcase your projects, share blog posts, and receive messages — with full CRUD, search, and pagination.

<p align="center">
  <img src="https://img.shields.io/badge/Django-4.x-green?style=for-the-badge&logo=django" />
  <img src="https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python" />
  <img src="https://img.shields.io/badge/Bootstrap-5-purple?style=for-the-badge&logo=bootstrap" />
  <img src="https://img.shields.io/badge/HTML%2FCSS%2FJS-orange?style=for-the-badge" />
</p>

---

## 📖 Overview

**Portfolio Website** is a Django-based personal portfolio that showcases your projects, about-me information, contact form, and blog. Includes a full CRUD system for posts, a messaging feature, search functionality, and pagination — all styled with Bootstrap 5.

## ✨ Features

| Page | Description |
|------|-------------|
| **Home** | Welcome message, blog posts list, pagination, search |
| **About** | Developer info, resume, image |
| **Projects** | Showcase your work with descriptions, links, images |
| **Contact** | Contact form with social media links (Instagram, Telegram, Twitter/X) |
| **Post Details** | Individual post pages with content, images, videos |
| **Admin** | Django Admin Panel to manage posts and messages |

## 🛠️ Technologies Used

| Layer | Technology |
|-------|------------|
| Backend | Django (Python) |
| Frontend | HTML, CSS, JavaScript, Bootstrap 5 |
| Database | SQLite (or your choice) |
| Auth | Django built-in authentication |

## 🚀 Installation

```bash
# 1. Clone the repository
git clone https://github.com/alirezz2030/Portfolio.git
cd Portfolio

# 2. Create a virtual environment
python -m venv .venv
#   macOS/Linux: source .venv/bin/activate
#   Windows:     .venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run migrations
python manage.py migrate

# 5. Create a superuser (for admin access)
python manage.py createsuperuser

# 6. Run the development server
python manage.py runserver

# 7. Visit: http://127.0.0.1:8000/
#   Admin: http://127.0.0.1:8000/admin/
```

## 🔮 Future Improvements

- Richer media system for posts (videos, podcasts)
- Django REST Framework API
- Enhanced form validation and error handling
- UI/UX animations and additional Bootstrap components

## 🤝 Contributing

Feel free to fork and submit a pull request. I'm not a frontend developer — if you are, you're welcome to show your art!

```bash
git checkout -b feature/your-feature
git commit -m "Add: your feature"
git push origin feature/your-feature
```

## 📜 License

This project is open-source and available under the **MIT License**.

---

## 👤 Author

**Alireza (alirezz2030)**  
Python & Django Developer | Data Analysis  
GitHub: [github.com/alirezz2030](https://github.com/alirezz2030)  
LinkedIn: [www.linkedin.com/in/narimannamjo](https://www.www.linkedin.com/in/narimannamjo)

## 🔗 Share

[![Share on LinkedIn](https://img.shields.io/badge/Share%20on-LinkedIn-blue?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/shareArticle?mini=true&url=https://github.com/alirezz2030/Portfolio&title=Portfolio%20Website&summary=A%20Django-based%20personal%20portfolio%20website%20to%20showcase%20projects%2C%20blog%20posts%2C%20and%20contact%20form.&source=https://github.com/alirezz2030)

