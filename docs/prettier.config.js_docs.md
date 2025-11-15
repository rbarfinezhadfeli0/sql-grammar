# prettier.config.js Documentation

## File Metadata

- **File Path**: `prettier.config.js`
- **File Type**: JavaScript - Prettier Configuration
- **Lines of Code**: 28
- **Size**: 412 bytes
- **Purpose**: Code formatting rules for Prettier

## Configuration Options

### Global Settings
- **arrowParens**: `"always"` - Always include parentheses around arrow function arguments
- **endOfLine**: `"auto"` - Maintain existing line endings
- **proseWrap**: `"always"` - Wrap prose (markdown) at print width
- **trailingComma**: `"all"` - Trailing commas everywhere possible (ES5+)
- **semi**: `false` - No semicolons (Standard style)

### File-Specific Overrides

#### JavaScript Files (.js)
```javascript
{
  files: "*.js",
  options: { parser: "babel" }
}
```

#### Markdown Files (.md)
```javascript
{
  files: "*.md",
  options: { parser: "markdown" }
}
```

#### TypeScript Files (.ts)
```javascript
{
  files: "*.ts",
  options: { parser: "typescript" }
}
```

## Related Files

- [.eslintrc.js](./.eslintrc.js_docs.md) - ESLint integration with Prettier
- [package.json](./package.json_docs.md) - Prettier dependency

## Summary

- ✅ No semicolons (Standard style)
- ✅ Trailing commas enabled
- ✅ File-specific parsers
- ✅ Consistent formatting across JS/TS/MD
