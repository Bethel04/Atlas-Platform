# PROJECT ATLAS
## WEEK 9 — MONDAY: DOCKER FUNDAMENTALS

### 1. Introduction to Docker

Docker is a platform used to build, package and run applications with their dependencies inside containers.

Docker helps applications run consistently across different environments.

### 2. What is a Container?

A container is an isolated environment in which an application and its dependencies run.

**Atlas example:**

Our Atlas project has three main services:

- Flask — application service.
- PostgreSQL — database service.
- Nginx — web server and reverse proxy.

Each service can run in its own container.

### 3. Containers versus Virtual Machines

**Virtual Machines:**
- Run their own guest operating systems.
- Use a hypervisor.
- Have virtual hardware resources such as CPU, RAM and storage.
- Generally consume more resources.

**Docker Containers:**
- Run applications in isolated environments.
- Share the host operating system's kernel.
- Generally consume fewer resources than full virtual machines.

**Atlas example:** VirtualBox runs our Ubuntu virtual machine, while Docker runs containers inside that Ubuntu environment.

### 4. Linux Container Technologies

**Namespaces**

Namespaces provide isolation between containers.

Examples:
- PID: Process isolation.
- NET: Network isolation.
- MNT: Mount-point isolation.
- UTS: Hostname isolation.
- IPC: Inter-process communication isolation.
- USER: User and group ID isolation.

**Cgroups**

Control and monitor resource usage, including:
- CPU.
- Memory.
- Disk I/O.

### 5. Docker Images and Containers

- Image: A template used to create containers.
- Container: An instance created from an image.

One image can create multiple containers.

### 6. Practical Exercises

**Exercise 1: Check Docker version**

```bash
docker --version
```

Purpose: Displays the installed Docker version.

**Exercise 2: Inspect Docker environment**

```bash
docker info
```

Purpose: Displays information about the Docker installation, containers, images and available resources.

**Exercise 3: List Docker images**

```bash
docker images
```

Purpose: Displays locally available Docker images.

**Exercise 4: Create and run a container**

```bash
docker run --name atlas-hello-review hello-world
```

Purpose:
- `docker`: Docker command-line tool.
- `run`: Creates and starts a container.
- `--name`: Assigns a name to the container.
- `atlas-hello-review`: Our chosen container name.
- `hello-world`: The image used.

Result: Docker displayed the successful installation message, and the container exited after completing its task.

**Exercise 5: Inspect containers**

```bash
docker ps -a
```

Purpose: Lists all containers, including stopped containers.

### 7. Troubleshooting Lesson

We encountered a container-name conflict when attempting to reuse an existing name.

Docker requires container names to be unique. A stopped container retains its name until it is removed.

### 8. Assessment Results

Topics successfully answered:
- Definition of Docker.
- Definition of a container.
- Difference between containers and virtual machines.
- Relationship between images and containers.
- Functions of namespaces and cgroups.

### 9. Key Lessons

1. Docker is the platform; containers are the isolated environments.
2. Images are templates used to create containers.
3. Namespaces provide isolation.
4. Cgroups control and monitor resource consumption.
5. A container can stop without being deleted.

### 10. Next Topic

Week 9 — Tuesday: Dockerfile Fundamentals.

Topics:
- FROM
- COPY
- RUN
- CMD
- Building and running a Docker image.

# Project Atlas – Week 9, Tuesday
## Dockerfile Basics: Building and Running the First Image

### 1. Objective

Understand how to write a Dockerfile, build a Docker image, and run an application inside a Docker container.

### 2. Important Concepts

**Dockerfile:** A text file containing instructions Docker uses to build an image.

**Docker image:** A packaged, read-only template containing an application, its dependencies, and instructions for running it.

**Docker container:** A runnable instance created from a Docker image.

### 3. Dockerfile Instructions

| Instruction | Purpose |
|---|---|
| `FROM` | Selects the base image. |
| `WORKDIR` | Sets the working directory inside the image. |
| `COPY` | Copies files from the build context into the image. |
| `RUN` | Executes commands during image building. |
| `CMD` | Specifies the default command when the container starts. |

### 4. Practical Directory

Working directory:

`/home/bethel/ts-academy/dockerfile-practice/`

Files created:
- `Dockerfile`
- `app.py`
- `requirements.txt`

### 5. Application Code

**app.py**

```python
from flask import Flask

app = Flask(__name__)

@app.route("/")
def home():
    return "Atlas Docker Practice is running!"

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

**requirements.txt**

```text
Flask
```

### 6. Dockerfile Created

```dockerfile
FROM python:3.12

WORKDIR /app

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

CMD ["python3", "app.py"]
```

### 7. Building the Docker Image

Command:

```bash
docker build -t atlas-docker-practice:v1 .
```

Explanation:
- `docker build` builds an image.
- `-t` assigns a name and tag.
- `atlas-docker-practice` is the image name.
- `v1` is the version tag.
- `.` specifies the current directory as the build context.

**Result:** The image was successfully built.

### 8. Running the Container

The first attempt used:

```bash
docker run -d --name atlas-docker-practice -p 5000:5000 atlas-docker-practice:v1
```

It failed because host port 5000 was already being used by Gunicorn.

We investigated with:

```bash
sudo ss -ltnp | grep ':5000'
```

We discovered that Gunicorn was listening on port 5000.

We removed only the failed practice container, preserving the image:

```bash
docker rm atlas-docker-practice
```

We then used another host port:

```bash
docker run -d --name atlas-docker-practice -p 5001:5000 atlas-docker-practice:v1
```

**Port mapping explanation:**
- `5001` is the Ubuntu host port.
- `5000` is the application port inside the container.

### 9. Verification

The container was checked with:

```bash
docker ps
```

The container showed a running status and the port mapping:

`5001 -> 5000`

We opened the following address in the browser:

`http://localhost:5001`

Successful response:

`Atlas Docker Practice is running!`

This confirmed that the Flask application was running inside the Docker container and was accessible through the host port.

### 10. Lessons from Troubleshooting

1. Docker build files must be available in the build context.
2. File names must match exactly, including spelling.
3. A host port cannot be used by two processes simultaneously.
4. A container name must be unique among existing containers.
5. Removing a container does not automatically remove its image.
6. Docker's `EXPOSE` instruction is optional metadata; it is not required for publishing a port with `-p`.

### 11. Key Differences

| Docker image | Docker container |
|---|---|
| Built from a Dockerfile. | Created from an image. |
| Acts as a template. | Is a runnable instance. |
| Can be used to create multiple containers. | Can be started, stopped and removed. |

### 12. Assessment

**Question:** What is the difference between a Docker image and a Docker container?

**Answer:** A Docker image is a packaged template built from a Dockerfile, while a Docker container is a runnable instance created from that image.

**Question:** If a container is deleted, does its image also get deleted?

**Answer:** No. Removing a container does not automatically delete the image. The image can be used to create another container.
