# VS Code Extension Development — How-To Guide

## What is a VS Code Extension?

A VS Code extension is a Node.js package that runs inside VS Code's **Extension Host** — an isolated process separate from the editor UI. Extensions communicate with VS Code through the `vscode` API module, which exposes everything from file system access to UI contributions like panels, commands, and status bar items.

---

## Prerequisites

```bash
node --version   # 18+
npm --version
code --version   # VS Code installed and on PATH
```

Install the generator (optional but useful for scaffolding):

```bash
npm install -g yo generator-code
yo code          # interactive scaffolding wizard
```

Or bootstrap manually (what this project does).

---

## Minimal File Structure

```
my-extension/
├── .vscode/
│   ├── launch.json     # how to run/debug the extension
│   └── tasks.json      # build tasks (compile TypeScript)
├── src/
│   └── extension.ts    # entry point
├── package.json        # extension manifest + npm config
├── tsconfig.json       # TypeScript compiler config
└── .vscodeignore       # excludes files from the packaged .vsix
```

---

## `package.json` — The Extension Manifest

This is the most important file. VS Code reads it at startup to decide whether and when to activate the extension, and what UI contributions to register.

### Required fields

```json
{
  "name": "my-extension",
  "displayName": "My Extension",
  "version": "0.0.1",
  "publisher": "your-publisher-id",
  "engines": { "vscode": "^1.80.0" },
  "main": "./out/extension.js",
  "activationEvents": ["onCommand:myext.hello"],
  "contributes": {}
}
```

- `engines.vscode` — minimum VS Code version required
- `main` — the compiled JS entry point (not the `.ts` source)
- `activationEvents` — when to load the extension (see below)
- `contributes` — what UI/behavior to register (see below)

### Activation events

VS Code is lazy — extensions only load when triggered. Common triggers:

```json
"activationEvents": [
  "onCommand:myext.hello",         // when a specific command runs
  "onView:myViewId",               // when a custom view is opened
  "workspaceContains:.git",        // when a .git folder is found
  "onLanguage:python",             // when a Python file opens
  "*"                              // always (use sparingly — slows startup)
]
```

### The `contributes` block

This declares what the extension adds to VS Code's UI. Nothing in `contributes` requires JavaScript — it's declarative and processed at install time.

```json
"contributes": {
  "commands": [...],          // palette commands
  "menus": {...},             // where commands appear (editor, explorer, view toolbar)
  "views": {...},             // tree views inside containers
  "viewsContainers": {...},   // Activity Bar icons and side panel containers
  "configuration": {...},     // settings (accessible via vscode.workspace.getConfiguration)
  "keybindings": [...],       // keyboard shortcuts
  "languages": [...],         // language definitions
  "grammars": [...],          // syntax highlighting
  "themes": [...]             // color themes
}
```

---

## The Extension Entry Point

VS Code calls two exported functions from `main`:

```typescript
// src/extension.ts
import * as vscode from 'vscode';

export function activate(context: vscode.ExtensionContext) {
  // Called once when the extension activates.
  // Register commands, providers, watchers here.
  // Push all disposables to context.subscriptions so they auto-cleanup.

  const cmd = vscode.commands.registerCommand('myext.hello', () => {
    vscode.window.showInformationMessage('Hello from My Extension!');
  });

  context.subscriptions.push(cmd);
}

export function deactivate() {
  // Optional cleanup. Usually empty — subscriptions handle it.
}
```

**`context.subscriptions`** is the key lifecycle mechanism. Anything pushed here gets `.dispose()` called when the extension deactivates. Always push disposables there.

---

## Adding an Activity Bar Icon + Tree View

This is the most common custom UI pattern. It requires three pieces working together.

### 1. Register a container in `package.json`

```json
"contributes": {
  "viewsContainers": {
    "activitybar": [
      {
        "id": "my-container",
        "title": "My Panel",
        "icon": "icons/my-icon.svg"
      }
    ]
  },
  "views": {
    "my-container": [
      {
        "id": "myTreeView",
        "name": "My Tree"
      }
    ]
  }
}
```

- `viewsContainers.activitybar` creates the icon in the left bar
- `views["my-container"]` registers a tree view inside that container
- The `icon` must be a **monochrome SVG** — VS Code applies color tinting; multi-color icons look wrong

### 2. Implement a `TreeDataProvider`

```typescript
import * as vscode from 'vscode';

class MyItem extends vscode.TreeItem {
  constructor(label: string, uri?: vscode.Uri) {
    super(label, vscode.TreeItemCollapsibleState.None);
    if (uri) {
      this.resourceUri = uri;       // gives the item a language icon + SCM colors
      this.command = {
        command: 'vscode.open',
        title: 'Open',
        arguments: [uri]
      };
    }
  }
}

class MyProvider implements vscode.TreeDataProvider<MyItem> {
  private _onChange = new vscode.EventEmitter<MyItem | undefined | null>();
  readonly onDidChangeTreeData = this._onChange.event;

  getTreeItem(element: MyItem): vscode.TreeItem {
    return element;
  }

  async getChildren(element?: MyItem): Promise<MyItem[]> {
    if (element) return [];  // leaf nodes have no children
    return [
      new MyItem('file.ts', vscode.Uri.file('/path/to/file.ts')),
      new MyItem('other.ts', vscode.Uri.file('/path/to/other.ts')),
    ];
  }

  refresh(): void {
    this._onChange.fire(undefined);  // undefined = rebuild whole tree
  }
}
```

