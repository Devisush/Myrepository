# Простое прилржение на Flask

Создал файл requirements.txt:
```
Flask==3.0.0
```

Создал Dockerfile:
```dockerfile
# Базовый образ – официальный легковесный Python
FROM python:3.11-slim
# Устанавливаем рабочую директорию внутри контейнера
WORKDIR /app
# Копируем файл с зависимостями сначала (используем кэш слоёв)
COPY requirements.txt .
# Устанавливаем зависимости
RUN pip install --no-cache-dir -r requirements.txt
# Копируем остальные файлы проекта
COPY . .
# Указываем, какой порт будет слушать приложение внутри контейнера
EXPOSE 5000
# Команда для запуска приложения
CMD ["python", "app.py"]
```

создал .dockerignore:
```
__pycache__
*.pyc
.git
.env
```

Создал app.py:
```py
from flask import Flask

# Создаём экземпляр приложения
app = Flask(__name__)

# Определяем маршрут для главной страницы
@app.route('/')
def hello():
    return "Hello, Docker! Привет из Flask!"

# Эндпоинт для проверки работоспособности (healthcheck)
@app.route('/health')
def health():
    return {"status": "healthy"}, 200

# Запускаем приложение, если файл выполняется напрямую
if __name__ == '__main__':
    # Важно: слушаем на всех интерфейсах (0.0.0.0), чтобы контейнер был доступен снаружи
    app.run(host='0.0.0.0', port=5000, debug=True)
```

Построил образ:

![](./build.png)

Запустил сайт через порт 8082:

![](./site.png)