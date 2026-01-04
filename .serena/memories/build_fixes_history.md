# Build System Fixes (2026-01-04)

## Commit 7b46042: Fix vsce package failure

### Problem
The `vsce package` command was failing due to two issues:

1. **TypeScript compilation error**: TypeScript 4.5.4 was incompatible with globally installed `@types/lodash` type definitions, causing syntax errors during webpack build.

2. **Incorrect webpack output path**: The webpack configuration was outputting to `build/dist/extension.js` instead of `dist/extension.js`, causing vsce to fail finding the extension entry point.

### Solution Applied

#### 1. TypeScript Upgrade (package.json)
```diff
- "typescript": "^4.5.4"
+ "typescript": "^5.9.3"
```

#### 2. Webpack Path Fix (build/webpack.config.js)
```diff
- entry: './src/extension.ts',
+ entry: path.resolve(__dirname, '..', 'src', 'extension.ts'),

- path: path.resolve(__dirname, 'dist'),
+ path: path.resolve(__dirname, '..', 'dist'),
```

### Root Cause
- `__dirname` in webpack.config.js points to the `build/` directory, not the project root
- Using relative paths (`./src`) resolved incorrectly from the build directory
- TypeScript 4.5.4 couldn't parse newer syntax in global @types packages

### Result
- ✅ `vsce package` now successfully generates `vscode-markdown-abc-0.0.1.vsix` (137.71 KB)
- ✅ Extension bundle output to correct location: `dist/extension.js`
- ✅ No TypeScript compilation errors

### Lessons Learned
- Always use `path.resolve(__dirname, '..', ...)` when webpack config is in a subdirectory
- Keep TypeScript updated to avoid conflicts with global type definitions
- The `vscode:prepublish` script runs `package` + `build-abc` automatically during packaging