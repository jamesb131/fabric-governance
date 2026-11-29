# Project Specification: Microsoft Fabric Governance

## 1. Project overview

### Project name

Fabric Governance

### GitHub repository

`fabric-governance`

The public GitHub repository has already been created with:

- Public visibility.
- MIT licence.
- Initial README.
- Node `.gitignore`.

The repository description is:

> Open-source reference implementation for policy-driven Microsoft Fabric provisioning, governance and compliance.

This is a new project. There is no existing application codebase to preserve.

### Project objective

Develop an open-source reference implementation demonstrating how modern Microsoft Fabric governance capabilities can be combined into a practical, automated, policy-driven operating model.

The project will include a Microsoft Fabric-hosted application built using Rayfin, alongside reusable Terraform modules, Fabric API integrations, Microsoft Graph integrations, deployment automation and governance monitoring.

The application will provide a self-service catalogue through which users can request governed Microsoft Fabric environments, source system access, data products, user access and additional Fabric capabilities.

Approved requests will be translated into technical configurations and deployed through dedicated automation identities.

The application will subsequently monitor deployed environments and other Fabric resources for configuration drift, permission exceptions and governance policy violations.

### The most important project principle

**This project exists to showcase what can be achieved with Microsoft Fabric governance capabilities, not to showcase the application itself.**

The application is a practical vehicle for demonstrating these capabilities working together.

The governance patterns, Terraform modules and API integrations should remain useful independently of the application.

Someone should be able to adopt an individual governance pattern without deploying Rayfin or the entire solution.

---

# 2. Conference context

The initial delivery milestone is a proposed presentation at the Microsoft Fabric + SQL Community Conference in Sydney, Australia, in April 2027.

The presentation proposal has been submitted, but acceptance is not guaranteed.

Development should proceed independently of whether the presentation is accepted.

## Presentation title

From Catalogue to Capability: Governed Fabric Provisioning

## Submitted presentation abstract

What if a data engineering team could request a Fabric environment for lakehouses, notebooks and pipelines, while a reporting team could use the same catalogue to request one for reports and semantic models?

In this session, I’ll demo a Fabric App prototype that lets teams choose a workspace blueprint, nominate their users and submit a request for approval. Once approved, Terraform provisions the workspace set, applies workspace roles and deploys the starter items defined by the blueprint. We’ll also look at how the workflow can grant access to capabilities governed through the Fabric admin portal, such as adding an approved team to the security group allowed to create Fabric items.

The app records what was deployed and notifies the requester. Then we’ll change a workspace role in the Fabric portal and see how a drift check flags the difference. You’ll leave with a practical pattern for handling requests, approvals, provisioning and ongoing access checks across multiple teams.

## Presentation philosophy

The presentation should focus on Microsoft Fabric governance and the practical application of native Fabric governance features.

It should not become a product demonstration centred around how attractive or sophisticated the application is.

The application should make the technical governance patterns understandable and tangible.

The presentation should demonstrate three core pillars:

### Provision

- Self-service catalogue.
- Governed workspace blueprints.
- Requests and approvals.
- Infrastructure as code.
- Identity and permissions.
- Automated resource deployment.

### Enforce

- Fabric Policies.
- Tenant capability entitlements.
- Source system access.
- Connection governance.
- Credential management.
- Outbound access protection.
- Granular data access.

### Assure

- Resource inventory.
- Item-level permission monitoring.
- Connection compliance.
- Expected versus actual configuration.
- Configuration drift detection.
- Human accountability.
- Audit history.

The intended audience is Fabric platform administrators, architects, data engineers, governance professionals and technical delivery teams.

The audience should leave with reusable governance patterns they can implement using this project or their own tooling.

---

# 3. Development and demonstration philosophy

## 3.1 Capability-first development

Develop reusable technical capabilities rather than bespoke implementations for each workspace blueprint.

For example, the following should be independently reusable:

- Workspace provisioning.
- Workspace role assignments.
- Security group membership management.
- Fabric policy configuration.
- Fabric connection role assignments.
- OneLake shortcut provisioning.
- Outbound access protection.
- Item-level permission inventory.
- Configuration drift detection.

A workspace blueprint should compose these capabilities through configuration.

Adding a new blueprint should primarily involve defining configuration, rather than writing an entirely new provisioning implementation.

## 3.2 Demonstration scope versus product scope

The minimum viable demonstration is not the same as a fully implemented product.

The application may contain catalogue entries representing future or conceptual governance patterns.

For example, a dbt Engineering blueprint may be visible in the catalogue even if native dbt Job provisioning has not yet been implemented.

This is acceptable provided that:

- The blueprint is clearly identified as conceptual, experimental or unavailable.
- Users cannot accidentally submit unsupported deployments.
- The application does not misrepresent simulated capabilities as working functionality.
- Documentation clearly distinguishes between implemented and proposed features.

We do not need every blueprint to be functional by the conference.

We do need the underlying governance capabilities selected for the demonstration to work genuinely in Microsoft Fabric.

## 3.3 Prioritisation

Prioritise technical capabilities that illustrate interesting governance patterns over general application functionality.

A basic but working integration with Fabric Policies is more valuable than an elaborate dashboard displaying simulated policy information.

A working automated connection permission assignment is more valuable than a comprehensive connection management UI without real integration.

Avoid spending excessive time on:

- Complex animations.
- Highly customised visual components.
- Enterprise-scale workflow engines.
- General-purpose metadata catalogue functionality.
- Complex application branding.
- Large-scale multi-tenancy.
- Unnecessary microservices.

## 3.4 Incremental implementation

Build in small, testable increments.

Do not attempt to implement the complete project immediately.

Establish technical feasibility before committing to architectural assumptions.

Where a capability is documented but untested, record it as such.

Where a capability is not supported by an API or automation identity, investigate alternatives and document the limitation.

Do not invent unsupported Fabric API endpoints, Terraform resources or Rayfin functionality.

---

# 4. Open-source requirements

This project will be publicly available under the MIT licence.

The developer intends to share the repository with conference attendees and other Fabric practitioners.

The project must be designed for external adoption from the beginning.

## 4.1 Independence from existing organisations

The project must not contain:

- Employer-specific intellectual property.
- Client-specific implementation code.
- Client data.
- Client names or proprietary architecture documentation.
- Existing organisation-specific security group names.
- Private business information.
- Production credentials.
- Hard-coded tenant-specific identifiers.

The implementation must be developed as an independent, generic reference architecture.

Existing professional experience informs the conceptual architecture, but proprietary materials must not be copied into this project.

## 4.2 Configuration

All environment-specific configuration must be externalised.

Examples include:

- Microsoft Entra tenant ID.
- Azure subscription ID.
- Azure resource group names.
- Fabric capacity ID.
- Fabric workspace IDs.
- Entra group IDs.
- Application registration IDs.
- Azure Key Vault names.
- Storage account names.
- Connection IDs.
- Source system identifiers.
- GitHub organisation and repository names.

Provide example configuration files containing placeholders or clearly synthetic values.

Actual environment configurations must not be committed to the public repository.

## 4.3 Public repository security

The public repository must never contain:

- Terraform state files.
- Saved Terraform plans containing sensitive information.
- Client secrets.
- Access tokens.
- Refresh tokens.
- Connection credentials.
- Actual tenant inventory.
- Real user access inventories.
- Actual audit records.
- Sensitive execution logs.
- Real connection metadata that exposes internal infrastructure.
- Private deployment configuration.

Extend the existing `.gitignore` appropriately.

Enable or recommend appropriate secret scanning, dependency scanning and push protection.

GitHub Actions workflows must not allow untrusted pull requests or arbitrary user-supplied workflow parameters to invoke privileged Azure or Fabric operations.

## 4.4 Public source and private execution

The proposed repository architecture is:

### Public repository: `fabric-governance`

Contains:

- Application source code.
- Terraform modules.
- Reusable automation libraries.
- Workflow templates.
- Blueprint definitions.
- Example policies.
- Synthetic demo data.
- Tests.
- Documentation.
- Standalone governance examples.

### Potential private repository: `fabric-governance-deployment`

Contains:

- Actual deployment configuration.
- Environment-specific workflow execution.
- Private inventory scans.
- Tenant-specific policy configuration.
- Operational integration details.

The private deployment repository has not yet been created.

It should be introduced if required to prevent disclosure of tenant information through public GitHub Actions logs, workflow artifacts or execution history.

The private execution repository must not become a dependency that prevents other users from adopting the public project.

Provide reusable templates and instructions for users to establish their own private execution environments.

---

# 5. Existing development environment

The developer has an existing Microsoft tenant associated with Querious.

Available infrastructure includes:

- Microsoft Entra tenant.
- Azure subscription.
- Existing Azure infrastructure.
- Existing paused Fabric capacity.
- Microsoft Fabric environment.
- Public GitHub repository.
- Local Mac development environment.
- Access to Codex.

The developer has confirmed that the required foundational infrastructure is available to begin development.

However, the following details have not yet been captured in the project documentation:

- Exact tenant ID.
- Azure subscription ID.
- Fabric capacity SKU.
- Fabric capacity region.
- Existing resource group names.
- Existing workspace inventory.
- Available Microsoft licences.
- Rayfin feature availability in the tenant.
- Exact GitHub repository URL.

Do not invent these values.

Discover them through appropriate authenticated tooling or request them from the developer when genuinely necessary.

Do not automatically modify existing infrastructure merely because it is accessible.

## 5.1 Infrastructure cost philosophy

Keep infrastructure and operating costs low.

Reuse the existing Fabric capacity where appropriate.

The developer intends to resume the Fabric capacity during development and pause it when not required.

Design workflows to tolerate a paused or unavailable capacity and report this condition clearly.

Do not provision additional compute infrastructure unless a demonstrated technical requirement exists.

Initially avoid:

- Azure virtual machines.
- Kubernetes.
- Dedicated application servers.
- Azure Functions.
- Container Apps.
- Dedicated database servers.
- Self-hosted GitHub runners.
- Complex virtual networking.
- Multiple dedicated Fabric capacities.

Some of these technologies may become appropriate if feasibility testing identifies a genuine gap.

## 5.2 Proposed Azure foundation

A dedicated Azure resource group should eventually be established, for example:

`rg-fabric-governance-dev`

Potential resources include:

- Azure Storage account for Terraform remote state.
- Private Blob containers for state and potentially execution records.
- Azure Key Vault where required.
- Optional demonstration data source such as Azure SQL Database.
- Additional resources only where justified.

Prefer infrastructure as code for establishing these resources.

Document the initial bootstrap requirements where a resource must exist before Terraform can use it.

Use Microsoft Entra authentication rather than storage account keys wherever practical.

## 5.3 Proposed Fabric workspaces

Initial development may use:

### Platform Governance

Hosts the Rayfin application and associated application resources.

Potentially includes a governance inventory database or other reporting resources if required.

### Platform Governance Sandbox

Used for disposable technical feasibility experiments.

### Demonstration workspaces

Created by the governance application's provisioning engine.

Use a clearly identifiable naming convention for disposable test and demo resources.

Do not modify unrelated existing Fabric workspaces.

Capacity-wide policy experiments require particular care because they may affect resources outside the application.

---

# 6. Proposed technology stack

The technology stack below represents the currently preferred architecture, subject to technical feasibility testing.

| Layer | Proposed technology |
|---|---|
| Frontend | React |
| Application language | TypeScript |
| UI library | Fluent UI v9 |
| Frontend build | Vite |
| Application framework | Rayfin |
| Application hosting | Microsoft Fabric Apps |
| Application database | Rayfin-managed application SQL database |
| Authentication | Microsoft Entra ID |
| Application authorisation | Rayfin entity permissions and server-side logic |
| Backend business logic | Rayfin TypeScript functions |
| Infrastructure as code | Terraform |
| Fabric provisioning | Microsoft Fabric Terraform provider and REST APIs |
| Azure provisioning | AzureRM Terraform provider |
| Entra provisioning | AzureAD Terraform provider and Microsoft Graph |
| API automation | TypeScript preferred initially |
| Additional automation | Python where justified |
| Source control | GitHub |
| Execution engine | GitHub Actions, subject to feasibility |
| Terraform state | Azure Blob Storage |
| Secrets | Azure Key Vault or appropriate federated identity |
| Development agent | Codex |

Do not introduce alternative technologies without a documented reason.

Where an architectural assumption proves incorrect, propose an appropriate alternative and create an architecture decision record.

## 6.1 Rayfin documentation

Rayfin is a rapidly evolving SDK.

Always consult current official documentation before implementing Rayfin integrations.

Useful starting points:

- https://rayfin.ai/
- https://rayfin.ai/llms.txt
- https://rayfin.ai/docs/reference/agent-rules
- https://rayfin.ai/docs/reference/known-limitations
- https://rayfin.ai/docs/start/deploy-to-fabric
- https://github.com/microsoft/rayfin

Validate that these documentation locations remain current.

Do not rely solely on the coding agent's pretrained knowledge.

Use version-pinned packages and document the versions being used.

## 6.2 Fabric API documentation

Useful starting points:

- https://learn.microsoft.com/en-us/rest/api/fabric/
- https://learn.microsoft.com/en-us/fabric/
- https://microsoft.github.io/terraform-provider-fabric/
- https://learn.microsoft.com/en-us/graph/

Review current API permission requirements, identity support and preview status for every implemented integration.

---

# 7. High-level application architecture

The proposed architecture separates the governance decision layer from the privileged execution layer.

