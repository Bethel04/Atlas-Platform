# PROJECT ATLAS
## DOCKER SECURITY AND IMAGE MANAGEMENT
**Topic:** Docker Best Practices and Image Security  
**Practical Environment:** Ubuntu Linux, Docker and Trivy  
**Working Directory:** `~/ts-academy/bet.learn`

---

# 1. DOCKER HUB: AUTHENTICATION AND IMAGE MANAGEMENT

### Introduction

Docker Hub is a cloud-based container registry where developers can store, share, download and manage Docker images.

It allows DevOps engineers to distribute container images without having to build them again on every machine.

### Important Docker commands

**1. Docker login**

```bash
docker login
```

This authenticates the Docker CLI with Docker Hub.

**2. List available images**

```bash
docker images
```

This displays Docker images available locally.

**3. Tag an image**

```bash
docker tag bethel-app:v1 bethel001n/bethel-app:v1
```

This gives the image a repository name under the Docker Hub account.

**4. Push an image**

```bash
docker push bethel001n/bethel-app:v1
```

This uploads the image to Docker Hub.

**5. Remove a local image reference**

```bash
docker rmi bethel001n/bethel-app:v1
```

This removes the local image reference. It does not delete the image from Docker Hub.

**6. Pull an image**

```bash
docker pull bethel001n/bethel-app:v1
```

This downloads the image from Docker Hub.

### Practical result

- Docker Hub login was successful.
- The image was tagged successfully.
- The image was pushed to Docker Hub.
- The push operation completed and returned an image digest.
- The local registry-tagged image reference was removed.
- The image was successfully pulled again.

### Public and private repositories

A public repository allows other people to access and download its images.

A private repository restricts access to authorized users.

**Security lesson:** Never publish passwords, API keys, database credentials or confidential information inside a public Docker image.

---

# 2. DOCKERFILE SECURITY: RUNNING CONTAINERS AS NON-ROOT USERS

### Introduction

By default, many Docker images run processes as the root user unless another user is configured.

Running an application as root can increase security risks if an attacker compromises the application.

A better practice is to create a normal user and run the application with that user's permissions.

### The USER instruction

```dockerfile
USER bethel
```

The `USER` instruction specifies the user account that runs subsequent Dockerfile instructions and the container's default process.

However, the user must exist before Docker switches to it.

### Example

```dockerfile
RUN useradd --create-home bethel

USER bethel
```

**Explanation:**

- `RUN` executes a command during image building.
- `useradd` creates a new Linux user.
- `--create-home` creates a home directory for that user.
- `USER bethel` switches the default execution user to bethel.

### Practical result

The Dockerfile was edited to include:

```dockerfile
RUN useradd --create-home bethel
USER bethel
```

The learner correctly identified:

- Dockerfile instruction: `USER`
- Username: `bethel`

The subsequent Docker image build completed successfully.

### Why this matters

Running containers as non-root users helps:

1. Reduce unnecessary privileges.
2. Limit the potential impact of application compromise.
3. Follow the principle of least privilege.
4. Improve container security.

---

# 3. UPDATING DOCKER BASE IMAGES

### Introduction

A base image is the starting point used when building a Docker image.

It is usually specified with the `FROM` instruction in a Dockerfile.

Example:

```dockerfile
FROM python:3.12-slim
```

Base images contain an operating system environment and the software required to run an application.

Older base images may contain outdated packages with known security vulnerabilities.

### Why update base images?

Updating base images helps:

- Obtain newer operating-system packages.
- Receive available security fixes.
- Reduce exposure to known vulnerabilities.
- Keep the application environment maintained.

### Practical commands

```bash
docker pull python:3.12-slim
```

This downloads the specified Python base image.

To rebuild the application image:

```bash
docker build -t bethel-app:v2 .
```

The `-t` option assigns a name and tag to the image.

The dot (`.`) tells Docker to use the current directory as the build context.

### Troubleshooting encountered

The first attempts to download the image produced a network error:

```text
connect: network is unreachable
```

We tested basic connectivity:

```bash
ping -c 4 google.com
```

The test returned four successful replies with 0% packet loss.

A later image pull succeeded:

```text
Status: Downloaded newer image for python:3.12-slim
```

### Dockerfile error encountered

The initial Dockerfile contained an incomplete instruction:

```dockerfile
COPY requirements.txt
```

Docker returned a parse error because the `COPY` instruction requires a source and destination.

Corrected instruction:

```dockerfile
COPY requirements.txt .
```

After correcting the Dockerfile, the image built successfully:

```bash
docker build -t bethel-app:v2 .
```

**Important lesson:** Updating a base image does not automatically guarantee that all vulnerabilities have been removed. Always scan the rebuilt image.

---

# 4. DOCKER IMAGE VULNERABILITY SCANNING WITH TRIVY

### Introduction

Trivy is an open-source security scanner used to identify vulnerabilities and other security issues in container images, filesystems, repositories and configuration files.

It helps DevOps engineers identify potentially vulnerable software packages before deploying applications.

### Installing and checking Trivy

We checked the installed version using:

```bash
trivy --version
```

The installed version shown in the terminal was:

```text
Version: 0.76.1
```

### Important Trivy command

To scan a Docker image:

