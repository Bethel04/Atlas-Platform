# Atlas VM Hardening

# 1. Introduction to Server Hardening
# 2. Why We Avoid Using the Root Account for Routine Administration
# 3. UFW Firewall Configuration
# 4. Practical Verification of Ufw
# 5. SSH (Secure Shell) and Key-Based Authentication
# 6.INSTALLING AND CONFIGURING NGINX AS A REVERSE PROXY

## 1. Introduction to Server Hardening

### What is server hardening?

Server hardening is the process of improving a server's security by reducing unnecessary access, permissions and security risks.

A server is a computer that provides services or resources to other computers. For example, our Atlas Ubuntu machine runs a web application that users can access through a browser.

Hardening helps protect:
- The operating system.
- Application files and data.
- User accounts.
- Network services.
- Information stored on the server.

The goal is to make it more difficult for unauthorised people to access or damage the system.

## 2. Why We Avoid Using the Root Account for Routine Administration

### What is root?

Root is the superuser account in Linux. It has unrestricted administrative privileges and can perform almost any operation on the system.

For example, root can:
- Install and remove software.
- Create and delete user accounts.
- Modify system configuration files.
- Change file permissions.
- Stop important system services.

### Why is using root for everything dangerous?

There are two major risks:

**1. Security compromise**

If an attacker gains access to the root account, the attacker can obtain extensive control over the server.

**2. Human error**

A system administrator can accidentally execute a destructive command and delete important system files or damage the operating system.

### What is the principle of least privilege?

The principle of least privilege means giving a user or application only the permissions required to perform its assigned responsibilities.

For Atlas, we use a dedicated deployment account instead of performing all routine application-management tasks as root.

When administrative operations are necessary, specific privileges can be requested using `sudo`.

## 3. UFW Firewall Configuration

### 3.1 What is a firewall?

A firewall is a security system that controls network traffic entering or leaving a computer or server.

Think of it as a security guard at the entrance of a building. It checks which connections are allowed to enter and which should be blocked.

In Linux, Ubuntu provides a firewall management tool called UFW.

### What is UFW?

UFW stands for **Uncomplicated Firewall**.

It provides a simpler way to manage firewall rules on Ubuntu without having to write complex firewall configurations manually.

### 3.2 Checking the firewall status

We used:

```bash
sudo ufw status verbose
```

**Understanding each part:**

- `sudo`: Runs a command with administrative privileges. Firewall configuration requires these privileges.
- `ufw`: Opens the Uncomplicated Firewall management tool.
- `status`: Requests information about the current firewall state and its rules.
- `verbose`: Displays additional information, including default policies and logging settings.

**Important terms in the output:**

- `Status: active`: The firewall is enabled and enforcing its rules.
- `Logging: on`: Firewall events are being logged.
- `Default: deny (incoming)`: Incoming connections are blocked unless an appropriate rule allows them.
- `Default: allow (outgoing)`: Outgoing connections are allowed by default.
- `deny (routed)`: Forwarded network traffic is denied by default.

### 3.3 Understanding ports and firewall rules

A network port is a numbered communication endpoint used by a service or application.

For example, a web server commonly uses port 80 for HTTP traffic, while SSH commonly uses port 22.

The following ports were found in our original firewall configuration:

| Port | Service | Purpose |
|---|---|---|
| 22 | SSH | Remote server administration |
| 5000 | Atlas application | Application development/server access |
| 80 | HTTP | Web traffic handled by Nginx |

The firewall initially allowed incoming connections on all three ports.

### 3.4 Inspecting listening network services

We used:

```bash
sudo ss -tulpn
```

**What is `ss`?**

`ss` stands for socket statistics. It is a Linux command used to inspect network sockets and connections.

A socket is an endpoint through which applications communicate over a network.

**Understanding the command options:**

- `sudo`: Allows us to see process information that may require administrative privileges.
- `ss`: Displays socket information.
- `-t`: Displays TCP sockets.
- `-u`: Displays UDP sockets.
- `-l`: Displays listening sockets.
- `-p`: Displays the processes using the sockets.
- `-n`: Displays numerical addresses and port numbers instead of resolving service names.

**Important terms:**

- `LISTEN`: A service is waiting for incoming TCP connections.
- `UNCONN`: A UDP socket is not connected to a specific remote endpoint.
- `127.0.0.1`: The loopback address, also called localhost. It refers to the same computer.
- `0.0.0.0`: Means a service is listening on all available IPv4 network interfaces.
- `[::]`: Means a service is listening on all available IPv6 network interfaces.

### 3.5 Important findings from Atlas

The inspection showed the following:

| Service | Listening address | Explanation |
|---|---|---|
| Nginx | `0.0.0.0:80` | Accepts HTTP connections through all IPv4 interfaces |
| SSH | `0.0.0.0:22` | Accepts SSH connections through all IPv4 interfaces |
| Gunicorn | `127.0.0.1:5000` | Application server listens only on localhost |
| PostgreSQL | `127.0.0.1:5432` | Database listens only on localhost |

**What is Gunicorn?**

Gunicorn is a Python application server used to run Python web applications, including Flask applications.

**What is PostgreSQL?**

PostgreSQL is a relational database management system used to store and manage structured application data.

**Why is localhost important?**

When Gunicorn listens on `127.0.0.1:5000`, it accepts connections from the same machine rather than directly accepting connections through its external network interfaces.

This is useful because Nginx can communicate with Gunicorn locally without requiring the application port to be publicly exposed.