## 7.1 Application layer

The Rayfin application is responsible for:

- User authentication.
- Application authorisation.
- Catalogue presentation.
- Request submission.
- Approval routing.
- Business rule validation.
- Blueprint configuration.
- Source registry management.
- Data product registry management.
- Deployment specification generation.
- Execution job submission.
- Deployment status presentation.
- Compliance presentation.
- Audit history.

The application should not require broad Fabric administrator privileges to perform these functions.

## 7.2 Execution layer

A separate execution layer is responsible for:

- Terraform plan and apply.
- Fabric REST API operations.
- Fabric Admin API operations.
- Microsoft Graph operations.
- Policy configuration.
- Connection role assignments.
- Network configuration.
- Data access provisioning.
- Inventory collection.
- Scheduled drift scans.
- Verification of deployed configuration.

The initial proposed execution engine is GitHub Actions.

GitHub Actions is preferred because it provides:

- Hosted execution environments.
- Terraform execution support.
- Scheduling.
- Workflow history.
- Workload identity federation.
- Source-controlled execution definitions.
- Minimal additional infrastructure.

However, the final execution architecture must be confirmed through technical feasibility testing.

Potential alternatives include:

- Azure DevOps Pipelines.
- Azure Container Apps Jobs.
- Azure Durable Functions combined with an appropriate execution environment.
- Other securely authenticated orchestration mechanisms.

## 7.3 Critical architectural requirement

**The governance application must not rely on the elevated Fabric administrator permissions of the application owner.**

This is an explicit, non-negotiable design requirement.

Previous Rayfin research indicated that certain deployed server-side external API calls may execute using the Fabric application owner's identity.

This behaviour must be independently validated.

If this remains the case, the application owner must not be used as the privileged provisioning identity.

Use dedicated automation identities for privileged operations.

The application must not become a mechanism through which ordinary requesters can indirectly exercise unrestricted administrator permissions.

## 7.4 Application-to-execution integration

One significant architectural question remains unresolved.

The execution layer requires a secure mechanism to:

1. Retrieve the exact approved deployment specification.
2. Validate that it is authorised.
3. Execute the approved operations.
4. Return deployment progress.
5. Return execution results.
6. Publish inventory findings.
7. Publish compliance findings.
8. Correlate execution records with the initiating human identity.

Previous research suggested that Rayfin's application authentication mechanism may not support standard app-only service principal tokens for application data access.

Rayfin CLI service principal support must not be confused with unattended application data API access.

Investigate the following options:

- Direct Rayfin API access using a supported non-human identity.
- Rayfin connectors to an independently accessible SQL database.
- Azure Blob Storage for approved manifests and result records.
- A small authenticated orchestration API.
- Secure GitHub workflow status and result retrieval.
- Other supported Rayfin integration mechanisms.

Choose the simplest architecture that provides:

- Strong authentication.
- Explicit authorisation.
- Reliable result delivery.
- No privileged application-owner dependency.
- No exposure of secrets.
- Reliable auditing.
- Appropriate data integrity.

Do not settle on a mechanism purely because it is convenient to implement.

## 7.5 Long-running operations

Previous research indicated that Rayfin server-side functions have a finite execution timeout, reported as 240 seconds at the time of research.

Validate the current limitation.

Regardless of the exact timeout, do not rely on synchronous application requests for long-running Terraform operations or large inventory scans.

Use asynchronous job execution.

The application should submit work, track progress and display results.

The browser should not need to remain open for provisioning to complete.

---

# 8. Application experiences

The solution should provide two distinct application experiences.

The preferred initial architecture is one codebase, one shared backend and two role-based interfaces.

Separate deployed Fabric Apps may be considered if Rayfin's authorisation model makes that more appropriate.

## 8.1 Self-service portal

Intended for:

- Engineering teams.
- Reporting teams.
- Data scientists.
- Business users.
- Environment owners.

Functions include:

### Service catalogue

Browse available workspace blueprints.

Display:

- Blueprint name.
- Intended workload.
- Description.
- Included resources.
- Permitted capabilities.
- Available configuration options.
- Availability status.
- Relevant governance restrictions.

### New environment request

Allow users to:

- Select a blueprint.
- Enter an environment name.
- Provide a business justification.
- Nominate an owner.
- Nominate users or security groups.
- Select approved source systems.
- Select approved data products.
- Request additional Fabric capabilities.
- Review the proposed environment configuration.
- Submit the request for approval.

### My requests

Display:

- Submitted requests.
- Request status.
- Outstanding approvals.
- Approval decisions.
- Deployment progress.
- Completed environments.
- Failed deployments.
- Relevant user-facing error information.

### My environments

Allow authorised users to view their managed environments.

Potential follow-up request types:

- Additional users.
- Changed workspace roles.
- Additional source access.
- Additional data product access.
- Additional Fabric capabilities.
- Changes to approved environment configuration.

Not all follow-up request types need to be implemented in the initial release.

## 8.2 Governance portal

Intended for:

- Platform administrators.
- Platform approvers.
- Data owners.
- Governance personnel.
- Auditors.

Proposed navigation:

1. Overview.
2. Approvals.
3. Blueprints.
4. Source registry.
5. Data products.
6. Environments.
7. Connections.
8. Policies.
9. Item-level access.
10. Deployments.
11. Compliance and drift.
12. Audit history.
13. Settings, if required.

### Overview

Present a concise summary of:

- Managed environments.
- Registered sources.
- Published blueprints.
- Pending approvals.
- Active deployments.
- Failed deployments.
- Compliance findings.
- Drift findings.
- Unregistered item-level access.
- Connection compliance findings.

### Approvals

Provide an approval queue.

Allow an authorised approver to review:

- Requester.
- Business justification.
- Requested environment.
- Selected blueprint version.
- Requested users and roles.
- Requested source systems.
- Requested data products.
- Requested capabilities.
- Proposed governance configuration.
- Required approvals.
- Potential policy conflicts.

Support approve and reject actions.

Require a recorded reason where appropriate.

### Blueprints

Manage reusable workspace blueprint definitions.

Support:

- Blueprint metadata.
- Blueprint versioning.
- Draft and published states.
- Retired blueprints.
- Supported configuration options.
- Required starter items.
- Permitted item types.
- Capability requirements.
- Default permissions.
- Source access requirements.
- Connectivity policies.
- Approval requirements.
- Deployment implementation status.

### Source registry

Maintain registered source systems and their access rules.

### Data products

Maintain published consumable datasets and approved downstream access patterns.

### Environments

Display managed Fabric environments and their associated workspaces.

Show:

- Environment owner.
- Blueprint and version.
- Expected configuration.
- Deployed resources.
- Workspace permissions.
- Source dependencies.
- Data product dependencies.
- Connection permissions.
- Tenant capability entitlements.
- Governance policies.
- Connectivity settings.
- Compliance status.
- Deployment history.

### Connections

Provide connection inventory, permissions, authentication information and compliance findings.

### Policies

Provide visibility into:

- Blueprint item creation policies.
- Fabric policy sets and rules.
- Tenant capability entitlements.
- Connection authentication standards.
- Network governance requirements.
- Governance exceptions.

### Item-level access

Provide an inventory of permissions granted at the item level, particularly permissions outside the expected workspace access model.

### Deployments

Display:

- Deployment operation ID.
- Associated request.
- Initiating human identity.
- Execution identity.
- Deployment status.
- Execution timestamps.
- Terraform results.
- API operation results.
- Verification results.
- External workflow identifiers.
- Failure information.
- Retry history.

### Compliance and drift

Display:

- Expected versus actual configuration.
- Unauthorised changes.
- Missing resources.
- Unexpected permissions.
- Connection compliance violations.
- Item-level access exceptions.
- Policy and connectivity deviations.
- Unknown or unverifiable compliance conditions.

### Audit history

Provide an end-to-end record of application actions, approvals, execution operations and governance findings.

---

# 9. Application authentication and authorisation

Use Microsoft Entra ID authentication through Rayfin where supported.

Validate the actual identity information available in deployed Rayfin functions.

## 9.1 Application roles

Design the authorisation model to support the following logical roles:

### Requester

- Browse published and available blueprints.
- Submit requests.
- View their own requests.
- View environments they are authorised to access.

### Environment owner

- View managed environments they own.
- Request access and configuration changes.
- Review relevant deployment and compliance information.

### Data owner

- Approve access to designated source systems and data products.
- Review relevant source access requests.
- View approved consumers where appropriate.

### Platform approver

- Review and approve platform requests.
- Review requested capabilities.
- Authorise deployment specifications.

### Platform administrator

- Manage blueprint configuration.
- Manage platform governance configuration.
- Manage source registry entries.
- Manage data product definitions.
- Inspect deployments and compliance findings.
- Initiate explicitly authorised operations.

### Auditor

- Read-only access to governance records.
- Read-only access to relevant inventory and compliance findings.
- Read-only access to audit history.

### Automation identity

- Not a normal interactive application user.
- Executes specifically authorised operations.
- Has only the technical privileges required for its responsibilities.

The initial demonstration may consolidate several human roles into two or three test accounts.

The application data model should nevertheless distinguish these responsibilities.

## 9.2 Authorisation requirements

Authorisation must be enforced server-side.

Hiding navigation links or buttons is not sufficient.

A requester must not be able to:

- Directly invoke an administrator-only function.
- Approve their own request where segregation of duties is required.
- Modify an approved deployment specification.
- Change their application role.
- Change blueprint permissions.
- Read other users' protected request records.
- Access privileged connection metadata unnecessarily.
- Modify audit history.
- Submit arbitrary Terraform or API commands.
- Bypass the approval workflow.

Previous Rayfin research indicated that entities without explicit permission declarations may have permissive default CRUD access.

Independently verify this behaviour.

Every Rayfin entity must have explicitly defined permissions.

Never rely on default entity permissions.

## 9.3 Fabric application sharing

Investigate sharing the Fabric App with Run and interact permissions without granting requesters membership of the underlying governance workspace.

This would allow users to access the application without receiving inappropriate workspace-level access.

This may also provide a legitimate example of a governed item-level permission exception.

---

# 10. Workspace blueprint architecture

The blueprint is the central configuration object within the application.

A blueprint is not simply a collection of starter resources.

**A blueprint is a governance contract describing what an environment should contain, who can access it, what users can create, what capabilities they can use and which data they can access.**

## 10.1 Blueprint definition

The blueprint schema should support concepts including:

- Blueprint ID.
- Name.
- Description.
- Version.
- Lifecycle status.
- Implementation status.
- Intended workload.
- Workspace topology.
- Capacity selection rules.
- Domain association rules.
- Required Fabric items.
- Optional Fabric items.
- Permitted user-created item types.
- Permitted automation-created item types.
- Required workspace roles.
- Default security groups.
- Required capability entitlements.
- Tenant setting dependencies.
- Source access requirements.
- Data product access requirements.
- Connectivity requirements.
- Outbound protection configuration.
- Connection policy requirements.
- Git integration requirements.
- Required approvals.
- Configuration parameters.
- Deployment capability references.
- Compliance checks.
- Drift detection rules.

Avoid prematurely designing an excessively complex universal blueprint language.

Begin with the minimum schema required to implement the first real blueprint.

Extend it incrementally.

## 10.2 Blueprint lifecycle

Proposed lifecycle states:

- Draft.
- Published.
- Retired.

Maintain implementation availability separately, for example:

- Concept.
- Experimental.
- Available.
- Unavailable.

A published blueprint does not necessarily mean its automated implementation is complete.

Only allow real deployment requests against supported, available configurations.

## 10.3 Blueprint versioning

Each approved request must reference a specific blueprint version.

Once a request is approved, subsequent blueprint edits must not silently alter what was approved.

Store or derive an immutable approved deployment specification.

Existing environments should retain a reference to the blueprint version used during provisioning.

Future functionality may identify environments that no longer conform to a newer blueprint version.

---

# 11. Proposed workspace catalogue

The catalogue should illustrate a broad range of governed Fabric workload patterns.

Not every pattern needs to be implemented for the conference.

## 11.1 Source Ingestion

Purpose:

Provide dedicated ingestion and isolation for an individual source system.

This is particularly useful for:

- Sensitive source systems.
- Highly complex integrations.
- Expensive source extraction processes.
- Rate-limited APIs.
- Centrally managed source credentials.
- Shared source ingestion processes.

Potential starter resources:

- Lakehouse.
- Mirrored database.
- Data pipeline.
- Notebook.
- Dataflow, where appropriate.
- Approved source connection.

Governance characteristics:

- Scoped to a single source system.
- Restricted workspace access.
- Centrally controlled source credentials.
- Approved ingestion identities.
- Restricted connection sharing.
- Optional or required outbound protection depending on source policy.
- Approved publication of downstream datasets.

The source ingestion workspace may represent the raw or Bronze layer of the data architecture.

Downstream engineering workspaces should not need to duplicate raw data unnecessarily.

## 11.2 Lakehouse Engineering

Purpose:

Support Spark-oriented data engineering.

Potential resources:

- Lakehouses.
- Notebooks.
- Data pipelines.
- Spark environments.
- OneLake shortcuts.

Potential architectural layers:

- Raw or virtual Bronze.
- Optional persisted Bronze.
- Silver.
- Gold.

Governance characteristics:

- Required source system selection.
- Approved source access patterns.
- Appropriate item creation policies.
- Controlled connection permissions.
- Configurable Git integration.
- Configurable outbound protection.

This is a preferred candidate for the first fully implemented engineering blueprint.