```bash
trivy image bethel-app:v1
```

This scans the image named `bethel-app:v1`.

**Note:** The correct Trivy subcommand is `image`, not `images`.

### Scan only HIGH and CRITICAL vulnerabilities

```bash
trivy image --severity HIGH,CRITICAL bethel-app:v2
```

This filters the scan results to show HIGH and CRITICAL vulnerabilities.

### Ignore vulnerabilities without available fixes

```bash
trivy image --severity HIGH,CRITICAL --ignore-unfixed bethel-app:v2
```

This hides vulnerabilities for which Trivy does not identify an available fix.

It does not repair the vulnerabilities.

### Generate a JSON report

```bash
trivy image --format json --output result.json bethel-app:v2
```

This saves the scan result in JSON format.

### Generate a CycloneDX report

```bash
trivy image --format cyclonedx --output result.cdx bethel-app:v2
```

This generates a software bill of materials (SBOM) in CycloneDX format.

---

# 5. UNDERSTANDING OUR TRIVY SCAN RESULTS

### First scan: bethel-app:v1

The scan identified the operating system as Debian 13.8.

One report displayed the following results:

| Severity | Findings |
|---|---:|
| UNKNOWN | 29 |
| LOW | 68 |
| MEDIUM | 83 |
| HIGH | 53 |
| CRITICAL | 0 |
| **TOTAL** | **233** |

A later report showed 53 HIGH vulnerabilities and zero CRITICAL vulnerabilities.

### Second scan: bethel-app:v2

After pulling the newer Python base image and rebuilding the application, we scanned it again.

Command:

```bash
trivy image --severity HIGH,CRITICAL bethel-app:v2
```

The report showed:

| Severity | Findings |
|---|---:|
| HIGH | 53 |
| CRITICAL | 0 |
| **TOTAL** | **53** |

The scan identified Debian operating-system packages, including:

- bsdutils
- dpkg
- libacl1
- libblkid1

Some Python package entries showed zero vulnerabilities.

### What did we learn?

Updating the Python base image and rebuilding the application did not reduce the reported HIGH vulnerability count in our captured results.

This means we still need to investigate the affected Debian packages.

We must not assume that a successful Docker build means the image is secure.

---

# 6. TROUBLESHOOTING AND ERRORS CORRECTED

### Error 1: Incorrect Trivy command

Incorrect:

```bash
trivy images
```

Correct:

```bash
trivy image bethel-app:v2
```

### Error 2: Docker image pull network failure

The first attempts to pull the Python image failed with an IPv6 network error.

We tested connectivity using:

```bash
ping -c 4 google.com
```

The ping test succeeded, and a later image pull also succeeded.

The exact cause of the initial pull failure was not established.

### Error 3: Dockerfile COPY instruction

Incorrect:

```dockerfile
COPY requirements.txt
```

Correct:

```dockerfile
COPY requirements.txt .
```

The corrected Dockerfile built successfully.

### Error 4: Docker Registry HTTP 401

A registry HTTP request returned:

```text
HTTP/2 401
```

This can occur when a registry endpoint requires authentication. It does not, by itself, mean Docker Hub is unavailable.

The later successful `docker pull` confirmed that the image could be downloaded.

---

# 7. IMPORTANT SECURITY LESSONS

From these practicals, we learned that:

1. Docker images should be scanned before deployment.
2. Base images should be maintained and updated.
3. Applications should run as non-root users whenever practical.
4. Unnecessary privileges should be removed.
5. Public repositories should never contain confidential credentials.
6. Vulnerability reports should be investigated, not ignored.
7. Images should be rebuilt after relevant security updates.
8. A new scan should be performed after remediation.
9. A successful image build does not mean the image is free from vulnerabilities.
10. Security is an ongoing process, not a one-time activity.

---

### Deferred practicals

- [ ] Investigate and remediate the 53 HIGH vulnerabilities.
- [ ] Update affected operating-system packages where fixes are available.
- [ ] Rebuild the image after remediation.
- [ ] Run Trivy again and compare the results.
- [ ] Verify that unnecessary Linux capabilities have been dropped from a running container.

**Progress note:** Vulnerability scanning was completed, but vulnerability remediation remains unfinished. We will revisit it after further study.

---

# 9. REVISION QUESTIONS

1. What is Docker Hub?
2. What is the difference between `docker push` and `docker pull`?
3. Why should we avoid running applications as root inside containers?
4. What does the Dockerfile `USER` instruction do?
5. What is a Docker base image?
6. Why should base images be updated?
7. What is Trivy?
8. What is the difference between HIGH and CRITICAL vulnerabilities?
9. What does `--ignore-unfixed` do?
10. Why should we scan an image again after updating its packages?

---

## CONCLUSION

This practical session introduced important Docker security practices, including registry management, non-root container execution, base-image updates and vulnerability scanning.

We successfully authenticated with Docker Hub, pushed and pulled an application image, created a non-root user in our Dockerfile, updated the Python base image and built a new application image.

We also installed Trivy and scanned our application images. The scan revealed HIGH vulnerabilities that require further investigation.

The major lesson is that building and deploying containers is not enough. A responsible DevOps engineer must also consider image security, package maintenance, access privileges and continuous vulnerability assessment.