### 3.6 Understanding the Atlas reverse proxy

A reverse proxy is a server that receives requests from clients and forwards those requests to another server or application.

In Atlas, Nginx acts as the reverse proxy.

The request flow is:

1. A client sends an HTTP request to Nginx.
2. Nginx receives the request on port 80.
3. Nginx forwards the request to Gunicorn on `127.0.0.1:5000`.
4. Gunicorn processes the request through the Atlas application.
5. The response travels back through Nginx to the client.

This arrangement allows clients to communicate with the application through Nginx rather than accessing Gunicorn directly.

### 3.7 Testing the Nginx reverse proxy

We used:

```bash
curl -i http://127.0.0.1
```

**What is curl?**

`curl` is a command-line tool used to send requests to servers and receive their responses.

It is useful for testing websites, APIs and network services without opening a web browser.

**Understanding each part:**

- `curl`: Runs the command-line request tool.
- `-i`: Includes the HTTP response headers in the output.
- `http://`: Specifies the HTTP communication protocol.
- `127.0.0.1`: Sends the request to the local machine.
- No port is specified, so HTTP uses its default port, 80.

**Observed result:**

```text
HTTP/1.1 200 OK
Server: nginx/1.28.3 (Ubuntu)
Content-Type: application/json
Content-Length: 42
Connection: keep-alive

{"message":"Atlas Notes API is running"}
```

**Understanding the response:**

- `HTTP/1.1 200 OK`: The server successfully processed the HTTP request.
- `Server: nginx/1.28.3`: Identifies Nginx as the responding web server.
- `Content-Type: application/json`: Indicates that the response body contains JSON data.
- `Content-Length: 42`: Indicates the size of the response body in bytes.
- `Connection: keep-alive`: Indicates that the connection can remain open for additional communication.

**Result:** The successful response confirms that Nginx is serving the Atlas API response through the local HTTP endpoint.

### 3.8 Removing unnecessary public access to port 5000

Our socket inspection showed that Gunicorn was listening on `127.0.0.1:5000`.

This means the application was already configured to accept connections through localhost.

However, UFW still had rules allowing incoming traffic to port 5000.

Since external clients should access the application through Nginx, we removed those unnecessary firewall allowances.

We used:

```bash
sudo ufw delete allow 5000
```

**Understanding each part:**

- `sudo`: Executes the firewall operation with administrative privileges.
- `ufw`: Opens the firewall management tool.
- `delete`: Requests removal of an existing firewall rule.
- `allow`: Identifies the type of rule to remove.
- `5000`: Identifies the application port.

**Observed result:**

```text
Rule deleted
Rule deleted (v6)
```

The first message confirms removal of the IPv4 rule, while the second confirms removal of the IPv6 rule.

**Security outcome:**

The public firewall allowances for port 5000 were removed. Nginx remains the intended external entry point for the Atlas application.

The SSH and HTTP rules are retained so that server administration and web access can continue.

## 4. Practical Verification of Ufw

After changing firewall rules, we must inspect the configuration again to confirm that the intended rules remain.

Command:

```bash
sudo ufw status numbered
```

**Understanding the command:**

- `sudo`: Requests administrative privileges.
- `ufw`: Manages the firewall.
- `status`: Displays the firewall state and rules.
- `numbered`: Displays each rule with a number, making individual rules easier to identify.

We expect the firewall to remain active, with SSH and HTTP access allowed and the previous port 5000 allowances removed.

## 5. Key Lessons Learned

By completing this practical exercise, we learned:

1. Why server hardening is important.
2. Why routine administration should avoid unrestricted root access.
3. What a firewall does and how UFW manages network traffic.
4. How to inspect listening services using `ss`.
5. The difference between localhost and all-interface listening addresses.
6. How Nginx acts as a reverse proxy for a Gunicorn application.
7. How to test an HTTP endpoint using `curl`.
8. How to remove unnecessary firewall rules.

**Atlas security principle:** Expose only the network services that need to be reachable, and keep internal application services restricted whenever possible.

### 4.1 Verified Firewall Configuration

After removing the port 5000 rules, we executed:

```bash
sudo ufw status
```

The firewall returned the following configuration:

| Rule | Action | Source |
|---|---|---|
| OpenSSH | ALLOW IN | Anywhere |
| 80/tcp | ALLOW IN | Anywhere |
| OpenSSH (v6) | ALLOW IN | Anywhere (v6) |
| 80/tcp (v6) | ALLOW IN | Anywhere (v6) |

**Verification result:**

- UFW remained active.
- SSH access was retained for IPv4 and IPv6.
- HTTP access was retained for IPv4 and IPv6.
- The previous public access rules for port 5000 were no longer present.

**Conclusion:** The firewall now allows the intended external entry points while removing the unnecessary public application-port allowances.

# 5. SSH (Secure Shell) and Key-Based Authentication

## 5.1 What is SSH?

SSH stands for **Secure Shell**.

It is a network protocol that allows users and administrators to securely connect to and manage another computer over a network.

For example, as a DevOps engineer, you may have an Ubuntu server running in a cloud environment. Instead of physically accessing that server, you can use SSH from your laptop to log in remotely.

SSH provides a secure way to:
- Access remote Linux servers.
- Execute commands on remote machines.
- Transfer files between computers.
- Manage servers and applications.
- Automate remote administrative tasks.

### How SSH works

Imagine that your laptop is the client and your Ubuntu server is the remote machine.

