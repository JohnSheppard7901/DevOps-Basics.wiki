## The Gap Between "It Works on My Machine" and a Real Website
 
When you develop locally, your app runs on your own computer.
`localhost:8080` means: your computer itself is the server.
Only you can access it – nobody else on the internet can reach it.
 
For a real website that anyone in the world can open, your app needs to run on a machine that is:
- **Always on** – your laptop gets shut down, a production server does not
- **Publicly reachable** – it has a fixed IP address that the internet can connect to
- **Reliable and fast** – it can handle many users at the same time
- **Maintained** – hardware failures, security updates, and backups are handled
 
You could theoretically buy your own server and put it in your basement.
But in practice, almost every company rents servers from a **Cloud Provider** instead.
 
---
 
## What is a Cloud Provider?
 
A **Cloud Provider** is a company that owns massive data centers around the world
and rents out computing resources (servers, storage, networking) on demand.
 
You do not buy hardware – you pay for what you use, when you use it.
Need more power? Scale up in minutes. Need less? Scale down and pay less.
 
### The Big Three
 
| Provider | Company | Known for |
|---|---|---|
| **AWS** (Amazon Web Services) | Amazon | Largest, most services, most widely used |
| **Azure** | Microsoft | Strong .NET integration, popular in enterprise |
| **GCP** (Google Cloud Platform) | Google | Strong in data and machine learning |
 
In a DevOps job you will encounter all three. The concepts are the same across all of them –
the services just have different names.
 
### What They Offer
 
Cloud providers do not just give you raw servers. They offer hundreds of services, but the most important categories are:
 
| Category | What it means | AWS example | Azure example |
|---|---|---|---|
| **Compute** | Rent a virtual server to run your app | EC2 | Virtual Machine |
| **Container hosting** | Run Docker containers without managing servers | ECS / EKS | ACI / AKS |
| **Database** | Managed database (no setup, automatic backups) | RDS | Azure SQL |
| **Storage** | Store files (images, backups, artifacts) | S3 | Blob Storage |
| **Container Registry** | Store Docker images | ECR | ACR |
| **DNS** | Map a domain name to your server | Route 53 | Azure DNS |
 
You rarely build everything yourself – you combine these managed services
so you can focus on your application instead of infrastructure.
 
---
 
## IaaS vs. PaaS vs. SaaS
 
Cloud services come in three levels of abstraction.
The higher the level, the less you manage yourself.
 
```
                        You manage:
┌─────────────────────────────────────────────────────┐
│ SaaS  (Software as a Service)                       │  Nothing – just use the app
│  e.g. Gmail, GitHub, Jira                           │
├─────────────────────────────────────────────────────┤
│ PaaS  (Platform as a Service)                       │  Only your code
│  e.g. Azure App Service, Heroku, Railway            │  Provider manages OS, runtime,
│                                                     │  scaling, patching
├─────────────────────────────────────────────────────┤
│ IaaS  (Infrastructure as a Service)                 │  OS, runtime, dependencies,
│  e.g. AWS EC2, Azure Virtual Machine                │  your app, scaling
│                                                     │  Provider manages only hardware
└─────────────────────────────────────────────────────┘
```
 
**For a junior developer / DevOps role:**
- You will mostly work with **PaaS** for simpler deployments
- And **IaaS + containers (Kubernetes)** for more complex setups
 
---
 
## The Journey: From Your Code to a Live Website
 
Here is the complete path your application takes from your local machine to production.
 
### Step 1 – Your App is Ready Locally
 
You have written your Spring Boot or .NET backend and your frontend.
Everything runs on `localhost`. Time to ship it.
 
```
Your machine
├── backend/   (Spring Boot .jar or .NET .dll)
└── frontend/  (React, Angular, or similar – builds to static HTML/CSS/JS files)
```
 
### Step 2 – Containerize Your App
 
You write a **Dockerfile** for your backend (and optionally your frontend)
so it can run consistently anywhere – not just on your machine.
 
```dockerfile
# Example: Spring Boot
FROM eclipse-temurin:21-jre
WORKDIR /app
COPY target/my-app.jar .
ENTRYPOINT ["java", "-jar", "my-app.jar"]
```
 
```dockerfile
# Example: .NET
FROM mcr.microsoft.com/dotnet/aspnet:8.0
WORKDIR /app
COPY publish/ .
ENTRYPOINT ["dotnet", "MyApp.dll"]
```
 
For the frontend, you typically do not containerize it at all –
static files (HTML, CSS, JS) are served directly from a **CDN or storage bucket** (more on this below).
 
