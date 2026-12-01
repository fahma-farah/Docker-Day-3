# Docker Day 3: Volumes

**Author:** Fahma Farah

Yesterday, when I changed my website, nothing happened until I rebuilt the image. Today I fixed that with a **volume**: a live connection between my computer and the container.

## Task 1: Research

### What is a Docker Volume?

A volume is a way to keep files **outside** the container. Think of a toy box next to your bed. Even if you throw away your backpack (the container), the toy box (your files) is still safe.

### How do Docker Volumes work?

Docker connects a folder on my computer to a folder inside the container. It is like a **window** between two rooms. Both rooms see the same things. If I change something in one room, the other room sees it right away.

### What is the difference between a Volume and COPY?

| | COPY | Volume |
|---|---|---|
| Think of it as | A **photocopy** | A **window** |
| When it happens | Once, when I build the image | All the time, while the container runs |
| If I edit my file | The copy does **not** change | The container sees the change **instantly** |
| Needs a rebuild? | Yes | No |

## Task 2: Back to My Workspace

I went back to my `Day2` folder and checked that `index.html` and `Dockerfile` were still there. Yesterday's container was already removed during cleanup, so I only had to confirm it with `docker ps -a`.

**What happens to my files when a container is removed?** Nothing. My files live on my computer, not inside the container.

## Task 3: Run a Container with a Volume

```bash
docker run -d -p 8080:80 --name fahma-volume-site -v $(pwd):/usr/local/apache2/htdocs/ httpd:2.4
```

| Part | What it means |
|---|---|
| `-d` | Run in the background |
| `-p 8080:80` | My port 8080 goes to Apache's port 80 |
| `--name fahma-volume-site` | A name I chose for my container |
| `-v` | Build the live connection (the window) |
| `$(pwd)` | Fill in the full path of the folder I am in |
| `httpd:2.4` | The official Apache image, with nothing custom |

### What does `-v` do?

It connects a folder on my computer to a folder in the container, in the format `MY_FOLDER:CONTAINER_FOLDER`. Both sides share the same files.

### What does `$(pwd)` do?

`pwd` means "print working directory", which is the folder I am standing in. The `$( )` part is called **command substitution**: the shell runs the command inside first, then pastes the answer into my command. So `$(pwd)` becomes something like `/home/fahma/Day2`. Docker needs the full path, and this saves me from typing it.

### Why `/usr/local/apache2/htdocs/`?

It is the folder where the people who made the Apache image told it to look for web pages. If my files are in that folder, Apache serves them.

## Task 4: Open My Website

I visited **http://localhost:8080** and my page looked exactly the same as yesterday.

<img width="1920" height="1008" alt="Screenshot 2026-12-01 221423" src="https://github.com/user-attachments/assets/860912a3-c108-4727-acd0-62ed6b0c28b0" />


## Task 5: Experience the Magic

I edited `index.html`, saved it, and refreshed the browser. The change appeared **right away**.

- Did I rebuild the image? **No.**
- Did I stop the container? **No.**
- Did I start a new container? **No.**

**Why did it work?** The container does not keep its own copy of my file. Apache reads the file straight from my project folder. When I saved my change, I changed the very same file Apache was showing.

<img width="1920" height="1008" alt="Screenshot 2026-12-01 232949" src="https://github.com/user-attachments/assets/a6ba0ec1-dd57-4cdc-b064-b28c319d7e31" />


## Task 6: Verify the Volume

```bash
docker inspect fahma-volume-site
```

In the **Mounts** section I found:

| Field | Value | Meaning |
|---|---|---|
| `Type` | `bind` | The kind of connection |
| `Source` | my `Day2` folder | The folder on **my computer** being shared |
| `Destination` | `/usr/local/apache2/htdocs` | The folder **inside the container** it is connected to |

<img width="1734" height="927" alt="Screenshot 2026-12-01 233106" src="https://github.com/user-attachments/assets/ca56b07e-7576-47e5-9106-bc0d59ddef84" />


## Task 7: Docker Volume Management

```bash
docker volume ls
docker ps
docker stop fahma-volume-site
docker rm fahma-volume-site
ls
docker ps -a
```

| Command | What it does |
|---|---|
| `docker volume ls` | Lists all Docker volumes |
| `docker ps` | Lists running containers |
| `docker stop` | Stops the container |
| `docker rm` | Removes the container |
| `ls` | Shows my files are still on my computer |

**Something I noticed:** `docker volume ls` did not show my project folder. That is because `-v $(pwd):...` makes a **bind mount** (a folder from my computer). Docker's volume list only shows **named volumes** that Docker manages itself.

After removing the container, `index.html` and `Dockerfile` were still in my folder. The container was gone, but my files were safe.

<img width="1734" height="927" alt="Screenshot 2026-12-01 233320" src="https://github.com/user-attachments/assets/157432e0-6a64-475e-9801-ea1a97f42f65" />


## Reflection

### What surprised me most about Docker Volumes?

My website updated the moment I saved the file. I did not rebuild anything or restart anything.

### Why are Volumes better than rebuilding an image every time?

Rebuilding takes time and extra steps for every tiny change. With a volume I just save the file and refresh the browser.

### When would I use a Volume instead of COPY?

Use a **volume** while I am building and editing (development), or when data must survive after the container is gone. Use **COPY** when I am finished and want to ship one complete, fixed image that runs the same everywhere.

### Which part was the most difficult?

Running `docker run` twice gave me a name conflict error: the name `fahma-volume-site` was already used by the first container. I learned that the first run had already worked, so I only needed to check it with `docker ps`. If I ever need to start over, `docker rm -f NAME` removes the old one.

## Troubleshooting Log

| Error | Cause | Fix |
|---|---|---|
| `container name is already in use` | I ran `docker run --name` twice | Use the running container, or `docker rm -f fahma-volume-site` |
| `docker: unknown command: docker ps-a` | Missing space | Type `docker ps -a` |
| `permission denied ... docker.sock` | My user is not in the docker group | Use `sudo` |

## Summary

A Docker **volume** is a live connection between a folder on my computer and a folder inside a container, like a window between two rooms. With `COPY`, my file is copied into the image once, so changes need a rebuild. With `-v $(pwd):/usr/local/apache2/htdocs/`, Apache reads my files directly, so changes show up the moment I save and refresh. `$(pwd)` fills in my current folder's full path. I checked the connection with `docker inspect` and found my folder as the `Source` and Apache's web folder as the `Destination`. When I removed the container, my files were still safe on my computer.