1. Your laptop initiates an SSH connection to the server.
2. The server checks the authentication method.
3. Your identity is verified using a password or SSH key.
4. If authentication succeeds, the server grants access.
5. You can now execute commands on the remote machine.

SSH normally uses TCP port 22.

### Understanding SSH client and server

**SSH client:** The software on your computer that initiates an SSH connection.

**SSH server:** The service running on the remote computer that accepts SSH connections. On Linux, this is commonly provided by OpenSSH Server (`sshd`).

**OpenSSH:** A widely used implementation of the SSH protocol. It provides tools such as `ssh`, `ssh-keygen`, `ssh-copy-id` and `sshd`.

## 5.2 Understanding SSH Keys

SSH supports public-key authentication, which uses two mathematically related keys:

1. Private key.
2. Public key.

These two keys are generated together as a key pair.

### What is a private key?

A private key is a secret file stored on the computer you use to connect to a remote server.

It proves that you possess the credential associated with your public key.

Important security rules:
- Never share your private key.
- Never upload it to a public GitHub repository.
- Protect it with appropriate file permissions.
- Consider protecting it with a passphrase.

### What is a public key?

A public key is the matching key that you can safely provide to a remote server.

The server stores an authorised public key in the user's SSH configuration directory, usually inside a file named `authorized_keys`.

When you connect, the server checks whether you can prove possession of the corresponding private key.

**Important:** The public key does not contain your private key. Someone who obtains your public key cannot use it to reconstruct your private key.

### How public-key authentication works

1. You generate a public and private key pair on your local computer.
2. You place the public key on the remote server.
3. You initiate an SSH connection.
4. Your SSH client proves possession of the corresponding private key using a cryptographic authentication process.
5. The server verifies the proof using the stored public key.
6. If verification succeeds and the account is permitted to log in, access is granted.

The private key never needs to be copied to the remote server.

## 5.3 Generating an SSH Key Pair

Linux provides a command called `ssh-keygen` for generating SSH keys.

We will use the Ed25519 algorithm.

### What is Ed25519?

Ed25519 is a modern public-key cryptography algorithm commonly used for SSH authentication.

It provides strong security and efficient key operations.

### Command

```bash
ssh-keygen -t ed25519 -C "atlas-laptop"
```

### Explanation of the command

- `ssh-keygen`: The utility used to generate and manage SSH keys.
- `-t`: Specifies the type of key to generate.
- `ed25519`: Selects the Ed25519 algorithm.
- `-C`: Adds a comment to help identify the key.
- `"atlas-laptop"`: The comment attached to this key pair.

### What happens after running the command?

SSH will ask where to save the key.

Example:

```text
Enter file in which to save the key:
```

The default location is:

```text
/home/username/.ssh/id_ed25519
```

Press Enter to accept the default if you do not want to replace an existing key.

**Important:** If a key with that name already exists, do not overwrite it unless you have deliberately backed it up and intend to replace it.

SSH will then ask for a passphrase.

A passphrase adds another layer of protection to your private key. If someone obtains the private key file, the passphrase can make it harder for them to use it.

After generation, two files are created:

```text
~/.ssh/id_ed25519
~/.ssh/id_ed25519.pub
```

| File | Description |
|---|---|
| `id_ed25519` | Private key. Keep secret. |
| `id_ed25519.pub` | Public key. Can be installed on remote servers. |

## 5.4 Understanding the SSH Directory

SSH normally stores user-specific keys and configuration files inside:

```text
~/.ssh/
```

The tilde (`~`) represents the current user's home directory.

To inspect the directory, run:

```bash
ls -la ~/.ssh/
```

### Command explanation

- `ls`: Lists files and directories.
- `-l`: Displays detailed information such as permissions, ownership and file size.
- `-a`: Includes hidden files and directories.
- `~/.ssh/`: Specifies the SSH directory.

### Important SSH files

| File | Purpose |
|---|---|
| `id_ed25519` | Private key |
| `id_ed25519.pub` | Public key |
| `authorized_keys` | Public keys authorised to log in to an account |
| `known_hosts` | Records identities of remote SSH servers |
| `config` | Optional SSH client configuration |

### Understanding file permissions

Private keys should be protected from access by other local users.

For example:

```bash
chmod 600 ~/.ssh/id_ed25519
```

Explanation:

- `chmod`: Changes file permissions.
- `600`: Gives the owner read and write permissions, while removing permissions for group and other users.
- `~/.ssh/id_ed25519`: Specifies the private key file.

The public key does not need the same level of secrecy as the private key.

## 5.5 Installing a Public Key on a Remote Server

Generating a key pair is not enough. The remote server must also have your public key.

A common way to install it is with `ssh-copy-id`.

### Command

```bash
ssh-copy-id username@server_ip
```

Example:

```bash
ssh-copy-id bethel@192.168.1.100
```

### Explanation

- `ssh-copy-id`: Copies your public key to the remote account's authorised keys.
- `username`: The account you want to access on the remote server.
- `@`: Separates the username from the server address.
- `server_ip`: The IP address or hostname of the remote server.

The command normally asks for the remote account's password during the initial installation.

It adds the public key to:

```text
~/.ssh/authorized_keys
```

on the remote account.

**Important:** The example IP address is illustrative. Replace it with the actual address of your remote server.

## 5.6 Connecting to a Remote Server Using SSH

Once the public key has been installed, connect using:

```bash
ssh username@server_ip
```

Example:

```bash
ssh bethel@192.168.1.100
```

### Explanation