## 11.3 Warehouse Engineering

Purpose:

Support SQL-centric data engineering and dimensional modelling.

Potential resources:

- Fabric Warehouses.
- SQL scripts.
- Stored procedures.
- Data pipelines.
- Lakehouses where required for staging or shortcut-based access.

Governance characteristics:

- SQL-oriented workload.
- Approved source selection.
- Appropriate SQL and Fabric permissions.
- Restricted item creation.
- Controlled connection access.

This may be implemented after the Lakehouse Engineering blueprint.

## 11.4 Hybrid Engineering

Purpose:

Combine Lakehouse and Warehouse patterns.

For example:

- Spark-based raw and Silver processing.
- SQL Warehouse-based Gold modelling.

The blueprint should illustrate that the platform does not force all teams into a single architectural pattern.

Implementation is optional for the conference.

## 11.5 dbt Engineering

Purpose:

Support engineering teams that prefer dbt-based transformation workflows.

Potential resources:

- Fabric Warehouse.
- Fabric Lakehouse where appropriate.
- Native dbt Job item.
- Data pipelines.
- Starter dbt project.
- dbt source definitions.
- Git integration.

Potential governance characteristics:

- Tenant capability entitlement for dbt.
- Dedicated security group membership.
- dbt-specific item creation policy.
- Approved source access.
- Appropriate transformation target.

Previous research indicated that native dbt Job integration and associated tenant settings were emerging Fabric capabilities.

Verify the current state of native dbt support, supported targets, deployment APIs and Terraform coverage before attempting implementation.

This blueprint may remain conceptual for the conference.

It is valuable as an example of how new Fabric capabilities could be onboarded through the governance framework.

## 11.6 Machine Learning and Data Science

Purpose:

Support model development, experimentation and analytical machine learning.

Potential resources:

- Lakehouses.
- Notebooks.
- Spark environments.
- ML experiments.
- ML models.
- Approved training datasets.

Potential governance characteristics:

- ML-specific permitted item types.
- Approved training data.
- Restricted access to sensitive data.
- Optional capability entitlements.
- Controlled connectivity.

Implementation is optional initially.

## 11.7 AI and Agents

Purpose:

Support governed AI-enabled analytical workloads.

Potential resources:

- Fabric data agents.
- Ontologies where appropriate.
- Notebooks.
- Approved analytical data products.

Potential governance characteristics:

- Controlled AI capability entitlement.
- Relevant Copilot and AI tenant settings.
- Appropriate security group membership.
- Approved data access.
- Item creation policies.
- Connectivity controls.

Do not enable AI-related tenant settings indiscriminately.

Additional considerations may include data geography, preview status and capacity requirements.

This blueprint may remain conceptual for the initial demonstration.

## 11.8 Reporting and Analytics

Purpose:

Provide governed Power BI reporting environments that consume approved engineering data products.

Potential resources:

- Managed Lakehouse containing approved shortcuts.
- Semantic models.
- Reports.

Governance characteristics:

- Outbound access protection enabled where supported.
- Approved engineering data product dependencies.
- No direct source system connectivity by default.
- Restricted item creation.
- Reporting-oriented workspace permissions.
- Approved connection exceptions.
- Managed shortcut provisioning.

Users should generally be permitted to create reports and semantic models but not arbitrary engineering resources.

The automation identity may create managed Lakehouses and shortcuts even when reporting developers cannot create those item types themselves.

This is an essential blueprint for the conference demonstration.

---

# 12. Engineering architecture options

The application must not impose one engineering architecture on every team.

Engineering teams should be able to select from approved patterns.

Potential configuration dimensions include:

- Lakehouse.
- Warehouse.
- Hybrid.
- dbt-oriented transformation.
- Single workspace.
- Multiple environment workspaces.
- Required architectural layers.
- Optional persisted Bronze.
- Git integration.
- Starter artifacts.
- Permitted source access.
- Connectivity restrictions.

## 12.1 Bronze layer considerations

A dedicated source ingestion workspace may already provide persisted raw data.

Where an engineering workspace consumes centrally managed raw data, a second persisted Bronze layer may be unnecessary.

A possible pattern is:

Source system → ingestion Lakehouse → OneLake shortcut → engineering Silver → engineering Gold → reporting workspace.

Support an optional persisted Bronze layer where there is a valid requirement for:

- Snapshotting.
- Historical retention.
- Replay.
- Local ingestion.
- Source-specific engineering processing.

Do not require medallion layers to correspond to separate workspaces.

This should be configurable.

## 12.2 Environment topology

Potential future topology options include:

- Single workspace.
- Development and Production.
- Development, Test and Production.
- Separate ingestion and engineering workspaces.
- Separate engineering and reporting workspaces.

For the initial demonstration, a simple workspace topology is acceptable.

Do not build a full enterprise ALM framework unless necessary to demonstrate a selected governance capability.

---

# 13. Source system registry and governance

The source registry is a central functional component.

Engineering environments should explicitly declare which source systems they require.

This does not mean that every source must be accessed through a dedicated ingestion workspace.

## 13.1 Source registry metadata

Potential attributes include:

- Source ID.
- Source name.
- Description.
- Source system type.
- Source owner.
- Business owner.
- Data classification.
- Sensitivity.
- Source access strategy.
- Approved connection references.
- Ingestion workspace reference.
- Published downstream datasets.
- Approval requirements.
- Authentication standards.
- Credential storage standards.
- Connectivity requirements.
- Environment restrictions.
- Operational status.

Never store actual connection credentials in the source registry.

## 13.2 Source access strategies

Support at least three logical access strategies.

### Direct access permitted

Engineering teams may connect directly to the source following the appropriate approval process.

Examples:

- Public reference APIs.
- Approved operational databases.
- Low-risk data sources.
- Team-owned applications.

The application may grant access to a centrally managed connection or support an approved source-specific configuration.

### Managed ingestion required

Engineering teams consume data through an established ingestion process.

Direct source access is not normally permitted.

Reasons may include:

- Source system complexity.
- Expensive extraction.
- API rate limits.
- Centralised integration ownership.
- Data consistency.
- Reusable ingestion.
- Credential management.

The source may not necessarily contain sensitive information.

### Protected source

Access is tightly controlled.

Examples:

- HR systems.
- Payroll systems.
- Sensitive customer data.
- Highly restricted operational data.

The source should normally be accessed through a dedicated ingestion workspace.

Downstream consumers receive only approved datasets through the appropriate data access mechanism.

Additional data owner approval may be required.

## 13.3 Separate sensitivity from ingestion strategy

Do not model sensitivity and ingestion strategy as the same property.

A complex but non-sensitive source may require centrally managed ingestion.

A sensitive source may have a narrowly approved direct access pattern for a specific team.

Represent these concerns independently.

## 13.4 Source access request behaviour

When an engineering environment is requested, source selection should be an explicit step.

A team may indicate that no source access is initially required.

For each selected source:

- Evaluate the source access strategy.
- Determine required approvals.
- Determine the permitted data access mechanism.
- Determine required connection permissions.
- Determine applicable network rules.
- Determine necessary data security assignments.
- Generate the proposed deployment configuration.

Do not provision source access that was not requested and approved.

## 13.5 Enforcement limitations

Recording a source in the registry does not automatically enforce source access.

Fabric item creation policies do not prevent arbitrary code from connecting to external systems.

Source access enforcement must use appropriate combinations of:

- Source system authentication.
- Source system authorisation.
- Fabric connection permissions.
- Workspace identities.
- Service principals.
- Managed identities where supported.
- OneLake security.
- SQL permissions.
- Item-level permissions.
- Outbound access protection.
- Network restrictions.

Document workload-specific limitations.

---

# 14. Data product catalogue

The data product catalogue represents approved datasets available for downstream consumption.

It is not intended to replace Microsoft Purview, OneLake Catalog or a full enterprise data catalogue.

The initial catalogue only needs enough metadata to support governed data access requests and automatic deployment.

## 14.1 Potential data product metadata

- Data product ID.
- Name.
- Description.
- Data owner.
- Source dependencies.
- Publishing environment.
- Fabric workspace ID.
- Fabric item ID.
- Item type.
- Table or folder references.
- Sensitivity.
- Approved consumer types.
- Access approval requirements.
- Supported consumption methods.
- Operational status.
- Version or relevant schema metadata.

## 14.2 Consumption patterns

Potential consumption methods include:

- OneLake shortcuts.
- Approved SQL access.
- Shared semantic models.
- Approved item-level access.
- Other documented Fabric consumption patterns.

Do not assume every data product can be exposed through a OneLake shortcut.

Validate the actual item type, target path, permissions and supported consumption mechanism.

## 14.3 Reporting environments

A reporting environment request should allow the requester to select approved data products.

The provisioning process may create:

- Reporting workspace.
- Managed Lakehouse.
- Approved shortcuts.
- Necessary underlying data permissions.
- Required network exceptions.
- Starter semantic model.
- Starter report.

The exact implementation should be validated experimentally.

---

# 15. Fabric Policies

Fabric Policies are expected to be one of the central technical showcases of the project.

The objective is to enforce workload-specific item creation restrictions based on approved workspace blueprints.

## 15.1 Policy examples

### Reporting workspace

Ordinary reporting developers may create:

- Reports.
- Semantic models.

They should generally not create:

- Notebooks.
- Data pipelines.
- Mirrored databases.
- Arbitrary additional Lakehouses.
- Unapproved AI items.

The automation identity may have narrowly scoped permission to create required managed resources.

### Lakehouse Engineering workspace

Ordinary engineering developers may create:

- Lakehouses.
- Notebooks.
- Pipelines.
- Spark environments.

Other item types may be restricted according to organisational policy.

### Warehouse Engineering workspace

Ordinary engineering developers may create:

- Warehouses.
- Approved SQL-oriented resources.
- Data pipelines.

### dbt Engineering workspace

Where supported:

- dbt Jobs.
- Approved transformation targets.
- Relevant orchestration items.

### Machine Learning workspace

Where supported:

- Notebooks.
- ML experiments.
- ML models.
- Spark environments.
- Approved Lakehouses.

## 15.2 Policy generation

The application should derive required Fabric policy configuration from the approved blueprint and deployment specification.

Potential rule inputs include:

- Capacity.
- Workspace ID.
- Principal or security group.
- Permitted item types.
- Automation identity exceptions.

Previous research indicated that Fabric supports capacity-level policy sets with rules targeting specific workspaces and principals.

Verify the current implementation and enforcement semantics.

Pay particular attention to:

- Policy precedence.
- Policy evaluation behaviour.
- Default allow or default deny behaviour.
- Policy set activation.
- Existing policy sets.
- Impact on unrelated workspaces.
- Supported item types.
- Service principal support.
- Required administrative permissions.
- API coverage.
- Preview limitations.
- Propagation delays.

## 15.3 Capacity-wide safety

Fabric Policies may have a broader impact than an individual workspace.

Do not activate or replace capacity-wide policies without evaluating their impact on existing workspaces.

The implementation must avoid accidentally denying legitimate operations in unrelated environments.

Technical feasibility experiments must be performed in an explicitly approved test environment.

If the existing capacity contains important workloads, consider an isolated test capacity before experimenting with advanced enforcement.

## 15.4 Demonstration

A particularly valuable demonstration would use the same human user with Contributor permissions in two different workspaces.

The user can create a notebook in an engineering workspace but cannot create one in a reporting workspace.

This illustrates the distinction between workspace RBAC and workload-specific item creation policies.

---

# 16. Fabric tenant settings and capability entitlements

The application should demonstrate controlled enablement of Fabric capabilities.

Many Fabric capabilities can be scoped through tenant settings and Microsoft Entra security groups.

The preferred operating model is:

1. Platform administrators establish approved capability settings.
2. The relevant tenant setting is scoped to an appropriate security group.
3. A user or team requests the capability.
4. The request is approved.
5. Automation grants membership to the approved security group.
6. The application records the entitlement and verifies the result where possible.

This avoids manually editing tenant settings for every user request.

## 16.1 Potential capabilities

Examples include:

- Ability to create Fabric items.
- Ability to create Fabric Apps.
- dbt Jobs.
- Workspace identities.
- Relevant AI capabilities.
- Fabric data agents.
- Other Fabric capabilities supporting scoped enablement.

Actual capability availability, tenant setting names and scope behaviour must be verified.

## 16.2 Capability registry

Consider a small configuration registry mapping logical capabilities to:

- Tenant setting identifier.
- Required security group.
- Approval requirements.
- Eligible blueprint types.
- Prerequisites.
- Applicable licensing or capacity requirements.
- Verification method.

Do not hard-code tenant settings based on display names alone.

## 16.3 Tenant setting automation

Where appropriate and supported, automation may configure tenant settings themselves.

However, changing a tenant-wide setting is different from granting membership to a security group already approved for that setting.

Treat these as separate operations with separate privileges and audit requirements.

Prefer group membership changes for routine entitlement requests.

Do not broadly enable new capabilities for the entire tenant.

---

# 17. Workspace outbound access protection

Outbound access protection is a significant governance feature for the Reporting and Analytics blueprint.

The goal is to prevent supported workloads in reporting environments from establishing arbitrary external connectivity.

Reporting environments should normally consume approved data products published by engineering environments.

## 17.1 Proposed reporting pattern

- Enable workspace outbound access protection.
- Create the managed Lakehouse.
- Provision approved OneLake shortcuts.
- Configure required permitted connections or network exceptions.
- Deploy a compatible semantic model.
- Verify permitted data access.
- Verify that an unsupported or unauthorised connection is blocked where applicable.

