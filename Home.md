## Welcome to the todolist wiki!

[ Главная ](#Home)
[ Архитектура и технологии](01-architecture.md)
[ API ](02-api.md)

**todolist ** — это веб-приложение для управления проектами и задачами с системой уведомлений о дедлайнах. Проект разработан для командной работы, позволяет создавать проекты, назначать ответственных за задачи и отслеживать сроки выполнения.

---

## 🚀 Быстрый старт

### Запуск проекта

```bash
# Бэкенд (FastAPI)
cd backend
python -m venv venv
venv\Scripts\activate  # Windows
# source venv/bin/activate  # Mac/Linux
pip install -r requirements.txt
uvicorn main:app --reload --port 8000

# Фронтенд (React + Vite)
cd frontend
npm install
npm run dev