---
title: Registry Service (E2E test)
description: Dummy page used to prove that docs/public changes reach the docs site automatically.
---

This page is test content for the docs pipeline.

## Status

E2E marker: Kaja live test 1 2026-12-07T17:32:01Z

```mermaid
flowchart LR
  A[Push to docs/public] --> B[notify-docs] --> C[repository_dispatch] --> D[sync and build]
```

> [!NOTE]
> This repository holds dummy content only.
