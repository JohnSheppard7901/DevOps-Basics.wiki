
## What is a Pipeline?
 
> CI/CD is the concept. The pipeline is how you implement it!

A pipeline is an **automated sequence of steps** that runs every time you push code.
It takes your raw source code and moves it through a defined process –
building, testing, and eventually deploying it – without any manual intervention.
 
Think of it like an assembly line in a factory:
- Raw material (your code) goes in at one end
- Each station does one specific job
- A finished, tested, deployable product comes out at the other end
- If something is broken at any station, the line stops immediately
 
---
 
## Why Pipelines Exist
 
Without a pipeline, this process is manual:
1. Developer writes code
2. Developer remembers to run tests locally (or forgets)
3. Developer manually builds the artifact
4. Someone manually copies it to a server
5. It works – or it doesn't, and nobody knows why
 
**Problems:** slow, error-prone, inconsistent, not reproducible.
 
With a pipeline, every single push goes through the exact same steps automatically.
The team always knows the current state of the codebase.
 
---
 
## Anatomy of a Pipeline
 
A pipeline is made up of **Stages** and **Jobs**.
 
### Stages
A stage is a logical phase of the pipeline. Stages run **sequentially** – one after another.
If a stage fails, the pipeline stops and the following stages do not run.
 
### Jobs
A job is a concrete unit of work inside a stage. Jobs within the same stage can run **in parallel**.
 
```
Pipeline
├── Stage: Build
│   └── Job: compile-app
├── Stage: Test
│   ├── Job: unit-tests        ← these two run in parallel
│   └── Job: integration-tests ← at the same time
├── Stage: Package
│   └── Job: build-docker-image
└── Stage: Deploy
    └── Job: deploy-to-staging
```
 
---
 
## A Typical Pipeline Step by Step
 
Here is what happens from the moment you push code to the moment it is deployed:
 
```
You push code to Git
        ↓
┌─────────────────────────────────────────────┐
│ Stage 1: Build                              │
│  - Restore dependencies (NuGet / Maven)     │
│  - Compile the code                         │
│  - Produce the artifact (.dll / .jar)       │
└──────────────────┬──────────────────────────┘
                   │ success
┌──────────────────▼──────────────────────────┐
│ Stage 2: Test                               │
│  - Run unit tests                           │
│  - Run integration tests                    │
│  - Check code coverage                      │
└──────────────────┬──────────────────────────┘
                   │ success
┌──────────────────▼──────────────────────────┐
│ Stage 3: Package                            │
│  - Build a Docker image from the artifact   │
│  - Push the image to a container registry   │
└──────────────────┬──────────────────────────┘
                   │ success
┌──────────────────▼──────────────────────────┐
│ Stage 4: Deploy                             │
│  - Pull the image on the target server      │
│  - Start the new container                  │
│  - Old container is replaced                │
└─────────────────────────────────────────────┘
```
 
If **any stage fails**, the pipeline stops. The broken code never reaches production.
 
---
 
## Pipeline as Code
 
Modern pipelines are not configured through a UI – they are written as code,
usually in a **YAML file** that lives inside your repository.
 
This means your pipeline is versioned alongside your code.
If someone changes the pipeline, that change is tracked in Git just like any other code change.
 
### Example: GitHub Actions
 
The pipeline is defined in `.github/workflows/ci.yml`:
 
```yaml
name: CI/CD Pipeline
 
on:
  push:
    branches: [main]
 
jobs:
 
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
 
      - name: Restore dependencies
        run: dotnet restore
 
      - name: Build
        run: dotnet build --no-restore
 
  test:
    runs-on: ubuntu-latest
    needs: build           # only runs if "build" job succeeded
    steps:
      - uses: actions/checkout@v3
 
      - name: Run tests
        run: dotnet test --no-build
 
  package:
    runs-on: ubuntu-latest
    needs: test            # only runs if "test" job succeeded
    steps:
      - uses: actions/checkout@v3
 
      - name: Build Docker image
        run: docker build -t my-app:${{ github.sha }} .
 
      - name: Push to registry
        run: docker push my-app:${{ github.sha }}
 
  deploy:
    runs-on: ubuntu-latest
    needs: package         # only runs if "package" job succeeded
    steps:
      - name: Deploy to staging
        run: echo "deploying..."   # in reality: SSH into server or call deploy API
```
 
### Key concepts in the YAML
 
| Concept | Meaning |
|---|---|
| `on: push` | The pipeline triggers on every push to `main` |
| `jobs` | Each top-level entry is a job |
| `needs` | Defines dependencies between jobs – enforces order |
| `steps` | The individual commands inside a job |
| `runs-on` | The machine/OS the job runs on (provided by GitHub) |
| `uses` | Reuses a pre-built action (e.g. checking out your code) |
| `run` | Executes a shell command |
 
---
 
## Artifacts in a Pipeline
 
When the Build stage compiles your code, it produces an **artifact** (see [What is DevOps](../01_Grundlagen/what_is_devops.md)).
This artifact is then passed to the next stages.
 
The key principle: **build once, deploy the same artifact everywhere.**
 
```
Build stage produces:  my-app.jar  (or Docker image)
                            ↓
              deployed to Staging  ← same artifact
                            ↓
              deployed to Production ← same artifact, not rebuilt
```
 
This guarantees that exactly what was tested is what goes to production.
If you rebuilt the artifact for each environment, subtle differences could creep in.
 
---
 
## When a Pipeline Fails
 
When a stage fails, the pipeline stops and the team gets notified (e.g. via email or Slack).
 
Common failure scenarios:
 
| Failure | Stage | What it means |
|---|---|---|
| Compilation error | Build | Code does not compile – syntax error or missing dependency |
| Failing test | Test | A unit or integration test did not pass |
| Image build error | Package | Something wrong with the Dockerfile |
| Deploy error | Deploy | Server unreachable, wrong credentials, out of memory |
 
The earlier in the pipeline a problem is caught, the cheaper it is to fix.
A failing test caught in Stage 2 is much better than a bug discovered in production.
 