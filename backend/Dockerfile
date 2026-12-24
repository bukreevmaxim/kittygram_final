# Образ на основе Python 3.12
FROM python:3.12

# Рабочая директория внутри образа
WORKDIR /app

# Зависимости
COPY requirements.txt .
RUN pip install gunicorn==23.0.0
RUN pip install -r requirements.txt --no-cache-dir

# Код проекта
COPY . .

# Запуск WSGI-приложения через gunicorn
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "kittygram_backend.wsgi:application"]