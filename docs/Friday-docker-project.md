# PROJECT ATLAS
## FRIDAY PROJECT REPORT: DOCKERIZING THE EXISTING ATLAS NOTES API

**Project:** Atlas Notes API  
**Project environment:** Ubuntu Linux  
**Working directory:** `~/Atlas-Platform1`  
**Application:** Python Flask  
**Application server:** Gunicorn  
**Containerization tool:** Docker  
**Date of practical:** 18 December 2026

---

# 1. PROJECT OVERVIEW

The Friday Project focused on taking the existing Atlas Notes API application and packaging it into a Docker image.

The objective was to understand how an existing application can be containerized without unnecessarily rebuilding or damaging the infrastructure already established in Project Atlas.

The practical involved inspecting the application files, understanding its Docker configuration, building a Docker image, creating a container, publishing its application port, and testing access from different devices.

The wider Atlas architecture already includes PostgreSQL, Docker Compose, Nginx and other infrastructure components. The aim is to integrate the application into that environment while preserving existing services, containers, volumes and configurations.

# 2. PROJECT OBJECTIVES

The objectives of this practical were to:

1. Inspect the existing Atlas application.
2. Understand the purpose of its application files.
3. Review the Dockerfile and its instructions.
4. Understand the Python dependencies required by the application.
5. Understand the purpose of `.dockerignore`.
6. Build a Docker image from the existing application.
7. Assign a meaningful name and version tag to the image.
8. Run the image as a Docker container.
9. Publish the application's internal port.
10. Verify that the application responds successfully.
11. Understand how another device on the same local network can access the application.

# 3. INSPECTING THE PROJECT DIRECTORY

I started by navigating to the Project Atlas directory.

```bash
cd ~/Atlas-Platform1
```

I inspected the application directory using:

```bash
ls -la atlas-app/
```

The output showed the following important files and directories:

```text
atlas-app/
├── .dockerignore
├── Dockerfile
├── __pycache__/
├── app.py
├── requirements.txt
└── venv/
```

### Understanding the files

**Dockerfile**

Contains the instructions Docker follows when building the application image.

**app.py**

Contains the Python Flask application and its routes.

**requirements.txt**

Lists the external Python packages needed by the application.

**.dockerignore**

Specifies files and directories that should not be included in the Docker build context.