## 17.2 Engineering and ingestion patterns

Outbound protection may also be useful for ingestion and engineering environments.

However, do not require it universally without understanding connector and workload compatibility.

An ingestion workspace may need connectivity to a specific source system.

An engineering workspace may need several approved direct source connections.

Connectivity configuration should be driven by the blueprint and selected source access strategies.

## 17.3 Technical limitations

Validate current Fabric documentation regarding:

- Supported capacity SKUs.
- Supported Fabric item types.
- Supported connectors.
- Semantic model connectivity.
- OneLake shortcut connectivity.
- Cross-workspace network exceptions.
- Gateway-based connections.
- Spark managed private endpoints.
- Connection rules.
- Propagation delays.
- Service principal API support.
- Preview restrictions.

Previous research indicated that configuration changes may take a meaningful amount of time to propagate.

Design the live demonstration accordingly.

Outbound protection must not be represented as a complete data exfiltration prevention solution.

---

# 18. OneLake shortcuts and data access

The application should demonstrate automatic provisioning of approved OneLake shortcuts.

Shortcuts are particularly useful for:

- Sharing centrally ingested raw data with engineering environments.
- Sharing curated engineering datasets with reporting environments.
- Avoiding unnecessary duplication of data.

## 18.1 Provisioning

For an approved shortcut request, determine:

- Source workspace.
- Source item.
- Target path.
- Target workspace.
- Target item.
- Shortcut name.
- Applicable identity.
- Required source permissions.
- Required network configuration.

Use the Fabric Terraform provider where supported.

Use documented Fabric REST APIs where Terraform is not appropriate or does not provide required functionality.

## 18.2 Data authorisation

Shortcut creation and permission to consume underlying data are separate concerns.

Creating a shortcut must not be assumed to grant the user appropriate access to its target.

Validate:

- Pass-through authentication.
- Delegated authentication.
- OneLake security.
- Item-level permissions.
- Workspace permissions.
- SQL access permissions.
- Semantic model execution identity.
- Relevant network restrictions.

Avoid granting broad access to a protected ingestion workspace simply to enable access to a particular approved dataset.

Where granular data access is supported, grant the minimum required permissions.

---

# 19. Fabric Connections API

Connection governance is a core requirement.

The application must demonstrate how Fabric connections can be centrally managed, selectively granted and monitored.

The objective is to separate the ability to use a connection from the ability to create, administer or reshare a connection.

## 19.1 Managed connection registry

Associate registered source systems with approved Fabric connections.

Potential metadata includes:

- Connection ID.
- Display name.
- Connector type.
- Source system reference.
- Connectivity type.
- Environment.
- Connection owner.
- Approved consumer types.
- Authentication method.
- Approved credential handling pattern.
- Data sensitivity.
- Connection permissions.
- User-controlled code settings where available.
- Compliance status.

Do not store passwords, client secrets or access tokens.

## 19.2 Connection roles

Previous research identified roles including:

- User.
- UserWithReshare.
- Owner.

Verify the current API role definitions.

The default grant for an approved consumer should generally be User.

Do not grant ownership or resharing merely because a user needs to use a connection.

Support group-based role assignments where available.

## 19.3 Direct source access example

A team requests access to an approved operational database.

The deployment process should potentially:

- Identify the registered Fabric connection.
- Validate the source access policy.
- Grant the approved Entra security group the minimum connection usage role.
- Configure any required network exception.
- Bind a starter pipeline to the connection where supported.
- Record the resulting permission.
- Verify the actual connection assignment.

## 19.4 Protected source example

A team requests access to a protected HR source.

The deployment process should not grant access to the underlying HR system connection.

Instead:

- Route the request to the appropriate data owner.
- Determine the approved downstream dataset.
- Provision the appropriate shortcut or other access mechanism.
- Grant only the required data permissions.

The underlying HR connection remains restricted to authorised ingestion processes and identities.

## 19.5 Connection scope limitations

Fabric connection permissions are generally principal-based rather than inherently workspace-scoped.

Granting a security group access to a connection does not necessarily limit its usage to a particular workspace.

Do not misrepresent this behaviour.

Combine connection permissions with:

- Source authentication and authorisation.
- Execution identities.
- Outbound protection.
- Connection configuration.
- Workload-specific restrictions.
- Appropriate organisational policies.

## 19.6 Initial API implementation priorities

Priority 0:

- List accessible connections.
- Retrieve connection metadata.
- List connection role assignments.
- Add an approved connection role assignment.
- Verify the resulting assignment.
- Compare expected and actual connection permissions.

Priority 1:

- Remove connection role assignments.
- Change connection role assignments.
- List supported connection types.
- Validate connector configuration.
- Identify additional connection compliance findings.

Priority 2:

- Create new connections.
- Update connection credentials.
- Automate credential rotation.
- Delete connections.
- Comprehensive connection lifecycle management.

For the initial conference demonstration, pre-created connections are acceptable.

The key demonstration is governed use of the Connections API, not necessarily automated creation of every connection.

---

# 20. Connection authentication and credential compliance

The application should identify connection configurations that violate organisational authentication and credential management standards.

This is distinct from connection permission monitoring.

## 20.1 Authentication standards

Support configurable policy rules for connection authentication.

Potential examples:

| Authentication pattern | Example policy |
|---|---|
| Workspace identity | Preferred where supported |
| Managed identity | Preferred where supported |
| Federated service principal | Preferred where supported |
| Service principal with approved Key Vault reference | Approved |
| Dedicated database service account with Key Vault reference | Approved where necessary |
| Directly stored service principal secret | Exception required |
| Directly stored database credentials | Restricted |
| Personal organisational account | Restricted for production workloads |
| Anonymous authentication | Approved for suitable public sources |

These are example organisational standards, not universal Microsoft requirements.

Some legacy source systems legitimately require basic database authentication.

The application should support approved exceptions.

## 20.2 Separate authentication concerns

Represent the following independently:

- Authentication method.
- Identity type.
- Identity ownership.
- Credential storage mechanism.
- Source system permissions.
- Environment.
- Applicable governance policy.

A connection using a service principal is not necessarily compliant if the service principal secret is handled insecurely.

A database connection using username and password authentication is not necessarily noncompliant if it uses an approved dedicated service account and appropriate credential management.

## 20.3 Azure Key Vault

Investigate native Azure Key Vault references for applicable Fabric connections.

Where supported, demonstrate how approved connections can reference securely managed credentials.

Prefer secretless authentication where possible.

Do not create secrets solely for the purpose of demonstrating Key Vault when a suitable secretless pattern is available.

Never retrieve or display raw credential values through the governance application.

## 20.4 Compliance evidence

An important limitation identified during previous research is that connection metadata APIs may expose authentication type without exposing the actual credential storage mechanism.

Do not assume compliance without sufficient evidence.

Support compliance states such as:

- Verified compliant.
- Verified noncompliant.
- Approved exception.
- Unable to verify.
- Not applicable.

Potential evidence sources include:

- Fabric API metadata.
- Approved provisioning records.
- Connection configuration records.
- Verified Key Vault references where exposed.
- Identity metadata.
- Approved manual attestations.
- Other documented evidence sources.

Record the evidence source and verification timestamp.

Do not claim that a connection uses Key Vault merely because the connection uses service principal authentication.

## 20.5 Potential compliance checks

Where supported:

- Authentication type.
- Personal versus shared connection.
- Connection ownership.
- Encryption configuration.
- Privacy level.
- Single sign-on configuration.
- Connection permissions.
- Reshare permissions.
- User-controlled code access.
- Credential storage evidence.
- Approved identity type.
- Source access policy.
- Connection usage recency.

Document the API visibility and limitations for each check.

## 20.6 Data connection policies

Investigate native Fabric Data connection policies.

Previous research indicated that these policies may support governance over authentication types and Entra tenant boundaries for cloud connections.

Treat this as a separate Fabric governance feature from workload item creation policies.

Validate:

- Current availability.
- Configuration mechanisms.
- Programmatic API support.
- Scope.
- Supported authentication controls.
- Enforcement behaviour.
- Impact on existing connections.
- Preview limitations.

Where possible, demonstrate preventative connection governance using native Fabric controls.

Where native enforcement is unavailable, demonstrate detective compliance monitoring rather than claiming that the application blocks the behaviour.

---

# 21. Item-level access catalogue

The governance portal must include a dedicated item-level access inventory.

Item-level permissions can be legitimate and necessary, but they represent additional access paths outside the normal workspace access model.

The application should make these access paths visible.

## 21.1 Purpose

Identify and monitor:

- Direct user grants.
- Security group grants.
- Service principal grants.
- Tenant-wide principals.
- Unexpected access.
- Reshare permissions.
- Broad data access permissions.
- Access to sensitive items.
- Grants not associated with approved access requests.
- Other exceptions to the expected workspace access model.

## 21.2 Inventory information

Potential fields:

- Workspace ID and name.
- Item ID and name.
- Item type.
- Principal ID.
- Principal display name.
- Principal type.
- Permission values.
- Grant mechanism where identifiable.
- Associated workspace role.
- Expected access configuration.
- Associated approval record.
- Sensitivity classification.
- Compliance status.
- Last observed timestamp.
- Evidence source.

## 21.3 Fabric API

Investigate the Fabric Admin API documented as List Item Access Details.

Previously identified endpoint:

GET /v1/admin/workspaces/{workspaceId}/items/{itemId}/users

Documentation:

https://learn.microsoft.com/en-us/rest/api/fabric/admin/items/list-item-access-details

Verify the endpoint and its current:

- Permission requirements.
- Supported identities.
- Supported item types.
- Response fields.
- Pagination behaviour.
- Rate limits.
- Coverage.
- Representation of direct versus inherited access.
- Representation of sharing links.

Do not assume the API represents every effective access path.

## 21.4 Permission classification

An item-level permission should not automatically be considered a violation.

Examples of legitimate item-level access include:

- Report distribution.
- Shared semantic model consumption.
- Approved cross-workspace Lakehouse access.
- Sharing the governance application with Run and interact permissions.
- Approved data product access.

Classify grants according to expected configuration and available evidence.

Possible states:

- Expected.
- Approved exception.
- Unregistered.
- Noncompliant.
- Unable to determine.

## 21.5 MVP behaviour

The initial item-level access inventory should be read-only.

Do not attempt to automate arbitrary item-level permission assignment or remediation unless a supported API and appropriate security model have been established.

The value of the initial implementation is visibility.

## 21.6 Limitations

Do not claim that this inventory represents a complete effective permission model.

Additional access mechanisms may include:

- Workspace RBAC.
- Entra nested group membership.
- Power BI application audiences.
- Sharing links.
- SQL permissions.
- OneLake security roles.
- Row-level security.
- Object-level security.
- Other workload-specific security models.

Document these separately.

---

# 22. Request and approval workflow

The application should implement a simple, extensible approval mechanism.

Do not build a general-purpose workflow engine initially.

## 22.1 Request types

Potential request types:

- New environment.
- Additional source access.
- Additional data product access.
- Additional workspace user access.
- Additional Fabric capability.
- Environment configuration change.
- Access revocation.
- Environment retirement.

The first implementation should focus on new environment requests.

## 22.2 Request content

A request should include:

- Request ID.
- Request type.
- Requester identity.
- Requested environment.
- Business justification.
- Selected blueprint version.
- Requested configuration.
- Requested users and groups.
- Requested roles.
- Requested sources.
- Requested data products.
- Requested capabilities.
- Required approvals.
- Creation timestamp.
- Current status.

## 22.3 Approval routing

Determine approval requirements based on:

- Request type.
- Blueprint.
- Source system policy.
- Data product policy.
- Requested capabilities.
- Data sensitivity.
- Other explicit governance rules.

An environment request may require both platform approval and data owner approval.

All required approvals must be completed before execution begins.

## 22.4 Approval integrity

An approver must approve a specific configuration.

The application must record the exact approved deployment specification.

If a material configuration change occurs after approval, invalidate or re-evaluate the approval.

Do not execute a mutable draft that can be modified after approval.

Consider a canonical representation and configuration hash for integrity verification.

## 22.5 Suggested lifecycle

Potential request states:

- Draft.
- Submitted.
- Awaiting approval.
- Approved.
- Rejected.
- Queued.
- Provisioning.
- Verifying.
- Completed.
- Failed.
- Cancelled.

The deployment operation may have a separate lifecycle from the request.

Avoid conflating approval completion with successful technical deployment.

## 22.6 Segregation of duties

Support configurable separation between requester, approver and deployment operator.

For the initial implementation, approval may automatically trigger deployment.

If an administrator manually presses Deploy, record that separate initiating identity.

---

# 23. Traceable automation and human accountability

This is a fundamental architectural requirement.

The developer specifically wants to know which human pressed a button that caused a technical operation.

Native Fabric, Azure or Git audit logs may identify the service principal executing an operation.

That is not sufficient for end-to-end human accountability.

## 23.1 Identity distinctions

Record the following identities separately where applicable:

### Requested by

The human who submitted the request.

### Approved by

The human or humans who authorised the requested change.

### Initiated by

The human who triggered an execution or state-changing operation.

### Executed by

The service principal, managed identity or other technical identity that actually performed the operation.

### Owned by

The human or team accountable for the resulting environment or resource.

These identities may be different.

## 23.2 Trusted caller identification

The initiating human identity must come from a trusted, authenticated server-side context.

