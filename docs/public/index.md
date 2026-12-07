---
title: Registry Service (E2E Test)
description: End-to-end documentation pipeline validation, covering repository updates, automated synchronization, build execution, and deployment verification.
---

# Registry Service Written By Kaja

## Overview

The Registry Service documentation page is part of an end-to-end (E2E) test designed to validate the automated documentation publishing pipeline.

The primary objective is to verify that changes made inside the `docs/public` directory are automatically detected, synchronized with the documentation repository, and published to the documentation website without requiring manual intervention.

This page contains dummy content and is intended exclusively for validating the documentation infrastructure.

## Objectives

The E2E test validates the following capabilities:

- **Change Detection:** Detect changes pushed to the `docs/public` directory.
- **Event Notification:** Trigger the documentation synchronization workflow.
- **Repository Dispatch:** Send an event to the target documentation repository.
- **Synchronization:** Retrieve and apply the latest documentation changes.
- **Build Validation:** Execute the documentation build process.
- **Deployment Verification:** Ensure updated documentation reaches the published website.

## Architecture Overview

The documentation pipeline consists of multiple stages, starting with a developer pushing changes to the source repository and ending with the updated documentation being published.

```mermaid
flowchart TD
    A["Developer"] --> B["Push changes"]
    B --> C["Source Repository"]
    C --> D["docs/public directory"]
    D --> E["notify-docs workflow"]
    E --> F["repository_dispatch event"]
    F --> G["Documentation Repository"]
    G --> H["Synchronize content"]
    H --> I["Install dependencies"]
    I --> J["Build Astro Starlight"]
    J --> K{"Build successful?"}
    K -->|Yes| L["Deploy documentation"]
    K -->|No| M["Report build failure"]
    L --> N["Published Documentation Website"]

    style A fill:#2563eb,color:#fff
    style N fill:#15803d,color:#fff
    style M fill:#dc2626,color:#fff
```

## Pipeline Components

### 1. Source Repository

The source repository contains the documentation content that needs to be published.

**Directory:**

`docs/public/`

Any supported content changes made within this directory can initiate the documentation pipeline, depending on the configured workflow path filters.

Examples include:

- Markdown documentation files.
- MDX documentation pages.
- Images and static assets.
- Supporting documentation resources.

### 2. Notification Workflow

The `notify-docs` workflow is responsible for notifying the documentation repository whenever relevant changes are pushed.

Its responsibilities include:

- Detecting relevant repository changes.
- Preparing the dispatch event.
- Authenticating with the target repository.
- Sending the event to trigger synchronization.

### 3. Repository Dispatch

GitHub Repository Dispatch provides an event-based mechanism for triggering workflows in another repository.

The notification workflow sends a `repository_dispatch` event to the documentation repository.

The receiving repository listens for the configured event type and starts its synchronization workflow.

### 4. Documentation Synchronization

After receiving the event, the documentation repository executes its synchronization process.

Typical responsibilities include:

- Checking out the target repository.
- Retrieving the latest source documentation.
- Synchronizing the relevant files.
- Preserving the expected documentation structure.

### 5. Build and Deployment

Once synchronization is complete, the documentation site is built using Astro Starlight.

The build process validates:

- Markdown and MDX syntax.
- Page configuration and frontmatter.
- Internal navigation and links.
- Mermaid diagram compatibility.
- Static asset references.

If the build succeeds, the generated website is deployed to the configured hosting platform.

## End-to-End Execution Flow

The following sequence diagram illustrates how the different systems communicate during an automated documentation update.

```mermaid
sequenceDiagram
    autonumber
    actor Developer
    participant Source as Source Repository
    participant Notify as notify-docs
    participant GitHub as GitHub API
    participant Docs as Documentation Repository
    participant Build as Astro Starlight
    participant Site as Documentation Website

    Developer->>Source: Push documentation changes
    Source->>Notify: Trigger workflow
    Notify->>Notify: Validate changed paths
    Notify->>GitHub: Send repository_dispatch
    GitHub->>Docs: Trigger receiving workflow
    Docs->>Docs: Checkout repository
    Docs->>Docs: Synchronize documentation
    Docs->>Build: Execute production build

    alt Build successful
        Build-->>Docs: Build artifacts generated
        Docs->>Site: Deploy updated website
        Site-->>Developer: Updated documentation available
    else Build failed
        Build-->>Docs: Return build errors
        Docs-->>Developer: Report workflow failure
    end
```

## Workflow State Diagram

The pipeline moves through a series of execution states.

```mermaid
stateDiagram-v2
    [*] --> Waiting
    Waiting --> ChangeDetected: Push event
    ChangeDetected --> Notification: Relevant files changed
    ChangeDetected --> Waiting: No relevant changes
    Notification --> DispatchSent
    DispatchSent --> Synchronizing
    Synchronizing --> Building
    Building --> BuildSuccess: Build passes
    Building --> BuildFailure: Build fails
    BuildSuccess --> Deploying
    Deploying --> Published
    Published --> [*]
    BuildFailure --> Failed
    Failed --> [*]
```

## Configuration and Dependencies

The pipeline depends on the following components:

| Component | Purpose |
|---|---|
| GitHub Actions | Workflow automation |
| GitHub Repository Dispatch | Cross-repository event notification |
| GitHub authentication token | Secure repository communication |
| Git | Source control and synchronization |
| Node.js | JavaScript runtime |
| Astro | Static site generation |
| Astro Starlight | Documentation framework |
| Mermaid | Technical diagrams |

Actual workflow names, event types, secrets, and deployment providers depend on the repository configuration.

## End-to-End Validation

The following checklist can be used to verify the documentation pipeline.

| Test | Expected result |
|---|---|
| Push a Markdown file | Push succeeds |
| Trigger notification workflow | Workflow starts |
| Send dispatch event | Event is accepted |
| Receive dispatch event | Target workflow starts |
| Synchronize documentation | Latest files are available |
| Run Starlight build | Build completes successfully |
| Deploy website | Updated page becomes accessible |

### Test Execution Flow

```mermaid
flowchart TD
    A["Start E2E Test"] --> B["Modify test documentation"]
    B --> C["Commit and push changes"]
    C --> D["Check notification workflow"]
    D --> E{"Dispatch successful?"}
    E -->|No| F["Investigate notification failure"]
    E -->|Yes| G["Check target workflow"]
    G --> H{"Synchronization successful?"}
    H -->|No| I["Investigate sync failure"]
    H -->|Yes| J["Validate Starlight build"]
    J --> K{"Build successful?"}
    K -->|No| L["Review build logs"]
    K -->|Yes| M["Verify published page"]
    M --> N["E2E Test Completed"]
```

## Test Status

**E2E Marker:** `Kaja live test 1`

**Execution Timestamp:** `2026-12-07T17:32:01Z`

**Purpose:** Confirm that documentation changes propagate from the source repository to the published documentation website.

> [!NOTE]
> This repository currently contains dummy content for testing the documentation pipeline. It is not a production Registry Service implementation.

## Troubleshooting

| Issue | Possible cause | Recommended check |
|---|---|---|
| Notification workflow does not start | Incorrect path filters | Review
This page is test content for the docs pipeline.

## Status

E2E marker: Kaja live test 1 2026-12-07T17:32:01Z

```mermaid
flowchart LR
  A[Push to docs/public] --> B[notify-docs] --> C[repository_dispatch] --> D[sync and build]
```

> [!NOTE]
> This repository holds dummy content only.
