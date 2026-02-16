<!--
Sync Impact Report:
- Version change: 1.1.0 -> 1.2.0
- Added sections:
    - Key Standards (Containerization, Helm, Manifests, AIOps, Local Env)
    - Constraints (Resource Limits, Timeframe, No Manual Edits)
    - Success Criteria (Functionality, Technical, Quality)
    - Implementation Rules
    - Validation Requirements
    - Documentation Standards
    - Phase-Specific Notes
- Modified principles:
    - Refined VII-XI to align with Phase 4 Kubernetes deployment requirements.
- Templates requiring updates:
    - .specify/templates/plan-template.md (✅ updated/aligned)
    - .specify/templates/spec-template.md (✅ aligned)
    - .specify/templates/tasks-template.md (✅ aligned)
- Follow-up TODOs: None.
-->

# Phase 4 - Local Kubernetes Deployment of Todo Chatbot Constitution

## Core Principles

### I. Spec-Driven Development (SDD)
All functional changes MUST originate from a formal specification in the `/specs/` directory, followed by a technical implementation plan and a granular task list. Code implementation only begins after the specification and plan are ratified.

### II. Tool-First Intelligence (MCP)
Every core business capability MUST be exposed via standardized Model Context Protocol (MCP) tools. The AI agent MUST NOT interact with the database or business logic directly; it MUST use these standardized interfaces to ensure observability, control, and protocol-level isolation.

### III. Strict Security & Multi-tenancy
Mandatory JWT verification via Better Auth is required for every request. All data access MUST be strictly isolated by `user_id` at both the database layer (SQLModel) and the MCP tool level. Proving data isolation through automated security tests is a non-negotiable success criterion for every feature.

### IV. Model-Driven Architecture (SQLModel)
SQLModel serves as the single source of truth for database schema, API validation, and internal data structures. Every core entity (Task, Conversation, Message) MUST be defined as a SQLModel class to ensure type safety and consistency across the stack.

### V. Conversational Integrity
Every chat interaction MUST be persisted in the `Conversation` and `Message` tables. The chat endpoint MUST remain stateless, reconstructing the necessary context from the database for each agent invocation. This ensures that the system remains robust, auditable, and capable of long-term memory.

### VI. Test-First & Verifiable Quality
Test-Driven Development (TDD) is the standard for all core logic. Every User Story defined in a specification MUST have an associated independent test journey. No PR shall be merged without passing all unit, integration, and security-focused regression tests.

### VII. Spec-Driven Deployment (SDD-Infra)
All Kubernetes and Docker configurations MUST be generated from specifications; no manual editing of YAML or Dockerfiles. This ensures that the infrastructure remains in sync with the application requirements and is easily recreatable.

### VIII. AI-Assisted Operations (AIOps)
Use Gordon (Docker AI), kubectl-ai, and kagent for all infrastructure tasks; manual commands are only allowed for verification. This principle ensures that the deployment process is driven by AI intelligence and follows established patterns.

### IX. Reproducibility & Infrastructure as Code (IaC)
The entire deployment MUST be repeatable from scratch using the specifications and provided scripts. All cluster resources (deployments, services, configmaps, secrets) MUST be defined in Helm charts and versioned.

### X. Security by Default (Kubernetes)
Secrets MUST NEVER be hardcoded; use environment variables or Kubernetes secrets. RBAC and network policies should be used where appropriate to ensure a secure local cluster environment.

### XI. Minimal Resource Footprint (Local K8s)
Deployments MUST respect local Minikube resource limits (CPU, memory) to avoid instability. Resource requests and limits MUST be explicitly defined in all Kubernetes manifests.

## Key Standards

### Containerization
- Frontend and backend must be containerized using Dockerfiles.
- Gordon must be used for Dockerfile generation and optimization.
- Images must be tagged with meaningful versions and documented.

### Helm Charts
- All Kubernetes resources must be packaged in Helm charts.
- Charts must be parameterized (values.yaml) for environment differences.
- Use kubectl-ai or kagent to generate initial chart structure.