### 3. Register the tree view in `activate()`

```typescript
const provider = new MyProvider();
const view = vscode.window.createTreeView('myTreeView', {
  treeDataProvider: provider,
  showCollapseAll: true
});
context.subscriptions.push(view);
```

---

## Commands

Commands are the primary way users interact with extensions (palette, keybindings, buttons).

### Declare in `package.json`

```json
"contributes": {
  "commands": [
    { "command": "myext.refresh", "title": "Refresh", "icon": "$(refresh)" }
  ],
  "menus": {
    "view/title": [
      {
        "command": "myext.refresh",
        "when": "view == myTreeView",
        "group": "navigation"
      }
    ]
  }
}
```

`$(refresh)` uses VS Code's built-in [codicons](https://code.visualstudio.com/api/references/icons-in-labels). The `when` clause controls visibility. `group: "navigation"` places it in the toolbar (right side of panel header).

### Register in `activate()`

```typescript
context.subscriptions.push(
  vscode.commands.registerCommand('myext.refresh', () => {
    provider.refresh();
  })
);
```

---

## File System Watchers

Watch for file changes to trigger UI updates:

```typescript
// Watch a specific file (e.g., .git/HEAD for branch changes)
const watcher = vscode.workspace.createFileSystemWatcher(
  new vscode.RelativePattern(workspaceRoot, '.git/HEAD')
);
watcher.onDidChange(() => provider.refresh());
context.subscriptions.push(watcher);

// Watch all files in the workspace
const allFiles = vscode.workspace.createFileSystemWatcher('**/*');
allFiles.onDidChange(() => provider.refresh());
allFiles.onDidCreate(() => provider.refresh());
allFiles.onDidDelete(() => provider.refresh());
context.subscriptions.push(allFiles);
```

Debounce heavy watchers to avoid thrashing:

```typescript
function debounce(fn: () => void, ms: number): () => void {
  let timer: ReturnType<typeof setTimeout>;
  return () => { clearTimeout(timer); timer = setTimeout(fn, ms); };
}

allFiles.onDidChange(debounce(() => provider.refresh(), 500));
```

---

## Running Shell Commands (e.g., git)

Use Node.js `child_process` — it's available in extension code:

```typescript
import * as cp from 'child_process';

function execGit(args: string[], cwd: string): Promise<string> {
  return new Promise((resolve, reject) => {
    const proc = cp.spawn('git', args, { cwd });
    let stdout = '';
    let stderr = '';
    proc.stdout.on('data', d => stdout += d);
    proc.stderr.on('data', d => stderr += d);
    proc.on('close', code => {
      if (code === 0) resolve(stdout.trim());
      else reject(new Error(stderr.trim()));
    });
  });
}

// Usage:
const branch = await execGit(['rev-parse', '--abbrev-ref', 'HEAD'], workspaceRoot);
```

---

## Opening Files in the Editor

```typescript
// Open a file (single click = preview tab, double click = permanent)
await vscode.window.showTextDocument(uri, { preview: true });

// Open a diff view
await vscode.commands.executeCommand('vscode.diff', uriA, uriB, 'Title');

// Open the built-in git diff for a file
await vscode.commands.executeCommand('git.openChange', uri);
```

---

## Reading Extension Settings

```typescript
const config = vscode.workspace.getConfiguration('myext');
const baseBranch = config.get<string>('baseBranch', '');  // second arg = default
const showUntracked = config.get<boolean>('showUntracked', true);
```

Listen for settings changes:

```typescript
vscode.workspace.onDidChangeConfiguration(e => {
  if (e.affectsConfiguration('myext')) {
    provider.refresh();
  }
});
```

---

## Showing Messages and Input

```typescript
// Notifications
vscode.window.showInformationMessage('Done!');
vscode.window.showWarningMessage('Are you sure?', 'Yes', 'No').then(choice => {
  if (choice === 'Yes') { /* ... */ }
});

// Quick pick (dropdown)
const pick = await vscode.window.showQuickPick(['main', 'master', 'develop'], {
  placeHolder: 'Select base branch'
});

// Free text input
const input = await vscode.window.showInputBox({ prompt: 'Enter branch name' });
```

---

## Debugging the Extension

1. Open the extension folder in VS Code
2. Press **F5** — this compiles TypeScript and opens a new **Extension Development Host** window with the extension loaded
3. Use `console.log()` / `console.error()` — output appears in the **Debug Console** of the first window
4. Make changes, press **Ctrl+Shift+F5** to restart the host