Do not trust a user ID, username or email address submitted by the frontend.

Previous Rayfin research indicated that server-side functions may expose the authenticated caller through `ctx.user.id`.

Validate this and establish whether it maps directly to an Entra object ID or requires additional identity mapping.

Retain stable identity identifiers.

Display names and email addresses may change and should not be the primary identity key.

## 23.3 State-changing operations

For every authorised state-changing operation:

1. Authenticate the caller.
2. Verify the caller's application permissions.
3. Validate the requested action.
4. Verify applicable approvals.
5. Record an audit event.
6. Generate an operation correlation ID.
7. Generate or retrieve the approved execution specification.
8. Submit the execution job.
9. Execute using the appropriate dedicated identity.
10. Record actual execution results.
11. Verify the resulting configuration.
12. Link downstream request identifiers where available.
13. Record the final outcome.

Do not impersonate the human user merely to make native audit logs display their identity.

Native logs should accurately identify the technical executor.

Application audit records should link the technical executor to the accountable human action.

## 23.4 Automatic and scheduled operations

Not every operation will be initiated by a human.

For scheduled inventory scans or automated follow-up operations:

- Record a system or scheduled initiating actor.
- Record the relevant schedule or triggering rule.
- Preserve links to any originating request where applicable.
- Do not invent a human initiator.

## 23.5 Correlation

Capture relevant identifiers from:

- Application request.
- Approval records.
- Execution operation.
- GitHub workflow run.
- Git commit.
- Terraform plan.
- Terraform apply.
- Fabric API request and activity IDs.
- Microsoft Graph request IDs.
- Deployed resource identifiers.
- Native Fabric activity events where available.

Do not assume that every downstream system supports a caller-supplied correlation ID.

Capture returned identifiers where available.

## 23.6 Audit integrity

Audit records should be append-only through ordinary application interfaces.

Do not allow standard administrators or users to silently rewrite previous audit events.

For stronger long-term audit integrity, consider exporting records to an independently controlled store.

Clearly distinguish an append-only application model from independently immutable audit storage.

Never write credentials or access tokens to audit records.

Record relevant failed operations and unauthorised attempts.

---

# 24. Dedicated automation identities

Use dedicated, least-privilege automation identities.

Do not use the developer's administrator account as the production execution identity.

Do not rely on the Rayfin application owner's administrative permissions.

## 24.1 Logical identity boundaries

Potential identities include:

### Provisioning identity

Responsible for:

- Terraform workspace provisioning.
- Workspace role assignments.
- Approved resource configuration.

### Governance identity

Responsible for:

- Fabric policy configuration.
- Applicable platform governance operations.

### Identity management identity

Responsible for:

- Approved Entra security group membership changes.
- Other explicitly approved identity operations.

### Connection management identity

Responsible for:

- Approved Fabric connection role assignments.
- Connection configuration where necessary.

### Inventory identity

Responsible for:

- Read-only workspace inventory.
- Connection inventory.
- Item access inventory.
- Compliance scans.
- Native activity log collection where supported.

These are logical responsibility boundaries.

Do not automatically create five service principals before understanding the actual API permission requirements.

The initial implementation may use fewer dedicated identities where justified.

The design should preserve separation of duties.

## 24.2 Workload identity federation

Prefer GitHub OIDC workload identity federation.

Avoid long-lived client secrets wherever possible.

Restrict trust to:

- Approved repository.
- Approved branch or deployment environment.
- Approved workflow execution context.
- Appropriate identity audience.

Do not grant a public pull request workflow access to privileged identities.

## 24.3 Permission discovery

For every automation integration, document:

- Required API.
- Supported authentication types.
- Minimum Entra permissions.
- Minimum Fabric permissions.
- Relevant security group requirements.
- Admin consent requirements.
- Required tenant settings.
- Resource scope.
- Known limitations.

Some Fabric APIs may not support service principal authentication.

Do not bypass this limitation by automatically falling back to the application owner's elevated identity.

Document the gap and establish an explicitly approved alternative.

---

# 25. Infrastructure as code

Terraform is the preferred mechanism for repeatable infrastructure and workspace provisioning.

The project should demonstrate Terraform as part of a governed operating model rather than treating Terraform as the entire solution.

## 25.1 Logical provisioning planes

Previous architectural thinking distinguishes three deployment planes.

### Control Plane

Responsibilities may include:

- Capacities.
- Tenant governance.
- Domains.
- Platform configuration.
- Foundational identity configuration.
- Supporting Azure infrastructure.

### Area Plane

Responsibilities may include:

- Workspace provisioning.
- Workspace capacity association.
- Workspace roles.
- Security group assignments.
- Git configuration.
- Environment-specific configuration.
- Approved shortcuts where appropriate.

### Data Plane

Responsibilities may include:

- Lakehouses.
- Warehouses.
- Notebooks.
- Pipelines.
- Semantic models.
- Reports.
- Other Fabric items.

The application acts as an orchestration and governance layer over these responsibilities.

Do not assume Terraform should manage every Fabric resource.

Use appropriate Fabric APIs or supported content deployment tooling where required.

## 25.2 Terraform modules

Build reusable modules with documented:

- Inputs.
- Outputs.
- Required permissions.
- Supported provider versions.
- Resource dependencies.
- Behaviour.
- Known limitations.

Potential modules include:

- Bootstrap infrastructure.
- Workspace provisioning.
- Workspace access.
- Entra security groups.
- Fabric item provisioning.
- Shortcut provisioning.
- Supporting storage.
- Workload identity federation.

Actual module boundaries should follow provider capabilities and practical implementation needs.

## 25.3 Terraform state

Prefer remote Terraform state in Azure Blob Storage.

Use Microsoft Entra authentication and OIDC where appropriate.

Implement appropriate:

- State locking.
- State isolation.
- Blob access restrictions.
- State recovery.
- Versioning.
- Environment separation.

Do not store Terraform state in the public repository.

Investigate the most suitable state partitioning model for individual governed environments.

Avoid a design where one failed environment deployment unnecessarily locks every managed environment.

## 25.4 Terraform execution

The execution process should support:

- Input validation.
- Plan generation.
- Approved configuration verification.
- Apply.
- Output capture.
- Failure handling.
- Post-deployment verification.

Only execute trusted Terraform modules from approved source-controlled versions.

Do not allow users to submit arbitrary Terraform code through the application.

Avoid exposing sensitive plan output in public workflow logs.

## 25.5 Content deployment

Terraform may provision supported Fabric items directly.

For unsupported content deployment, investigate:

- Fabric REST APIs.
- `fabric-cicd`.
- Fabric Git integration.
- Other supported deployment mechanisms.

Keep content deployment separate from infrastructure provisioning where this improves lifecycle management.

A complete enterprise Dev/Test/Prod content release pipeline is not required for the initial demonstration.

---

# 26. Expected state, actual state and drift

The application should maintain a clear distinction between organisational standards and observed technical configuration.

## 26.1 State representations

### Blueprint state

The configuration and governance rules defined by the selected blueprint version.

### Approved state

The specific configuration approved for an environment.

### Terraform state

The resources and configuration tracked by Terraform.

### Actual state

The configuration currently observed in Fabric, Entra and other relevant systems.

### Latest standard

Potentially the newest published blueprint or organisational governance rule.

These representations must not be conflated.

For example, Terraform state is not necessarily an accurate representation of current configuration until refreshed.

An environment may comply with its originally approved blueprint but not with the latest published standard.

## 26.2 Drift detection architecture

Use a combination of:

- Terraform refresh and plans.
- Fabric REST API queries.
- Fabric Admin API queries.
- Microsoft Graph queries.
- Connection metadata queries.
- Policy queries.
- Approved configuration records.

Terraform alone will not detect every governance deviation.

Some relevant configuration is managed through APIs outside Terraform.

## 26.3 Initial drift scenarios

Priority 0:

- Workspace user added unexpectedly.
- Workspace role changed unexpectedly.
- Approved workspace permission removed.
- Connection user added unexpectedly.
- Connection role elevated unexpectedly.

Priority 1:

- Outbound access protection disabled.
- Unapproved network exception added.
- Approved shortcut removed.
- Unapproved shortcut added.
- Shortcut target changed.
- Item creation policy changed.
- Unexpected item type created.
- Capability entitlement changed.
- Unapproved item-level permission identified.

Priority 2:

- Capacity assignment changed.
- Domain assignment changed.
- Managed resource deleted.
- Environment no longer meets latest blueprint standard.
- Broader configuration compliance.

## 26.4 Finding structure

A compliance or drift finding should contain:

- Finding ID.
- Finding type.
- Resource type.
- Resource ID.
- Resource display name.
- Workspace or environment reference.
- Expected value.
- Observed value.
- Applicable policy or approval reference.
- Severity.
- Evidence source.
- First detected timestamp.
- Last observed timestamp.
- Current finding status.
- Optional remediation guidance.

Support an unknown or unverifiable state where evidence is incomplete.

Do not treat API failures or missing scan permissions as proof of compliance.

## 26.5 Native activity correlation

Investigate whether native Fabric activity events can identify the human or technical identity responsible for an out-of-band change.

Where possible, associate drift findings with:

- Actor.
- Operation.
- Timestamp.
- Relevant native activity event.

For example:

An administrator elevated a workspace user from Contributor to Admin outside the approved workflow.

This is a valuable extension but is not required for the first drift detection implementation.

Do not attribute a change to a person unless supported by reliable evidence.

## 26.6 Remediation

Initial drift detection should be read-only.

Automated remediation is optional and should be introduced only after reliable detection and approval mechanisms exist.

Do not automatically restore configuration where doing so may remove legitimate emergency access or cause disruption.

---

# 27. Compliance rules and governance exceptions

The application should provide a lightweight governance rule evaluation mechanism.

It is not intended to become a universal enterprise policy engine.

## 27.1 Potential rule categories

- Workspace roles.
- Permitted item types.
- Required managed items.
- Source access.
- Connection usage permissions.
- Connection authentication.
- Credential handling.
- Network configuration.
- Shortcut configuration.
- Item-level access.
- Capability entitlements.

## 27.2 Preventative versus detective controls

Distinguish between:

### Preventative controls

Native mechanisms that actually prevent unauthorised behaviour.

Examples:

- Fabric Policies.
- Connection permissions.
- Source permissions.
- Outbound access protection.
- Tenant capability restrictions.

### Detective controls

Checks that identify undesired or unexpected behaviour after it occurs.

Examples:

- Drift detection.
- Item-level permission inventory.
- Connection authentication compliance.
- Inventory-based policy checks.

Do not present a detective check as preventative enforcement.

## 27.3 Exceptions

Organisations may legitimately approve exceptions.

Potential exception metadata includes:

- Exception ID.
- Applicable rule.
- Resource or principal.
- Business justification.
- Approver.
- Approval timestamp.
- Expiry date.
- Current status.
- Supporting evidence.

A complete exception management workflow is not required initially.

However, the compliance model should distinguish approved exceptions from genuine violations.

---

# 28. Proposed application data model

The following is a conceptual entity list.

Do not implement every entity before validating the initial use cases.

Refine the schema based on Rayfin's actual data modelling capabilities.

## Identity and authorisation

- UserIdentity.
- ApplicationRole.
- UserRoleAssignment.
- OwnershipAssignment.

## Catalogue

- Blueprint.
- BlueprintVersion.
- BlueprintParameter.
- BlueprintCapability.
- BlueprintItemDefinition.
- BlueprintPolicyDefinition.

## Source governance

- SourceSystem.
- SourceAccessPolicy.
- SourceOwner.
- ManagedConnection.
- SourceConnectionAssignment.

## Data products

- DataProduct.
- DataProductVersion.
- DataProductAccessPolicy.
- DataProductOwner.

## Requests and approvals

- Request.
- RequestConfiguration.
- RequestPrincipal.
- RequestSource.
- RequestDataProduct.
- RequestCapability.
- ApprovalRequirement.
- ApprovalDecision.
- ApprovedDeploymentSpecification.

## Environments

- ManagedEnvironment.
- ManagedWorkspace.
- ManagedItem.
- ExpectedWorkspaceRole.
- ExpectedConnectionRole.
- ExpectedShortcut.
- ExpectedCapabilityEntitlement.
- ExpectedNetworkConfiguration.
- ExpectedPolicyConfiguration.

## Execution

- DeploymentOperation.
- ExecutionJob.
- ExecutionStep.
- ExecutionResult.
- ExternalExecutionReference.

## Inventory

- InventoryScan.
- ObservedWorkspace.
- ObservedWorkspaceRole.
- ObservedFabricItem.
- ObservedItemAccess.
- ObservedConnection.
- ObservedConnectionRole.
- ObservedShortcut.
- ObservedPolicy.
- ObservedNetworkConfiguration.

## Compliance

- ComplianceRule.
- ComplianceFinding.
- GovernanceException.
- ComplianceEvidence.

## Audit

- AuditEvent.
- OperationCorrelation.
- ExternalActivityReference.

These are proposed logical entities, not a required final database design.

Some may be represented through relational tables, structured configuration documents or immutable deployment manifests.

Prefer a simple, understandable initial model.

Apply explicit permissions to every Rayfin entity.

Keep mutable application configuration separate from immutable approval and execution records.

---

# 29. User interface design

The interface should feel like a practical Microsoft platform administration application.

The preferred UI component library is Fluent UI v9, subject to Rayfin compatibility.

## 29.1 Visual principles

