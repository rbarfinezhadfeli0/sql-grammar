# CONTRIBUTING.md Documentation

## File Metadata

- **File Path**: `CONTRIBUTING.md`
- **File Type**: Markdown Documentation
- **Lines of Code**: 29
- **Size**: 1.7 KB
- **Purpose**: Contribution guidelines for the sql-grammar project

## Content Overview

### 1. Project Simplicity Explanation
Clarifies that `@questdb/sql-grammar` is a simple project containing only arrays of strings for:
- Keywords (e.g., `select`, `from`)
- Functions (e.g., `count`, `format`)
- Constants (e.g., `true`, `false`)

### 2. Contribution Redirect
Most contributions should go to the core QuestDB project, not this repository.
Links to: https://github.com/questdb/questdb/blob/master/CONTRIBUTING.md

### 3. Usage Examples
Shows how this package is used in:
- **QuestDB Web Console**: Monaco editor syntax highlighting and autocomplete
- **grafana-datasource**: Grafana integration

### 4. Release Process (lines 18-24)
Steps to publish new version:
1. Update `version` in package.json
2. Submit PR
3. After merge to master, GitHub Action automatically publishes to npmjs.com if version is newer

### 5. Support
Links to Slack channel: https://slack.questdb.io

## Key Information

**Automated Publishing**:
- GitHub Actions checks version
- Auto-publishes to NPM if version bumped
- No manual npm publish needed

**Contribution Focus**:
- Grammar additions should come from core QuestDB changes
- This repo is downstream from QuestDB core

## Related Files

- [README.md](./README.md_docs.md) - Main documentation
- [package.json](./package.json_docs.md) - Version configuration
- [.github/workflows/ci.yml](./.github/workflows/ci.yml_docs.md) - CI/CD automation

## Summary

- ✅ Clear contribution guidelines
- ✅ Automated NPM publishing
- ✅ Links to core project and support
- ✅ Explains project scope and simplicity