- `ssh`: Starts an SSH connection.
- `bethel`: The username on the remote server.
- `@`: Separates the username and server address.
- `192.168.1.100`: The remote server's IP address.

If key-based authentication is configured correctly, SSH can authenticate using your private key.

If the server uses a non-default SSH port, you can specify it with `-p`:

```bash
ssh -p 2222 bethel@192.168.1.100
```

Here, `-p` specifies the remote SSH port.

## 5.7 Understanding the known_hosts File

When you connect to a remote server for the first time, SSH may ask you to verify the server's host identity.

This protects against connecting to an unexpected or impersonated server.

After verification, the server's host key is recorded in:

```text
~/.ssh/known_hosts
```

The `known_hosts` file helps your SSH client recognise servers during future connections.

**Important:** If SSH reports that a server's host identification has changed, do not automatically ignore the warning. Verify whether the server was rebuilt, its host key legitimately changed, or there is a possible security issue.

## 5.8 Using SSH to Transfer Files

SSH also provides secure file-transfer tools.

### SCP

SCP stands for Secure Copy Protocol. It allows files to be copied between computers over SSH.

Example:

```bash
scp report.txt bethel@192.168.1.100:/home/bethel/
```

This copies `report.txt` from your local computer to the remote server's `/home/bethel/` directory.

To copy a file from the remote server to your local computer:

```bash
scp bethel@192.168.1.100:/home/bethel/report.txt .
```

The dot (`.`) means the current local working directory.

### SFTP

SFTP stands for SSH File Transfer Protocol.

It provides an interactive way to transfer files securely over SSH.

Start a session with:

```bash
sftp bethel@192.168.1.100
```

Common SFTP commands include:

| Command | Purpose |
|---|---|
| `ls` | Lists remote files |
| `pwd` | Displays the remote working directory |
| `cd` | Changes the remote directory |
| `get file.txt` | Downloads a remote file |
| `put file.txt` | Uploads a local file |
| `exit` | Ends the SFTP session |

## 5.9 SSH Agent

An SSH agent is a background program that can hold private-key credentials in memory after you unlock them.

This allows you to use an encrypted private key for multiple SSH connections without repeatedly entering its passphrase.

Start the agent in a shell session with:

```bash
eval "$(ssh-agent -s)"
```

Then add your private key:

```bash
ssh-add ~/.ssh/id_ed25519
```

`ssh-add` loads the private key into the running agent.

## 5.10 Troubleshooting Common SSH Problems

| Error or problem | Possible explanation |
|---|---|
| `Permission denied (publickey)` | The public key may not be installed for the correct remote account, or the client may be using a different key. |
| `Connection refused` | The SSH service may not be running, or the server may not be listening on the requested port. |
| `Connection timed out` | Network connectivity or firewall rules may be blocking the connection. |
| `WARNING: REMOTE HOST IDENTIFICATION HAS CHANGED!` | The server's recorded host key differs from the current one. Investigate before proceeding. |
| `UNPROTECTED PRIVATE KEY FILE` | Private-key permissions are too open. Restrict them with `chmod 600`. |

For troubleshooting, use:

```bash
ssh -v username@server_ip
```

The `-v` option enables verbose output, showing more details about the connection and authentication process.

Do not share verbose logs without checking them for sensitive information.

## 5.11 Securing the SSH Server

Once key-based login has been tested successfully, an administrator can consider disabling password-based SSH authentication.

The relevant OpenSSH server settings include:

```text
PubkeyAuthentication yes
PasswordAuthentication no
```

These settings enable public-key authentication and disable password authentication.

Before applying changes:

1. Confirm that the correct public key is installed for the remote account.
2. Test a new SSH session using the key.
3. Keep an existing working session open.
4. Ensure the firewall allows the SSH port.
5. Validate the SSH configuration before restarting or reloading the service.
6. Keep a recovery method available.

Never disable password authentication before verifying that key-based access works.

## 5.12 Key Security Best Practices

1. Never share or publish private keys.
2. Use a passphrase to protect important private keys.
3. Use restrictive permissions on private-key files.
4. Keep public keys and private keys separate.
5. Remove old public keys from `authorized_keys` when access is no longer required.
6. Verify server host keys when connecting to unfamiliar servers.
7. Use separate keys for different environments when appropriate.
8. Never commit private keys to GitHub or other source-control repositories.

## 5.13 Summary: What We Have Learned

By studying SSH, we understand:

- What Secure Shell is and why DevOps engineers use it.
- The difference between SSH clients and servers.
- How public-key and private-key authentication works.
- How to generate an Ed25519 key pair.
- How to install a public key on a remote server.
- How to connect to remote machines.
- How to transfer files securely.
- How to use SSH agents.
- How to troubleshoot common SSH problems.
- How to secure SSH authentication.

**Atlas security objective:** Configure the server to accept verified SSH key-based authentication and disable password-based SSH login only after successful testing.

# PROJECT ATLAS
# 6.INSTALLING AND CONFIGURING NGINX AS A REVERSE PROXY

## 1. Introduction

### What is Nginx?

Nginx (pronounced Engine-X) is an open-source web server that can also function as a reverse proxy, load balancer and HTTP cache.

In DevOps, Nginx is commonly used to receive requests from users and forward those requests to backend applications.

For example, imagine that we have developed a web application using Python Flask. The application runs on port 5000, but we want users to access it through a web browser using the server's IP address.

Instead of allowing users to communicate directly with the application server, we can place Nginx in front of it.

Nginx receives the requests and forwards them to the application.

