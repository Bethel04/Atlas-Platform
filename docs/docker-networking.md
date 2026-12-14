# PROJECT ATLAS — DEVOPS CURRICULUM
# WEEK 9: DOCKER FUNDAMENTALS
## WEDNESDAY: DOCKER NETWORKING FUNDAMENTALS

---

## 1. Introduction

Docker networking is the system that allows Docker containers to communicate with one another, communicate with the host machine, and access external networks.

In real-world applications, different services are often placed in separate containers.

For example, the Atlas application may have:

- A Flask application container.
- A PostgreSQL database container.
- An Nginx web server container.

These containers need to communicate for the application to work properly.

Docker networking provides the connection that makes this possible.

### Learning objectives

At the end of this lesson, I should be able to:

1. Explain Docker networking.
2. Identify the major Docker network drivers.
3. Explain the bridge network.
4. Differentiate between the default bridge and user-defined bridge.
5. Create and inspect Docker networks.
6. Connect containers to the same network.
7. Test communication between containers.
8. Explain Docker DNS and container-name resolution.
9. Troubleshoot basic Docker networking problems.

---

## 2. What is a Docker network?

A Docker network is a virtual network that connects containers and enables them to exchange information.

Think of a Docker network like a communication system connecting different departments in an organisation.

For example:

- The Flask application is one department.
- PostgreSQL is another department.
- Nginx is another department.

Although they operate separately, they need to communicate.

Docker networking provides this communication channel.

### Why do we need Docker networking?

Docker networking is important because:

- Applications need to communicate with databases.
- Web servers need to communicate with application servers.
- Containers may need access to external services.
- Different containers can communicate without running inside one container.
- Services can be organised into separate containers while remaining connected.

---

## 3. Types of Docker network drivers

Docker supports different network drivers. Each driver serves a different networking purpose.

### A. Bridge network

A bridge network connects containers on the same Docker host.

It is commonly used when containers running on one machine need to communicate.

There are two important bridge network arrangements:

**Default bridge network**

Docker creates a default bridge network automatically. Containers attached to it can communicate using IP addresses, but automatic container-name DNS resolution is not provided in the same way as on user-defined bridge networks.

**User-defined bridge network**

This is a bridge network created by the Docker user.

It provides automatic DNS resolution, allowing containers to communicate using their container names.

This is the type we practised on Wednesday.

### B. Host network

The host network allows a container to share the host machine's network namespace.

This means the container uses the host's networking directly rather than receiving its own separate network namespace.

### C. None network

The none network disables normal external networking for a container.

It is useful when a container does not need network connectivity.

### D. Overlay network

An overlay network connects containers across multiple Docker hosts.

It is commonly associated with multi-host container environments and Docker Swarm.

---

## 4. Default bridge vs user-defined bridge

| Feature | Default bridge | User-defined bridge |
|---|---|---|
| Created automatically | Yes | No |
| Created manually | Not necessary | Yes |
| Container-name DNS resolution | Not provided by default | Supported |
| Container isolation | Yes | Yes |
| Suitable for organised application networking | Less flexible | More flexible |

### Important lesson

For communication between containers in an organised application environment, a user-defined bridge network is generally preferred.

---

## 5. IP addresses and container names

Every container connected to a Docker network receives an IP address on that network.

For example, our practical showed:

`172.18.0.2`

This was the IP address assigned to the target container during the exercise.

However, container IP addresses can change when containers are recreated or their network connections change.

This is why using container names is generally more reliable.

For example:

Instead of communicating with:

`172.18.0.2`

A container can communicate with:

`atlas-network-test`

Docker's embedded DNS service resolves the container name to its current network IP address.

### Key difference

- IP address: identifies the container's network address.
- Container name: provides a convenient name that Docker can resolve on a user-defined network.

---

## 6. Practical implementation — Project Atlas

### Practical objective

Create a user-defined Docker bridge network and connect two containers to it.

We will use:

- Network: `atlas-network`
- Target container: `atlas-network-test`
- Client container: `atlas-client`
- Image: `atlas-docker-practice:v1`
- Alpine image: `alpine`

### Step 1: List existing Docker networks

Command:

```bash
docker network ls
```

Explanation:

- `docker`: communicates with the Docker engine.
- `network`: selects Docker's networking commands.
- `ls`: lists available networks.

