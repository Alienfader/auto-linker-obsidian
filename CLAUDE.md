# CLAUDE.md - AI Assistant Guide for auto-linker-obsidian

This document provides comprehensive information about the auto-linker-obsidian codebase for AI assistants working on this project.

## Project Overview

**Repository**: Alienfader/auto-linker-obsidian
**Type**: Obsidian Plugin
**Language**: TypeScript
**Build System**: esbuild
**License**: MIT (ISC-style)

This is an Obsidian plugin built on the official Obsidian sample plugin template. Obsidian is a powerful knowledge base application that works on top of local folders of plain text Markdown files.

### Current State
The codebase currently contains the sample plugin template structure. The plugin is intended to be developed into an auto-linker tool for Obsidian.

## Repository Structure

```
auto-linker-obsidian/
├── .git/                    # Git repository data
├── .editorconfig            # Editor configuration
├── .eslintignore           # ESLint ignore patterns
├── .eslintrc               # ESLint configuration
├── .gitignore              # Git ignore patterns
├── .npmrc                  # npm configuration
├── LICENSE                 # MIT-style license
├── README.md               # User-facing documentation
├── esbuild.config.mjs      # esbuild bundler configuration
├── main.ts                 # Main plugin entry point
├── manifest.json           # Obsidian plugin manifest
├── package.json            # npm package configuration
├── styles.css              # Plugin styles (optional)
├── tsconfig.json           # TypeScript configuration
├── version-bump.mjs        # Version management script
└── versions.json           # Version compatibility mapping
```

### Key Files

#### main.ts (main.ts:1)
The main plugin entry point. Contains:
- Plugin class extending `Plugin` from obsidian (main.ts:13)
- Settings interface and management (main.ts:5-11)
- Command registration (main.ts:32-66)
- UI components (modals, settings tab)
- Event handlers and lifecycle methods

#### manifest.json
Obsidian plugin metadata:
- Plugin ID, name, version
- Minimum Obsidian version compatibility
- Author and funding information
- Desktop/mobile compatibility flags

#### package.json
npm package configuration:
- Dependencies (dev only - obsidian API, TypeScript, esbuild)
- Build scripts (`dev`, `build`, `version`)
- Project metadata

#### esbuild.config.mjs (esbuild.config.mjs:1)
esbuild bundler configuration:
- Entry point: `main.ts`
- Output: `main.js` (bundled, not committed to repo)
- External dependencies: obsidian, electron, codemirror
- Development mode: watch mode with inline sourcemaps
- Production mode: minified, no sourcemaps

#### tsconfig.json
TypeScript compiler configuration:
- Target: ES6
- Module: ESNext
- Strict null checks enabled
- Inline source maps for debugging

## Development Workflow

### Initial Setup

```bash
# Ensure Node.js v16+ is installed
node --version

# Install dependencies
npm install

# Start development mode (watch + rebuild)
npm run dev
```

### Development Mode
When running `npm run dev`:
- esbuild watches for TypeScript file changes
- Automatically recompiles to `main.js`
- Includes inline source maps for debugging
- Keep this running during development

### Testing Changes in Obsidian
1. Copy/symlink this folder to: `<vault>/.obsidian/plugins/sample-plugin/`
2. Copy `main.js`, `manifest.json`, and `styles.css` to that directory
3. Reload Obsidian (Ctrl/Cmd + R)
4. Enable the plugin in Settings → Community Plugins

### Build for Production

```bash
# Type-check and build minified version
npm run build
```

This command:
1. Runs TypeScript type checking (no emit)
2. Builds minified `main.js` without source maps

## Code Conventions

### Style Guidelines

#### Indentation (.editorconfig:8-10)
- **Use TABS** for indentation
- Tab width: 4 spaces
- This is enforced by .editorconfig

#### Line Endings
- LF (Unix-style) line endings
- UTF-8 encoding
- Files should end with a newline

#### TypeScript Style
- Use interfaces for data structures
- Async/await for asynchronous operations
- Proper typing (avoid `any` when possible due to `noImplicitAny: true`)

### ESLint Rules (.eslintrc:16-22)

Key rules enforced:
- `@typescript-eslint/no-unused-vars`: Error (except for unused args)
- `@typescript-eslint/ban-ts-comment`: Off (allows @ts-ignore, etc.)
- `no-prototype-builtins`: Off
- `@typescript-eslint/no-empty-function`: Off

### Naming Conventions

Based on the sample code:
- Classes: PascalCase (e.g., `MyPlugin`, `SampleModal`)
- Interfaces: PascalCase with descriptive names (e.g., `MyPluginSettings`)
- Constants: SCREAMING_SNAKE_CASE (e.g., `DEFAULT_SETTINGS`)
- Variables/functions: camelCase

## Plugin Architecture

### Obsidian Plugin Lifecycle

