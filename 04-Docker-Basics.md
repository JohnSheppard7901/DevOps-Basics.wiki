
## The Problem Docker Solves
 
You build an app on your machine. It works perfectly.
You share it with a colleague – it crashes.
 
> *"It works on my machine."*
 
The reason: different OS, different runtime versions, different environment variables, missing dependencies.
 
**Docker solves this** by packaging your app together with everything it needs to run – so it behaves identically on every machine.
 
---
 
## What is Containerization?
 
Containerization means bundling an application together with its entire runtime environment into a self-contained unit called a **container**.
 
A container includes:
 
- **The application code**                                                                                                                           
  Your compiled program – for example the `.jar` file of your Spring Boot app or the `.dll` of your .NET app.
  This is the actual logic you wrote.
 
- **The runtime**                                                                                                                           
  The environment your code needs in order to execute at all.
  Your code is not a standalone program – it needs an interpreter or virtual machine to run on.
  A `.jar` file for example cannot run on its own, it needs the Java Runtime (JDK/JRE) to be installed.
  A `.dll` needs the .NET runtime. The container ships this runtime bundled with your app,
  so the host machine does not need to have it installed.
 
- **Dependencies and libraries**                                                                                                                           
  Additional packages your code relies on that you did not write yourself.
  In .NET these are your NuGet packages, in Java/Spring Boot these are your Maven or Gradle dependencies
  (e.g. `Newtonsoft.Json`, `Spring Security`, `Entity Framework`).
  Without these, your code would not compile or run because it references code that lives in those packages.
 
- **Configuration files**                                                                                                                           
  Settings your app needs at startup – for example which database to connect to,
  which port to listen on, or which log level to use.
  In .NET this is typically `appsettings.json`, in Spring Boot `application.properties` or `application.yml`.
 

The container runs in isolation from the host system and from other containers. It does not know or care what OS or machine it runs on.
 
### Container vs. Virtual Machine
 
A common question: isn't that just a Virtual Machine?
 
| | Virtual Machine | Container |
|---|---|---|
| Includes | Full guest OS | Only app + dependencies |
| Size | Several GB | Usually MB |
| Startup time | Minutes | Seconds |
| Isolation | Very strong | Strong |
| Use case | Run different OS | Run apps consistently |
 
Containers share the host OS kernel – that is why they are so much lighter and faster than VMs.
 
---

## What is a Docker Image?
 
A **Docker Image** is a read-only blueprint for a container.
It defines what the container will contain and how it starts.
 
Think of it like a **class** in object-oriented programming:
 
| OOP | Docker |
|---|---|
| Class | Image |
| Instance (Object) | Container |
 
You can create many containers from the same image, just like you can instantiate a class multiple times.

Images come from two places:
- **Docker Hub** – a public registry with thousands of ready-made images (e.g. `postgres`, `nginx`, `redis`)
- **Built by you** – using a Dockerfile (see below)
 
When you ran your database, Docker pulled a ready-made `postgres` image from Docker Hub
and started a container from it. You did not need a Dockerfile for that,
because someone else already built and published that image.
 
--- 

## What is a Container?
 
A **container** is a running instance of an image.
 
When you started your database earlier, Docker took a PostgreSQL (or similar) image and started a container from it. That container had its own filesystem, its own network port, and ran in isolation – but used your host machine's resources.
 
```
Docker Image (blueprint)
        ↓
docker run
        ↓
Container (running instance)
```
 
You can:
- start and stop containers
- run multiple containers from the same image simultaneously
- delete a container without affecting the image
 
---
 

## The Dockerfile – Building Your Own Image
 
A **Dockerfile** is a text file that describes how to build a custom image for **your own application**.
 
You only need a Dockerfile when you want to package **your own code** into an image.
For standard software like databases, web servers, or caches, you just use the ready-made images from Docker Hub.
 
### When do you need a Dockerfile?
 
| Situation | Do you need a Dockerfile? |
|---|---|
| Running a PostgreSQL database | ❌ No – use the official `postgres` image |
| Running an nginx web server | ❌ No – use the official `nginx` image |
| Running **your own** .NET or Spring Boot app | ✅ Yes – you need to build a custom image |
 
### Example: Dockerfile for a .NET App
 
