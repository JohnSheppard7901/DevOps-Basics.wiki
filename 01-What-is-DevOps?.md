## Definition
 
DevOps is a **culture and methodology** that bridges the gap between Development (*Dev*) and Operations (*Ops*).
The goal is to deliver software faster, more reliably, and more frequently.
 
## Core Principles
 
- **Collaboration** – Dev and Ops share ownership of the product
- **Automation** – manual steps get automated (tests, deployments, infrastructure, ...)
- **Continuous Improvement** – fast feedback loops, iterative progress
- **Shift Left** – quality and security are checked early in the process, not just at the end
 
## The DevOps Lifecycle
 
```
Plan → Code → Build → Test → Release → Deploy → Operate → Monitor
                                                               ↓
                                                     (Feedback back to Plan)
```
 
| Phase | Description |
|---|---|
| Plan | Define features, bugs, requirements |
| Code | Write and review code |
| Build | Compile, resolve dependencies |
| Test | Automated tests (unit, integration, ...) |
| Release | Prepare artifact for deployment |
| Deploy | Roll out to environment (staging, production) |
| Operate | Keep the system running |
| Monitor | Observe metrics, logs, errors → feed back into planning |
 


### Key Terms
 
**Artifact** – the output of a build step. The finished, executable file that gets produced from your source code and then deployed. Examples:
 
| Technology | Artifact |
|---|---|
| .NET | `.dll` or `.exe` |
| Spring Boot | `.jar` |
| Docker | Container Image |
| Frontend | bundled `dist/` folder |
 
**Environment** – a separate, isolated instance where your application runs. Each environment serves a different purpose:
 
| Environment | Purpose |
|---|---|
| Development (Dev) | Local or shared sandbox for active development |
| Staging | Production-like environment for final testing before release |
| Production (Prod) | The live system used by real users |
 
### A Real-World Example
 
Imagine you push a bug fix to your Spring Boot app:
 
1. **Build** – Maven compiles your code and packages it into a `.jar` (artifact)
2. **Test** – your unit and integration tests run automatically
3. **Release** – the `.jar` is versioned and stored (e.g. in a package registry)
4. **Deploy Staging** – the artifact is deployed to the staging environment for final checks
5. **Deploy Production** – after approval, the same artifact goes live in production
6. **Monitor** – logs and metrics are watched; if something breaks, the feedback loop starts again
 

## DevOps vs. Traditional Development
 
| | Traditional | DevOps |
|---|---|---|
| Team structure | Dev and Ops siloed | Shared responsibility |
| Release frequency | Monthly / quarterly | Daily / on every push |
| Feedback speed | Slow (end of cycle) | Fast (automated, continuous) |
| Failure handling | Avoid at all costs | Fail fast, recover fast |