- Professional.
- Understated.
- Functional.
- Clear information hierarchy.
- Accessible.
- Consistent with the Microsoft ecosystem.
- Suitable for a live technical demonstration.
- Efficient for administrative workflows.

Avoid:

- Excessive animations.
- Decorative gradients.
- Unnecessary cards.
- Overly elaborate marketing-style landing pages.
- Large amounts of bespoke CSS.
- Complex navigation patterns.
- Visual elements that distract from technical information.

## 29.2 Important UI components

Potential reusable components:

- Application navigation.
- Blueprint catalogue card.
- Blueprint availability indicator.
- Request form.
- Source selection control.
- Data product selection control.
- Principal selection control.
- Permission assignment editor.
- Deployment preview.
- Approval detail view.
- Deployment status indicator.
- Resource inventory table.
- Compliance finding table.
- Expected versus actual comparison.
- Audit timeline.
- Policy matrix.
- Connection permission table.
- Authentication compliance table.
- Item-level access inventory.

## 29.3 Operational feedback

The application should clearly distinguish:

- Loading.
- Awaiting approval.
- Queued.
- Deploying.
- Awaiting propagation.
- Verifying.
- Successful.
- Failed.
- Partially successful.
- Unavailable.
- Unable to verify.
- Not implemented.

Do not display a successful state before the underlying operation has completed and been appropriately verified.

---

# 30. Notifications

The original conference proposal includes notifying the requester after deployment.

Implement a simple notification mechanism when practical.

Potential channels include:

- In-application notifications.
- Email.
- Microsoft Teams.

The initial implementation may use in-application notifications and a single externally delivered notification type.

Investigate supported Rayfin integrations and available identity permissions.

Notifications should not require broad mailbox permissions or unrestricted access to organisational messaging systems.

Do not allow notification functionality to become a major implementation effort.

---

# 31. Reliability and execution safety

The provisioning engine must handle failure safely.

## 31.1 Idempotency

Where possible, operations should be idempotent.

Retrying a failed deployment should not unnecessarily create duplicate workspaces, groups, connections or role assignments.

Use stable resource identifiers and operation IDs.

## 31.2 Concurrency

Prevent conflicting operations against the same managed environment.

Use appropriate state locking and execution coordination.

Avoid running conflicting capacity-wide policy changes concurrently.

## 31.3 Partial failure

A deployment may partially succeed.

For example:

- Workspace created.
- Roles assigned.
- Policy configuration failed.

Record successful and failed steps independently.

Do not report the whole deployment as successful.

Retain sufficient information to retry or recover safely.

## 31.4 Validation

Validate deployment inputs before execution.

Validate that:

- The blueprint is available.
- The selected blueprint version exists.
- The requested configuration is supported.
- Required approvals are complete.
- The approved specification has not changed.
- Target resources are authorised.
- Required identities exist.
- Requested role assignments are permitted.
- The target capacity is available.
- Required tenant capabilities are enabled.

## 31.5 Destructive operations

Do not introduce destructive automation casually.

Deletion, retirement, broad access revocation and capacity-wide policy replacement should require explicit safeguards.

Use dry-run or plan functionality where appropriate.

Never automatically delete existing resources merely because they are not represented in the application's state.

---

# 32. Observability

The application should provide enough information to understand execution failures and governance findings.

Potential observability information includes:

- Operation ID.
- Execution stage.
- Execution identity.
- Started timestamp.
- Completed timestamp.
- Result status.
- API response status.
- Safe error details.
- Retry count.
- External execution reference.
- Correlation identifiers.

Do not expose:

- Access tokens.
- Credentials.
- Raw secret values.
- Sensitive source data.
- Unnecessary private connection details.

Use structured logging where practical.

Redact sensitive fields before publishing execution logs.

Private operational records must not be included in public workflow artifacts.

---

# 33. Repository structure

The repository already exists and should be extended incrementally.

Proposed structure:

```
fabric-governance/
  README.md
  AGENTS.md
  LICENSE
  SECURITY.md
  CONTRIBUTING.md
  CHANGELOG.md
  .gitignore
  .env.example

  app/
    README.md
    src/
    tests/

  automation/
    README.md
    fabric/
    entra/
    connections/
    policies/
    inventory/
    compliance/

  terraform/
    README.md
    bootstrap/
    modules/
    examples/

  blueprints/
    README.md
    ingestion/
    engineering/
    reporting/
    machine-learning/
    ai/

  policies/
    README.md
    item-creation/
    connections/
    compliance/

  examples/
    README.md

  tests/
    unit/
    integration/
    security/

  docs/
    PRODUCT.md
    ARCHITECTURE.md
    SECURITY.md
    DATA_MODEL.md
    ROADMAP.md
    FEASIBILITY.md
    DEPLOYMENT.md
    DEMO.md
    API_CAPABILITIES.md
    adr/

  demo/
    README.md
    seed-data/
    scenarios/

  .github/
    workflows/
```

This is a proposed structure, not a requirement to create empty directories immediately.

Allow the actual Rayfin project scaffolding to inform the final application directory layout.

Avoid duplicating source code between standalone examples and production automation libraries.

---

# 34. Repository documentation

Create and maintain persistent project documentation.

## README.md

Include:

- Project purpose.
- Current development status.
- High-level architecture.
- Key governance capabilities.
- Prerequisites.
- Local development instructions.
- Deployment overview.
- Security considerations.
- Known limitations.
- Links to standalone examples.
- MIT licence information.

Clearly identify early-stage functionality.

## AGENTS.md

Provide persistent instructions to Codex and other coding agents.

Include:

- Project purpose.
- Architecture principles.
- Security requirements.
- Development conventions.
- Documentation requirements.
- Testing expectations.
- Rayfin documentation references.
- Fabric API verification requirements.
- Infrastructure safety rules.
- Public repository security rules.
- Required approval for privileged external changes.
- No reliance on application-owner privileges.
- Human initiating identity requirements.
- Instructions to maintain architecture decision records.

## docs/PRODUCT.md

Describe the functional product scope.

## docs/ARCHITECTURE.md

Describe the technical architecture and component boundaries.

Distinguish confirmed decisions from unresolved architectural questions.

## docs/SECURITY.md

Describe:

- Threat model.
- Authentication.
- Authorisation.
- Automation identities.
- Credential management.
- Public repository security.
- Privileged execution controls.
- Audit integrity.
- Source data access.
- Security limitations.

## docs/DATA_MODEL.md

Describe logical and implemented application entities.

## docs/ROADMAP.md

Describe phased implementation priorities.

## docs/FEASIBILITY.md

Maintain technical feasibility experiments and outcomes.

## docs/API_CAPABILITIES.md

Maintain a verified API capability register.

## docs/DEPLOYMENT.md

Describe bootstrap, infrastructure configuration and application deployment.

## docs/DEMO.md

Describe the conference demonstration narrative and technical setup.

## docs/adr/

Maintain architecture decision records for significant decisions.

Suggested initial ADR topics:

- Rayfin application framework.
- Separation of privileged execution.
- Application portal architecture.
- Automation identity boundaries.
- Execution orchestration.
- Application-to-execution integration.
- Terraform state management.
- Approved configuration integrity.
- Audit identity model.
- Public source and private execution.

Do not mark unresolved decisions as accepted.

---

# 35. Standalone governance examples

The open-source repository should include independently understandable examples of the underlying governance patterns.

Potential examples:

## Workspace provisioning

Demonstrate Terraform-based workspace creation and RBAC.

## Item creation policies

Demonstrate policy-as-code and workload-specific Fabric item restrictions.

## Capability entitlements

Demonstrate controlled tenant capability access through approved Entra security group membership.

## Managed connections

Demonstrate connection discovery, minimum role assignment and verification.

## Connection compliance

Demonstrate authentication and permission compliance checks.

## Outbound protection

Demonstrate supported network restriction configuration.

## Governed shortcuts

Demonstrate approved cross-workspace shortcut deployment.

## Item access inventory

Demonstrate discovery of item-level permissions and potential exceptions.

## Configuration drift

Demonstrate expected versus actual configuration comparison.

## Traceable automation

Demonstrate correlation between human actions and service principal execution.

Each example should document:

- What it demonstrates.
- Prerequisites.
- Required permissions.
- Supported identities.
- Setup.
- Execution.
- Expected result.
- Cleanup.
- Known limitations.

Where possible, the application should use the same reusable libraries demonstrated by the examples.

---

# 36. Technical feasibility register

Before committing to the final architecture, establish a technical feasibility register.

Each experiment should capture:

- Experiment ID.
- Capability.
- Objective.
- Priority.
- Documentation references.
- SDK or API version.
- Prerequisites.
- Test environment.
- Execution identity.
- Test steps.
- Expected result.
- Actual result.
- Limitations.
- Security considerations.
- Recommended implementation.
- Status.
- Verification date.

Potential statuses:

- Not investigated.
- Documentation reviewed.
- Implementation proposed.
- Experiment ready.
- Verified.
- Partially verified.
- Blocked.
- Unsupported.
- Superseded.

Do not mark a capability verified merely because documentation exists.

---

# 37. Priority technical feasibility experiments

## Experiment 1: Basic Rayfin deployment

Objective:

Confirm that a simple Rayfin application can be built and deployed into the existing Fabric environment.

Validate:

- Tenant availability.
- Capacity compatibility.
- Region availability.
- Required tenant settings.
- Local CLI authentication.
- Application deployment.
- Application runtime.
- Basic entity storage.
- Basic frontend interaction.

## Experiment 2: Application authentication

Objective:

Confirm that two distinct human users can authenticate to the deployed application.

Validate:

- Stable user identity.
- Entra identity mapping.
- Available authentication claims.
- Application sharing.
- Required licences.
- Behaviour without workspace membership.

## Experiment 3: Entity authorisation

Objective:

Prove that application entities are secured appropriately.

Validate:

- Explicit entity permissions.
- Role-based access.
- Row-level access.
- Request ownership.
- Administrator-only records.
- Rejection of unauthorised API requests.

## Experiment 4: Privileged function authorisation

Objective:

Prove that a requester cannot invoke an administrator-only operation directly.

Test both:

- Normal UI interaction.
- Direct invocation attempts against the relevant application API.

## Experiment 5: Human initiator identity

Objective:

Identify the authenticated human caller in a deployed Rayfin server-side function.

Validate:

- Stable user ID.
- Relationship to Entra object ID.
- Trusted server-side retrieval.
- Audit event creation.
- Distinction from external execution identity.

## Experiment 6: Rayfin external API identity

Objective:

Determine the actual identity used when a deployed Rayfin function calls external APIs.

Compare:

- Local development execution.
- Deployed application execution.
- Application owner.
- Authenticated caller.
- Dedicated execution identities.

Document the results.

## Experiment 7: Application-to-runner integration

Objective:

Establish a secure asynchronous execution integration.

Validate:

- Approved deployment specification handoff.
- Secure job triggering.
- Job status retrieval.
- Unattended execution.
- Secure result writeback.
- Correlation IDs.
- Replay prevention or idempotency.

This is a critical architectural experiment.

## Experiment 8: GitHub workload identity federation

Objective:

Authenticate a GitHub Actions workflow to Azure or the relevant Microsoft APIs using an approved dedicated identity without a client secret.

Validate trust restrictions and required permissions.

## Experiment 9: Terraform workspace provisioning

Objective:

Create a disposable Fabric workspace using Terraform and a dedicated execution identity.

Validate:

- Workspace creation.
- Capacity assignment.
- Workspace role assignment.
- Remote state.
- Verification.
- Safe cleanup.

## Experiment 10: Fabric Policies

Objective:

Configure and activate a narrowly scoped item creation policy through supported automation.

Validate:

- Policy API.
- Required identity.
- Workspace targeting.
- Principal targeting.
- Item type targeting.
- Enforcement.
- Existing policy interaction.
- Propagation.
- Impact on unrelated workspaces.

Demonstrate that an authorised user can create a permitted item but cannot create a prohibited item.

## Experiment 11: Capability entitlement

Objective:

Grant an approved Fabric capability through Microsoft Entra security group membership.

Validate:

- Tenant setting configuration.
- Group membership operation.
- Minimum identity privileges.
- Propagation.
- User-visible entitlement.
- Verification.

## Experiment 12: Connection role assignment

Objective:

Grant a user or Entra group minimum usage access to an approved Fabric connection.

Validate:

- Connections API.
- Required identity.
- User role assignment.
- Connection usage.
- Reshare restrictions.
- Role readback.
- Revocation.
- Principal versus workspace scope.

## Experiment 13: Connection authentication metadata

Objective:

Identify which authentication and credential compliance information is available through supported APIs.

Validate:

- Authentication type.
- Credential storage visibility.
- Key Vault evidence.
- Connection ownership.
- Personal connection classification.
- User-controlled code configuration.
- Other security-relevant metadata.

Document which checks cannot be independently verified.

## Experiment 14: Key Vault connection references

Objective:

Validate native Key Vault references for a supported connection type.

Use a controlled demonstration source.

Compare available connection configuration evidence with API readback.

## Experiment 15: Data connection policies

Objective:

Evaluate native Fabric connection governance policies.

Validate supported configuration and enforcement.

Do not modify tenant-wide settings without explicit approval.

## Experiment 16: Outbound access protection

Objective:

Configure outbound access protection on a disposable reporting workspace.

Validate:

- Supported capacity.
- Supported identity.
- API configuration.
- Network exceptions.
- Allowed connection.
- Blocked connection.
- Propagation.
- Workload limitations.

