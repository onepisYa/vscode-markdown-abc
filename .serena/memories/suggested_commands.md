# Development Commands

## Build Commands
```bash
# Compile extension in development mode
npm run compile

# Watch for changes during development
npm run watch

# Production build for packaging
npm run package

# Build abcjs bundle
npm run build-abc
```

## VSCode Extension Packaging
```bash
# Install vsce globally (if not installed)
npm install -g vsce

# Package extension (runs prepublish: package + build-abc)
vsce package

# Install packaged extension locally
code --install-extension vscode-markdown-abc-0.0.1.vsix
```

## Testing Commands
```bash
# Compile tests
npm run compile-tests

# Watch tests
npm run watch-tests

# Run tests (requires compile first)
npm run pretest
npm run test
```

## Linting
```bash
# Run ESLint
npm run lint
```

## Pre-publish Script
The `vscode:prepublish` script automatically runs:
1. `npm run package` - webpack production build of extension
2. `npm run build-abc` - webpack build of abcjs bundle

## Output Locations
- `dist/extension.js` - Main extension bundle (from webpack.config.js)
- `page.bundle.js` - abcjs library bundle (from abc.webpack.config.js)
- `out/` - Compiled test outputs