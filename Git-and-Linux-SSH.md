# Git and Linux SSH Script Guide

## Part 1: GIT

### 1. Install Docker

Depending on your operating system, the command to install Docker may vary. Here are some examples:

- **Ubuntu**:

    ```bash
    sudo apt-get update
    sudo apt-get install docker-ce docker-ce-cli containerd.io
    ```

- **Debian**:

    ```bash
    sudo apt-get update
    sudo apt-get install docker-ce docker-ce-cli containerd.io
    ```

- **Windows**:

    You need to download the Docker Desktop installer and follow the installation wizard.

After installation, you can verify that Docker is installed correctly by running: `docker --version`.

### 2. Install Git

You can install Git using the following commands based on your operating system:

- **Ubuntu/Debian**:

    ```bash
    sudo apt-get update
    sudo apt-get install git
    ```

- **Windows**:

    You need to download the Git installer and follow the installation wizard.

After installation, you can verify that Git is installed correctly by running: `git --version`.

### 3. Generate SSH Keys

You can generate SSH keys using the `ssh-keygen` command. Here's an example:

```bash
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```

This will create a new SSH key using the provided email as a label.

### 4. Clone Your Repository

You can clone your repository using the `git clone` command. Here’s an example:

```bash
git clone git@github.com:username/repository.git
```

Replace `username` and `repository` with your GitHub username and the name of your repository.

### 5. Add, Commit, and Push Changes

You can add, commit, and push changes using the `git add`, `git commit`, and `git push` commands. Here’s an example:

```bash
git add .
git commit -m "Your commit message"
git push origin master
```

## Part 2: Hardening SSH

### 1. Harden SSH

You can harden your SSH server by modifying the SSH configuration file located at `/etc/ssh/sshd_config`. Some recommended settings include:

- Disabling root login: `PermitRootLogin no`
- Disabling password authentication: `PasswordAuthentication no`
- Changing the default SSH port: `Port 2222` (or any other number)

Remember to restart the SSH service after making changes: `sudo systemctl restart sshd`.
