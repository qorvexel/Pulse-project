# Pulse

Pulse — API для учёта учебных задач. Студенты смогут создавать задачи, просматривать список и отмечать выполненные задания.

## Команда

- @qorvexel — разработка приложения, координация.
- @n1ftyz — документация, разработка и ревью.

## Стек технологий

Python 3.12, FastAPI, Uvicorn. Зависимости устанавливаем через pip.

## Статус

Практика №1. Добавлены базовое приложение и health-check. CRUD учебных задач запланирован на следующие этапы.

## Установка и запуск

```bash
git clone https://github.com/qorvexel/Pulse-project.git
cd Pulse-project
```

Для проверки PR до merge переключиться на его ветку.

```bash
git switch feature/initial-api
```

Windows PowerShell

```powershell
py -3.12 -m venv venv
.\venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python -m uvicorn main:app --reload
```

macOS / Linux

```bash
python3.12 -m venv venv
source venv/bin/activate
python -m pip install -r requirements.txt
python -m uvicorn main:app --reload
```

Проверить http://localhost:8000/health — ожидается 200 и {"status":"healthy"}. Документация доступна по http://localhost:8000/docs.

## Предметная область

- **Основная сущность:** учебная задача с названием, описанием и признаком выполнения.
- **Пользователи:** студенты, которые ведут список учебных задач и отмечают выполненные задания.
- **Планируемые эндпоинты:**
  - создание задачи — `POST /tasks`;
  - список задач — `GET /tasks`;
  - одна задача — `GET /tasks/{id}`;
  - изменение задачи — `PUT /tasks/{id}`;
  - удаление задачи — `DELETE /tasks/{id}`.
