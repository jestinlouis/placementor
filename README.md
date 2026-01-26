# 🎓 PlaceMentor – College Placement Cell Web Application

PlaceMentor is a web-based **College Placement Cell Management System** built using **Django**.  
It helps colleges manage placements by connecting **students**, **HRs**, and **administrators** on a single platform.

---

## 🚀 Features
- Student registration, login, and job applications  
- HR job posting and applicant management  
- Admin control over users and placements  
- Placement notifications and application tracking  

---

## 🧰 Tech Stack
- **Backend:** Python, Django  
- **Frontend:** HTML, CSS, JavaScript, Bootstrap  
- **Database:** SQLite  
- **Version Control:** Git & GitHub  

---

## 🏗️ Project Structure
placementor/
├── home/
├── placementor/
├── static/
├── templates/
├── manage.py
└── README.md



---

## ⚙️ Setup & Run
```bash
git clone https://github.com/jestinlouis/placementor.git
cd placementor
python -m venv venv
venv\Scripts\activate
pip install django
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
Open: http://127.0.0.1:8000/

🔐 Security
.gitignore used to exclude sensitive files

Environment variables recommended for production

📈 Future Scope
Resume parsing

Email notifications

Interview scheduling

Analytics dashboard

👤 Author
Jestin Louis
MCA Student | Python & Django Developer
GitHub: https://github.com/jestinlouis

📜 License
Educational use only.





