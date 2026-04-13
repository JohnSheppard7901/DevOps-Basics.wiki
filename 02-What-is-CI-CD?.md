
## Definition
 
CI/CD stands for **Continuous Integration** and **Continuous Delivery/Deployment** —
the practice of automatically building, testing, and delivering code changes.
 
---
 
## CI – Continuous Integration
 
> *"Every push is automatically built and tested."*
 
Whenever you push code to a repository, the following runs automatically:
 
1. Code is compiled (build)
2. Tests are executed
3. You get immediate feedback on whether something broke
 
**Goal:** Catch integration errors early, before they pile up.
 
---
 
## CD – Continuous Delivery vs. Continuous Deployment
 
| | Continuous **Delivery** | Continuous **Deployment** |
|---|---|---|
| What | Code is always *deployable* | Code is deployed automatically |
| Trigger | Manual deploy step required | Fully automatic after green tests |
| When useful | When manual approval is needed | When test coverage is high and mature |
 
---
 
## A Typical Pipeline
 
```
Push to Git
    ↓
[Build]             ← compile, resolve dependencies
    ↓
[Test]              ← unit tests, integration tests
    ↓
[Code Quality]      ← linting, security scan (optional)
    ↓
[Deploy Staging]    ← automatically deploy to test environment
    ↓
[Deploy Production] ← manual (Delivery) or automatic (Deployment)
```
 
---
 
## Example: GitHub Actions (YAML)
 
```yaml
name: CI Pipeline
 
on: [push]
 
jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
 
      - name: Build
        run: dotnet build        # or: ./mvnw package
 
      - name: Test
        run: dotnet test         # or: ./mvnw test
```
 
### Key terms in the YAML
 
| Term | Meaning |
|---|---|
| `on` | What triggers the pipeline (e.g. push, pull request) |
| `jobs` | Independent units of work that can run in parallel |
| `steps` | Sequential actions within a job |
| `runs-on` | The OS/environment the job runs on |
| `uses` | Reuses a pre-built action (e.g. checkout code) |
| `run` | Executes a shell command |
 
---
 
## Why CI/CD Matters
 
Without CI/CD:
- Bugs are found late (expensive to fix)
- Deployments are manual, error-prone, and stressful
- Teams deploy rarely → each release is a big risk
 
With CI/CD:
- Bugs are caught immediately after a bad commit
- Deployments are automated and repeatable
- Teams deploy frequently → smaller changes, lower risk
 

 