### Step 3 – Push Your Code to Git
 
You push your code to GitHub (or GitLab, Azure DevOps, etc.).
This triggers your **CI/CD pipeline**.
 
### Step 4 – The CI/CD Pipeline Runs
 
The pipeline automatically:
1. Builds your app (compiles code, resolves dependencies)
2. Runs your tests
3. Builds a Docker image from your Dockerfile
4. Pushes the image to a **Container Registry** (e.g. GHCR, ACR, ECR)
 
```
Git push
    ↓
Pipeline builds Docker image
    ↓
Image pushed to registry: ghcr.io/my-company/my-app:a3f9c12
```
 
### Step 5 – Deploy to a Server
 
Now the image is in the registry. The next step is getting it running on a real server.
 
There are two common approaches depending on the complexity of your project:
 
---
 
#### Option A – PaaS (Simple, good starting point)
 
Services like **Azure App Service**, **AWS Elastic Beanstalk**, or **Railway** let you deploy
a Docker container without managing any servers yourself.
 
You point the service at your container image, configure environment variables (database URL, API keys etc.),
and the provider handles everything else – the OS, scaling, SSL certificates, restarts on crash.
 
```
Container Registry
        ↓
Azure App Service / Railway
  → pulls your image
  → runs it on managed infrastructure
  → gives you a public URL: https://my-app.azurewebsites.net
```
 
**Best for:** smaller projects, early-stage apps, teams without a dedicated DevOps engineer.
 
---
 
#### Option B – Kubernetes (Complex, industry standard for larger systems)
 
For larger applications with multiple services, high traffic, or strict reliability requirements,
the image gets deployed to a **Kubernetes cluster**.
 
```
Container Registry
        ↓
Kubernetes Cluster (e.g. AKS on Azure, EKS on AWS)
  → pulls image
  → runs 3 Pods (replicas) of your app
  → load balances traffic across them
  → restarts crashed Pods automatically
  → performs rolling updates on new deployments
```
 
**Best for:** production systems that need scaling, high availability, and zero-downtime deployments.
 
---
 
### Step 6 – The Frontend
 
The frontend is a special case. After building (e.g. `npm run build`),
it produces static files: HTML, CSS, and JavaScript.
These do not need a running server – they just need to be *served*.
 
The standard approach is to upload them to a **CDN (Content Delivery Network)**:
 
| Provider | Service |
|---|---|
| AWS | S3 + CloudFront |
| Azure | Static Web Apps or Blob Storage + CDN |
| Netlify / Vercel | Simple hosting for frontend-only projects |
 
A CDN stores your files on servers around the world and delivers them from the location closest to the user –
making your frontend fast regardless of where the user is.
 
```
npm run build → dist/ folder (static files)
        ↓
Upload to CDN (e.g. Azure Static Web Apps)
        ↓
User in Tokyo → gets files from Tokyo CDN node
User in Vienna → gets files from Frankfurt CDN node
```
 
### Step 7 – Domain and HTTPS
 
Your app is running, but right now it has an ugly URL like `https://my-app.azurewebsites.net`.
 
To get `https://www.my-app.com` you need:
- A **domain name** – bought from a registrar (e.g. Namecheap, GoDaddy, or directly from the cloud provider)
- **DNS configuration** – pointing your domain to your server's IP address
- An **SSL certificate** – enables HTTPS (most cloud providers generate this automatically)
 
---
 
## The Complete Picture
 
```
Developer
    ↓ git push
GitHub / GitLab
    ↓ triggers
CI/CD Pipeline
    ↓ builds & tests
Docker Image → pushed to Container Registry
                            ↓
                    Cloud Provider (Azure / AWS / GCP)
                    ├── Backend → App Service or Kubernetes
                    └── Frontend → CDN (Static Web Apps / S3)
                            ↓
                    Domain + HTTPS (DNS + SSL)
                            ↓
                    https://www.my-app.com  ← accessible to everyone
```
 
---
 
## Summary: What You Need for a Production Deployment
 
| What | Why |
|---|---|
| **Dockerfile** | Packages your app so it runs anywhere |
| **Container Registry** | Stores your Docker image |
| **CI/CD Pipeline** | Automates build, test, and deploy on every push |
| **Cloud Provider** | Provides the infrastructure to run your app 24/7 |
| **PaaS or Kubernetes** | Runs your container in the cloud |
| **CDN** | Serves your frontend fast to users worldwide |
| **Domain + DNS + SSL** | Makes your app reachable at a real URL with HTTPS |
 