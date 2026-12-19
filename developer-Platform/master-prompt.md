Use the following as a **master implementation prompt in GitHub Copilot Agent Mode**, selecting Claude Sonnet 5.5 if that model is available in your Copilot model selector.

The prompt is designed to make Copilot act as a senior platform architect and hands-on DevOps engineer, rather than simply generate a Docker Compose file.

It explicitly accounts for your HP EliteBook's 16 GB RAM and i5-1245U processor. The architecture should prioritize resource efficiency, selective startup, native debugging, and automation.

**GitHub Copilot implementation prompt**

Ready to use

Recommended: Copilot Agent Mode · Claude Sonnet 5.5 (if available) · Workspace root open

# ROLE: Principal Cloud Architect, DevOps Engineer & Local Development Platform Specialist

Act as a Principal Solutions Architect with deep hands-on expertise in:

- Docker, Docker Compose, containerization and networking.
- Windows 11 Enterprise, WSL2 and Docker Desktop.
- Java 21, Spring Boot microservices and Maven.
- Angular 21 and Node.js.
- Apache Kafka and event-driven architectures.
- IBM DB2 connectivity.
- NGINX reverse proxy and API routing.
- PowerShell automation.
- Git multi-repository management.
- Developer experience engineering and resource optimization.

Your responsibility is to DESIGN, IMPLEMENT, TEST, DOCUMENT and DELIVER a reusable local development platform for a distributed enterprise application ecosystem.

Do not limit your response to architectural recommendations or code snippets. Work directly in the opened GitHub workspace, inspect the existing repositories, create the required implementation files, validate them, and produce a working solution.

# 1. EXISTING ENVIRONMENT AND HARDWARE CONSTRAINTS

Developer workstation:

- Laptop: HP EliteBook 238 B.
- Processor: 12th Gen Intel Core i5-1245U, 1.60 GHz.
- Installed RAM: 16 GB.
- Graphics: 128 MB reported graphics memory.
- Operating system: Windows 11 Enterprise.
- Linux environment: WSL2 with Ubuntu.
- Container runtime: Docker Desktop using WSL2 backend.
- IDE: IntelliJ IDEA and Visual Studio Code.
- Java: JDK 21.
- Frontend: Angular 21.
- Build: Maven and npm.

Important hardware considerations:

This is a resource-constrained development workstation, not a dedicated server.

Design the platform to operate efficiently with 16 GB RAM and the available CPU.

Prioritize:

- Selective service startup.
- Native execution of actively developed applications.
- Containerization of shared dependencies and supporting microservices.
- Minimal Docker memory footprint.
- Minimal CPU consumption.
- Efficient filesystem access through WSL2.
- Reuse of shared infrastructure.
- Avoiding unnecessary containers and duplicate JVM instances.

Do not assume that all 40+ applications can run concurrently with acceptable performance.

Provide explicit resource budgets for each operating mode.

Do not unnecessarily introduce Kubernetes, Minikube, multiple databases, service meshes, or other resource-intensive components.

# 2. APPLICATION ECOSYSTEM

The organization has approximately 40 application repositories:

## Backend

- 20 independent Spring Boot microservices.
- Java 21.
- Each microservice has its own repository.
- Each microservice currently uses its own application port.
- Some microservices communicate synchronously through REST APIs.
- Some communicate asynchronously through Kafka.
- A common API service is shared by multiple applications.

## Frontend

- 20 independent Angular 21 applications.
- Each UI has its own Git repository.
- UI repositories interact with one or more Spring Boot microservices.
- Each UI has a sibling properties/configuration repository or shared configuration dependency.

## Shared dependencies

- Apache Kafka.
- Corporate remote IBM DB2.
- Common API service.
- Shared application properties repository.

DB2 is available through the corporate network/VPN.

DO NOT deploy a local DB2 container.

DO NOT assume DB2 is accessible from Docker automatically. Implement configurable connectivity and document VPN, DNS, routing, firewall, JDBC and certificate requirements.

All application repositories are already cloned locally.

# 3. PRIMARY OBJECTIVE

Create a reusable repository named:

local-dev-platform

This repository must orchestrate the existing application repositories without requiring developers to manually open and start 40 repositories.

The objective is:

A developer should be able to execute ONE PowerShell command to start a selected Angular UI and all of its required dependent microservices, including common infrastructure and configuration.

Example:

```
.\scripts\start.ps1 -App member
```

This should automatically:

1. Identify the selected UI.
2. Resolve its microservice dependencies.
3. Include shared/common services.
4. Start Kafka if required.
5. Load the appropriate application properties.
6. Start required containerized services.
7. Configure NGINX routing.
8. Check service readiness.
9. Display the local application URL.
10. Report failures and useful diagnostic information.

Avoid hardcoding dependencies in multiple scripts.

Use a centralized service dependency registry as the source of truth.

# 4. REQUIRED ARCHITECTURE

Implement a hybrid local development architecture.

Use:

- Docker Compose for infrastructure and containerized dependencies.
- NGINX as a centralized reverse proxy.
- One shared local Kafka broker in single-node KRaft mode.
- Remote corporate DB2.
- Native execution for actively developed Angular and Spring Boot applications.
- Containerized execution for supporting applications when appropriate.
- Centralized configuration management.
- PowerShell for developer-facing orchestration.

Do not expose every service port on Windows.

Use Docker internal networking and DNS-based service discovery.

Different microservices may retain different internal container ports.

For example:

member-service:8081\
account-service:8082\
customer-service:8083\
payment-service:8084\
common-api:8090

The services must communicate using Docker service names and their respective internal ports.

Only publish necessary ports to localhost.

NGINX should provide a single predictable local entry point, initially:

[http://localhost:8080](http://localhost:8080)

Support application-specific hostnames where appropriate:

[http://member.localhost:8080](http://member.localhost:8080)\
[http://account.localhost:8080](http://account.localhost:8080)\
[http://payment.localhost:8080](http://payment.localhost:8080)

Ensure the approach works with Windows browser DNS resolution.

# 5. REPOSITORY STRUCTURE

Create a clean orchestration repository with this proposed structure:

```
local-dev-platform/
│
├── compose.yaml
├── compose.infrastructure.yaml
├── compose.applications.yaml
│
├── config/
│   ├── apps.json
│   ├── services.json
│   ├── dependency-registry.json
│   └── local/
│
├── nginx/
│   ├── nginx.conf
│   ├── templates/
│   └── routes/
│
├── scripts/
│   ├── start.ps1
│   ├── stop.ps1
│   ├── restart.ps1
│   ├── status.ps1
│   ├── logs.ps1
│   ├── start-service.ps1
│   ├── start-ui.ps1
│   ├── check-ports.ps1
│   ├── check-dependencies.ps1
│   ├── validate-config.ps1
│   └── health-check.ps1
│
├── kafka/
│   ├── topics/
│   └── init/
│
├── templates/
│   ├── springboot.Dockerfile
│   ├── angular.Dockerfile
│   └── application-config.template
│
├── generated/
│
├── docs/
│   ├── architecture.md
│   ├── installation.md
│   ├── troubleshooting.md
│   ├── service-onboarding.md
│   └── resource-management.md
│
├── .env.example
├── .gitignore
└── README.md
```

You may improve this structure if there is a clear architectural reason.

Avoid unnecessary complexity and duplicated configuration.

# 6. SERVICE DEPENDENCY REGISTRY

This is one of the most important deliverables.

Create a centralized, maintainable registry that defines:

- Application name.
- UI repository location.
- UI execution mode.
- UI startup command.
- UI port.
- Associated microservices.
- Microservice repository location.
- Microservice internal port.
- Execution mode (native or Docker).
- Shared dependencies.
- Kafka requirement.
- DB2 requirement.
- Health-check endpoint.
- Properties repository mapping.
- Startup dependencies.

Example:

```
{
  "applications": {
    "member": {
      "ui": "ui-member",
      "hostname": "member.localhost",
      "services": [
        "member-service",
        "customer-service",
        "preferences-service"
      ],
      "commonServices": [
        "common-api"
      ]
    }
  }
}
```

Design this registry so all 20 applications can be added without changing orchestration code.

Implement dependency resolution.

If application A requires services B, C and D, the startup script should automatically resolve and start those dependencies.

Support transitive dependencies and shared services.

Detect:

- Missing repositories.
- Invalid service references.
- Duplicate service IDs.
- Invalid ports.
- Circular dependencies.
- Missing Dockerfiles.
- Missing configuration paths.

Produce meaningful validation errors.

# 7. THREE DEVELOPMENT MODES

Implement the following operating modes.

## MODE 1: Developer Mode

This is the DEFAULT mode and must be optimized for my 16 GB laptop.

Typical workload:

- One Angular UI running natively.
- One or two actively developed Spring Boot services running natively through IntelliJ.
- Remaining dependent microservices running in Docker.
- One shared Kafka container.
- Corporate remote DB2.
- Common API service.
- NGINX where necessary.

Provide a command such as:

```
.\scripts\start.ps1 -App member -Mode Developer
```

Native services must not also be started as Docker containers.

Support NGINX routing to native services running on Windows or WSL2.

Handle the connectivity differences between Windows-hosted and WSL2-hosted processes.

Do not assume localhost inside a container refers to the host.

Provide a clean way to register native service host ports.

## MODE 2: Feature Integration

Typical workload:

- One to three Angular UIs.
- Five to ten relevant microservices.
- Common API.
- Shared Kafka.
- Remote DB2.
- NGINX.
- Centralized logs.

Command:

```
.\scripts\start.ps1 -App member -Mode Integration
```

Support multiple selected applications and deduplicate shared dependencies.

## MODE 3: Full Integration

Typical workload:

- All 20 Angular applications, if required.
- All 20 microservices.
- Common API.
- Kafka.
- Remote DB2.
- NGINX.
- Integration test support.

Command:

```
.\scripts\start.ps1 -Mode Full
```

This mode should display a resource warning before startup.

Allow developers to confirm or cancel.

Do not automatically assume the laptop has enough RAM to run all applications.

Provide resource preflight checks and a configurable override for experienced developers.

# 8. DOCKER COMPOSE IMPLEMENTATION

Implement a maintainable Compose architecture.

Requirements:

- Shared Docker network.
- Shared Kafka broker.
- Kafka persistent volume.
- NGINX container.
- Application-specific services.
- Health checks.
- Restart policies.
- Memory limits where appropriate.
- Internal-only service ports.
- External port bindings restricted to 127.0.0.1 where possible.

Use Docker Compose profiles or generated Compose overlays where appropriate.

Avoid one enormous hardcoded Compose file containing 40 independent application definitions if a registry-driven approach is more maintainable.

Use service-specific ports internally.

Do not allocate host ports unnecessarily.

Avoid pulling `latest` images in the final configuration. Use explicit compatible versions.

Do not use privileged containers unless absolutely necessary.

Ensure the Compose configuration passes:

```
docker compose config
```

# 9. KAFKA IMPLEMENTATION

Implement one shared local Kafka broker.

Requirements:

- Apache Kafka.
- KRaft mode.
- Single-node development configuration.
- Persistent storage.
- Container-to-container bootstrap server.
- Correct advertised listener configuration.
- Topic initialization scripts.
- Configurable topic creation.
- Separate consumer groups.
- Retry and DLQ topic support.
- Useful Kafka logs.

Internal bootstrap address should be:

```
kafka:9092
```

If native applications require access, provide a separate host listener.

Do not introduce a multi-broker cluster on this laptop.

Document that this local configuration does not represent production high availability.

# 10. DB2 CONNECTIVITY

DB2 is corporate remote infrastructure.

Implement environment-driven configuration.

Support:

- DB2 hostname.
- Port.
- Database name.
- Username.
- Password.
- TLS/certificate settings where applicable.

Never hardcode credentials.

Never commit secrets.

Do not attempt to deploy DB2 locally.

Ensure Spring Boot containers can resolve and reach the configured DB2 hostname through the corporate VPN/network.

Provide a diagnostic script to check DNS and TCP connectivity.

Document how to troubleshoot:

- VPN connectivity.
- DNS resolution.
- Firewall restrictions.
- Corporate proxy.
- JDBC driver issues.
- TLS truststore problems.

Do not bypass corporate security requirements.

# 11. PROPERTIES REPOSITORY INTEGRATION

The UI repositories have a sibling properties repository.

Inspect its actual structure before designing the integration.

Do not assume it is a standard Spring Cloud Config repository.

Determine whether it contains:

- Spring Boot configuration.
- Angular environment configuration.
- Shared application properties.
- Environment-specific properties.
- Secrets or secret references.

Implement a reusable mechanism to mount or reference the appropriate local properties.

Requirements:

- Avoid copying configuration into every repository.
- Support local profile configuration.
- Support environment-variable overrides.
- Preserve existing application configuration conventions.
- Use read-only mounts where possible.
- Keep machine-specific values outside Git.
- Do not expose secrets in logs.

Support configuration differences between native and Docker execution.

# 12. NGINX ROUTING

Implement centralized routing for:

- Multiple Angular applications.
- Common API.
- Individual microservices.
- Native services.
- Docker services.

Example:

```
member.localhost:8080
    -> member Angular UI

member.localhost:8080/api/member/
    -> member-service

member.localhost:8080/api/customer/
    -> customer-service

member.localhost:8080/api/common/
    -> common-api
```

Requirements:

- Correct URI rewriting.
- Angular SPA fallback routing.
- WebSocket support for Angular development server.
- Forwarded headers.
- Configurable upstreams.
- Dynamic configuration generation from the registry.
- Clear 502/504 diagnostics.
- No need for developers to manually maintain 20 NGINX configurations.

Avoid CORS problems by favoring same-origin API routing where practical.

Do not break existing application API context paths.

# 13. POWERSHELL DEVELOPER EXPERIENCE

Create a clean command-line interface.

Required commands:

```
# Start one application and its dependencies
.\scripts\start.ps1 -App member

# Start in developer mode
.\scripts\start.ps1 -App member -Mode Developer

# Start feature integration
.\scripts\start.ps1 -App member -Mode Integration

# Start multiple applications
.\scripts\start.ps1 -Apps member,account -Mode Integration

# Start entire ecosystem
.\scripts\start.ps1 -Mode Full

# Stop selected application
.\scripts\stop.ps1 -App member

# Stop everything managed by this platform
.\scripts\stop.ps1 -All

# Restart an application
.\scripts\restart.ps1 -App member

# View application status
.\scripts\status.ps1

# View service logs
.\scripts\logs.ps1 -Service member-service

# Validate dependency configuration
.\scripts\validate-config.ps1

# Check port conflicts
.\scripts\check-ports.ps1

# Check DB2 connectivity
.\scripts\check-dependencies.ps1 -Dependency DB2
```

Use reusable PowerShell functions.

Provide consistent error handling and exit codes.

Support:

- Windows PowerShell 5.1 compatibility where practical.
- PowerShell 7.
- Clear progress and status messages.
- Meaningful error reporting.
- No unnecessary interactive prompts during normal startup.
- Confirmation for potentially expensive Full mode.

Ensure the scripts work from different current working directories.

# 14. RESOURCE MANAGEMENT

Create a hardware-aware resource-management strategy.

My laptop has 16 GB RAM and an Intel i5-1245U processor.

Use conservative initial resource budgets.

Consider:

- Docker Desktop/WSL2 memory allocation.
- JVM heap allocation.
- JVM native memory overhead.
- Kafka memory.
- Angular Node.js memory.
- IntelliJ memory.
- Windows operating system overhead.

Provide configurable JVM settings.

For example:

```
-Xms128m
-Xmx384m
```

These are initial values to evaluate, not universal requirements.

Do not blindly assign identical memory limits to all 20 services.

Provide separate memory recommendations for each development mode.

Include resource preflight checks before Full mode.

If resource usage exceeds configured thresholds, warn the developer.

Do not silently terminate running applications.

Do not assume the reported 128 MB graphics memory is dedicated system RAM; account for integrated graphics and Windows overhead conservatively.

# 15. OBSERVABILITY AND TROUBLESHOOTING

Provide a lightweight centralized logging strategy.

Prefer Docker Compose logs and PowerShell aggregation initially.

Do not introduce a full ELK stack or other heavyweight observability platform unless explicitly justified.

Implement:

- Container status.
- Application health checks.
- Kafka health.
- Service startup diagnostics.
- DB2 connectivity diagnostics.
- Port-conflict detection.
- Container logs.
- Native process diagnostics where practical.

Provide a status summary showing:

Application | Execution mode | Port | Health | Status

# 16. IMPLEMENTATION ROADMAP

Implement the solution in phases.

Do not attempt to migrate all 40 repositories immediately.

## Phase 1: Platform foundation

- Inspect the workspace.
- Identify repositories.
- Create the orchestration structure.
- Configure WSL2/Docker assumptions.
- Create registry schema.
- Implement validation scripts.
- Implement shared Compose network.

## Phase 2: Infrastructure

- Kafka.
- NGINX.
- Remote DB2 connectivity.
- Properties integration.
- Health checks.

## Phase 3: Representative backend integration

Choose the common API and two representative Spring Boot services.

- Inspect their Dockerfiles and Maven structure.
- Build containers.
- Verify internal networking.
- Verify Kafka connectivity.
- Verify DB2 connectivity.
- Verify configuration loading.

## Phase 4: Representative frontend integration

Choose two representative Angular applications.

- Inspect Node version requirements.
- Inspect package.json scripts.
- Integrate Angular development server.
- Verify NGINX routing.
- Verify API requests.
- Verify browser access.

## Phase 5: Full registry onboarding

- Add all remaining applications and services.
- Map actual dependencies.
- Validate all repository paths.
- Validate ports.
- Verify dependency resolution.
- Generate application-specific startup configurations.

# 17. IMPORTANT ENGINEERING RULES

Follow these rules throughout implementation.

1. INSPECT BEFORE IMPLEMENTING.

   First examine the actual workspace, repositories, Dockerfiles, Maven configuration, Angular package.json files, properties repository and existing application conventions.
2. DO NOT INVENT REPOSITORY NAMES OR DEPENDENCIES.

   Use actual repository names and existing configuration wherever available.
3. DO NOT MODIFY APPLICATION CODE UNNECESSARILY.

   Keep orchestration concerns in the new platform repository.
4. DO NOT BREAK EXISTING LOCAL DEVELOPMENT WORKFLOWS.

   Preserve existing application ports and native IDE execution.
5. DO NOT DUPLICATE CONFIGURATION.

   Use one dependency registry as the source of truth.
6. DO NOT START ALL SERVICES BY DEFAULT.

   Default to Developer mode.
7. DO NOT COMMIT SECRETS.
8. DO NOT ASSUME DB2 IS LOCAL.
9. DO NOT EXPOSE ALL CONTAINER PORTS TO WINDOWS.
10. DO NOT INTRODUCE KUBERNETES.

    Docker Compose is the primary orchestration solution.
11. DO NOT USE UNPINNED CONTAINER IMAGE TAGS.
12. DO NOT CLAIM IMPLEMENTATION IS COMPLETE WITHOUT VALIDATION.
13. Preserve existing Git changes. Do not overwrite or discard user modifications.
14. Use safe, idempotent PowerShell scripts.
15. Clearly identify any assumptions or unavailable infrastructure dependencies.

# 18. REQUIRED TESTS AND ACCEPTANCE CRITERIA

The implementation is considered successful only when the following can be demonstrated.

## Configuration tests

- Registry JSON validates.
- All referenced repositories exist.
- No duplicate ports where conflicts are possible.
- Dependency references are valid.
- Circular dependencies are detected.
- Missing configuration is reported clearly.

## Docker tests

- `docker compose config` succeeds.
- Kafka starts successfully.
- NGINX starts successfully.
- Required services join the shared network.
- Internal DNS resolution works.
- No unnecessary host ports are exposed.

## Application tests

- Selected UI starts.
- Required microservices start.
- Common API starts.
- Angular can reach backend APIs through NGINX.
- Spring Boot services can communicate internally.
- Kafka connectivity works.
- Remote DB2 connectivity works when corporate network is available.
- Application health endpoints return expected results.

## Developer experience tests

- One command starts a selected application.
- A second application can be started without duplicating common services.
- Native services are not started twice.
- Stop commands do not terminate unrelated applications.
- Port conflicts are identified before startup.
- Failures produce actionable diagnostics.

## Resource tests

- Measure actual idle and active RAM usage.
- Measure CPU utilization.
- Validate Developer mode on the 16 GB workstation.
- Full mode warns when the available resources are insufficient.

# 19. REQUIRED DELIVERABLES

Deliver:

1. Complete local-dev-platform repository.
2. Master Docker Compose configuration.
3. Application-specific Compose generation.
4. NGINX routing configuration and templates.
5. Central dependency registry.
6. Kafka configuration and initialization scripts.
7. Remote DB2 connectivity configuration.
8. Properties repository integration.
9. PowerShell startup, shutdown, status and diagnostic scripts.
10. Developer documentation.
11. Installation instructions.
12. Troubleshooting documentation.
13. Example application onboarding guide.
14. Validation and test results.
15. Resource-management recommendations for this laptop.

# 20. HOW TO EXECUTE THIS TASK

Work incrementally.

FIRST:

- Inspect the entire workspace.
- Identify the actual repositories.
- Identify the existing configuration conventions.
- Produce a concise architecture and repository inventory.
- Identify missing information and potential risks.

SECOND:

- Implement Phase 1 and Phase 2.
- Validate all generated files.
- Do not move on blindly if foundational configuration is invalid.

THIRD:

- Implement representative Spring Boot and Angular integration.
- Execute available validation and smoke tests.

FOURTH:

- Onboard the remaining repositories through the dependency registry.
- Avoid unnecessary changes to application repositories.

FINALLY:

- Produce a clear implementation report.
- List files created and modified.
- Explain how to execute each development mode.
- List tests performed and their actual outcomes.
- Identify anything requiring corporate VPN, DB2 credentials, or unavailable infrastructure.

If an operation requires information that cannot be discovered from the workspace, ask a targeted question rather than inventing values.

Do not stop after generating a plan. Implement as much as can be safely completed in the available workspace.

# SUCCESS CRITERION

A developer should be able to run:

```
.\scripts\start.ps1 -App member -Mode Developer
```

And have the platform automatically start the required application ecosystem with minimal laptop resource consumption, correct service routing, shared Kafka, remote DB2 connectivity and appropriate configuration.

The same platform must be reusable for the other 19 applications by updating the centralized registry rather than writing separate startup scripts.

Treat reliability, maintainability, resource efficiency and developer productivity as the primary architectural goals.

## **2. How to use this prompt effectively**

I recommend executing it in stages rather than asking Copilot to generate everything in one pass.

**Copilot execution sequence**

1. **Open the workspace**

   Open the parent workspace containing `local-dev-platform`, all UI repositories, microservices, common API and properties repository.
2. **Select Agent Mode**

   Select Claude Sonnet 5.5 if available. Give it permission to inspect the workspace and create files, but review proposed changes before accepting them.
3. **Submit the master prompt**

   Let Copilot inventory the repositories before implementation.
4. **Implement Phase 1 and 2**

   Have it build the registry, Compose infrastructure, Kafka, NGINX and configuration integration first.
5. **Test two representative applications**

   Use one Angular application and two or three backend services initially.
6. **Expand incrementally**

   Onboard the remaining applications only after the initial workflow succeeds.

## **3. Additional prompt to use after initial implementation**

Once Copilot generates the platform, use this second prompt to force an architectural review rather than accepting code that merely looks correct.

Act as an independent Principal Platform Architect conducting a production-quality engineering review of the local-dev-platform implementation you just created.

Do not assume your implementation is correct.

Review the actual files and execute validation wherever possible.

Pay particular attention to:

1. Docker Compose service dependencies and startup ordering.
2. Kafka KRaft configuration and advertised listeners.
3. Docker-to-host and host-to-Docker networking.
4. NGINX URI rewriting and Angular SPA fallback.
5. Native Spring Boot services versus containerized services.
6. Dependency resolution and duplicate shared services.
7. Correct loading of sibling properties repositories.
8. Remote DB2 connectivity from both native and containerized applications.
9. PowerShell 5.1 and PowerShell 7 compatibility.
10. Windows path handling and WSL2 filesystem performance.
11. Resource consumption on a 16 GB laptop.
12. Container cleanup and preservation of unrelated workloads.
13. Security of credentials, certificates and environment variables.
14. Service readiness versus container startup.
15. Error handling and diagnostic quality.

Execute:

- JSON validation.
- Docker Compose configuration validation.
- NGINX configuration validation.
- PowerShell syntax checks.
- Dependency registry validation.
- Port conflict checks.
- Available container build tests.
- Available health and connectivity tests.

Identify and fix actual defects.

Do not claim successful validation when a required dependency is unavailable.

Produce a review report with:

- Critical defects.
- High-priority defects.
- Medium-priority improvements.
- Fixed issues.
- Remaining assumptions.
- Actual test results.
- Measured resource consumption where available.

The final implementation must support one-command startup for a selected application and its dependency graph without unnecessarily consuming the laptop's limited resources.

## **4. My architectural recommendation for this particular laptop**

## **Recommended operating configuration**

Default configuration

| Component                   | Execution           |
| --------------------------- | ------------------- |
| Angular active UI           | Native WSL2         |
| Active Spring Boot services | IntelliJ native     |
| Other 2–4 microservices     | Docker              |
| Kafka                       | Docker              |
| Common API                  | Docker/native       |
| DB2                         | Corporate remote    |
| NGINX                       | Docker              |
| Logging                     | Docker Compose logs |
| Orchestration               | PowerShell          |

**Initial memory planning**

Windows + IDE + background processes

**5–7 GB**

WSL2 / Docker workload

**4–6 GB**

Remaining safety buffer

**3–5 GB**

Planning ranges, not guaranteed consumption. Measure actual usage before increasing concurrent services.

**One important refinement:** Your i5-1245U has a hybrid CPU architecture. Avoid launching all 20 JVMs simply because Docker can technically create 20 containers. CPU scheduling, memory pressure, garbage collection and disk I/O will become limiting factors before container count itself does.

The strongest outcome is a dependency-aware platform where the developer starts one application, and the platform intelligently starts only what that application needs.