### What is a web server?

A web server is software that receives HTTP or HTTPS requests from clients, such as web browsers, and returns responses.

For example, when someone enters a website address into a browser, the browser sends a request to a web server.

Nginx can receive that request and return a web page or forward it to another application.

### What is a reverse proxy?

A reverse proxy is a server that receives requests from clients and forwards those requests to one or more backend servers.

Think of it as a receptionist in an organisation.

Visitors do not go directly to every department. They first meet the receptionist, who directs them to the appropriate department.

In the same way, Nginx receives requests and forwards them to the appropriate backend application.

## 2. Understanding the Atlas Architecture

Our Atlas project uses the following components:

1. Nginx: Receives incoming HTTP requests.
2. Gunicorn: Runs the Python Flask application.
3. Flask: Contains the application logic.
4. PostgreSQL: Stores application data.

### Request flow

A typical request follows this path:

Client browser → Nginx → Gunicorn → Flask application → PostgreSQL.

The response travels back through the application server and Nginx to the client.

### Understanding the ports

| Port | Service | Purpose |
|---|---|---|
| 22 | SSH | Remote server administration |
| 80 | HTTP | Web traffic |
| 443 | HTTPS | Secure web traffic |
| 5000 | Gunicorn | Atlas application server |
| 5432 | PostgreSQL | Database connections |

These are conventional ports. Individual services can be configured to use different ports.

## 3. Learning Objectives

At the end of this practical, a beginner should be able to:

1. Explain what Nginx is.
2. Explain the meaning of a reverse proxy.
3. Install Nginx on Ubuntu.
4. Check whether Nginx is running.
5. Understand basic Nginx configuration.
6. Configure a basic web server.
7. Understand how Nginx forwards requests to a backend application.
8. Test Nginx using a browser and command-line tools.
9. Troubleshoot basic Nginx problems.

## 4. Requirements

Before starting, ensure that you have:

- An Ubuntu virtual machine or server.
- A working internet connection.
- Administrative access through sudo.
- SSH access if managing the machine remotely.
- UFW configured to allow the required web traffic.
- Basic knowledge of Linux commands and networking.

## 5. Installing Nginx on Ubuntu

### Step 1: Update the package list

Before installing software, it is good practice to update Ubuntu's package information.

Command:

```bash
sudo apt update
```

Explanation:

- `sudo`: Runs the command with administrative privileges.
- `apt`: Ubuntu's package management tool.
- `update`: Refreshes the local list of available software packages and their versions.

Important: `apt update` does not upgrade all installed software. It refreshes package information.

### Step 2: Install Nginx

Command:

```bash
sudo apt install nginx -y
```

Explanation:

- `sudo`: Requests administrative privileges.
- `apt`: Manages software packages.
- `install`: Tells Ubuntu to install software.
- `nginx`: Specifies the software we want to install.
- `-y`: Automatically answers yes to confirmation prompts.

After installation, Ubuntu normally starts the Nginx service.

### Step 3: Check the Nginx service

Command:

```bash
sudo systemctl status nginx
```

Explanation:

- `sudo`: Runs the command with administrative privileges.
- `systemctl`: Manages services through systemd.
- `status`: Displays the current state of a service.
- `nginx`: Identifies the service we want to inspect.

Expected result:

```text
Active: active (running)
```

This indicates that the Nginx service is running.

Other useful service commands:

Check whether Nginx is running:

```bash
systemctl is-active nginx
```

Start Nginx:

```bash
sudo systemctl start nginx
```

Stop Nginx:

```bash
sudo systemctl stop nginx
```

Restart Nginx:

```bash
sudo systemctl restart nginx
```

Enable Nginx to start automatically when Ubuntu boots:

```bash
sudo systemctl enable nginx
```

## 6. Understanding the Nginx Directory Structure

After installation, Ubuntu stores Nginx configuration files in specific directories.

Important locations include:

| Directory or file | Purpose |
|---|---|
| `/etc/nginx/` | Main Nginx configuration directory |
| `/etc/nginx/nginx.conf` | Main Nginx configuration file |
| `/etc/nginx/sites-available/` | Stores available website configurations |
| `/etc/nginx/sites-enabled/` | Contains enabled website configurations, commonly through symbolic links |
| `/var/www/html/` | Default website document directory |
| `/var/log/nginx/` | Stores Nginx access and error logs |

### Understanding sites-available and sites-enabled

`sites-available` contains website configurations that can be enabled.

`sites-enabled` contains configurations that Nginx is configured to load, commonly through symbolic links to files in `sites-available`.

This separation makes it easier to manage multiple websites.

## 7. Configuring the Ubuntu Firewall

Nginx needs permission to receive incoming web traffic.

If UFW is enabled, HTTP traffic must be allowed through the firewall.

Command:

```bash
sudo ufw allow 'Nginx HTTP'
```

Explanation:

- `sudo`: Requests administrative privileges.
- `ufw`: Opens the Uncomplicated Firewall management tool.
- `allow`: Creates a rule permitting specified traffic.
- `'Nginx HTTP'`: Selects the predefined UFW application profile for Nginx HTTP traffic.

Check the firewall:

```bash
sudo ufw status
```

This displays the active firewall rules.

For Atlas, SSH access must remain allowed so that remote administration is not interrupted.

## 8. Testing the Default Nginx Web Page

After installation, we should test whether Nginx is responding to HTTP requests.

Command:

```bash
curl -I http://127.0.0.1
```

Explanation:

