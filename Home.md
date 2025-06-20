# 📦 Publish Your Docker App to GHCR (GitHub Container Registry)

This guide walks you through how to:

✅ Dockerize your app (Flask or Django)
✅ Build a Docker image
✅ Push to [GitHub Container Registry (GHCR)](https://ghcr.io)
✅ Make the image public so anyone can use it

---

## 📁 Step 1: Project Structure

Make sure your project is organized like this:

```bash
your-project/
├── Dockerfile
├── requirements.txt
├── app.py or manage.py
├── your_package/
│   └── __init__.py
└── ...
```

---

## 🐳 Step 2: Dockerfile

Create a file named `Dockerfile` in your root directory:

### For Flask:

```Dockerfile
FROM python:3.10-slim

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

WORKDIR /app

COPY . /app

RUN pip install --upgrade pip
RUN pip install -r requirements.txt

EXPOSE 5000

CMD ["gunicorn", "-w", "4", "-b", "0.0.0.0:5000", "app:app"]
```

> Replace `"app:app"` with your actual app/module if needed.

---

## 🔐 Step 3: Generate a GitHub Token

Go to GitHub:

* **Settings → Developer Settings → Personal Access Tokens → Tokens (Classic)**
* Click `Generate new token`
* Select scopes:

  * `write:packages` ✅
  * `read:packages` ✅
  * *(Optional)* `delete:packages`
* Copy the token somewhere safe.

---

## 🔐 Step 4: Login to GHCR

In terminal:

```bash
echo ghp_yourTokenHere | docker login ghcr.io -u yourGitHubUsername --password-stdin
```

---

## 🛠️ Step 5: Build Docker Image

```bash
docker build -t ghcr.io/yourGitHubUsername/your-image-name:latest .
```

For example:

```bash
docker build -t ghcr.io/imvickykumar999/flask-cms-gunicorn:latest .
```

---

## 🚀 Step 6: Push to GHCR

```bash
docker push ghcr.io/imvickykumar999/flask-cms-gunicorn:latest
```

---

## 🌐 Step 7: Make the Image Public (Optional)

1. Go to your **GitHub repository**
2. Click on **Packages** (right sidebar)
3. Select your container image
4. Click **Package Settings**
5. Set visibility to **Public**

Now anyone can run:

```bash
docker pull ghcr.io/imvickykumar999/flask-cms-gunicorn:latest
docker run -p 5000:5000 ghcr.io/imvickykumar999/flask-cms-gunicorn:latest
```

---

## 🧼 Troubleshooting

* ❌ **Port already in use?**

  ```bash
  sudo lsof -i :5000
  kill -9 <PID>
  ```

* ❌ **Container stuck?**

  ```bash
  docker ps -a
  docker stop <container_id>
  docker rm <container_id>
  ```

---

## 🎉 Done!

You now have a working Docker image for your Flask/Django app on GHCR!