## Experiment 17: Governed shortcut provisioning

Objective:

Create a cross-workspace OneLake shortcut through automation.

Validate:

- Shortcut provisioning.
- Source permissions.
- Target permissions.
- Consumer identity.
- Network restrictions.
- Readback.
- Access to approved data only.

## Experiment 18: Semantic model in protected workspace

Objective:

Verify that a supported semantic model can consume approved data inside a reporting workspace with outbound protection enabled.

Investigate Direct Lake or another appropriate supported storage mode.

## Experiment 19: Item-level access inventory

Objective:

Collect item access metadata using supported Fabric Admin APIs.

Validate:

- Supported identities.
- Required permissions.
- Returned permission semantics.
- Pagination.
- Direct versus inherited access visibility.
- Sharing link visibility.
- Supported item types.

## Experiment 20: Workspace permission drift

Objective:

Provision an expected workspace role assignment, manually change it and detect the discrepancy.

## Experiment 21: Connection permission drift

Objective:

Grant an expected connection usage permission, manually elevate it or add an unexpected principal and detect the discrepancy.

## Experiment 22: Native activity correlation

Objective:

Determine whether native Fabric activity events can identify the actor responsible for an out-of-band configuration change.

## Experiment 23: Scheduled inventory

Objective:

Establish a safe unattended inventory collection process.

Validate:

- Scheduling.
- Read-only execution identity.
- Result storage.
- Private operational logs.
- Pagination.
- Rate limiting.
- Failure handling.

---

# 38. Testing strategy

Testing is particularly important because the application handles privileged governance operations.

## 38.1 Unit tests

Cover:

- Blueprint validation.
- Request validation.
- Approval routing.
- Authorisation decisions.
- Deployment specification generation.
- Compliance rule evaluation.
- Expected versus actual comparisons.
- Audit event construction.
- Configuration parsing.
- Error handling.

## 38.2 Integration tests

Use disposable, explicitly authorised development resources.

Cover:

- Rayfin authentication.
- Rayfin entity permissions.
- External execution integration.
- Fabric APIs.
- Microsoft Graph.
- Terraform provisioning.
- Policy enforcement.
- Connection permissions.
- Shortcut access.
- Drift detection.

Do not run integration tests automatically against an arbitrary Azure or Fabric environment.

## 38.3 Security tests

Specifically test:

- Unauthorised function invocation.
- Cross-user request access.
- Self-approval restrictions.
- Approval bypass.
- Approved configuration tampering.
- Arbitrary execution parameters.
- Replay attempts.
- Permission escalation.
- Untrusted workflow execution.
- Sensitive information leakage.
- Unauthorised audit modification.

## 38.4 Simulated environments

Use synthetic data and mocked API adapters for local development where useful.

Mocked functionality must be clearly separated from real integrations.

Never report mocked policy enforcement as successful real-world enforcement.

## 38.5 Live testing safeguards

Before executing a live test, identify:

- Tenant.
- Capacity.
- Workspace.
- Resources affected.
- Execution identity.
- Potential impact.
- Cleanup approach.
- Expected cost where relevant.

Obtain explicit developer approval for material external changes.

---

# 39. Conference demonstration priorities

The conference demonstration should showcase the underlying capabilities rather than exhaustively demonstrate every application screen.

## Priority 0: Essential technical capabilities

- Rayfin-hosted application.
- Requester and governance portal separation.
- Governed blueprint catalogue.
- Request submission.
- Approval workflow.
- Terraform workspace provisioning.
- Workspace RBAC.
- Human initiating identity capture.
- Dedicated automation identity execution.
- Fabric item creation policies.
- Tenant capability entitlement.
- Managed connection usage permissions.
- Protected source access pattern.
- OneLake shortcut provisioning.
- Reporting workspace outbound protection.
- Workspace permission drift.
- Connection permission drift.
- Item-level access inventory.
- Connection authentication compliance visibility.

Not all of these need to be executed live on stage.

## Priority 1: Valuable extensions

- Warehouse Engineering blueprint.
- dbt Engineering blueprint implementation.
- Machine Learning blueprint implementation.
- AI capability entitlement.
- Automated Git configuration.
- Starter semantic model deployment.
- Starter report deployment.
- Policy drift.
- Network configuration drift.
- Shortcut drift.
- Additional source access requests.
- Native activity correlation.
- Scheduled inventory collection.
- External requester notifications.

## Priority 2: Future functionality

- Comprehensive connection creation.
- Automated credential rotation.
- Complete environment retirement workflow.
- Automated drift remediation.
- Enterprise-scale approval workflow.
- Full Dev/Test/Prod ALM.
- Advanced metadata catalogue integration.
- Chargeback.
- Cost optimisation.
- Organisation-wide policy engine.
- Multi-tenant management.
- Comprehensive governance exception lifecycle.

---

# 40. Proposed conference demonstration narrative

Build one coherent story rather than demonstrating unrelated features.

## Scene 1: Catalogue

Open the requester portal.

Show several governed workload patterns:

- Source Ingestion.
- Lakehouse Engineering.
- Warehouse Engineering.
- Hybrid Engineering.
- dbt Engineering.
- Machine Learning.
- AI and Agents.
- Reporting and Analytics.

Explain that the organisation can provide different Fabric capabilities without forcing every team into a single architectural pattern.

Conceptual blueprints may be displayed provided their implementation status is clear.

## Scene 2: Request an engineering environment

Select an implemented engineering blueprint.

Nominate users or a security group.

Select two contrasting sources:

- An approved direct source.
- A protected or centrally ingested source.

Show how the same request can result in different source access mechanisms.

## Scene 3: Approval

Switch to the authorised governance portal.

Review:

- Blueprint configuration.
- Workspace permissions.
- Requested sources.
- Capability entitlements.
- Applicable policies.

Approve the request.

Show the identity of the approver.

## Scene 4: Provisioning

Execute the approved deployment.

Show:

- Terraform.
- Dedicated execution identity.
- Workspace creation.
- Workspace role assignments.
- Fabric item creation policy.
- Applicable capability entitlement.
- Connection permission assignment.
- Shortcut provisioning.

The demonstration should show real results.

Some lengthy steps may use pre-provisioned environments.

## Scene 5: Policy enforcement

Sign in as an ordinary engineering or reporting user.

Demonstrate:

- A permitted Fabric item can be created.
- A prohibited Fabric item is blocked.

Ideally use the same user in different workspace types to illustrate why workspace RBAC alone is insufficient.

## Scene 6: Connection governance

Show that the engineering user can use an approved direct source connection.

Show that the user cannot administer or reshare the connection when granted only usage permissions.

Show that the protected source connection remains unavailable.

Show approved downstream data access through a shortcut or another governed mechanism.

## Scene 7: Reporting isolation

Show a reporting workspace consuming approved engineering data.

Demonstrate:

- Managed shortcut.
- Approved data product.
- Outbound access protection.
- Restricted item creation.
- Blocked unauthorised connectivity where supported.

## Scene 8: Connection compliance

Open the governance connection inventory.

Show example differences between:

- Secretless identity.
- Approved service principal.
- Approved Key Vault-backed credentials.
- Restricted personal credentials.
- Unverifiable credential storage.

Do not claim to verify credential storage where the API does not provide evidence.

## Scene 9: Item-level access

Show the item-level access register.

Explain the distinction between:

- Workspace RBAC.
- Approved granular grants.
- Unexpected granular grants.
- Other effective access mechanisms.

Show why item-level permissions need independent governance visibility.

## Scene 10: Drift detection

Manually change a workspace role outside the application.

Run or display a drift scan.

Show:

- Expected role.
- Actual role.
- Affected principal.
- Affected workspace.
- Compliance finding.

Optionally demonstrate connection permission drift.

## Scene 11: Human accountability

Show the audit trail.

Identify:

- Requester.
- Approver.
- Human initiator.
- Technical execution identity.
- Execution result.
- Correlation identifiers.

Explain that service principal execution does not remove human accountability.

## Scene 12: Open-source reference implementation

Provide a link to the public repository.

Explain that attendees can reuse individual governance examples without deploying the entire application.

---

# 41. Proposed implementation roadmap

## Phase 0: Repository and project foundations

Establish:

- Repository structure.
- Project documentation.
- AGENTS.md.
- Development conventions.
- Security rules.
- Feasibility register.
- API capability register.
- Initial architecture decision records.
- Local development prerequisites.

Do not deploy infrastructure automatically during this phase.

## Phase 1: Rayfin feasibility

Build the smallest possible Rayfin test application.

Validate:

- Local development.
- Deployment.
- Authentication.
- Entity permissions.
- Server-side functions.
- Trusted initiating identity.
- External API execution identity.
- Application sharing.

Keep this experiment small.

Do not build the full product UI yet.

## Phase 2: Execution architecture

Resolve:

- Secure application-to-runner integration.
- Dedicated automation identity.
- Workload identity federation.
- Approved configuration handoff.
- Execution status.
- Result writeback.
- Correlation.

Prove the full lifecycle using a harmless or disposable operation.

## Phase 3: First governed provisioning path

Implement:

- Minimal blueprint schema.
- Minimal request schema.
- Approval.
- Immutable approved specification.
- Terraform workspace provisioning.
- Workspace role assignments.
- Deployment records.
- Human initiator auditing.

This should establish the first complete end-to-end workflow.

## Phase 4: Fabric Policies and capability entitlements

Implement:

- Blueprint-driven item creation policies.
- Controlled capability entitlement.
- Security group integration.
- Policy verification.

Demonstrate real preventative governance.

## Phase 5: Source and connection governance

Implement:

- Source registry.
- Direct versus managed versus protected source strategies.
- Managed connection registry.
- Approved connection usage grants.
- Connection permission verification.
- Connection compliance rules.

## Phase 6: Data access and reporting isolation

Implement:

- Data product catalogue.
- Approved shortcut provisioning.
- Required data permissions.
- Reporting blueprint.
- Outbound protection.
- Approved connectivity.
- Compatible semantic model or reporting example.

## Phase 7: Inventory and compliance

Implement:

- Workspace inventory.
- Connection inventory.
- Item-level access inventory.
- Expected versus actual comparison.
- Workspace permission drift.
- Connection permission drift.
- Compliance findings.

## Phase 8: User experience consolidation

Complete:

- Requester navigation.
- Governance navigation.
- Approval queue.
- Environment details.
- Connection compliance page.
- Item-level access page.
- Deployment history.
- Audit history.
- Compliance dashboard.

Reuse functional components built during earlier phases.

## Phase 9: Additional catalogue patterns

Add conceptual or functional blueprint variations as time permits.

Prioritise:

- Warehouse Engineering.
- dbt Engineering.
- Machine Learning.
- AI and Agents.
- Hybrid Engineering.

Do not delay the core governance demonstration to complete these blueprints.

## Phase 10: Open-source and conference readiness

Complete:

- Deployment documentation.
- Bootstrap instructions.
- Standalone governance examples.
- Synthetic demo data.
- Repeatable demo setup.
- Demo cleanup.
- Known limitations.
- Security review.
- Licence review.
- Conference release tagging.
- Presentation scenario.

Potential release tag:

`v0.1.0-conference`

---

# 42. API capability register

Maintain a machine-readable or documented register of supported integrations.

Each integration should identify:

- Capability name.
- API endpoint or Terraform resource.
- Documentation URL.
- API version.
- Terraform provider version where applicable.
- Supported identity types.
- Required permissions.
- Required tenant settings.
- Scope.
- Read support.
- Create support.
- Update support.
- Delete support.
- Verification support.
- Preview or generally available status.
- Known limitations.
- Last verification date.
- Test reference.

Potential capability categories:

- Fabric workspace management.
- Workspace RBAC.
- Fabric item management.
- Fabric Policies.
- Tenant settings.
- Entra security groups.
- Entra group membership.
- Fabric Connections.
- Connection role assignments.
- Connection metadata.
- Data connection policies.
- Workspace identities.
- Key Vault references.
- Outbound protection.
- Network connection rules.
- OneLake shortcuts.
- Item-level access inventory.
- Fabric activity logs.
- Git integration.
- dbt Jobs.
- AI capabilities.

This register should prevent the application from being built on unsupported assumptions.

---

# 43. Coding and engineering conventions

The coding agent should follow these principles.

## General

- Prefer clear, maintainable implementations.
- Use descriptive names.
- Avoid premature abstraction.
- Avoid unnecessary dependencies.
- Prefer strongly typed interfaces.
- Validate inputs at system boundaries.
- Handle errors explicitly.
- Write testable business logic.
- Document material assumptions.

## TypeScript

- Enable appropriate strict typing.
- Avoid unnecessary use of `any`.
- Validate untrusted API responses.
- Separate API transport from business logic.
- Avoid embedding privileged operations in frontend components.

## Terraform

- Pin provider versions appropriately.
- Document module inputs and outputs.
- Validate configuration.
- Avoid hard-coded environment identifiers.
- Avoid sensitive values in outputs.
- Maintain clear state boundaries.
- Provide safe examples.

## API integrations

- Use documented endpoints.
- Validate current API behaviour.
- Handle pagination.
- Handle rate limits.
- Handle asynchronous operations.
- Capture correlation identifiers.
- Use bounded retries.
- Avoid retrying destructive or non-idempotent operations blindly.
- Redact sensitive information.

## Database design

- Apply explicit entity authorisation.
- Use stable identifiers.
- Preserve historical approved specifications.
- Avoid mutable audit records.
- Separate observed inventory from approved state.
- Record timestamps consistently.
- Avoid unnecessary storage of personal data.