- `curl`: Sends requests to a server from the command line.
- `-I`: Requests the HTTP response headers only.
- `http://`: Specifies the HTTP protocol.
- `127.0.0.1`: Refers to the local machine.

Expected response may include:

```text
HTTP/1.1 200 OK
Server: nginx
```

The `200 OK` response indicates that the HTTP request succeeded.

You can also open the browser on another machine and enter:

```text
http://YOUR_VM_IP
```

Replace `YOUR_VM_IP` with the actual IP address of your Ubuntu VM.

The default Nginx welcome page should appear if the default website configuration is enabled.

## 9. Understanding the Nginx Configuration File

Nginx uses configuration files to determine how it handles incoming requests.

A basic server block looks like this:

```nginx
server {
    listen 80;
    server_name YOUR_VM_IP;

    location / {
        root /var/www/html;
        index index.html;
    }
}
```

### Explanation of each directive

**server**

Defines a server block containing the configuration for a particular website or virtual server.

**listen 80**

Tells Nginx to listen for incoming HTTP connections on port 80.

**server_name**

Specifies the hostname or IP address associated with the server block.

**location /**

Defines how Nginx handles requests whose URL path matches `/`.

**root /var/www/html**

Specifies the directory from which Nginx serves website files.

**index index.html**

Specifies the default file Nginx should look for when a directory is requested.

## 10. Creating a Placeholder Web Page

A placeholder page is a simple temporary page used to confirm that the web server is working.

For example, we can create a basic HTML page.

First, create the file:

```bash
sudo nano /var/www/html/index.html
```

Explanation:

- `sudo`: Provides administrative privileges.
- `nano`: Opens the Nano text editor.
- `/var/www/html/index.html`: Specifies the location and name of the HTML file.

Add the following HTML:

```html
<!DOCTYPE html>
<html>
<head>
    <title>Atlas Platform</title>
</head>
<body>
    <h1>Welcome to Atlas Platform</h1>
    <p>Our Nginx web server is running successfully.</p>
</body>
</html>
```

Save the file in Nano using:

- Ctrl + O to write the file.
- Enter to confirm the filename.
- Ctrl + X to exit.

Now open the VM's IP address in a browser.

The Atlas placeholder page should appear.

This confirms that Nginx can serve a basic website.

## 11. Configuring Nginx as a Reverse Proxy

After understanding the basic web server configuration, we can configure Nginx to forward requests to our backend application.

For Atlas, our application runs through Gunicorn.

Our previously inspected application listener was:

```text
127.0.0.1:5000
```

This means Gunicorn listens on port 5000 on the local machine.

A reverse proxy configuration can look like this:

```nginx
server {
    listen 80;
    server_name YOUR_VM_IP;

    location / {
        proxy_pass http://127.0.0.1:5000;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

### Explanation

**proxy_pass**

Forwards the incoming request to the backend application.

In this example:

```nginx
proxy_pass http://127.0.0.1:5000;
```

Nginx forwards requests to the application running on localhost, port 5000.

**proxy_set_header Host $host**

Passes the original host information to the backend application.

**proxy_set_header X-Real-IP $remote_addr**

Passes the client's IP address to the backend.

**proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for**

Preserves the client IP information across proxy layers.

**proxy_set_header X-Forwarded-Proto $scheme**

Passes the original request protocol, such as HTTP or HTTPS.

Important: The example uses port 5000 because that was the Atlas application listener previously observed. Always verify the actual backend address before applying a configuration.

## 12. Enabling an Nginx Website Configuration

On Ubuntu, website configurations are commonly enabled by creating a symbolic link from `sites-available` into `sites-enabled`.

Example:

```bash
sudo ln -s /etc/nginx/sites-available/atlas /etc/nginx/sites-enabled/
```

Explanation:

- `sudo`: Administrative privileges.
- `ln`: Creates links between files.
- `-s`: Creates a symbolic link.
- First path: The configuration file we want to enable.
- Second path: The directory where enabled configurations are stored.

Do not run this blindly if the link or configuration already exists. Inspect the current setup first.

## 13. Testing the Nginx Configuration

Before reloading Nginx, test its configuration.

Command:

```bash
sudo nginx -t
```

Explanation:

- `sudo`: Runs the command with administrative privileges.
- `nginx`: Runs the Nginx command-line program.
- `-t`: Tests the configuration for syntax errors and attempts to open referenced files.

Expected output:

```text
syntax is ok
test is successful
```

If the configuration test succeeds, reload Nginx:

```bash
sudo systemctl reload nginx
```

Explanation:

- `sudo`: Administrative privileges.
- `systemctl`: Manages system services.
- `reload`: Asks the service to reload its configuration without a full restart.
- `nginx`: Specifies the service.

Reloading is generally preferable when you only need to apply configuration changes and the service supports a graceful reload.

## 14. Verifying the Reverse Proxy

Test the local HTTP endpoint:

```bash
curl -i http://127.0.0.1
```

Then test using the VM's IP address:

```bash
curl -i http://YOUR_VM_IP
```

Explanation:

- `curl`: Sends an HTTP request.
- `-i`: Displays response headers and the response body.
- `http://`: Uses HTTP.
- `YOUR_VM_IP`: The actual network IP address of the VM.

For the reverse proxy configuration, a successful response containing the Atlas API message confirms that the request reached the backend application through Nginx.

The placeholder page and the reverse-proxy response are two different testing stages. When the proxy configuration replaces the placeholder server configuration, the API response should be returned instead.

## 15. Troubleshooting Common Nginx Problems

| Problem | Possible cause | Useful command |
|---|---|---|
| Nginx is not running | Service stopped or failed | `sudo systemctl status nginx` |
| Website cannot be reached | Firewall or network issue | `sudo ufw status` |
| Nginx configuration error | Incorrect configuration syntax | `sudo nginx -t` |
| Bad Gateway (502) | Backend application unavailable or proxy target incorrect | `sudo journalctl -u nginx` |
| Default page still appears | Wrong or conflicting server block | Inspect enabled configurations |
| Website returns 403 | File or directory permissions issue | Inspect file permissions and Nginx logs |

Useful Nginx logs:

Access log:

```bash
sudo tail -f /var/log/nginx/access.log
```

Error log:

```bash
sudo tail -f /var/log/nginx/error.log
```

Explanation:

- `tail`: Displays the end of a file.
- `-f`: Continues displaying new log entries as they are written.
- The file paths identify the Nginx access and error logs.

Press Ctrl + C to stop following the log.

## 16. Thursday Practical Checklist

By the end of this practical, we should have:

- [ ] Installed Nginx on Ubuntu.
- [ ] Confirmed that the Nginx service is running.
- [ ] Understood the important Nginx directories.
- [ ] Allowed HTTP traffic through UFW.
- [ ] Tested the default Nginx page.
- [ ] Created and served an Atlas placeholder page.
- [ ] Understood Nginx server blocks.
- [ ] Understood reverse proxy configuration.
- [ ] Tested the Nginx configuration.
- [ ] Confirmed that the VM's IP address serves the intended page.

## 17. Important DevOps Interview Questions

**1. What is Nginx?**

Nginx is an open-source web server that can also function as a reverse proxy and load balancer.

**2. What is a reverse proxy?**

A reverse proxy receives requests from clients and forwards them to backend servers or applications.

**3. What is the difference between a web server and a reverse proxy?**

A web server can directly serve web content, while a reverse proxy forwards client requests to backend servers. Nginx can perform both functions.

**4. Why do we use Nginx in Atlas?**

We use Nginx as the external entry point for HTTP traffic. It forwards requests to our Gunicorn application server.

**5. What is the purpose of port 80?**

Port 80 is the conventional port used for HTTP communication.

**6. Why do we run `sudo nginx -t`?**

We use it to test the Nginx configuration and identify syntax or configuration-file errors before applying changes.

**7. What is the difference between `restart` and `reload`?**

Restart stops and starts a service again, while reload asks the service to apply updated configuration without a full restart.

## 18. Practical Outcome

The Thursday practical contributes to Atlas v0.1 by establishing Nginx as the web entry point for the Ubuntu server.

The intended result is that a user can access the server through its VM IP address and receive the Atlas placeholder page.

The reverse proxy configuration then provides the foundation for forwarding incoming requests to the Atlas Notes API.

**Project Atlas principle:** Do not simply install software. Understand its purpose, configure it correctly, test it, document the result and know how to troubleshoot it.

### 19. Testing Atlas from an External Device

After successfully testing Nginx through the Ubuntu machine's network IP, we performed another test using a separate device.

The iPhone was used as the client device.

The following address was entered into its browser:

```text
http://172.20.10.2
```

The browser displayed:

```json
{"message":"Atlas Notes API is running"}
```

### Explanation

This test demonstrates that the Atlas application can be reached through the Ubuntu machine's Wi-Fi network interface from a separate device.

The request passes through Nginx, which forwards it to the backend application running through Gunicorn.

### Practical outcome

- External device access was successful.
- Nginx responded to the HTTP request.
- The Atlas Notes API returned the expected JSON response.
- The HTTP firewall rule permitted the connection.

**Conclusion:** Atlas successfully served its API response to a separate device on the network through Nginx.

**Networking lesson:** Testing an application through localhost only proves local access. Testing from another device provides stronger evidence that the service is reachable across the network.

# PROJECT ATLAS
# THURSDAY PRACTICAL: NGINX INSTALLATION, CONFIGURATION AND REVERSE PROXY

## 1. Introduction

Nginx is a high-performance web server that can also function as a reverse proxy. In Project Atlas, Nginx acts as the entry point for incoming HTTP requests and forwards them to our Flask application through Gunicorn.

Our objective is to understand how Nginx communicates with Gunicorn and Flask, verify that the configuration works, and test the application locally.

## 2. Learning Objectives

By the end of this practical, we should understand:

1. What Nginx is and how it works.
2. The difference between a web server and a reverse proxy.
3. The roles of Nginx, Gunicorn and Flask.
4. How ports 80 and 5000 are used.
5. Why Gunicorn listens on localhost.
6. How to test Nginx configuration.
7. How to verify that Nginx is running.
8. How to test the application using curl.

## 3. Understanding the Atlas Architecture

Our application follows this request flow:

Client → Nginx → Gunicorn → Flask → Response.

- Client: The user accessing the application through a browser.
- Nginx: Receives HTTP requests and forwards them to the backend.
- Gunicorn: Runs the Flask application and handles application requests.
- Flask: Processes requests and generates responses.

### Why do we use both Nginx and Gunicorn?

Nginx acts as a reverse proxy, while Gunicorn serves as the Python WSGI server that runs our Flask application.

Nginx provides a public entry point for incoming requests, while Gunicorn handles communication with the Python application.

## 4. Understanding the Ports

**Port 80:** Nginx listens on this port for incoming HTTP requests.

**Port 5000:** Gunicorn listens on this local port for requests forwarded by Nginx.

We use `127.0.0.1:5000` because Nginx and Gunicorn are running on the same Ubuntu machine. The loopback address allows local communication without exposing Gunicorn directly to other computers.

## 5. Practical Activities and Commands

### Activity 1: Test the Nginx configuration

Command:

`sudo nginx -t`

Explanation:

- `sudo`: Executes the command with administrator privileges.
- `nginx`: Calls the Nginx program.
- `-t`: Tests the configuration for syntax errors and checks referenced files.

Successful output observed:

`nginx: the configuration file /etc/nginx/nginx.conf syntax is ok`

`nginx: configuration file /etc/nginx/nginx.conf test is successful`

Result: The Nginx configuration test was successful.

### Activity 2: Check the Nginx service status

Command:

`sudo systemctl status nginx`

Explanation:

- `sudo`: Runs the command with administrator privileges.
- `systemctl`: Manages system services.
- `status`: Displays the current state of a service.
- `nginx`: Specifies the service being checked.

Important output observed:

`Active: active (running)`

This confirms that Nginx was running.

The output also showed that the service was enabled, meaning it was configured to start automatically during system boot.

### Activity 3: Test the application locally

Command:

`curl -i http://127.0.0.1`

Explanation:

- `curl`: Sends requests to a URL from the terminal.
- `-i`: Displays the HTTP response headers together with the response body.
- `http://`: Specifies the HTTP protocol.
- `127.0.0.1`: The loopback address referring to the local computer.

Successful output observed:

`HTTP/1.1 200 OK`

`Server: nginx/1.28.3 (Ubuntu)`

`Content-Type: application/json`

Response body:

`{"message":"Atlas Notes API is running"}`

Result: The local HTTP request succeeded, and the Atlas API response was returned through Nginx.

### Activity 4: Inspect the loaded Nginx configuration

Command:

`sudo nginx -T`

Explanation:

- `sudo`: Runs with administrator privileges.
- `nginx`: Calls the Nginx program.
- `-T`: Tests and prints the complete loaded Nginx configuration, including included files.

The active configuration inspected was:

`/etc/nginx/sites-available/atlas`

Its enabled symbolic link was:

`/etc/nginx/sites-enabled/atlas`

The active server block contained:

```nginx
server {
    listen 80;
    server_name _;

    location / {
        proxy_pass http://127.0.0.1:5000;
    }
}
```

Explanation:

- `server`: Defines a server block.
- `listen 80`: Makes Nginx listen on port 80.
- `server_name _`: Uses an underscore as a catch-all server-name convention in this configuration.
- `location /`: Matches requests under the root URL path.
- `proxy_pass`: Forwards requests to the backend application.
- `127.0.0.1:5000`: The local backend address and port.

## 6. Understanding Why Gunicorn Uses Localhost

Gunicorn listens on `127.0.0.1:5000` so that other computers cannot directly connect to it through that loopback address.

Only applications running on the same machine can reach that service using its localhost address.

This reduces direct network exposure and ensures that external clients access the application through Nginx.

If Gunicorn were bound to `0.0.0.0:5000`, it could accept connections through the machine's network interfaces, subject to firewall rules.

## 7. Important Configuration Difference Discovered

During documentation, we inspected the repository configuration:

`infra/nginx/infra`

It contained:

```nginx
server {
    listen 80;
    server_name 10.240.235.242;

    location / {
        proxy_pass http://localhost:3000;

        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
}
```

However, the active Nginx configuration forwards requests to port 5000, not port 3000.

This difference must be reconciled before the repository configuration is treated as a faithful copy of the active deployment.

No configuration file was modified during this inspection.

## 8. Troubleshooting and Important Lessons

1. If Nginx configuration testing fails, inspect the reported file and line for errors.
2. If Nginx is not running, inspect its service status and logs.
3. If a request returns 502 Bad Gateway, check whether the backend application is running and reachable.
4. If a request returns 504 Gateway Timeout, investigate whether the backend is responding in time.
5. Always test the Nginx configuration before applying changes.
6. Do not expose sensitive credentials in project documentation.
7. Keep repository configuration and deployed configuration consistent.

## 9. Commands Learned

| Command | Purpose |
|---|---|
| `sudo nginx -t` | Test Nginx configuration |
| `sudo systemctl status nginx` | Check Nginx service status |
| `sudo nginx -T` | Test and display loaded configuration |
| `curl -i http://127.0.0.1` | Test local HTTP response |
| `ls -la` | List files, including hidden files |
| `cat filename` | Display file contents |

## 10. Thursday Practical Results

The following activities were successfully verified:

- Nginx configuration test.
- Nginx service running.
- Nginx enabled for automatic startup.
- Local HTTP request successful.
- Atlas API response returned with HTTP 200.
- Active Nginx reverse-proxy configuration inspected.
- Difference between repository and active configurations identified.

## 11. Conclusion

This practical helped us understand how Nginx works as a reverse proxy in Project Atlas. We learned how Nginx receives HTTP requests, forwards them to Gunicorn, and returns responses generated by our Flask application.

We also learned how to test Nginx configuration, check service status, inspect loaded configurations and verify the application using curl.

The next documentation task is to reconcile the repository Nginx configuration with the active configuration.

**Project:** Atlas-Platform  
**Practical:** Month 1 – Thursday  
**Topic:** Nginx Installation, Configuration and Reverse Proxy  
**Environment:** Ubuntu Linux