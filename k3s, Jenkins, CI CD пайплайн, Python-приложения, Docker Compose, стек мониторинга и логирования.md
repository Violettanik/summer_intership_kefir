**Задание:**
*Цель*: Построить полноценный CI/CD пайплайн для Python-приложения с аутентификацией и базой данЗаданиеных, развёрнутого с помощью Docker Compose, а также интегрировать стек мониторинга и логирования. Jenkins будет развёрнут в k3s/Minikube для динамического масштабирования агентов.

*Описание:*
Jenkins в k3s/Minikube:
Разверните k3s или Minikube на вашей машине.
Установите Jenkins внутри k3s/Minikube.
Настройте Jenkins Kubernetes Plugin, чтобы агенты Jenkins динамически поднимались как поды (Docker-контейнеры) внутри кластера k3s/Minikube при необходимости выполнения задач.

Python Веб-Сервис:
Создайте простой Python-веб-сервис (на базе Flask, FastAPI или Django) со следующей функциональностью:
Аутентификация/авторизация пользователей (например, через регистрацию и вход).
Взаимодействие с базой данных (PostgreSQL, MySQL, или на ваше усмотрение ) для хранения данных пользователей.
Возможность загружать и отображать картинки (хранение картинок должно быть на диске).
Код приложения и Dockerfile для его контейнеризации должны быть в Git-репозитории.