### Kubernetes Manifests
- Define Deployments with resource requests/limits.
- Expose services via ClusterIP or NodePort as needed.
- Use ConfigMaps for environment variables (except secrets).
- Secrets for API keys (Cohere, etc.) must be stored securely.

### AIOps Tools
- **Gordon**: Used for Dockerfile creation, image builds, and Docker Compose (if needed).
- **kubectl-ai**: Used for generating Kubernetes resources and debugging.
- **kagent**: Used for cluster health analysis and optimisation.

### Local Environment
- **Deployment target**: Minikube with Docker driver.
- All components must run inside the cluster.
- **External connectivity**: Ensure network policies allow egress to Neon database (cloud) if used.

## Constraints
- **Resource Limits**: Minikube VM allocated memory ≤ 4GB, CPU ≤ 4 cores; deployments must fit within these limits.
- **Timeframe**: Completion within hackathon schedule (by Jan 4, 2026).
- **No Manual Edits**: All configuration files must be generated via the AI agent from specs; any manual tweak must be reflected back in specs.
- **Gordon Availability**: If Gordon is unavailable, fallback to standard Docker commands but document the alternative.
- **Kubernetes Version**: Must match the version provided by Minikube (v1.35.0).

## Success Criteria

### Functionality
- Frontend and backend pods are running and healthy.
- Chatbot functionality (Phase III) works when accessed via Minikube service.
- Database connection from cluster to Neon is successful.
- All environment variables and secrets are correctly injected.

### Technical
- Dockerfiles exist for both frontend and backend, built and tagged.
- Helm charts for both services are created and installable.
- kubectl-ai and kagent commands have been used and logged.
- Deployment can be torn down and recreated with `helm uninstall` and `helm install`.

### Quality
- Zero manual coding violations – all code/config generated from specs.
- Resource limits prevent OOM kills.
- Logs show no persistent errors.
- AI tools usage is documented.

## Implementation Rules
1. **Spec-First**: Write complete deployment specs before any configuration generation.
2. **AI-Driven**: Use AI tools (Gordon, kubectl-ai, kagent) via appropriate prompts.
3. **Iterate with AI**: If a tool fails, refine the spec and retry; do not manually fix YAML.
4. **Version Control**: All generated files (Dockerfiles, Helm charts, Kubernetes YAML) must be committed.
5. **Test After Each Step**: Verify container images build, helm install works, pods start.

## Validation Requirements
- [ ] Docker images build without errors.
- [ ] Helm install completes successfully.
- [ ] `kubectl get pods` shows all pods in Running state.
- [ ] Port-forward or NodePort access to frontend works.
- [ ] Chatbot responds to natural language commands.
- [ ] AI tools (Gordon, kubectl-ai, kagent) were used and their output recorded.

## Documentation Standards
- `README.md` must include instructions for:
  - Building Docker images (with AI tool commands).
  - Installing Helm charts.
  - Accessing the application.
  - Teardown.
- All specs stored in `/specs/phase4/` with clear naming.
- Logs of AI tool interactions (optional but recommended).

## Phase-Specific Notes
- This phase focuses on **deployment only**; no new features.
- Must preserve Phase III functionality unchanged.
- If using external Neon database, ensure network policies allow egress.
- AI tools may be used for Dockerfile creation and Kubernetes manifests.

## Governance

- **Supremacy**: This Constitution supersedes all other project documentation and practices.
- **Amendments**: Changes to these principles require a version bump (SemVer) and a corresponding update to the Sync Impact Report at the top of this file.
- **Compliance**: All Pull Requests MUST include a "Constitution Check" in their implementation plan to justify any deviations or confirm adherence to these rules.
- **Versioning**: MAJOR bumps for principle removals, MINOR for additions, PATCH for clarifications.

**Version**: 1.2.0 | **Ratified**: 2026-02-11 | **Last Amended**: 2026-02-15
