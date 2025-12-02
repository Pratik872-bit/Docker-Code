# 🚀 Docker – Simple Notes

## 🟢 What is Docker?

Docker is a platform used to build, share, and run applications inside containers.

Think of a container like a **Maggi masala packet**:

* No matter where you make Maggi (home, mountains, hostel), the **taste remains same**
* Because the **masala packet is standardized**

Similarly, Docker packs your **code + libraries + dependencies + environment** into one container so:

✔ It works the same on every machine
✔ No version issues
✔ No "It works on my system" problems

---

## ❓ Why do we need Docker?

### 1️⃣ Consistency Across Environments

Applications may work on a developer’s machine but not on a tester’s or server due to:

* Different OS
* Different library versions

Docker solves this by shipping everything together.

### 2️⃣ Isolation

Multiple apps on one server? One app shouldn't affect another.

Docker containers are isolated environments.

### 3️⃣ Scalability

Traffic increased? Just run more containers.

---

## 🧱 Docker Components

| Term                 | Meaning                                       |
| -------------------- | --------------------------------------------- |
| **Docker Engine**    | Main service that creates and runs containers |
| **Docker Image**     | Blueprint/package of your application         |
| **Docker Container** | Running instance of an image                  |
| **Dockerfile**       | Instructions to create an image               |
| **Docker Registry**  | Place where images are stored (like GitHub)   |
| **Docker Hub**       | Public registry for Docker images             |

---

## 🖼 Docker Image

A Docker Image contains:

* Code
* Libraries
* Runtime (Python, Node, etc.)
* Environment variables
* OS layer

### 🛠 Life Cycle of Image

```
Create → Store → Pull → Execute
```

---

## 📦 Docker Container

**Container = Running image**

Example analogy:

* **Image = Movie DVD**
* **Container = Movie playing on TV**

---

## 🗃 Dockerfile

A Dockerfile is a text file containing instructions to build an image.

### Example:

```dockerfile
FROM python:3.9
WORKDIR /app
COPY . /app
RUN pip install -r requirements.txt
EXPOSE 5000
CMD ["python","app.py"]
```

---

## 🧪 Verify Docker Installation

```bash
docker
```

If a big help text appears → Docker installed correctly

### Run a test image:

```bash
docker pull hello-world
docker run hello-world
```

---

## 🎯 Practical Example 1 – Dockerizing a Flask App

### 1️⃣ Install dependencies

**requirements.txt**

```
Flask
```

### 2️⃣ Create Dockerfile

```dockerfile
FROM python:3.9
WORKDIR /app
COPY . /app
RUN pip install -r requirements.txt
EXPOSE 5000
CMD ["python","app.py"]
```

### 3️⃣ Build Image

```bash
docker build -t username/table .
```

### 4️⃣ Run Container (Port Mapping)

```bash
docker run -p 8888:5000 username/table
```

📝 **8888 → your machine port**
**5000 → container’s Flask port**

Open in browser:

```
http://localhost:8888
```

---

## 🚀 Practical Example 2 – Dockerizing ML Streamlit App

### Dockerfile

```dockerfile
FROM python:3.7
WORKDIR /app
COPY . /app
RUN pip install -r requirements.txt
EXPOSE 8501
CMD ["streamlit","run","app.py"]
```

### Build Image

```bash
docker build -t username/laptop .
```

### Run Image

```bash
docker run -p 8501:8501 username/laptop
```

Open:

```
http://localhost:8501
```

---

## ☁ Push Image to Docker Hub

### Login

```bash
docker login
```

### Push

```bash
docker push username/laptop
```

Now anyone can pull your image:

```bash
docker pull username/laptop
docker run -p 8501:8501 username/laptop
```

---

## 🏁 Final Workflow Diagram (VERY IMPORTANT)

```
Developer → writes code
↓
Creates Dockerfile
↓
docker build → Creates Image
↓
docker push → Upload to Docker Hub
↓
Tester / Client → docker pull
↓
docker run → Container runs exactly same everywhere
```

---

## 🎉 Summary

Docker helps you:

✔ ship your code with dependencies
✔ avoid version conflicts
✔ isolate environments
✔ scale with demand
✔ make deployment easy

**If this diagram and commands are clear → Docker is DONE! 🔥**