```typescript
export default class MyPlugin extends Plugin {
    async onload() {
        // Called when plugin is loaded
        // Initialize settings, commands, UI elements, event handlers
    }

    onunload() {
        // Called when plugin is disabled/unloaded
        // Cleanup is mostly automatic for properly registered components
    }
}
```

### Plugin Capabilities

The sample demonstrates key Obsidian plugin features:

1. **Commands** (main.ts:32-66)
   - Simple commands via `addCommand()`
   - Editor commands with `editorCallback`
   - Conditional commands with `checkCallback`

2. **UI Elements**
   - Ribbon icons (main.ts:20)
   - Status bar items (main.ts:28)
   - Modals (main.ts:94-108)
   - Settings tabs (main.ts:110-134)

3. **Settings** (main.ts:85-91)
   - Persistent settings via `loadData()` and `saveData()`
   - Settings UI via `PluginSettingTab`

4. **Event Handling**
   - DOM events via `registerDomEvent()` (main.ts:73)
   - Intervals via `registerInterval()` (main.ts:78)
   - Proper cleanup is automatic when using register methods

### Important Obsidian API Notes

- Always use `this.app` to access the Obsidian app instance
- Use registration methods (`registerDomEvent`, `registerInterval`, etc.) for automatic cleanup
- External dependencies must be listed in esbuild.config.mjs (esbuild.config.mjs:20-34)
- The `obsidian` module provides all core APIs

## TypeScript Configuration

### Compiler Options (tsconfig.json:2-19)

Key settings:
- `strictNullChecks: true` - Strict null checking enabled
- `noImplicitAny: true` - All variables must have types
- `inlineSourceMap: true` - Source maps for debugging
- `moduleResolution: "node"` - Node-style module resolution
- `target: "ES6"` - Compiles to ES6 JavaScript

### Type Checking

```bash
# Type check without building (part of npm run build)
npx tsc -noEmit -skipLibCheck
```

## Build System Details

### esbuild Configuration

The build process (esbuild.config.mjs):
- Bundles all TypeScript into single `main.js`
- Externalizes Obsidian API and dependencies
- Tree-shaking enabled for smaller bundle size
- Different behavior for dev vs. production

### Development vs. Production

**Development** (`npm run dev`):
- Watch mode active
- Inline source maps
- No minification
- Faster builds

**Production** (`npm run build`):
- One-time build
- No source maps
- Minified output
- Smaller file size

## Version Management

### Versioning Process

The project uses `version-bump.mjs` (version-bump.mjs:1) for version management:

```bash
# Update version (after manually updating minAppVersion in manifest.json)
npm version patch   # 1.0.0 -> 1.0.1
npm version minor   # 1.0.0 -> 1.1.0
npm version major   # 1.0.0 -> 2.0.0
```

This automatically:
1. Updates `package.json` version
2. Updates `manifest.json` version
3. Adds entry to `versions.json` mapping version to minAppVersion
4. Stages the changes for commit

### versions.json Format

Maps plugin versions to minimum Obsidian versions:
```json
{
    "1.0.0": "0.15.0",
    "1.0.1": "0.15.0"
}
```

## Release Process

### Creating a Release

1. **Update minimum version** in `manifest.json` if needed
2. **Bump version**: `npm version patch|minor|major`
3. **Build production**: `npm run build`
4. **Test**: Test in Obsidian vault
5. **Commit changes**: Commit manifest, package.json, versions.json
6. **Create GitHub release**:
   - Tag: Use exact version number (e.g., `1.0.1`, not `v1.0.1`)
   - Upload `main.js`, `manifest.json`, `styles.css` as release assets
7. **Publish release**

### Release Checklist

- [ ] `manifest.json` has correct version and minAppVersion
- [ ] `versions.json` updated via version bump script
- [ ] Production build completed (`npm run build`)
- [ ] Plugin tested in Obsidian
- [ ] GitHub release created with exact version tag
- [ ] Release assets uploaded: `main.js`, `manifest.json`, `styles.css`

## Git Workflow

### Branch Strategy

Currently on branch: `claude/add-claude-documentation-01Fwt4ySZ6TyKLMdzKDq4XTU`

**Important**: All development and commits should go to the designated Claude branch, not main.

### Commit Guidelines

- Write clear, descriptive commit messages
- Follow conventional commit format when appropriate
- Reference issue numbers when applicable (e.g., "fixes #123")

### Files Not Committed (.gitignore:1-22)

- `node_modules/` - npm dependencies
- `main.js` - Built output (goes to releases instead)
- `*.map` - Source maps
- `data.json` - Plugin data
- IDE files (.vscode, .idea, *.iml)
- `.DS_Store` - macOS metadata

## Common Tasks for AI Assistants

### Adding a New Command

1. Use `this.addCommand()` in `onload()` method
2. Provide unique `id` and descriptive `name`
3. Implement callback or editorCallback
4. Consider using checkCallback for conditional commands

### Adding Settings

1. Update interface (e.g., `MyPluginSettings`)
2. Update `DEFAULT_SETTINGS` constant
3. Add UI in settings tab's `display()` method
4. Use `this.saveSettings()` when settings change