The output showed several networks, including:

`atlas-network`

This confirmed that the network was available.

### Step 2: Create a user-defined bridge network

Command:

```bash
docker network create atlas-network
```

Explanation:

- `docker network`: accesses Docker networking functions.
- `create`: creates a new network.
- `atlas-network`: gives the network its name.

Note: This command is needed only when the network does not already exist. Do not recreate an existing network unnecessarily.

### Step 3: Inspect the network

Command:

```bash
docker network inspect atlas-network
```

This command displays detailed information about the selected network.

Important information includes:

- Network name.
- Network ID.
- Driver.
- Subnet.
- Gateway.
- Connected containers.
- Container IP addresses.

Our practical showed:

- Network name: `atlas-network`
- Driver: `bridge`
- Subnet: `172.18.0.0/16`
- Gateway: `172.18.0.1`

The target container later appeared with IP address `172.18.0.2`.

### Step 4: Run the target container

Command:

```bash
docker run -d --name atlas-network-test --network atlas-network -p 5002:5000 atlas-docker-practice:v1
```

Explanation of each argument:

- `docker run`: creates and starts a container.
- `-d`: runs the container in detached mode, in the background.
- `--name atlas-network-test`: gives the container a name.
- `--network atlas-network`: connects it to our user-defined network.
- `-p 5002:5000`: maps host port 5002 to container port 5000.
- `atlas-docker-practice:v1`: specifies the image used to create the container.

Why did we use port 5002?

Our earlier practical already used other host ports. Port 5002 was selected for this networking test.

The Flask application listens on port 5000 inside the container.

### Step 5: Start the client container

Command:

```bash
docker run -it --name atlas-client --network atlas-network alpine sh
```

Explanation:

- `docker run`: creates and starts a container.
- `-it`: provides an interactive terminal.
- `--name atlas-client`: names the container.
- `--network atlas-network`: connects it to the same network.
- `alpine`: selects the Alpine Linux image.
- `sh`: starts the shell inside the container.

After running the command, the terminal displayed:

`/ #`

This indicated that we were inside the Alpine container.

### What is Alpine Linux?

Alpine Linux is a lightweight Linux distribution commonly used for small Docker images and testing.

It was useful here because we needed a small container from which to test network communication.

---

## 7. Testing communication using an IP address

Inside the Alpine container, we ran:

```bash
ping -c 4 172.18.0.2
```

Explanation:

- `ping`: tests whether another network destination responds.
- `-c 4`: sends four packets.
- `172.18.0.2`: the target container's IP address.

### Actual result

```text
4 packets transmitted,
4 packets received,
0% packet loss
```

Interpretation:

The client container successfully communicated with the target container using its IP address.

This confirmed that both containers could communicate over the same Docker network.

---

## 8. Testing communication using a container name

Next, we tested Docker's DNS resolution.

Command:

```bash
ping -c 4 atlas-network-test
```

Instead of entering an IP address, we used the target container's name.

### Actual result

```text
PING atlas-network-test (172.18.0.2)
64 bytes from 172.18.0.2
```

The final statistics showed:

```text
4 packets transmitted,
4 packets received,
0% packet loss
```

### What happened?

Docker resolved the name `atlas-network-test` to the address `172.18.0.2`.

The client then communicated with the target container successfully.

This demonstrated automatic DNS resolution on our user-defined bridge network.

### Important conclusion

Container names are generally preferable to hard-coded IP addresses when connecting services on a user-defined Docker network.

---

## 9. Understanding the terminal prompt

While running the Alpine container, our terminal showed:

`/ #`

This was different from the normal Ubuntu prompt:

`bethel@hp-HP-EliteBook-840-G4:~$`

The difference:

- `/ #` means we are inside the Alpine container.
- `bethel@...$` means we are back in the Ubuntu host terminal.

To leave the Alpine shell, we used:

```bash
exit
```

An initial typing mistake produced:

```text
sh: eixt: not found
```

This happened because `eixt` was misspelled.

Correcting it to `exit` returned us to Ubuntu.

---

## 10. Verifying the containers

After leaving Alpine, we ran:

```bash
docker ps -a
```

Explanation:

- `docker`: Docker command-line interface.
- `ps`: displays containers.
- `-a`: includes stopped containers, not just running ones.