**venv/**

Contains the local Python virtual environment. It is not required inside the Docker image because the image has its own Python environment.

**__pycache__/**

Contains Python-generated cache files. These are not required to run the application.

# 4. UNDERSTANDING THE APPLICATION CODE

I inspected the application using:

```bash
cat atlas-app/app.py
```

The application code was:

```python
from flask import Flask

app = Flask(__name__)

@app.route("/")
def home():
    return {"message": "Atlas Notes API is running"}

if __name__ == "__main__":
    app.run(host="0.0.0.0", port=8080)
```

### Explanation

**`from flask import Flask`**

Imports the Flask framework used to create the web application.

**`app = Flask(__name__)`**

Creates the Flask application instance.

**`@app.route("/")`**

Defines the root URL route.

**`def home():`**

Defines the function that handles requests to the root route.

**`return {"message": "Atlas Notes API is running"}`**

Returns a JSON response confirming that the API is running.

The Dockerized application is served through Gunicorn rather than relying on Flask's development server.

# 5. UNDERSTANDING REQUIREMENTS.TXT

I inspected the dependency file using:

```bash
cat atlas-app/requirements.txt
```

The output was:

```text
flask==3.1.3
gunicorn==23.0.0
```

### Why do we need this file?

The application depends on external Python packages.

Flask provides the web application framework, while Gunicorn acts as the production application server.

By listing these packages in `requirements.txt`, Docker can install the required dependencies automatically during the image-building process.

The version numbers also help make the dependency installation more consistent.

# 6. UNDERSTANDING .DOCKERIGNORE

The `.dockerignore` file contains patterns that tell Docker which files should be excluded from the build context.

The inspected entries included:

```text
# Git repository files
.git
.gitignore

# Python virtual environments
venv/
.venv/

# Python cache files
__pycache__/
*.pyc

# Environment variables and secrets
.env
.env.*

# Backup files
*.bak
*.log

# Local database files
*.sqlite
```

### Why is .dockerignore important?

Without `.dockerignore`, unnecessary files could be sent to Docker during the build process.

This can:

- Increase the size of the build context.
- Make builds slower.
- Include unnecessary local development files.
- Risk exposing sensitive configuration files if they are copied into an image.

Excluding `.env` files is particularly important because they may contain database credentials and other secrets.

The `.dockerignore` file does not automatically remove files from the computer or Git repository. It controls what is sent as the Docker build context.

# 7. UNDERSTANDING THE DOCKERFILE

I inspected the Dockerfile using:

```bash
cat atlas-app/Dockerfile
```

The Dockerfile contained:

```dockerfile
FROM python:3.11-slim

WORKDIR /atlas-app

COPY requirements.txt .

RUN pip install -r requirements.txt

COPY app.py .

EXPOSE 8080

CMD ["gunicorn", "--bind", "0.0.0.0:8080", "app:app"]
```

### Explanation of each instruction

**FROM python:3.11-slim**

Selects the lightweight Python 3.11 base image.

**WORKDIR /atlas-app**

Sets `/atlas-app` as the working directory inside the image.

**COPY requirements.txt .**

Copies the dependency file into the working directory.

**RUN pip install -r requirements.txt**

Installs the packages listed in the dependency file.

**COPY app.py .**

Copies the application code into the image.

**EXPOSE 8080**

Documents that the application is intended to listen on port 8080 inside the container.

It does not publish the port to the host machine.

**CMD**

```dockerfile
CMD ["gunicorn", "--bind", "0.0.0.0:8080", "app:app"]
```

Starts the application using Gunicorn.

- `gunicorn` starts the application server.
- `--bind 0.0.0.0:8080` makes Gunicorn listen on all IPv4 interfaces inside the container, on port 8080.
- `app:app` tells Gunicorn to find the Flask application instance named `app` inside the Python module `app.py`.

# 8. BUILDING THE DOCKER IMAGE

From the Project Atlas root directory, I executed:

```bash
docker build -t bethel-app:v1 ./atlas-app
```

### Understanding the command

**`docker build`**

Instructs Docker to build an image.

**`-t`**

Assigns a name and tag to the image.

**`bethel-app`**

The chosen image name.

**`v1`**

The version tag assigned to the image.

**`./atlas-app`**

The build context directory. Docker uses this directory to access the files required for the build and looks for the Dockerfile there by default.

### Understanding image tags

The image name and version are separate parts of the image reference.

```text
bethel-app:v1
```

- `bethel-app` is the image name.
- `v1` is the version tag.

A later build could use another tag, such as `bethel-app:v2`, to identify another version.

### Build troubleshooting

During the initial attempt, Docker returned an error involving:

```text
failed to resolve source metadata
dial tcp: lookup registry-1.docker.io
server misbehaving
```

This indicated a DNS lookup problem while Docker was trying to retrieve the base image metadata from Docker Hub.

A subsequent build completed successfully.

The successful build showed the Docker build stages completing, including:

- Loading the Dockerfile.
- Loading the build context.
- Resolving the Python base image.
- Setting the working directory.
- Copying the requirements file.
- Installing dependencies.
- Copying the application.
- Exporting the final image.

# 9. VERIFYING THE BUILT IMAGE

After the build, I executed:

```bash
docker images
```

The output included:

```text
IMAGE          ID
bethel-app:v1  b47e8c5038ff
```

This confirmed that the image had been created and was available locally.

It is important to understand that an image is not the same thing as a running container.

An image is the packaged template. A container is created from that image when we execute `docker run`.

# 10. CREATING AND RUNNING THE CONTAINER

I ran the following command:

```bash
docker run -d --name bethel-atlas-test -p 8081:8080 bethel-app:v1
```

### Explanation

**`docker run`**

Creates and starts a container from an image.

**`-d`**

Runs the container in detached mode, meaning it continues running in the background.

**`--name bethel-atlas-test`**

Assigns a meaningful name to the container.

**`-p 8081:8080`**

Publishes the container's port to the host machine.

**`bethel-app:v1`**

Specifies the image used to create the container.

# 11. UNDERSTANDING DOCKER PORT MAPPING

This was one of the most important lessons from the practical.

The general format is:

```bash
-p HOST_PORT:CONTAINER_PORT
```

In our practical:

```bash
-p 8081:8080
```

This means:

| Port | Purpose |
|---|---|
| 8081 | Host port |
| 8080 | Container port |

The application listens on port 8080 inside the container.

Docker publishes host port 8081 and forwards incoming connections to container port 8080.

### Why did we use 8081?

The host port does not have to be the same as the container port.

We can choose an available host port that does not conflict with another service.

For example:

```bash
-p 8085:8080
```

would publish host port 8085 and forward requests to container port 8080.

The application's internal listening port would remain unchanged.

# 12. VERIFYING THE RUNNING CONTAINER

I executed:

```bash
docker ps
```

The output showed the container running with the image:

```text
bethel-app:v1
```

The port information showed:

```text
0.0.0.0:8081->8080/tcp
```

This confirmed that:

- The container was running.
- The correct image was being used.
- Host port 8081 was mapped to container port 8080.

# 13. TESTING THE APPLICATION FROM THE LAPTOP

I opened the browser on my Ubuntu laptop and entered:

```text
http://localhost:8081
```

The application returned:

```json
{
  "message": "Atlas Notes API is running"
}
```

This confirmed that the application was accessible through the published host port.

# 14. TESTING THE APPLICATION FROM AN IPHONE

I also tested the application from my iPhone.

I used the laptop's local network IP address:

```text
http://172.20.10.2:8081
```

The iPhone successfully returned:

```json
{"message":"Atlas Notes API is running"}
```

This was an important practical demonstration.

It showed that another device on the same local network could access the containerized application through the laptop's network address and published port.

The test depended on network connectivity between the devices and the host allowing the connection.

This does not mean the application was made publicly accessible over the internet.

# 15. WHAT HAPPENS WHEN A REQUEST IS SENT?

The request follows this path:

```text
iPhone or Laptop Browser
          |
          v
Laptop Network Interface
          |
          v
Host Port 8081
          |
          v
Docker Port Mapping
          |
          v
Container Port 8080
          |
          v
Gunicorn
          |
          v
Flask Application
          |
          v
JSON Response
```

This explains how a request from another device reaches the Flask application running inside the Docker container.

# 16. IMPORTANT LESSONS LEARNED

Through this practical, I learned the following:

1. How to inspect an existing application before containerizing it.
2. The role of a Dockerfile.
3. Why Python dependencies must be listed in `requirements.txt`.
4. Why `.dockerignore` is important.
5. How Docker uses a build context.
6. How to build an image from a specific directory.
7. How to assign image names and version tags.
8. The difference between Docker images and containers.
9. How detached mode works.
10. How to publish a container port.
11. The difference between host ports and container ports.
12. Why `EXPOSE` does not publish a port by itself.
13. How to verify a running container.
14. How to test an application from a laptop.
15. How to access a containerized application from another device on the same local network.

# 17. PROJECT VALIDATION CHECKLIST

| Requirement | Result |
|---|---|
| Inspect existing Atlas application | Completed |
| Inspect application code | Completed |
| Inspect requirements file | Completed |
| Inspect Dockerfile | Completed |
| Inspect `.dockerignore` | Completed |
| Build `bethel-app:v1` | Successful |
| Verify image with `docker images` | Successful |
| Run `bethel-atlas-test` | Successful |
| Publish port 8081 to 8080 | Successful |
| Verify container with `docker ps` | Successful |
| Test from laptop browser | Successful |
| Test from iPhone | Successful |
| Verify existing PostgreSQL integration | Not verified in this practical |
| Verify existing Nginx integration | Not verified in this practical |
| Verify existing Docker Compose deployment | Not verified in this practical |
| Verify existing volumes and database persistence | Not verified in this practical |

# 18. INFRASTRUCTURE PRESERVATION

Project Atlas already contains infrastructure components, including PostgreSQL, Nginx and Docker Compose configuration.

The objective is to preserve those existing components rather than accidentally replacing or disrupting them while working on the application container.

The practical documented here used a separate container named `bethel-atlas-test`.

It demonstrated that the Flask API could run independently in a Docker container.

However, this test did not establish that the new container was integrated with the existing PostgreSQL service or Nginx reverse proxy.

Those integrations require separate verification before they can be marked complete.

# 19. CONCLUSION

The Friday Project practical provided hands-on experience in containerizing the existing Atlas Notes API.

I inspected the application structure, reviewed the Dockerfile, examined the dependencies, understood the purpose of `.dockerignore`, built the `bethel-app:v1` image and launched the `bethel-atlas-test` container.

I successfully published host port 8081 to container port 8080 and confirmed that the API responded from both my Ubuntu laptop and my iPhone.

The practical strengthened my understanding of how Docker packages applications and makes them accessible through container networking.

It also provided an important foundation for the next stage of Project Atlas: integrating the containerized application with the existing database and reverse-proxy infrastructure.

---

**PROJECT ATLAS — FRIDAY PRACTICAL RECORD**

**Verified milestone:** Docker image built, container running, port mapping working and API responding from two devices.

**Remaining integration work:** Verify PostgreSQL connectivity, Nginx integration, Compose compatibility and database persistence without disrupting existing Atlas infrastructure.