CI/CD Пайплайн (Jenkins, Ansible/Bash, Docker Compose):
В Jenkins создайте Jenkins Pipeline (Jenkinsfile), который будет автоматизировать:
Клонирование Git-репозитория с кодом вашего Python-сервиса.
Сборку Docker-образа вашего Python-сервиса.
Публикацию собранного Docker-образа в локальный Docker Registry (например, Docker Hub или Minikube's built-in registry).
Развёртывание приложения с использованием Docker Compose. Для этого Jenkins-агент (или отдельный узел, доступный по SSH) должен выполнять Ansible Playbook или Bash-скрипт, который:
Получает последнюю версию Docker-образа.
Создает или обновляет docker-compose.yml файл, который включает ваше Python-приложение, базу данных и любой другой необходимый сервис (например, nginx как reverse proxy).
Запускает docker-compose up -d.

Стек Мониторинга и Логирования (Grafana, Loki, Prometheus):
Сам стек мониторинга должен быть также развёрнут через Docker Compose на той же машине, что и приложение.
Настройте Prometheus для сбора метрик с вашего Python-приложения (используйте prometheus_client в Python-коде), а также с хоста (например, node_exporter).
Настройте Loki для сбора логов вашего Python-приложения.
Разверните Grafana и создайте дашборд, который отображает:
Метрики приложения (количество запросов, время ответа, ошибки аутентификации, количество загруженных картинок).
Метрики Docker-контейнеров (CPU, память, I/O) для вашего приложения и БД (используйте cadvisor).
Логи вашего приложения, доступные через Loki.

Ограничения:
Размер Docker-образов:
Базовый Docker-образ вашего Python-приложения (до зависимостей) не должен превышать 150 МБ.
Финальный Docker-образ Python-приложения со всеми зависимостями не должен превышать 400 МБ.

Алерты:
Настройте Prometheus Alertmanager с как минимум тремя критическими алертами:
Высокий процент HTTP 5xx ошибок в Python-приложении (более 5% за 5 минут).
Контейнер Python-приложения или БД упал/перезапускается более 3 раз за 10 минут.
Использование CPU контейнера приложения или БД превышает 80% более 5 минут.
Дополнительный алерт: Если в логах Loki (через LogQL в Prometheus Alertmanager) обнаруживается 5 и более неудачных попыток авторизации за 1 минуту.
Производительность: Время ответа веб-сервиса не должно превышать 1 секунду при 10 одновременных запросах.
Безопасность: Все пароли и чувствительные данные должны быть переданы в контейнеры через переменные окружения, а не захардкожены в Dockerfile или репозитории."


**Выполнение:**
1. Запускаем k3s в контейнере
```shell
docker run -d   --name k3s-server   --privileged   --cpus=2   --memory=4g   -p 6443:6443   -p 50000:50000   -p 8080:8080   -v /var/lib/rancher/k3s:/var/lib/rancher/k3s   -v /root/.kube/k3s/k3s.yaml:/etc/rancher/k3s/k3s.yaml   rancher/k3s:v1.29.2-k3s1   server --kube-apiserver-arg "service-node-port-range=8000-50100"
```
Указываем переменную для работы с helm (и k9s)
```Shell
export KUBECONFIG=~/.kube/k3s/k3s.yaml
```

2. Поднимаем jenkins в k3s
```shell
helm repo add jenkins https://charts.jenkins.io #добавление репозитория Jenkins в Helm
helm repo update #обновляем репозиторий
helm install jenkins jenkins/jenkins -n jenkins --create-namespace # устанавливаем Jenkins и создаём namespace jenkins
docker exec -it k3s-server kubectl patch svc jenkins -n jenkins -p '{"spec":{"type":"NodePort"}}' 
service/jenkins patched # указываем тип сервиса NodePort, аналогично нужно проделать для jenkins-agent
docker exec -it k3s-server kubectl patch svc jenkins -n jenkins -p '{"spec":{"ports":[{"port":8080,"nodePort":8080}]}}' # назначаем порт 8080, аналогично нужно проделать для jenkins-agent (50000)
```
Если Jenkins не поднимается по причине ошибок healthcheck, то редактируем statefulset
```shell
docker exec -it k3s-server kubectl edit statefulset jenkins -n jenkins
```
Указываем
```shell
livenessProbe:
  failureThreshold: 10
  httpGet:
    path: /login
    port: http
    scheme: HTTP
  initialDelaySeconds: 120
  periodSeconds: 20
  successThreshold: 1
  timeoutSeconds: 10

readinessProbe:
  failureThreshold: 5
  httpGet:
    path: /login
    port: http
    scheme: HTTP
  initialDelaySeconds: 60
  periodSeconds: 15
  successThreshold: 1
  timeoutSeconds: 10
```

Узнаём пароль для входа в УЗ admin
```shell
docker exec -it k3s-server kubectl exec -n jenkins -it svc/jenkins -- cat /run/secrets/additional/chart-admin-password
```
Переходим по ссылке `http://<ip>:8080` и вводим пароль.

3. Настраиваем динамического агента в Jenkins.
Установите плагин Kubernetes через `Manage Jenkins → Plugins → Available plugins`.
После установки перейдите в `Manage Jenkins → Clouds → Add a new cloud → Kubernetes`.
В `Cloud kubernetes Configuration` указываем (в веб-интерфейсе)
```
Name: kubernetes
Kubernetes URL: https://<ip>:6443
Credentials: 
    Domain: Global credentials (unrestricted)
    Kind: Secret file
        Scope: Global (Jenkins, nodes, items, all child items, etc)
        File: ~/.kube/config # берём с сервера файл и загружаем
Jenkins URL: https://<ip>:8080
Jenkins tunnel: https://<ip>:50000
```

4. Создаём веб-сервис
Структура:
```shell
app
	routers
		__init__.py
		auth.py
		images.py
	templates
		login.html
		profile.html
		register.html
	__init__.py
	database.py
	main.py
	models.py
	requirements.txt
```

main.py:
```shell
from fastapi import FastAPI, Request
from fastapi.staticfiles import StaticFiles
from fastapi.templating import Jinja2Templates
from .database import engine
from .models import Base
from prometheus_client import make_asgi_app, Counter, Histogram, Gauge
import time
import logging

Base.metadata.create_all(bind=engine)

app = FastAPI()
templates = Jinja2Templates(directory="templates")

metrics_app = make_asgi_app()
app.mount("/metrics", metrics_app)

REQUEST_COUNT = Counter(
    'http_requests_total',
    'Total HTTP Requests',
    ['method', 'endpoint', 'status']
)

REQUEST_LATENCY = Histogram(
    'http_request_duration_seconds',
    'HTTP Request Latency',
    ['method', 'endpoint']
)

UPLOADED_IMAGES = Counter(
    'uploaded_images_total',
    'Total Uploaded Images'
)

AUTH_ERRORS = Counter(
    'auth_errors_total',
    'Total Authentication Errors'
)

@app.middleware("http")
async def monitor_requests(request: Request, call_next):
    start_time = time.time()
    method = request.method
    endpoint = request.url.path
    
    try:
        response = await call_next(request)
    except Exception as e:
        if "auth" in endpoint or "login" in endpoint or "register" in endpoint:
            AUTH_ERRORS.inc()
        REQUEST_COUNT.labels(method, endpoint, 500).inc()
        raise e
    
    latency = time.time() - start_time
    REQUEST_LATENCY.labels(method, endpoint).observe(latency)
    REQUEST_COUNT.labels(method, endpoint, response.status_code).inc()
    
    return response

from .routers import auth,images
app.include_router(auth.router)
app.include_router(images.router)

@app.get("/")
async def home():
    return {"message": "Welcome to Simple Auth with PostgreSQL"}
```

database.py:
```shell
from sqlalchemy import create_engine
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import sessionmaker

import os
from dotenv import load_dotenv
load_dotenv()

SQLALCHEMY_DATABASE_URL = os.getenv("DATABASE_URL")

engine = create_engine(SQLALCHEMY_DATABASE_URL)
SessionLocal = sessionmaker(autocommit=False, autoflush=False, bind=engine)

Base = declarative_base()

def get_db():
    db = SessionLocal()
    try:
        yield db
    finally:
        db.close()
```

models.py:
```shell
from sqlalchemy import Column, Integer, String
from .database import Base

class User(Base):
    __tablename__ = "users"

    id = Column(Integer, primary_key=True, index=True)
    username = Column(String, unique=True, index=True)
    email = Column(String, unique=True, index=True)
    password = Column(String)

class Image(Base):
    __tablename__ = "images"
    
    id = Column(Integer, primary_key=True, index=True)
    filename = Column(String)
    filepath = Column(String)
    owner_username = Column(String)
```

routers/auth.py:
```shell
from fastapi import APIRouter, Request, Form, Depends, HTTPException
from fastapi.responses import HTMLResponse, RedirectResponse
from fastapi.templating import Jinja2Templates
from pathlib import Path
from sqlalchemy.orm import Session
from ..main import AUTH_ERRORS
from ..models import User, Image
from ..database import get_db

router = APIRouter()
templates = Jinja2Templates(directory=str(Path(__file__).parent.parent / "templates"))

@router.get("/register", response_class=HTMLResponse)
async def register_page(request: Request):
    return templates.TemplateResponse("register.html", {"request": request})

@router.post("/register")
async def register_user(
    request: Request,
    username: str = Form(...),
    email: str = Form(...),
    password: str = Form(...),
    db: Session = Depends(get_db)
):
    if db.query(User).filter(User.username == username).first():
        AUTH_ERRORS.inc()
        return templates.TemplateResponse("register.html", {
            "request": request,
            "error": "Username already exists"
        })
    
    if db.query(User).filter(User.email == email).first():
        AUTH_ERRORS.inc()
        return templates.TemplateResponse("register.html", {
            "request": request,
            "error": "Email already exists"
        })
    
    user = User(username=username, email=email, password=password)
    db.add(user)
    db.commit()
    
    return RedirectResponse(url="/login", status_code=303)

@router.get("/login", response_class=HTMLResponse)
async def login_page(request: Request):
    return templates.TemplateResponse("login.html", {"request": request})

@router.post("/login")
async def login(
    request: Request,
    username: str = Form(...),
    password: str = Form(...),
    db: Session = Depends(get_db)
):
    user = db.query(User).filter(User.username == username).first()
    
    if not user or user.password != password:
        AUTH_ERRORS.inc()
        return templates.TemplateResponse("login.html", {
            "request": request,
            "error": "Invalid credentials"
        })
 
    response = RedirectResponse(url="/profile", status_code=303)
    response.set_cookie(key="username", value=username)
    return response

@router.get("/profile", response_class=HTMLResponse)
async def profile_page(request: Request, username: str = "", db: Session = Depends(get_db)):
    username = request.cookies.get("username")
    if not username:
        return RedirectResponse(url="/login")
    
    user = db.query(User).filter(User.username == username).first()
    if not user:
        return RedirectResponse(url="/login")
    images = db.query(Image).filter(Image.owner_username == username).all()

    return templates.TemplateResponse("profile.html", {
        "request": request,
        "username": username,
        "images": images
    })

@router.post("/logout")
async def logout():
    response = RedirectResponse(url="/login", status_code=303)
    response.delete_cookie("username")
    return response
```

routers/images.py:
```shell
from fastapi import APIRouter, UploadFile, File, Depends, HTTPException, Request
from fastapi.responses import FileResponse, RedirectResponse, JSONResponse
import os
from dotenv import load_dotenv
load_dotenv()
from pathlib import Path
from sqlalchemy.orm import Session
from ..models import Image, User
from ..database import get_db
import shutil
from ..main import UPLOADED_IMAGES

router = APIRouter()

IMAGES_DIR = os.getenv("IMAGES_DIR")
os.makedirs(IMAGES_DIR, exist_ok=True)

@router.post("/upload")
async def upload_image(
    request: Request,
    file: UploadFile = File(...),
    db: Session = Depends(get_db)
):
    username = request.cookies.get("username")
    try:
        UPLOADED_IMAGES.inc()
        file_path = os.path.join(IMAGES_DIR, file.filename)
        with open(file_path, "wb") as buffer:
            shutil.copyfileobj(file.file, buffer)
    
        db_image = Image(
            filename=file.filename,
            filepath=file_path,
            owner_username=username
        )
        db.add(db_image)
        db.commit()
        db.refresh(db_image)

        return JSONResponse(
            content={"filename": file.filename},
            status_code=200
        )
    except Exception as e:
        return JSONResponse(
            content={"error": str(e)},
            status_code=500
        )

@router.get("/images/{image_id}")
async def get_image(request: Request, image_id: int, db: Session = Depends(get_db)):
    username = request.cookies.get("username")
    if not username:
        return RedirectResponse(url="/login")

    db_image = db.query(Image).filter(Image.id == image_id).first()
    if not db_image:
        raise HTTPException(status_code=404, detail="Image not found")
    
    return FileResponse(db_image.filepath)

@router.get("/user/images")
async def get_user_images(
    request: Request,
    db: Session = Depends(get_db)
):
    username = request.cookies.get("username")
    if not username:
        return RedirectResponse(url="/login")

    images = db.query(Image).filter(Image.owner_username == username).all()
    return images
```

templates/login.html:
```shell
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Login</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            max-width: 400px;
            margin: 0 auto;
            padding: 20px;
        }
        .form-group {
            margin-bottom: 15px;
        }
        label {
            display: block;
            margin-bottom: 5px;
        }
        input {
            width: 100%;
            padding: 8px;
            box-sizing: border-box;
        }
        button {
            background: #4CAF50;
            color: white;
            padding: 10px 15px;
            border: none;
            cursor: pointer;
        }
        .error {
            color: red;
            margin-top: 10px;
        }
    </style>
</head>
<body>
    <h2>Login Form</h2>
    
    {% if error %}
    <div class="error">{{ error }}</div>
    {% endif %}
    
    <form method="post" action="/login">
        <div class="form-group">
            <label for="username">Username:</label>
            <input type="text" id="username" name="username" required>
        </div>
        
        <div class="form-group">
            <label for="password">Password:</label>
            <input type="password" id="password" name="password" required>
        </div>
        
        <button type="submit">Login</button>
    </form>
    
    <p>Don't have an account? <a href="/register">Register here</a></p>
</body>
</html>
```

templates/profile.html:
```shell
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>User Profile</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            max-width: 600px;
            margin: 0 auto;
            padding: 20px;
        }
        .profile-header {
            text-align: center;
            margin-bottom: 30px;
        }
        .profile-info {
            background: #f5f5f5;
            padding: 20px;
            border-radius: 5px;
        }
        .info-label {
            font-weight: bold;
            display: inline-block;
            width: 100px;
        }
        .logout-btn {
            background: #f44336;
            color: white;
            padding: 10px 15px;
            border: none;
            border-radius: 4px;
            cursor: pointer;
            margin-top: 20px;
        }
        .images-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 15px;
            margin-top: 20px;
        }
        .image-item img {
            max-width: 100%;
            height: auto;
            border: 1px solid #ddd;
            border-radius: 4px;
        }
        #uploadStatus {
            margin: 10px 0;
            padding: 10px;
            border-radius: 4px;
            display: none;
        }
        .success {
            background-color: #d4edda;
            color: #155724;
            display: block;
        }
        .error {
            background-color: #f8d7da;
            color: #721c24;
            display: block;
        }
        #previewContainer {
            margin: 10px 0;
        }
        #previewImage {
            max-width: 200px;
            max-height: 200px;
        }
    </style>
</head>
<body>
    <div class="profile-header">
        <h1>User Profile</h1>
        <p>Welcome back, {{ username }}!</p>
    </div>
    
    <div class="profile-info">
        <div class="info-item">
            <span class="info-label">Username:</span>
            <span>{{ username }}</span>
        </div>
    </div>
    
    <form action="/logout" method="post">
        <button type="submit" class="logout-btn">Logout</button>
    </form>

    <div class="image-upload">
        <h3>Upload Image</h3>
        <form id="uploadForm" enctype="multipart/form-data">
            <input type="file" id="fileInput" name="file" accept="image/*" required>
            <div id="previewContainer" style="display:none;">
                <p>Preview:</p>
                <img id="previewImage">
            </div>
            <button type="submit">Upload</button>
        </form>
        <div id="uploadStatus"></div>
    </div>

    <div class="user-images">
        <h3>Your Images</h3>
        <div class="images-grid">
            {% for image in images %}
            <div class="image-item">
                <img src="/images/{{ image.id }}" alt="{{ image.filename }}">
                <p>{{ image.filename }}</p>
            </div>
            {% endfor %}
        </div>
    </div>

    <script>
        // Превью изображения перед загрузкой
        document.getElementById('fileInput').addEventListener('change', function(e) {
            const file = e.target.files[0];
            if (file) {
                const reader = new FileReader();
                reader.onload = function(event) {
                    const preview = document.getElementById('previewImage');
                    preview.src = event.target.result;
                    document.getElementById('previewContainer').style.display = 'block';
                };
                reader.readAsDataURL(file);
            }
        });

        // AJAX-загрузка файла
        document.getElementById('uploadForm').addEventListener('submit', async function(e) {
            e.preventDefault();
            
            const fileInput = document.getElementById('fileInput');
            const statusDiv = document.getElementById('uploadStatus');
            const formData = new FormData();
            
            if (fileInput.files.length === 0) {
                statusDiv.textContent = "Please select a file first";
                statusDiv.className = 'error';
                return;
            }

            formData.append('file', fileInput.files[0]);

            try {
                const response = await fetch('/upload', {
                    method: 'POST',
                    body: formData
                });
                
                const result = await response.json();
                
                if (response.ok) {
                    statusDiv.textContent = `Image "${result.filename}" uploaded successfully!`;
                    statusDiv.className = 'success';
                    
                    // Очищаем форму
                    fileInput.value = '';
                    document.getElementById('previewContainer').style.display = 'none';
                    
                    // Обновляем список изображений (можно перезагрузить страницу или добавить динамически)
                    setTimeout(() => {
                        window.location.reload();
                    }, 1500);
                } else {
                    statusDiv.textContent = result.error || "Upload failed";
                    statusDiv.className = 'error';
                }
            } catch (error) {
                statusDiv.textContent = "Error: " + error.message;
                statusDiv.className = 'error';
            }
        });
    </script>
</body>
</html>
```

templates/register.html:
```shell
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Registration</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            max-width: 400px;
            margin: 0 auto;
            padding: 20px;
        }
        .form-group {
            margin-bottom: 15px;
        }
        label {
            display: block;
            margin-bottom: 5px;
        }
        input {
            width: 100%;
            padding: 8px;
            box-sizing: border-box;
        }
        button {
            background: #4CAF50;
            color: white;
            padding: 10px 15px;
            border: none;
            cursor: pointer;
        }
        .error {
            color: red;
            margin-top: 10px;
        }
    </style>
</head>
<body>
    <h2>Registration Form</h2>
    
    {% if error %}
    <div class="error">{{ error }}</div>
    {% endif %}
    
    <form method="post" action="/register">
        <div class="form-group">
            <label for="username">Username:</label>
            <input type="text" id="username" name="username" required>
        </div>
        
        <div class="form-group">
            <label for="email">Email:</label>
            <input type="email" id="email" name="email" required>
        </div>
        
        <div class="form-group">
            <label for="password">Password:</label>
            <input type="password" id="password" name="password" required>
        </div>
        
        <button type="submit">Register</button>
    </form>
    
    <p>Already have an account? <a href="/login">Login here</a></p>
</body>
</html>
```

requirements.txt:
```shell
sqlalchemy
fastapi
psycopg2-binary
uvicorn
python-dotenv
jinja2
python-multipart
prometheus-client
```

5. Создаём Dockerfile для сборки образа веб-сервиса и docker-compose.yml для запуска приложения с его базой.
Структура:
```shell
app
	...
	Dockerfile
docker-compose.yml
```

Dockerfile:
```shell
FROM python:slim

WORKDIR /

COPY app app

RUN mkdir /var/log/app

RUN pip install --no-cache-dir --upgrade -r app/requirements.txt

CMD ["sh", "-c", "uvicorn app.main:app --host 0.0.0.0 --port 8000 2>&1 | tee -a /var/log/app/app.log"]
```

docker-compose.yml:
```shell
version: '3.8'

services:
  app:
    build:
      context: .
      dockerfile: app/Dockerfile
      network: host
    image: violettanik/app_max:latest
    container_name: app
    ports:
      - "8000:8000"
    environment:
      - DATABASE_URL=${DATABASE_URL}
    volumes:
      - images:/app/uploads/images
      - ./app/logs:/var/log/app
    depends_on:
      db:
        condition: service_healthy
    env_file:
      - .env
    networks:
      - app_network

  db:
    container_name: db
    image: postgres:13
    environment:
      - POSTGRES_USER=${POSTGRES_USER}
      - POSTGRES_PASSWORD=${POSTGRES_PASSWORD}
      - POSTGRES_DB=${POSTGRES_DB}
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $${POSTGRES_USER} -d $${POSTGRES_DB}"]
      interval: 5s
      timeout: 5s
      retries: 5
    ports:
      - "5432:5432"
    env_file:
      - .env
    networks:
      - app_network

volumes:
  images:

networks:
  app_network:
    driver: bridge
```

Пушим в Git-репозиторий.

6. Jenkins pipeline
Cоздаём Docker credentials (креды в DockerHub)

Создаём файлы .env (для веб-сервиса), deploy.yml, vars.yml, inventory.ini.
deploy.yml:
```shell
- hosts: target_servers
  become: yes
  become_method: sudo
  become_user: root
  vars_files:
    - vars.yml
  tasks:
    - name: Clone repository
      git:
        repo: "{{ git_repository_url }}"
        dest: "{{ app_dir }}"
        version: "{{ git_branch | default('main') }}"
        force: yes

    - name: Login to Docker Hub
      community.docker.docker_login:
        username: "{{ docker_hub_username }}"
        password: "{{ docker_hub_password }}"
      no_log: yes

    - name: Copy .env file
      become: yes
      copy:
        src: ".env"
        dest: "{{ compose_dir }}/.env"


    - name: Pull latest images
      command: docker compose -f "{{ compose_dir }}/docker-compose.yml" pull

    - name: Bring up services
      command: docker compose -f "{{ compose_dir }}/docker-compose.yml" up -d

  handlers:
    - name: Start Docker
      service:
        name: docker
        state: started
        enabled: yes
```

vars.yml:
```shell
docker_hub_username: "violettanik"
docker_hub_password: ""
compose_dir: "/opt/app_max"
git_repository_url: "https://github.com/Violettanik/app_max.git"
app_dir: "/opt/app_max"
```

inventory.ini:
```shell
[target_servers]
server1 ansible_host=192.168.1.106 ansible_user=v.nikolaeva ansible_password=... ansible_become_pass=...

[all:vars] # опционально
ansible_become=yes 
ansible_become_method=sudo
ansible_become_user=root
ansible_host_key_checking=False
```

.env:
```shell
DATABASE_URL=postgresql://admin:admin@db:5432/db #postgresql://login:password@<ip/container_name>:db_port/db_name
IMAGES_DIR=uploads/images
POSTGRES_USER=admin
POSTGRES_PASSWORD=admin
POSTGRES_DB=db
```

Создаём configmap:
```shell
docker exec -it k3s-server kubectl -n jenkins create configmap ansible-config   --from-file=/tmp/ansible/deploy.yml   --from-file=/tmp/ansible/inventory.ini   --from-file=/tmp/ansible/.env   --from-file=/tmp/ansible/vars.yml
```

Создаём Jenkins pipeline
```shell
pipeline {
    agent {
        kubernetes {
            yaml '''
            apiVersion: v1
            kind: Pod
            spec:
              containers:
              - name: jnlp
                image: jenkins/inbound-agent:latest
              - name: docker
                image: docker:dind
                command: ["dockerd", "--host", "tcp://0.0.0.0:2375", "--tls=false"]
                securityContext:
                  privileged: true
                env:
                - name: DOCKER_TLS_CERTDIR
                  value: ""
              - name: docker-client
                image: docker:latest
                command: ['cat']
                tty: true
                env:
                - name: DOCKER_HOST
                  value: "tcp://localhost:2375"
              - name: ansible
                image: alpine/ansible:latest
                command: ['cat']
                tty: true
                volumeMounts:
                - name: ansible-config-volume
                  mountPath: /etc/ansible
              volumes:
              - name: ansible-config-volume
                configMap:
                  name: ansible-config
            '''
        }
    }
    
    environment {
        DOCKER_REGISTRY = 'registry.hub.docker.com'  // Явно указываем Docker Hub registry
        DOCKER_IMAGE = 'violettanik/app_max' // имя образа
        DOCKER_CREDENTIALS_ID = 'b49ce5c6-4118-4855-8f2e-01e9721b2de2' // id кредов Docker
        GIT_REPO = 'https://github.com/Violettanik/app_max.git' // Git-репозиторий с нашем вкб-сервисом
    }
    
    stages {
        stage('Checkout') {
            steps {
                git branch: 'main', url: env.GIT_REPO
            }
        }
        
        stage('Test Registry Connection') {
            steps {
                container('docker-client') {
                    script {
                        try {
                            docker.withRegistry("https://${env.DOCKER_REGISTRY}", env.DOCKER_CREDENTIALS_ID) {
                                echo "✅ Successfully connected to Docker Registry"
                            }
                        } catch (Exception e) {
                            error "❌ Failed to connect to Docker Registry: ${e.getMessage()}"
                        }
                    }
                }
            }
        }
        
        stage('Build Docker Image') {
            steps {
                container('docker-client') {
                    script {
                        docker.build("${env.DOCKER_IMAGE}:${env.BUILD_NUMBER}", "-f app/Dockerfile .")
                    }
                }
            }
        }
        
        stage('Push to Registry') {
            steps {
                container('docker-client') {
                    script {
                        docker.withRegistry("https://${env.DOCKER_REGISTRY}", env.DOCKER_CREDENTIALS_ID) {
                            docker.image("${env.DOCKER_IMAGE}:${env.BUILD_NUMBER}").push()
                            sh """
                                docker tag ${env.DOCKER_IMAGE}:${env.BUILD_NUMBER} ${env.DOCKER_IMAGE}:latest
                            """
                            docker.image("${env.DOCKER_IMAGE}:latest").push()
                        }
                    }
                }
            }
        }
        
        
        stage('Deploy with Ansible') {
            steps {
                container('ansible') {
                    script {
                        try {
                            sh '''
                                echo "=== Ansible Environment ==="
                                ansible --version
                                echo "=== Inventory Contents ==="
                                cat /etc/ansible/inventory.ini
                                echo "=== Playbook Execution ==="
                                ansible-playbook -i /etc/ansible/inventory.ini /etc/ansible/deploy.yml -vvv
                            '''
                        } catch (Exception e) {
                            error "Deployment failed: ${e.getMessage()}"
                        }
                    }

                }
            }
        }
        
        stage('Cleanup') {
            steps {
                container('docker-client') {
                    script {
                        sh "docker rmi ${env.DOCKER_IMAGE}:${env.BUILD_NUMBER} || true"
                        sh "docker rmi ${env.DOCKER_IMAGE}:latest || true"
                    }
                }
            }
        }
    }
    
    post {
        always {
            echo "Pipeline execution completed"
        }
        success {
            echo "✅ Pipeline succeeded"
        }
        failure {
            echo "❌ Pipeline failed"
        }
    }
}
```

Запускаем pipeline.

7. Мониторинг
Структура:
```shell
docker-compose.yml
	grafana
		datasources
			datasources.yml
	loki
		loki-config.yml
	prometheus
		prometheus.yml
	promtail
		promtail-config.yml
```

grafana/datasources/datasources.yml:
```shell
apiVersion: 1

datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://prometheus:9090
    isDefault: true

  - name: Loki
    type: loki
    access: proxy
    url: http://loki:3100
```

loki/loki-config.yml:
```shell
auth_enabled: false

server:
  http_listen_address: 0.0.0.0
  grpc_listen_address: 0.0.0.0
  http_listen_port: 3100
  grpc_listen_port: 9095
  log_level: info

common:
  path_prefix: /var/loki
  replication_factor: 1
  storage:
    filesystem:
      chunks_directory: /var/loki/chunks
      rules_directory: /var/loki/rules
  ring:
    instance_addr: 127.0.0.1
    kvstore:
      store: inmemory

schema_config:
  configs:
    - from: "2024-12-25"
      store: "tsdb"
      object_store: "filesystem"
      schema: "v13"
      index:
        prefix: "index_"
        period: 24h

limits_config:
  ingestion_rate_mb: 1024
  ingestion_burst_size_mb: 1024
```

prometheus/prometheus.yml:
```shell
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:
  - job_name: 'node'
    static_configs:
      - targets: ['node-exporter:9100']

  - job_name: 'app'
    static_configs:
      - targets: ['192.168.1.106:8000']

  - job_name: 'db'
    static_configs:
      - targets: ['192.168.1.106:9187']

  - job_name: 'cadvisor'
    static_configs:
      - targets: ['cadvisor:8080']

  - job_name: 'prometheus'
    static_configs:
      - targets: ['prometheus:9090']
```

promtail/promtail-config.yml:
```shell
server:
  http_listen_port: 9080
  grpc_listen_port: 0

positions:
  filename: /tmp/positions.yaml

clients:
  - url: http://loki:3100/loki/api/v1/push

scrape_configs:
- job_name: system
  static_configs:
  - targets:
      - localhost
    labels:
      job: node
      path: /var/log/syslog
      host: ${HOSTNAME}

- job_name: app
  static_configs:
  - targets:
      - localhost
    labels:
      job: app
      path: /var/log/app/*.log
      host: ${HOSTNAME}
```

docker-compose.yml:
```shell
version: '3.8'

services:
  prometheus:
    image: prom/prometheus
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus/prometheus.yml:/etc/prometheus/prometheus.yml
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
    depends_on:
      - node-exporter
      - cadvisor

  grafana:
    image: grafana/grafana
    dns: 8.8.8.8
    ports:
      - "3000:3000"
    volumes:
      - grafana-storage:/var/lib/grafana
      - ./grafana/datasources:/etc/grafana/provisioning/datasources
    depends_on:
      - prometheus
      - loki

  loki:
    image: grafana/loki:latest
    user: root
    ports:
      - "3100:3100"
    volumes:
      - ./loki/loki-config.yml:/etc/loki/local-config.yaml
    command: -config.file=/etc/loki/local-config.yaml

  promtail:
    image: grafana/promtail:latest
    volumes:
      - ./promtail/promtail-config.yml:/etc/promtail/config.yml
      - /var/lib/docker/containers:/var/lib/docker/containers:ro
      - /var/log/syslog:/var/log/syslog:ro
      - /opt/app_max/app/logs:/var/log/app/:ro
      - /etc/machine-id:/etc/machine-id:ro
    command: -config.file=/etc/promtail/config.yml
    depends_on:
      - loki

  cadvisor:
    image: gcr.io/cadvisor/cadvisor:latest
    ports:
      - "8090:8080"
    volumes:
      - /:/rootfs:ro
      - /var/run:/var/run:rw
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro

  node-exporter:
    image: prom/node-exporter
    ports:
      - "9100:9100"
    volumes:
      - /proc:/host/proc:ro
      - /sys:/host/sys:ro
      - /:/rootfs:ro
    command:
      - '--path.procfs=/host/proc'
      - '--path.sysfs=/host/sys'
      - '--collector.filesystem.ignored-mount-points=^/(sys|proc|dev|host|etc)($$|/)'
    restart: unless-stopped

  postgres-exporter:
    image: quay.io/prometheuscommunity/postgres-exporter
    ports:
      - "9187:9187"
    environment:
      DATA_SOURCE_NAME: "postgresql://admin:admin@192.168.1.106:5432/db?sslmode=disable" #postgresql://login:password@<ip/container_name>:db_port/db_name?sslmode=disable

volumes:
  grafana-storage:
```

8.  Настройка мониторинга 
Создаём дашборд App (`Settings -> JSON Model`):
```shell
{
  "annotations": {
    "list": [
      {
        "builtIn": 1,
        "datasource": {
          "type": "grafana",
          "uid": "-- Grafana --"
        },
        "enable": true,
        "hide": true,
        "iconColor": "rgba(0, 211, 255, 1)",
        "name": "Annotations & Alerts",
        "type": "dashboard"
      }
    ]
  },
  "editable": true,
  "fiscalYearStartMonth": 0,
  "graphTooltip": 0,
  "id": 1,
  "links": [],
  "panels": [
    {
      "datasource": {
        "type": "prometheus",
        "uid": "PBFA97CFB590B2093"
      },
      "fieldConfig": {
        "defaults": {
          "color": {
            "mode": "thresholds"
          },
          "mappings": [],
          "thresholds": {
            "mode": "absolute",
            "steps": [
              {
                "color": "green"
              }
            ]
          }
        },
        "overrides": []
      },
      "gridPos": {
        "h": 4,
        "w": 4,
        "x": 0,
        "y": 0
      },
      "id": 1,
      "options": {
        "colorMode": "value",
        "graphMode": "area",
        "justifyMode": "auto",
        "orientation": "auto",
        "percentChangeColorMode": "standard",
        "reduceOptions": {
          "calcs": [
            "lastNotNull"
          ],
          "fields": "",
          "values": false
        },
        "showPercentChange": false,
        "textMode": "auto",
        "wideLayout": true
      },
      "pluginVersion": "12.0.2",
      "targets": [
        {
          "datasource": {
            "type": "prometheus",
            "uid": "PBFA97CFB590B2093"
          },
          "editorMode": "code",
          "expr": "sum(http_requests_total)",
          "legendFormat": "__auto",
          "range": true,
          "refId": "A"
        }
      ],
      "title": "HTTP Requests Rate",
      "type": "stat"
    },
    {
      "datasource": {
        "type": "prometheus",
        "uid": "PBFA97CFB590B2093"
      },
      "fieldConfig": {
        "defaults": {
          "color": {
            "mode": "thresholds"
          },
          "mappings": [],
          "thresholds": {
            "mode": "absolute",
            "steps": [
              {
                "color": "green"
              },
              {
                "color": "red",
                "value": 80
              }
            ]
          },
          "unit": "s"
        },
        "overrides": []
      },
      "gridPos": {
        "h": 4,
        "w": 4,
        "x": 4,
        "y": 0
      },
      "id": 2,
      "options": {
        "colorMode": "value",
        "graphMode": "area",
        "justifyMode": "auto",
        "orientation": "auto",
        "percentChangeColorMode": "standard",
        "reduceOptions": {
          "calcs": [
            "lastNotNull"
          ],
          "fields": "",
          "values": false
        },
        "showPercentChange": false,
        "textMode": "auto",
        "wideLayout": true
      },
      "pluginVersion": "12.0.2",
      "targets": [
        {
          "editorMode": "code",
          "expr": "histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[5m])) by (le))",
          "legendFormat": "__auto",
          "range": true,
          "refId": "A"
        }
      ],
      "title": "Http_request_duration",
      "type": "stat"
    },
    {
      "datasource": {
        "type": "prometheus",
        "uid": "PBFA97CFB590B2093"
      },
      "fieldConfig": {
        "defaults": {
          "color": {
            "mode": "thresholds"
          },
          "mappings": [],
          "thresholds": {
            "mode": "absolute",
            "steps": [
              {
                "color": "green"
              },
              {
                "color": "red",
                "value": 0
              }
            ]
          }
        },
        "overrides": []
      },
      "gridPos": {
        "h": 4,
        "w": 4,
        "x": 8,
        "y": 0
      },
      "id": 3,
      "options": {
        "colorMode": "value",
        "graphMode": "area",
        "justifyMode": "auto",
        "orientation": "auto",
        "percentChangeColorMode": "standard",
        "reduceOptions": {
          "calcs": [
            "lastNotNull"
          ],
          "fields": "",
          "values": false
        },
        "showPercentChange": false,
        "textMode": "auto",
        "wideLayout": true
      },
      "pluginVersion": "12.0.2",
      "targets": [
        {
          "editorMode": "code",
          "expr": "sum(auth_errors_total)",
          "legendFormat": "__auto",
          "range": true,
          "refId": "A"
        }
      ],
      "title": "Auth_errors",
      "type": "stat"
    },
    {
      "datasource": {
        "type": "prometheus",
        "uid": "PBFA97CFB590B2093"
      },
      "fieldConfig": {
        "defaults": {
          "color": {
            "mode": "thresholds"
          },
          "mappings": [],
          "thresholds": {
            "mode": "absolute",
            "steps": [
              {
                "color": "green"
              },
              {
                "color": "red",
                "value": 80
              }
            ]
          }
        },
        "overrides": []
      },
      "gridPos": {
        "h": 4,
        "w": 4,
        "x": 12,
        "y": 0
      },
      "id": 4,
      "options": {
        "colorMode": "value",
        "graphMode": "area",
        "justifyMode": "auto",
        "orientation": "auto",
        "percentChangeColorMode": "standard",
        "reduceOptions": {
          "calcs": [
            "lastNotNull"
          ],
          "fields": "",
          "values": false
        },
        "showPercentChange": false,
        "textMode": "auto",
        "wideLayout": true
      },
      "pluginVersion": "12.0.2",
      "targets": [
        {
          "editorMode": "code",
          "expr": "sum(uploaded_images_total)",
          "legendFormat": "__auto",
          "range": true,
          "refId": "A"
        }
      ],
      "title": "Uploaded_images",
      "type": "stat"
    },
    {
      "datasource": {
        "type": "loki",
        "uid": "P8E80F9AEF21F6940"
      },
      "fieldConfig": {
        "defaults": {},
        "overrides": []
      },
      "gridPos": {
        "h": 10,
        "w": 16,
        "x": 0,
        "y": 4
      },
      "id": 5,
      "options": {
        "dedupStrategy": "none",
        "enableInfiniteScrolling": false,
        "enableLogDetails": true,
        "prettifyLogMessage": false,
        "showCommonLabels": false,
        "showLabels": false,
        "showTime": true,
        "sortOrder": "Descending",
        "wrapLogMessage": true
      },
      "pluginVersion": "12.0.2",
      "targets": [
        {
          "datasource": {
            "type": "loki",
            "uid": "P8E80F9AEF21F6940"
          },
          "direction": "backward",
          "editorMode": "builder",
          "expr": "{filename=\"/var/log/app/app.log\"} |= ``",
          "queryType": "range",
          "refId": "A"
        }
      ],
      "title": "New panel",
      "type": "logs"
    }
  ],
  "preload": false,
  "schemaVersion": 41,
  "tags": [],
  "templating": {
    "list": []
  },
  "time": {
    "from": "now-6h",
    "to": "now"
  },
  "timepicker": {},
  "timezone": "browser",
  "title": "App",
  "uid": "f925a78c-2c5d-4dfd-a355-4cc359332e53",
  "version": 20
}
```

Создаём дашборд Cadvisor exporter: `New -> Import -> 14282`.

Создаём правила алертов (в веб-интерфейсе):
```shell
- name: High 5xx Error Rate
	query (A): sum(increase(http_requests_total{status=~"5.*"}[5m])) / sum(increase(http_requests_total[5m])) * 100
	expressions:
		reduce (B): 
			input: A
			function: last
			mode: strict
		math (C):
			expression: $B > 5


- name: Frequent Container Restarts
	query (A): (max_over_time(pg_up{job="db"}[10m]) + 1) % 2 * 4 + (changes(pg_up{job="db"}[10m])) / 2
	query (B): (max_over_time(up{job="app"}[10m]) + 1) % 2 * 4 + (changes(up{job="app"}[10m])) / 2
	expressions:
		math (C):
			expression: $A > 3 || $B > 3

- name: High CPU Usage
	query (A): min by(name)(100 * rate(container_cpu_usage_seconds_total{name=~"app|db"}[5m]) / scalar(count(node_cpu_seconds_total{mode="idle"})))
	expressions:
		reduce (B): 
			input: A
			function: last
			mode: strict
		math (C):
			expression: $B > 80
```