Our screenshot showed:

- `atlas-network-test` — running.
- `atlas-client` — stopped after leaving the interactive shell.
- `atlas-docker-practice` — the earlier application container, also listed.

The target container remained running.

The client container stopping after the interactive session ended was expected.

---

## 11. Errors and troubleshooting lessons

### Error 1: Invalid Docker command format

We initially entered an incomplete command using a line-continuation character.

Docker returned:

`docker: invalid reference format`

Lesson:

A backslash (`\`) at the end of a line tells the shell that the command continues on the next line. It must be used correctly.

When unsure, enter the command on one line.

### Error 2: Typing mistake inside Alpine

We typed:

`eixt`

The shell returned:

`sh: eixt: not found`

Correction:

```bash
exit
```

Lesson:

Linux commands must be typed correctly. A misspelled command will not be recognised.

### Error 3: Understanding container IP addresses

We initially tested communication using the IP address.

The test succeeded, but IP addresses may change.

We then tested communication using the container name.

Lesson:

Use Docker's DNS-based container-name resolution on user-defined networks rather than depending on fixed container IP addresses.

---

## 12. Docker networking architecture

Our practical can be represented as follows:

```text
                 Ubuntu Host
                      |
              Docker Engine
                      |
              atlas-network
                (bridge)
                 /      \
                /        \
       atlas-client    atlas-network-test
          Alpine          Flask App
             |                |
             |                |
             +---- Ping ------+
                  by IP
                    and
               container name
```

The two containers were connected to the same user-defined bridge network.

The client communicated with the target using both its IP address and its container name.

---

## 13. Application to the Atlas project

In a real deployment, Atlas will have different services running in separate containers.

For example:

```text
             Atlas Network
             (bridge network)
                    |
          ---------------------
          |         |         |
        Nginx      Flask   PostgreSQL
       Container  Container Container
```

The services will communicate through their Docker network.

Examples:

- Nginx forwards requests to the Flask application.
- Flask communicates with PostgreSQL.
- PostgreSQL stores application data.

The purpose of separating services is to make the application easier to manage, maintain and scale.

This is the foundation for our upcoming Docker Compose practical.

---

## 14. Important commands for revision

| Command | Purpose |
|---|---|
| `docker network ls` | Lists Docker networks |
| `docker network create NAME` | Creates a network |
| `docker network inspect NAME` | Displays network details |
| `docker run --network NAME IMAGE` | Connects a new container to a network |
| `docker ps` | Lists running containers |
| `docker ps -a` | Lists all containers |
| `ping -c 4 IP` | Tests communication using an IP |
| `ping -c 4 CONTAINER_NAME` | Tests communication using a container name |
| `exit` | Leaves the current shell |

---

## 15. Assessment questions

Answer these questions in your own words before marking Wednesday complete.

1. What is Docker networking?
2. Why do we need Docker networks?
3. What is the difference between the default bridge and a user-defined bridge?
4. What does the `--network` option do?
5. Why did we use Alpine Linux in our practical?
6. Explain the command `docker run -it --name atlas-client --network atlas-network alpine sh`.
7. What does `-c 4` mean in the ping command?
8. Why is using a container name often better than using a fixed IP address?
9. What is Docker DNS resolution?
10. What happened when we ran `ping -c 4 atlas-network-test`?
11. What is the purpose of `docker network inspect`?
12. In the Atlas application, why would Flask and PostgreSQL need to communicate?

---

## 16. Practical challenge

Without copying the previous commands immediately, explain how you would:

1. Create a Docker network called `my-test-network`.
2. Start two containers on that network.
3. Enter one of the containers.
4. Ping the second container using its name.
5. Explain what successful ping results mean.

---

## 17. Conclusion

Wednesday's practical introduced Docker networking and demonstrated how containers communicate through a user-defined bridge network.

We created and inspected a Docker network, connected two containers to it, and tested communication using both an IP address and a container name.

Both tests returned four successful responses with zero packet loss.

The most important lesson was that containers connected to the same user-defined bridge network can communicate using Docker's automatic DNS resolution.

This knowledge prepares us for connecting the Atlas application, PostgreSQL database and Nginx service in a multi-container environment.

**End of Week 9 — Wednesday: Docker Networking Fundamentals.**
