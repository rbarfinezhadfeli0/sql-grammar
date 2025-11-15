# README.md Documentation

## File Metadata

- **File Path**: `README.md`
- **File Type**: Markdown Documentation
- **Lines of Code**: 82
- **Size**: 2.6 KB
- **Purpose**: Project documentation and user guide for @questdb/sql-grammar package

## High-Level Overview

The README.md is the **primary documentation** and entry point for the @questdb/sql-grammar repository. It provides installation instructions, usage examples, and links to QuestDB resources.

## Content Structure

### 1. Project Title and Badge
- Package name: `@questdb/sql-grammar`
- NPM version badge for quick version reference

### 2. Project Description
Explains that the package provides QuestDB SQL grammar components:
- Keywords
- Functions
- Constants
- Data types

**Use case**: Enriching frontend applications with QuestDB syntax support

### 3. Visual Diagram
Includes structure diagram (`.github/structure.png`) showing package architecture

### 4. Installation (lines 17-29)
Two methods:
- **NPM**: `npm install @questdb/sql-grammar`
- **Yarn**: `yarn add @questdb/sql-grammar`

### 5. Usage (lines 31-40)
**Import example**:
```js
import { dataTypes, functions, keywords, constants } from "@questdb/sql-grammar"
```

**Real-world example**: QuestDB Web Console integration with Monaco editor

### 6. QuestDB Resources (lines 42-72)
Comprehensive links to:
- **Get Started**: Docker, Binaries, Homebrew
- **Develop**: Connect, Insert, Query, Authenticate
- **Concepts**: SQL extensions, Storage model, Partitions, Designated timestamp
- **Support**: Slack channel
- **Roadmap**: GitHub projects

### 7. Contribute Section (lines 74-81)
- Invitation to contribute
- Link to CONTRIBUTING.md guide
- Link to core QuestDB contributing guide

## Related Files

- [CONTRIBUTING.md](./CONTRIBUTING.md_docs.md) - Contribution guidelines
- [package.json](./package.json_docs.md) - Package metadata
- [src/index.ts](./src/index.ts_docs.md) - Main entry point
- [.github/structure.png](./.github/structure.png_docs.md) - Architecture diagram

## Summary

Essential documentation providing:
- ✅ Clear installation instructions
- ✅ Usage examples with real-world context
- ✅ Comprehensive resource links
- ✅ Contribution guidelines
- ✅ Visual architecture diagram
