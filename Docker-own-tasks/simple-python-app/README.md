# Простое приложение на Python

Создал Dockerfile с содержимым:
```dockerfile
# Используем официальный образ Python 3 (slim-версия для меньшего размера)
FROM python:3-slim
# Устанавливаем рабочую директорию внутри контейнера
WORKDIR /app
# Копируем файл приложения в контейнер
COPY app.py .
# Запускаем приложение
CMD ["python", "app.py"]
```

Создал файл Python с содержимым:
```py
print("Hello from Python in Docker! 🐍")
```

Построил образ:

![](./build.png)

Запустил образ:

![](./run.png)