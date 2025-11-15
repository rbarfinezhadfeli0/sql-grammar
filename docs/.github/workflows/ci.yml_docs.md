# ci.yml Documentation

## File Metadata

- **File Path**: `.github/workflows/ci.yml`
- **File Type**: YAML - GitHub Actions Workflow
- **Lines of Code**: 34
- **Size**: 696 bytes
- **Purpose**: CI/CD pipeline for building, testing, and publishing package

## Workflow Configuration

### Trigger
```yaml
on: push
```
Runs on every push to any branch

### Job: CI

**Runner**: `ubuntu-latest`

**Steps**:

#### 1. Checkout Code
```yaml
- uses: actions/checkout@v3
```
Clones repository

#### 2. Setup Node.js
```yaml
- uses: actions/setup-node@v3
  with:
    node-version: "16.13.1"
    cache: "yarn"
```
- Node version: 16.13.1
- Caches yarn dependencies for faster builds

#### 3. Install Dependencies
```yaml
- name: Install dependencies
  run: yarn install --immutable --immutable-cache
```
- Uses `--immutable` flags to ensure reproducible installs
- Fails if yarn.lock would change

#### 4. Build
```yaml
- name: Build
  run: yarn build
```
Compiles TypeScript to JavaScript (runs `tsc`)

#### 5. Lint
```yaml
- name: Lint
  run: yarn lint
```
Runs ESLint with zero-warning policy

#### 6. Publish to NPM (Conditional)
```yaml
- name: Publish @questdb/sql-grammar to npm
  if: github.ref == 'refs/heads/master'
  uses: JS-DevTools/npm-publish@v1
  with:
    token: ${{ secrets.NPM_TOKEN }}
    access: public
    check-version: true
    package: ./package.json
```

**Conditions**:
- Only runs on `master` branch
- Uses NPM_TOKEN secret for authentication
- `check-version: true` - Only publishes if version > latest on NPM
- `access: public` - Package is publicly accessible

## Pipeline Flow

```
Push to any branch
    ↓
Install dependencies
    ↓
Build (tsc)
    ↓
Lint (eslint)
    ↓
[If master branch]
    ↓
Check version > NPM latest
    ↓
Publish to NPM
```

## Key Features

### Automated Publishing
- No manual `npm publish` needed
- Version bump in package.json triggers publish
- Safe: only publishes if version increased

### Quality Gates
- Must build successfully
- Must pass linting (zero warnings)
- Uses immutable dependency install

### Caching
- Yarn cache speeds up CI runs
- Dependencies cached between runs

## Related Files

- [package.json](../package.json_docs.md) - Version number and scripts
- [CONTRIBUTING.md](../CONTRIBUTING.md_docs.md) - Release process documentation

## Summary

- ✅ Automated CI/CD on every push
- ✅ Build and lint quality gates
- ✅ Automatic NPM publishing on master
- ✅ Version-aware publishing
- ✅ Fast builds with yarn caching
