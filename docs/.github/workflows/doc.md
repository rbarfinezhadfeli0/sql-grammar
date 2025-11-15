# workflows/ Directory Documentation

## Overview

The `workflows/` directory contains GitHub Actions workflow definitions that automate the software development lifecycle for the @questdb/sql-grammar package.

## Purpose

### Continuous Integration
Automatically verifies code quality on every push:
- Ensures code compiles successfully
- Validates code style and linting rules
- Maintains quality standards

### Continuous Deployment
Automates the NPM publishing process:
- No manual `npm publish` needed
- Version-controlled releases
- Safe, idempotent publishing

## Current Workflows

### ci.yml - Main CI/CD Pipeline

**Scope**: Complete build, test, and deploy pipeline

**Quality Assurance**:
- **Build Verification**: TypeScript must compile without errors
- **Code Quality**: ESLint must pass with zero warnings
- **Dependency Integrity**: Immutable yarn install ensures reproducibility

**Deployment Strategy**:
- **Branch Protection**: Only publishes from `master` branch
- **Version Awareness**: Only publishes if package.json version > NPM latest version
- **Authentication**: Uses GitHub secrets for NPM token
- **Access**: Public package (accessible to all)

## Workflow Best Practices

### Fast Feedback
- Workflows run on every push
- Fail fast on quality issues
- Use caching for speed (yarn cache)

### Security
- Secrets never exposed in logs
- Limited permissions per workflow
- Only trusted branches can deploy

### Reliability
- Immutable dependency installation
- Deterministic builds
- Idempotent deployments

## Adding New Workflows

To add a new workflow:
1. Create new YAML file in this directory
2. Define trigger conditions (`on:`)
3. Specify jobs and steps
4. Add required secrets in GitHub settings
5. Test on a branch before merging

Example skeleton:
```yaml
name: New Workflow
on: [push, pull_request]
jobs:
  job-name:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Do something
        run: echo "Hello"
```

## Monitoring and Debugging

### Viewing Workflow Runs
- GitHub Actions tab in repository
- Green check = success, Red X = failure
- Click for detailed logs

### Common Issues

**Build Failures**: Check TypeScript errors in logs
**Lint Failures**: Run `yarn lint` locally to see issues
**Publish Failures**: Verify NPM_TOKEN is valid and version is bumped

## Future Workflow Ideas

Potential additional workflows:
1. **PR Validation**: Extra checks on pull requests
2. **Dependency Updates**: Automated Dependabot merges
3. **Release Notes**: Auto-generate from commits
4. **Security Scanning**: CodeQL analysis
5. **Performance Tests**: Benchmark on each commit

## Summary

The workflows directory provides automation that:
- ✅ Verifies code quality on every commit
- ✅ Prevents broken code from merging
- ✅ Automates NPM publishing safely
- ✅ Maintains high development velocity
- ✅ Reduces manual errors in release process