### Adding UI Elements

- Ribbon icons: `this.addRibbonIcon()`
- Status bar: `this.addStatusBarItem()`
- Modals: Extend `Modal` class
- Settings: Extend `PluginSettingTab` class

### Working with the Editor

Access via editor callback:
```typescript
editorCallback: (editor: Editor, view: MarkdownView) => {
    const selection = editor.getSelection();
    editor.replaceSelection('new text');
}
```

### Debugging

1. Use browser DevTools (Ctrl/Cmd + Shift + I in Obsidian)
2. Console.log() outputs appear in DevTools console
3. Source maps enabled in dev mode for easier debugging
4. Check for errors in Obsidian's console

## Dependencies

### Production Dependencies
None (plugin runs in Obsidian environment)

### Development Dependencies (package.json:14-23)

- `obsidian`: Latest - Obsidian API type definitions
- `typescript`: 4.7.4 - TypeScript compiler
- `esbuild`: 0.17.3 - Bundler
- `@typescript-eslint/*`: 5.29.0 - TypeScript ESLint support
- `@types/node`: ^16.11.6 - Node.js type definitions
- `tslib`: 2.4.0 - TypeScript runtime library
- `builtin-modules`: 3.3.0 - Node.js builtin modules list

### Updating Dependencies

```bash
# Update Obsidian API
npm update

# Check for outdated packages
npm outdated
```

## API Documentation

- Official Obsidian API: https://github.com/obsidianmd/obsidian-api
- Plugin Guidelines: https://docs.obsidian.md/Plugins/Releasing/Plugin+guidelines
- Sample Plugin Reference: https://github.com/obsidianmd/obsidian-sample-plugin

## Troubleshooting

### Build Issues

**Problem**: esbuild fails
**Solution**: Check that `main.ts` has no syntax errors, ensure all imports are valid

**Problem**: Type errors during build
**Solution**: Run `npx tsc --noEmit` to see detailed type errors

### Plugin Not Loading

**Problem**: Plugin doesn't appear in Obsidian
**Solution**:
- Ensure `main.js`, `manifest.json`, `styles.css` are in plugin folder
- Check manifest.json has valid JSON
- Reload Obsidian
- Check console for errors

### Development Workflow Issues

**Problem**: Changes not reflected
**Solution**:
- Ensure `npm run dev` is running
- Reload Obsidian after changes (Ctrl/Cmd + R)
- Check console for build errors

## AI Assistant Best Practices

### When Modifying Code

1. **Preserve indentation**: Use TABS as per .editorconfig
2. **Maintain type safety**: Don't use `any`, leverage TypeScript types
3. **Follow Obsidian patterns**: Use registration methods for proper cleanup
4. **Test changes**: Recommend testing in Obsidian after modifications
5. **Update manifest**: If adding features, update manifest.json description

### When Adding Features

1. **Check Obsidian API**: Review what's available in the Obsidian API
2. **External dependencies**: Add to esbuild externals if needed
3. **Settings**: Add settings if feature needs configuration
4. **Commands**: Make features accessible via command palette
5. **Documentation**: Update README.md with new features

### Code Quality

1. **Run linter**: `eslint main.ts` before committing
2. **Type check**: Ensure `npm run build` passes type checking
3. **Test build**: Verify production build works: `npm run build`
4. **No console spam**: Avoid excessive logging in production code

## Project-Specific Notes

### Current Development Status
This codebase is currently using the Obsidian sample plugin template. When developing the auto-linker functionality:

1. The main plugin class should be renamed from `MyPlugin` to something more descriptive
2. Settings interface should be updated for auto-linker specific configuration
3. Sample commands should be replaced with auto-linker functionality
4. Consider what UI elements are needed (ribbon icon, commands, settings)

### Manifest Updates Needed

When transitioning from sample to actual plugin:
- Update `id` from "sample-plugin" to "auto-linker"
- Update `name` from "Sample Plugin" to descriptive name
- Update `description` with actual feature description
- Update `author` and `authorUrl`
- Update `fundingUrl` if applicable

## Quick Reference Commands

```bash
# Development
npm install              # Install dependencies
npm run dev             # Start development mode (watch)
npm run build           # Production build

# Version Management
npm version patch       # Bump patch version
npm version minor       # Bump minor version
npm version major       # Bump major version

# Quality Checks
eslint main.ts          # Lint main file
npx tsc --noEmit        # Type check only

# Testing
# Copy main.js, manifest.json, styles.css to vault
# Reload Obsidian (Ctrl/Cmd + R)
```

## Summary

This is an Obsidian plugin project based on TypeScript, using esbuild for bundling. The development workflow involves running watch mode, making changes to TypeScript files, and testing in Obsidian by reloading the plugin. The project follows strict TypeScript settings and uses tabs for indentation. When ready for release, create a GitHub release with the compiled `main.js` and metadata files.
