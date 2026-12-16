# PROJECT ATLAS
## WEEK 9 — THURSDAY
# DOCKER VOLUMES: PERSISTENT STORAGE

## 1. Introduction to Docker Volumes

Docker containers are designed to be replaceable. You can stop, remove, or recreate a container without necessarily affecting the application image.

However, there is a problem: data stored only in a container's writable layer is removed when that container is deleted.

Imagine running a PostgreSQL database inside a Docker container. You create databases, tables, and records. Later, you remove the container and create another one.

Without persistent storage, the database files stored in the old container's writable layer are lost.

This is why Docker volumes are important.

**A Docker volume is a storage mechanism managed by Docker that allows data to exist independently of a container's lifecycle.**

Even if a container is removed, the volume and its data can remain available for another container to use.

## 2. Why Do We Need Docker Volumes?

Docker volumes are useful because:

1. They preserve important application data.
2. They allow data to survive container removal.
3. They make it possible to recreate containers without losing stored data.
4. They can be shared between multiple containers.
5. They make database storage easier to manage.
6. They support backup and migration workflows.

### Example using Project Atlas

Project Atlas uses PostgreSQL as its database.

The PostgreSQL container stores information belonging to the Atlas application.

If the database data exists only inside the container and that container is removed, the data may be lost.

By attaching a Docker volume to PostgreSQL's data directory, the database files are stored independently of the container's writable layer.

This means we can replace the PostgreSQL container and attach the same volume to a new container.

## 3. Container Storage vs Docker Volume

There are two important concepts to distinguish.

### A. Container writable layer

This is the writable storage layer belonging to an individual container.

Files written here are associated with that container.

When the container is removed, its writable layer is removed too.

### B. Docker volume

A Docker volume is managed separately by Docker.

It can be mounted into a container when the container is created.

When the container is removed, the volume normally remains until someone explicitly removes it.

### Comparison

| Container writable layer | Docker volume |
|---|---|
| Belongs to a container | Managed independently by Docker |
| Removed with the container | Normally remains after container removal |
| Not suitable as the only storage for important database data | Suitable for persistent database data |
| Tied to the container lifecycle | Has its own lifecycle |

## 4. Understanding Docker Volume Types

### A. Named volumes

A named volume has a name that you choose.

Example:

`atlas-practice-data`

You can refer to this volume whenever you create another container.

Named volumes are useful for PostgreSQL databases because you can attach the same volume to a replacement container.

### B. Anonymous volumes

An anonymous volume is created without a name chosen by the user.

Docker assigns it a unique identifier.

For example, Docker may generate a long identifier similar to the first volume displayed when you ran `docker volume ls`.

Anonymous volumes can also persist beyond container removal, unless removed through applicable automatic cleanup behaviour such as `--rm`.

### C. Bind mounts

A bind mount connects a specific directory or file on your host machine to a location inside a container.

For example:

`/home/bethel/project:/app`

Here:

- `/home/bethel/project` is a directory on the Ubuntu host.
- `/app` is a directory inside the container.

Bind mounts are useful when you want to edit files on your host and see those changes inside the container.

### Difference between named volumes and bind mounts

| Named volume | Bind mount |
|---|---|
| Managed by Docker | Uses a host path you choose |
| Docker controls its storage location | You control the host directory |
| Useful for database data | Useful for source code and configuration files |
| Managed with Docker volume commands | Managed using normal host filesystem tools |

**Important:** For persistent database storage in Project Atlas, we will focus on named volumes.

## 5. Important Docker Volume Commands

### Command 1: List existing volumes

`docker volume ls`

Purpose: Displays all Docker volumes on your machine.

You already executed this command successfully.

### Command 2: Create a named volume

`docker volume create atlas-practice-data`

Explanation:

- `docker` — communicates with Docker.
- `volume` — selects volume management.
- `create` — creates a new volume.
- `atlas-practice-data` — the name we choose.

Expected output:

`atlas-practice-data`

This command creates a new volume without modifying your existing Atlas database volumes.

### Command 3: Inspect a volume

`docker volume inspect atlas-practice-data`

Purpose: Displays detailed information about the volume.

You can see:

- Name
- Driver
- Mountpoint
- Creation information
- Other volume metadata

The mountpoint is the location where Docker stores the volume's data on the host.

### Command 4: Remove a volume

`docker volume rm atlas-practice-data`

This deletes the volume and its stored data.

Only remove a volume when you are certain it is no longer needed and no container is using it.

Never run this against your existing Atlas database volumes during this lesson.

### Command 5: Remove unused volumes

`docker volume prune`

This removes unused volumes according to Docker's cleanup rules.

**Warning:** Do not use this command casually. An unused volume may still contain important database data.

## 6. How to Attach a Volume to a Container

Creating a volume alone does not mean a container is using it.

We must mount it into a directory inside the container.

There are two common ways to do this.

### Method A: Using -v

General format:

`docker run -v volume_name:container_path image_name`

Example:

`docker run -d --name volume-test -v atlas-practice-data:/data nginx`

Explanation:

- `docker run` — creates and starts a container.
- `-d` — runs the container in the background.
- `--name volume-test` — names the container.
- `-v` — mounts a volume.
- `atlas-practice-data` — the named volume.
- `/data` — the mount location inside the container.
- `nginx` — the image used to create the container.

### Method B: Using --mount

Example:

`docker run -d --name volume-test --mount type=volume,source=atlas-practice-data,target=/data nginx`

Explanation:

- `--mount` — specifies a mount.
- `type=volume` — tells Docker that this is a volume mount.
- `source=atlas-practice-data` — identifies the volume.
- `target=/data` — specifies where it will appear inside the container.

The `--mount` method is more explicit and is generally preferred in Docker documentation.

## 7. Practical Lab: Create Your First Docker Volume

We will use a separate practice volume.

We will not modify any of your existing Atlas database volumes.

### Step 1: Create the volume

Run:

`docker volume create atlas-practice-data`

Expected output:

`atlas-practice-data`

What happened?

You created a named volume managed by Docker.

### Step 2: Confirm that it exists

Run:

`docker volume ls`

Look for:

`atlas-practice-data`

### Step 3: Inspect the volume

Run:

`docker volume inspect atlas-practice-data`

Study the output.

Pay attention to:

- Name
- Driver
- Mountpoint

### Step 4: Create a test container using the volume

Run:

`docker run -d --name volume-test --mount type=volume,source=atlas-practice-data,target=/data nginx`

This creates an Nginx container and attaches your practice volume to `/data`.

### Step 5: Create a file inside the mounted volume

Run:

`docker exec volume-test sh -c "echo 'Atlas persistent storage test' > /data/atlas.txt"`

Explanation:

- `docker exec` — executes a command inside an existing container.
- `volume-test` — identifies the container.
- `sh -c` — runs the supplied shell command.
- `echo` — prints the text.
- `>` — redirects the text into a file.
- `/data/atlas.txt` — the file created inside the mounted volume.

### Step 6: Confirm that the file exists

Run:

`docker exec volume-test cat /data/atlas.txt`

Expected output:

`Atlas persistent storage test`

This confirms that the file was written successfully.

### Step 7: Remove the container

Run:

`docker rm -f volume-test`

This removes the practice container.

It does not normally remove the named volume.

### Step 8: Create a new container using the same volume

Run:

`docker run -d --name volume-test-new --mount type=volume,source=atlas-practice-data,target=/data nginx`

This creates a new container and mounts the same volume.

### Step 9: Check whether the file survived

Run:

`docker exec volume-test-new cat /data/atlas.txt`

Expected output:

`Atlas persistent storage test`

If you see this output, congratulations!

You have successfully demonstrated that data can survive the removal of the container that originally created it.

This is the central practical lesson of Docker volumes.

## 8. Applying Docker Volumes to Project Atlas PostgreSQL

Project Atlas uses PostgreSQL.

The database must retain its information even when its container is replaced.

A named volume can provide persistent storage.

For example, a PostgreSQL service can use a named volume in Docker Compose.

Conceptually:

```yaml
services:
  db:
    image: postgres:18
    volumes:
      - atlas_db_data:/var/lib/postgresql

volumes:
  atlas_db_data:
```

Explanation:

- `services` defines application services.
- `db` identifies the PostgreSQL service.
- `image` specifies the PostgreSQL image.
- `volumes` attaches persistent storage.
- `atlas_db_data` is the named volume.
- `/var/lib/postgresql` is the PostgreSQL 18 data parent directory used in the current official image guidance.

**Important:** PostgreSQL 18 changed its default data-directory layout compared with older image versions. Always match the mount destination to the image version and its documented `PGDATA` configuration.

This is an illustration of how volumes work in Compose. We will study the full Compose configuration in Week 10, not today.

## 9. Important Differences to Remember

### Docker image vs container vs volume

| Item | Purpose |
|---|---|
| Image | Template used to create containers |
| Container | Running or stopped instance of an image |
| Volume | Persistent storage for data |

Example:

- Image: `postgres:18`
- Container: `atlas-db`
- Volume: `atlas_db_data`

A PostgreSQL image creates a container. The container runs PostgreSQL. The volume stores its database files.

### Does deleting a container delete its volume?

Normally, no.

A named volume remains available after its container is removed.

### Can two containers use one volume?

Yes. Multiple containers can mount the same volume, although applications must handle concurrent access correctly.

### Does a volume replace a database backup?

No.

A volume protects data against container replacement, but it is not a complete backup strategy.

You should still maintain database backups and test restoration.

## 10. Common Mistakes

1. Creating a volume but forgetting to mount it into the container.
2. Mounting the volume at the wrong directory.
3. Confusing a named volume with a bind mount.
4. Assuming removing a container automatically removes every volume.
5. Running `docker volume prune` without checking what might be removed.
6. Assuming a persistent volume is the same as a database backup.
7. Accidentally mounting an empty volume over a directory containing important files.

## 11. Practical Revision Commands

```bash
# List volumes
docker volume ls

# Create a named volume
docker volume create atlas-practice-data

# Inspect a volume
docker volume inspect atlas-practice-data

# Run a container with a volume
docker run -d --name volume-test \
  --mount type=volume,source=atlas-practice-data,target=/data nginx

# Write a file
docker exec volume-test sh -c \
  "echo 'Atlas persistent storage test' > /data/atlas.txt"

# Read the file
docker exec volume-test cat /data/atlas.txt

# Remove the container
docker rm -f volume-test

# Remove a volume only when it is safe and no longer needed
docker volume rm atlas-practice-data
```

## 12. Learning Objectives

By the end of this lesson, you should be able to:

1. Explain what Docker volumes are.
2. Explain why persistent storage is important.
3. Distinguish container writable storage from volumes.
4. Differentiate named volumes, anonymous volumes, and bind mounts.
5. Create a Docker volume.
6. List and inspect Docker volumes.
7. Mount a volume into a container.
8. Demonstrate that data survives container removal.
9. Explain how volumes support PostgreSQL in Project Atlas.

## 13. Final Assessment

Answer these questions in your own words.

1. What is a Docker volume?
2. Why is it dangerous to store important PostgreSQL data only inside a container's writable layer?
3. What is the difference between a named volume and an anonymous volume?
4. What is a bind mount?
5. Which command creates a Docker volume?
6. What does `docker volume inspect` do?
7. In `atlas-practice-data:/data`, what does each side of the colon represent?
8. What happens to a named volume when its container is removed?
9. Can two containers use the same named volume?
10. Why should Project Atlas PostgreSQL use persistent storage?

### Practical Assessment

Create a named volume called `atlas-practice-data`.

Attach it to a test container, create a file inside it, remove the container, and create another container using the same volume.

Prove that the file is still available.

Do not use or delete the existing Atlas database volumes.

## 14. Completion Criteria

Thursday will only be marked complete when:

- You understand the theory.
- You can explain the difference between volumes and container storage.
- You successfully create and inspect a named volume.
- You successfully mount it into a container.
- You remove the first container and recover the test file from a new container.
- You pass the final assessment.

**NEXT: WEEK 9, FRIDAY — PROJECT DAY**

Build a Dockerfile for the Atlas application, build and run it locally, and confirm that it serves requests.

We will not move to Friday until Thursday's practical and assessment are completed.