```dockerfile
# 1. Start from an official base image (already has the .NET runtime installed)
FROM mcr.microsoft.com/dotnet/aspnet:8.0
 
# 2. Set the working directory inside the container
WORKDIR /app
 
# 3. Copy your compiled app into the container
COPY ./publish .
 
# 4. Define the command that runs when the container starts
ENTRYPOINT ["dotnet", "MyApp.dll"]
```
 
Step by step:
- `FROM` – you don't start from scratch, you build on top of an existing base image
- `WORKDIR` – sets the folder you're working in inside the container (like `cd /app`)
- `COPY` – copies your built artifact (the `.dll`) from your machine into the image
- `ENTRYPOINT` – the command Docker runs when the container starts
 
### Building and running a custom image
 
```bash
# Build an image from the Dockerfile in the current directory, tag it as "my-app:1.0"
docker build -t my-app:1.0 .
 
# Run a container from your custom image
docker run -p 8080:80 my-app:1.0
```
 
---
 
## docker-compose.yml – Running Multiple Containers Together
 
In a real project, you rarely run just one container.
A typical setup might be: your app + a database + maybe a cache like Redis.
 
Starting each container manually with `docker run` would be tedious and error-prone.
**Docker Compose** solves this – it lets you define all your containers in a single `docker-compose.yml` file
and start everything with one command.
 
### Example: App + Database
 
```yaml
services:
 
  # Your application
  app:
    build: .                  # Build an image from the Dockerfile in the current directory
    ports:
      - "8080:80"             # Map port 8080 on your machine to port 80 inside the container
    depends_on:
      - db                    # Wait for the database to start first
    environment:
      - ConnectionStrings__Default=Host=db;Database=mydb;Username=user;Password=secret
 
  # The database – uses a ready-made image, no Dockerfile needed
  db:
    image: postgres:16        # Pull this image directly from Docker Hub
    ports:
      - "5432:5432"
    environment:
      - POSTGRES_DB=mydb
      - POSTGRES_USER=user
      - POSTGRES_PASSWORD=secret
```
 
### Key fields in docker-compose.yml
 
| Field | Purpose |
|---|---|
| `services` | Defines all the containers that belong together |
| `image` | Use a ready-made image from Docker Hub |
| `build` | Build a custom image from a Dockerfile (used for your own app) |
| `ports` | Map a port on your machine to a port inside the container |
| `environment` | Set environment variables inside the container |
| `depends_on` | Define startup order between containers |
 
### Starting and stopping
 
```bash
# Start all containers defined in docker-compose.yml (in the background)
docker compose up -d
 
# Stop and remove all containers
docker compose down
 
# View logs of all running containers
docker compose logs
 
# Rebuild images (e.g. after changing your Dockerfile)
docker compose up -d --build
```
 
---
 
## Dockerfile vs. docker-compose.yml – The Big Picture
 
This is the most important thing to understand:
 
| | Dockerfile | docker-compose.yml |
|---|---|---|
| **Purpose** | Defines how to build a single image | Defines how to run multiple containers together |
| **Used for** | Packaging your own application | Connecting app + database + other services |
| **Output** | A Docker Image | Running containers |
| **Command** | `docker build` | `docker compose up` |
| **Needed for** | Your own app code | Any multi-container setup |
 
They are not alternatives – **they work together**:
 
```
Your App Code
      +
  Dockerfile          →   docker build   →   Image of your app
                                                     ↓
docker-compose.yml    →   docker compose up  →   your app container
                                               +  postgres container
                                               +  redis container
                                               (all connected and running)
```
 
In the example above:
- The `app` service uses `build: .` → Docker Compose reads your Dockerfile and builds the image automatically
- The `db` service uses `image: postgres:16` → no Dockerfile needed, image comes from Docker Hub
 
---





---
 
## Port Mapping explained
 
```
ports:
  - "8080:80"
     │     └── port inside the container (your app listens here)
     └───────── port on your host machine (you open this in your browser)
```
 
When you access `http://localhost:8080`, Docker forwards that to port 80 inside the container.
---
 
## Key Docker Commands
 
```bash
# Pull an image from Docker Hub
docker pull postgres
 
# Run a single container
docker run -d --name my-db -p 5432:5432 postgres
 
# List running containers
docker ps
 
# Stop / remove a container
docker stop my-db
docker rm my-db
 
# List local images
docker images
 
# Build an image from a Dockerfile
docker build -t my-app:1.0 .
 
# Docker Compose
docker compose up -d        # start all services
docker compose down         # stop and remove all containers
docker compose logs         # view logs
docker compose up --build   # rebuild and restart
```
 