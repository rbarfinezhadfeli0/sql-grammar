# workflows/ Directory Index

## Directory Overview

**Path**: `.github/workflows/`
**Purpose**: GitHub Actions workflow definitions
**Files**: 1 YAML workflow file

## Files in this Directory

### [ci.yml](./ci.yml_docs.md)
- **Type**: YAML - GitHub Actions Workflow
- **Size**: 696 bytes
- **Purpose**: CI/CD pipeline for build, test, and NPM publish
- **Trigger**: On every push to any branch
- **Steps**: Checkout → Setup Node → Install → Build → Lint → Publish (if master)

## Directory Structure

```
workflows/
└── ci.yml    (Main CI/CD workflow)
```

## Workflow Overview

### ci.yml Pipeline
**On**: Push to any branch
**Runner**: ubuntu-latest
**Node Version**: 16.13.1

**Quality Gates**:
1. ✅ Dependencies install (immutable)
2. ✅ TypeScript compilation succeeds
3. ✅ ESLint passes with zero warnings

**Deployment**:
- Publishes to NPM if on `master` branch
- Only if version in package.json > latest on NPM
- Uses NPM_TOKEN secret for authentication

## Purpose

This directory contains all GitHub Actions workflows that automate:
- Code quality verification
- Build process
- Deployment to NPM

## Navigation

- [← Back to .github/ Directory](../index.md)
- [← Back to Repository Root](../../index.md)
