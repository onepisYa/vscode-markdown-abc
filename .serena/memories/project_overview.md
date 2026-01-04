# VSCode Markdown ABC Notation Support - Project Overview

## Purpose
Adds support for [ABC music notation](https://abcnotation.com/) to VS Code's builtin markdown preview. Users can write ABC notation in markdown code blocks and see them rendered as sheet music.

## Tech Stack
- **Language**: TypeScript 5.9.3 (target: ES2020, module: commonjs)
- **Extension Platform**: VS Code (^1.64.0)
- **Build Tools**: webpack 5.x, webpack-cli, ts-loader
- **Dependencies**:
  - abcjs ^6.0.0 - ABC notation rendering library
  - markdown-it-container ^3.0.0 - Markdown container plugin
- **Dev Tools**: ESLint, Mocha, @vscode/test-electron

## Architecture
- **Backend Extension** (`src/extension.ts`): 
  - Activates on markdown language or command
  - Provides markdown-it plugin for ABC notation containers
  - Uses `:::abc` code fence syntax for ABC blocks
  
- **Frontend Script** (`page.js` → `page.bundle.js`):
  - Bundled abcjs library for client-side rendering
  - Injected into markdown preview via `markdown.previewScripts` contribution

## Code Structure
```
src/
├── extension.ts         # Main extension entry point
└── test/
    ├── runTest.ts       # Test runner
    └── suite/
        ├── index.ts     # Test suite entry
        └── extension.test.ts

build/
├── webpack.config.js    # Extension bundle config (outputs to dist/)
└── abc.webpack.config.js # abcjs bundle config (outputs to page.bundle.js)
```

## Key Design Patterns
- **Markdown-it Plugin**: Uses container pattern with custom marker (backtick)
- **Token Manipulation**: Parses markdown tokens to extract ABC content
- **Container Rendering**: Wraps ABC content in div with class="abc"

## Known Issues / Future Work
- Fix packaging metadata
- Add extension icon
- Display errors for invalid ABC notation
- Support additional renderer options