The `.vscode/launch.json` for this:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Run Extension",
      "type": "extensionHost",
      "request": "launch",
      "args": ["--extensionDevelopmentPath=${workspaceFolder}"],
      "outFiles": ["${workspaceFolder}/out/**/*.js"],
      "preLaunchTask": "${defaultBuildTask}"
    }
  ]
}
```

And `.vscode/tasks.json` to compile TypeScript before launching:

```json
{
  "version": "2.0.0",
  "tasks": [
    {
      "type": "npm",
      "script": "watch",
      "problemMatcher": "$tsc-watch",
      "isBackground": true,
      "presentation": { "reveal": "never" },
      "group": { "kind": "build", "isDefault": true }
    }
  ]
}
```

Add to `package.json` scripts:

```json
"scripts": {
  "compile": "tsc -p ./",
  "watch": "tsc -watch -p ./"
}
```

---

## Unit Testing

VS Code extensions can be tested two ways, often used together:

### 1. Pure unit tests (no VS Code required)

For pure logic (parsing, data transformation, utilities) — run with plain Mocha and `ts-node`, no editor involved. These are fast and CI-friendly.

```bash
npm install --save-dev mocha @types/mocha ts-node
```

```typescript
// src/test/suite/myService.test.ts
import * as assert from 'assert';
import { MyService } from '../../myService';

suite('MyService', () => {
  test('parses input correctly', () => {
    const svc = new MyService();
    assert.deepStrictEqual(svc.parse('foo'), { key: 'foo' });
  });
});
```

Run with:

```json
"scripts": {
  "test:unit": "mocha --require ts-node/register 'src/test/suite/**/*.test.ts'"
}
```

### 2. Integration tests (with VS Code extension host)

For tests that need `vscode.*` APIs. Uses `@vscode/test-electron` to launch a headless VS Code, load the extension, then run Mocha inside it.

```bash
npm install --save-dev @vscode/test-electron
```

Structure:

```
src/test/
├── runTests.ts          # launches VS Code + Mocha
└── suite/
    ├── index.ts         # Mocha root — discovers test files
    └── extension.test.ts
```

```typescript
// src/test/runTests.ts
import * as path from 'path';
import { runTests } from '@vscode/test-electron';

async function main() {
  const extensionDevelopmentPath = path.resolve(__dirname, '../../');
  const extensionTestsPath = path.resolve(__dirname, './suite/index');
  await runTests({ extensionDevelopmentPath, extensionTestsPath });
}
main();
```

```typescript
// src/test/suite/index.ts
import * as path from 'path';
import Mocha from 'mocha';
import { glob } from 'glob';

export async function run(): Promise<void> {
  const mocha = new Mocha({ ui: 'tdd', color: true });
  const files = await glob('**/*.test.js', { cwd: path.resolve(__dirname) });
  files.forEach(f => mocha.addFile(path.resolve(__dirname, f)));
  return new Promise((resolve, reject) => {
    mocha.run(failures => failures ? reject(new Error(`${failures} tests failed`)) : resolve());
  });
}
```

### Mocking the `vscode` module for unit tests

When a class imports `vscode` but you want to run it outside the extension host, mock the module:

```typescript
// src/test/mocks/vscode.ts
export const Uri = {
  file: (p: string) => ({ fsPath: p, scheme: 'file' }),
};
export const ThemeIcon = class { constructor(public id: string) {} };
// ... add only what your code uses
```

Then in `tsconfig.test.json`:

```json
{ "compilerOptions": { "paths": { "vscode": ["src/test/mocks/vscode.ts"] } } }
```

Or use a Mocha module alias: `npm install --save-dev module-alias`.

---

## Packaging and Publishing

Package as a `.vsix` file to share or install locally:

```bash
npm install -g @vscode/vsce
vsce package        # creates my-extension-0.0.1.vsix
code --install-extension my-extension-0.0.1.vsix
```

Publish to the VS Code Marketplace:

```bash
vsce publish        # requires publisher account at marketplace.visualstudio.com
```

---

## Key API References

| Task | API |
|---|---|
| Show a tree view | `vscode.window.createTreeView()` |
| Register a command | `vscode.commands.registerCommand()` |
| Show a message | `vscode.window.showInformationMessage()` |
| Watch files | `vscode.workspace.createFileSystemWatcher()` |
| Open a file | `vscode.window.showTextDocument()` |
| Read settings | `vscode.workspace.getConfiguration()` |
| Get workspace root | `vscode.workspace.workspaceFolders?.[0]?.uri.fsPath` |
| Use codicons | `new vscode.ThemeIcon('refresh')` or `"$(refresh)"` in labels |
| Store persistent data | `context.globalState.get/update()` |
| Store workspace data | `context.workspaceState.get/update()` |

Full API reference: https://code.visualstudio.com/api/references/vscode-api
