# Pattern Name: Shared-Deployment Monorepo

## 🏷️ Category
Deployment / CI-CD / Repository Strategy

## 🎯 Intent
- Maintain multiple workloads (e.g., REST API, cron jobs, workers) in a **single repository**.
- Deploy all workloads together using a **shared deployment pipeline and release lifecycle**.
- Simplify coordination, versioning, and operational ownership.

## 📖 Motivation / Problem
- Some systems have workloads that are:
  - Tightly coupled
  - Released together
  - Operated by the same team
- Independent deployments add unnecessary complexity:
  - Multiple pipelines
  - Version skew
  - Coordination overhead
- Teams need a **simpler, unified deployment model** while retaining modular code structure.

## 🧩 Applicability
- Small to medium-sized platforms
- Workloads with shared data models or business logic
- Single-team ownership
- Systems where **atomic releases** are preferred
- Examples:
  - REST API + cron jobs
  - API + background workers
  - API + scheduled maintenance tasks

## 💡 Solution
- Use a **monorepo** to host all workloads.
- Share a **single CI/CD pipeline** and release version.
- Build all modules together and deploy them as part of one release.
- Allow different runtime configurations per workload while keeping deployment synchronized.

### Example Repository Structure (Need to update)
```text
repo/
├── apps/
│   ├── api/
│   └── cron/
├── shared/
│   ├── config/
│   └── utils/
├── .github/workflows/
│   └── deploy.yml
