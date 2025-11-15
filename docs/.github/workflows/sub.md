# workflows/ Directory - Consolidated Keywords

This directory contains only one file (ci.yml), so keywords are primarily from that workflow.

## C

### CI/CD
- **Source**: [ci.yml](./ci.yml_kw.md)
- **Description**: Continuous Integration/Continuous Deployment
- **Context**: Automated build, test, and deployment pipeline

## G

### GitHub Actions
- **Source**: [ci.yml](./ci.yml_kw.md)
- **Description**: GitHub's automation and CI/CD platform
- **Context**: Executes workflows on GitHub infrastructure

## N

### NPM Publishing
- **Source**: [ci.yml](./ci.yml_kw.md)
- **Description**: Process of publishing package to NPM registry
- **Context**: Automated on master branch with version checks

## V

### Version Check
- **Source**: [ci.yml](./ci.yml_kw.md)
- **Description**: Verification that package version > latest published version
- **Context**: Prevents accidental republishing of same version

## Y

### Yarn
- **Source**: [ci.yml](./ci.yml_kw.md)
- **Description**: Package manager used for dependency management
- **Context**: Immutable install with caching for speed

## Additional Concepts

### Workflow
- **Description**: Automated process defined in YAML
- **Context**: ci.yml defines the main CI/CD workflow

### Quality Gate
- **Description**: Checkpoint that must pass before proceeding
- **Context**: Build and lint must succeed before publishing

### Secrets
- **Description**: Encrypted credentials stored in GitHub
- **Context**: NPM_TOKEN for authenticated publishing