## Documentation

- Update documentation when decisions change.
- Record important architecture decisions.
- Document unsupported capabilities.
- Distinguish documentation-based assumptions from tested functionality.
- Keep the README consistent with current implementation status.

---

# 44. Non-negotiable security requirements

The following requirements must not be compromised to accelerate development.

1. The Rayfin application must not rely on its owner's elevated Fabric administrator permissions.

2. Privileged execution must use dedicated, appropriately scoped identities.

3. Every state-changing human action must be attributable to a trusted authenticated caller.

4. Human initiators and technical execution identities must be recorded separately.

5. Backend authorisation must be enforced independently of the frontend.

6. Every Rayfin entity must have explicitly defined permissions.

7. Users must not be able to bypass required approvals.

8. Approved deployment specifications must not be silently modified.

9. The execution engine must not accept arbitrary privileged commands from users.

10. Secrets must never be committed to the public repository.

11. Secrets must never be displayed in application audit records or execution logs.

12. Actual tenant inventory must not be published to the public repository.

13. Public pull requests must not have access to privileged deployment identities.

14. Capacity-wide and tenant-wide governance changes require safeguards.

15. Unsupported API functionality must not be invented.

16. Simulated functionality must not be presented as real enforcement.

17. Missing evidence must not be interpreted as proof of compliance.

18. Protected source access must not be implemented by granting unnecessarily broad access to the protected source.

19. Connection usage should be granted with least privilege.

20. Existing unrelated infrastructure must not be modified without explicit authorisation.

---

# 45. Architecture decisions currently established

The following decisions represent the current agreed project direction.

- The project will be open source.
- The public repository is named `fabric-governance`.
- The project uses the MIT licence.
- The project is intended to demonstrate Fabric governance rather than promote the application.
- Governance patterns should be independently reusable.
- Development will be capability-first.
- Not every catalogue blueprint needs a working implementation.
- Conceptual functionality must be clearly identified.
- Requester and governance application experiences must be separated.
- Authorisation must be enforced server-side.
- Privileged execution must not depend on application-owner administration rights.
- Human initiating identity must be captured.
- Technical execution identity must be captured separately.
- Terraform is the preferred infrastructure provisioning mechanism.
- Fabric Policies are a central technical capability.
- Tenant capability entitlements should be controlled.
- Source access strategies should be configurable.
- Direct source access should remain available where appropriate.
- Protected and complex sources may use dedicated ingestion workspaces.
- Reporting environments should consume approved engineering data products.
- Outbound protection should be demonstrated for reporting environments where supported.
- Connection permissions and authentication should be governed.
- Item-level permission inventory is required.
- Configuration drift detection is required.
- Initial automated remediation is not required.
- Existing Querious infrastructure should be reused where appropriate.

---

# 46. Provisional architecture decisions

The following are preferred approaches but require validation.

- Rayfin as the application framework.
- React and TypeScript.
- Fluent UI v9.
- Vite.
- One application with two role-based experiences.
- Rayfin-managed application database.
- GitHub Actions as the external execution engine.
- Azure Blob Storage for Terraform state.
- OIDC workload identity federation.
- TypeScript for API automation.
- A separate private deployment repository.
- The exact number and separation of automation identities.
- A minimal configuration-driven approval model.
- In-application and external requester notifications.

Do not treat these as immutable decisions.

Validate them through implementation experiments.

---

# 47. Major unresolved technical questions

Resolve these early.

1. Is Rayfin fully available in the existing Fabric tenant and capacity region?

2. What is the current deployed Rayfin function execution identity?

3. Can Rayfin securely distinguish the authenticated human user from the external execution identity?

4. What application authorisation mechanisms are available in the actual deployment environment?

5. Can external automation identities securely read and write Rayfin application data?

6. What is the simplest secure asynchronous integration between Rayfin and the execution engine?

7. Which Fabric governance APIs support dedicated service principal authentication?

8. What minimum permissions are required for each API operation?

9. How can capacity-level policy changes be safely scoped to managed workspaces?

10. Which Fabric item types are currently supported by item creation policies?

11. How do outbound protection, shortcuts and semantic models interact?

12. What connection authentication and credential storage evidence is available through APIs?

13. What native data connection policies can be configured and enforced?

14. How accurately do item access APIs distinguish direct grants from other access mechanisms?

15. What native Fabric activity events are available for attribution of out-of-band changes?

16. What Terraform resource coverage exists for the selected governance capabilities?

17. How should Terraform state be partitioned across managed environments?

18. How should deployment approvals be protected from subsequent configuration modification?

19. How should actual execution results be stored without exposing tenant information?

20. What additional infrastructure, if any, is genuinely necessary?

---

# 48. Initial instructions to Codex

You are acting as the software engineering and architecture partner for this project.

The developer is experienced in:

- Microsoft Fabric.
- Power BI.
- Data engineering.
- Microsoft Azure.
- Microsoft Entra.
- Terraform.
- Enterprise governance.
- Security architecture.
- Deployment automation.

Communicate at an appropriate technical level.

Do not simplify technical explanations unnecessarily.

## Your first task

Do not attempt to build the complete application immediately.

Begin by inspecting the existing GitHub repository.

Confirm:

- Current repository contents.
- Existing README.
- Existing licence.
- Existing `.gitignore`.
- Git status.
- Local development environment where accessible.

Then establish the foundational project documentation.

At minimum, create or appropriately update:

- README.md.
- AGENTS.md.
- docs/PRODUCT.md.
- docs/ARCHITECTURE.md.
- docs/SECURITY.md.
- docs/ROADMAP.md.
- docs/FEASIBILITY.md.
- docs/API_CAPABILITIES.md.
- docs/DEMO.md.
- Initial architecture decision records.

Use this specification as the source for those documents.

Avoid duplicating the entire specification across multiple files.

Organise information into the appropriate document.

Preserve the distinction between:

- Confirmed requirements.
- Provisional architecture.
- Proposed features.
- Technical feasibility questions.
- Future functionality.

Review current Rayfin documentation and identify any material changes since the earlier research.

Validate the proposed technology stack against the actual current Rayfin SDK.

Create a prioritised technical feasibility backlog.

Identify the prerequisites for deploying a minimal Rayfin test application.

Prepare a proposed implementation plan for Phase 1.

Do not create privileged identities, deploy Azure infrastructure, resume paid capacity, change Fabric tenant settings or modify existing Fabric resources without explicit developer authorisation.

Before performing a material external operation, explain:

- What will change.
- Why it is required.
- Which environment is affected.
- Which identity will perform the operation.
- Potential cost or security implications.
- How the operation can be reversed.

Local documentation and code scaffolding may proceed normally.

## Working relationship

Work incrementally with the developer.

Present meaningful architectural decisions when they arise.

Do not repeatedly request approval for trivial local code changes.

Do not silently make material security or infrastructure decisions.

When an assumption proves incorrect:

- Explain the evidence.
- Record the limitation.
- Propose alternatives.
- Recommend an approach.
- Update the relevant architecture documentation.

Keep implementation progress visible and maintain the roadmap.

Do not invent successful test results.

Do not claim external operations succeeded without verification.

When blocked, explain the specific blocker and the smallest action needed to resolve it.

## First development milestone

The first meaningful development milestone is not a complete governance dashboard.

It is a small deployed Rayfin application demonstrating:

- Successful Fabric hosting.
- Microsoft Entra authentication.
- Two distinct application roles.
- Secure entity access.
- Server-side authorisation.
- Trusted human initiating identity.
- A harmless operation request.
- Secure handoff to an independent execution identity.
- Execution result correlation.
- An auditable end-to-end operation.

Once this milestone is achieved, proceed to the first real governed Fabric workspace provisioning workflow.

---

# 49. Final project principles

The application must allow teams to choose how they work within centrally defined, technically enforced governance boundaries.

The blueprint defines the approved environment pattern.

The request captures the business requirement.

The approval authorises a specific configuration.

The execution engine implements the approved configuration.

Native Fabric and Entra controls enforce the governance boundaries.

Inventory and compliance scans verify that the environment remains aligned with expectations.

Audit records preserve human accountability.

The open-source repository makes the underlying governance patterns reusable.

Rayfin is replaceable.

The governance patterns are not dependent on Rayfin.

The application is the vehicle.

**Microsoft Fabric governance is the subject.**

Begin with repository inspection, project documentation and technical feasibility validation.

# 50. Project specification amendments

The following amendments supersede any conflicting requirements or terminology in the preceding project specification.

## 50.1 Data product catalogue — removed from initial scope

A dedicated data product catalogue is explicitly out of scope for the initial product and conference demonstration.

Do not include a data product catalogue as a required application module, navigation item, database entity family or implementation milestone.

The project may revisit this functionality in the future if the core governance capabilities have been successfully implemented and sufficient development time remains.

Do not prioritise data product catalogue functionality over the core technical governance capabilities.

The following functionality remains in scope:

- Source system registry.
- Source system classification and ownership.
- Direct, managed and protected source access strategies.
- Managed Fabric connection registry.
- Connection permissions and authentication compliance.
- Selection of approved upstream Fabric workspaces and items.
- Automated OneLake shortcut provisioning.
- Appropriate underlying data access permissions.
- Reporting workspace outbound access protection.
- Governance of cross-workspace data access.

Where a deployment requires an upstream data dependency, use a lightweight mechanism to reference the relevant Fabric workspace, item, table or folder.

This may be implemented through a resource selector, registered resource reference or approved deployment configuration.

Do not build a full data product catalogue merely to support shortcut provisioning.

References elsewhere in this specification to data product publication, data product versioning, data product ownership, data product discovery and dedicated data product catalogue management should be treated as deferred future functionality.

Update the application navigation, data model, implementation roadmap and feasibility backlog accordingly.

## 50.2 Item-level access inventory — retained as a core requirement

The item-level access inventory remains an essential component of the governance application.

The developer considers item-level permissions a significant governance visibility gap, particularly in organisations that primarily govern access through workspace roles and Entra security groups.

Provide a dedicated Item-Level Access page within the governance portal.

Where supported by documented Fabric APIs, the application should identify:

- Item-level permissions.
- Principal types.
- Individual user grants.
- Security group grants.
- Service principal grants.
- Tenant-wide grants.
- Reshare permissions.
- Unexpected or unregistered access.
- Approved exceptions to the standard workspace access model.

The application should distinguish direct item-level permissions from inherited or effective permissions wherever reliable API evidence allows.

Where the source of a permission cannot be established, report the uncertainty rather than incorrectly classifying it as a direct grant.

The initial implementation should be read-only and focused on visibility, inventory and compliance.

Automated item-level permission assignment and remediation are not required for the MVP.

This capability should be prioritised ahead of optional workspace blueprints and any future data product catalogue functionality.

## 50.3 Architectural terminology — Service Plane

Replace all references to the Area Plane with the Service Plane.

The proposed logical architectural boundaries are:

### Control Plane

Responsible for foundational platform configuration and governance, including:

- Fabric capacities.
- Tenant settings.
- Domains.
- Foundational identity configuration.
- Supporting platform infrastructure.
- Organisation-wide governance configuration.

### Service Plane

Responsible for provisioning and governing individual Fabric environments, including:

- Workspace provisioning.
- Workspace topology.
- Capacity association.
- Workspace role assignments.
- Environment-specific security groups.
- Workspace-specific policy configuration.
- Approved connection access.
- Connectivity configuration.
- Git configuration.
- Approved upstream dependencies and shortcuts where appropriate.

### Data Plane

Responsible for Fabric workload resources and analytical content, including:

- Lakehouses.
- Warehouses.
- Notebooks.
- Pipelines.
- Semantic models.
- Reports.
- Other supported Fabric artifacts.

These are logical architectural boundaries for this project, not official Microsoft Fabric architectural classifications.

Avoid carrying over organisation-specific terminology from previous enterprise implementations.

## 50.4 Asynchronous execution clarification

Long-running provisioning and compliance operations should execute independently of the Rayfin application request lifecycle.

The intended execution pattern is:

1. An authenticated human initiates an authorised operation.
2. The application validates the request and applicable approvals.
3. The application records the initiating identity and creates a persistent operation record.
4. The application submits the approved execution specification to a separate execution mechanism.
5. The application returns control to the user without waiting for the complete deployment.
6. The execution mechanism performs Terraform and API operations using dedicated automation identities.
7. Execution status and results are made available to the application through a secure integration.
8. The application presents the operation status, results and verification outcome.

The user must not need to keep their browser open for execution to complete.

Do not build a bespoke job scheduling or execution engine unless technical feasibility testing demonstrates that one is required.

Prefer to reuse the existing capabilities of the selected execution platform, provisionally GitHub Actions.

A simple execution status model is sufficient for the MVP:

- Queued.
- Running.
- Verifying.
- Completed.
- Failed.

More detailed step-level progress reporting, retries and partial failure handling may be introduced incrementally.

The architectural requirement is separation of application interaction from long-running privileged execution, not the development of a comprehensive orchestration platform.

The exact job submission, status retrieval and result writeback mechanisms remain subject to technical feasibility testing.

## 50.5 Scope control

The initial functional discovery phase is considered complete.

Do not expand the product scope without an identifiable technical or governance benefit.

Prioritise working implementations of native Microsoft Fabric governance capabilities over additional general-purpose application functionality.

The application remains the demonstration vehicle.

Microsoft Fabric governance remains the subject.
