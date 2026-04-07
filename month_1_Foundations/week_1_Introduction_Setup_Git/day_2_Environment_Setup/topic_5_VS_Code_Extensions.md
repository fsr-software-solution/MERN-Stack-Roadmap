# VS Code Extensions

## Why Use Extensions?

VS Code extensions enhance your editor with additional features, language support, and tools. They can significantly improve your productivity and coding experience.

## Essential Extensions for MERN Development

### 1. Prettier - Code Formatter

**Purpose:** Automatically formats your code to maintain consistent style.

- **Features:**
  - Consistent code formatting
  - Supports multiple languages
  - Formats on save
  - Customizable rules

**Installation:**
1. Open VS Code
2. Press `Ctrl+Shift+X` (Extensions)
3. Search "Prettier - Code formatter"
4. Click "Install"

**Configuration:**
```json
// settings.json
{
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.formatOnSave": true
}
```

### 2. ESLint

**Purpose:** Finds and fixes problems in your JavaScript code.

- **Features:**
  - Static code analysis
  - Finds bugs automatically
  - Enforces coding standards
  - Auto-fix many issues

**Installation:**
1. Search "ESLint" in Extensions
2. Click "Install"

### 3. ES7+ React/Redux/React-Native snippets

**Purpose:** Provides shortcuts for common React patterns.

- **Features:**
  - Quick React component creation
  - Redux snippets
  - React Native snippets
  - Custom snippets

**Common Snippets:**
- `rafce` - Creates React Arrow Function Component with Export
- `rce` - Creates React Class Component
- `rfce` - Creates React Functional Component with Export

### 4. Auto Rename Tag

**Purpose:** Automatically renames paired HTML/XML tags.

- **Features:**
  - Rename opening tag → closing tag updates
  - Works with JSX
  - Saves time when refactoring

### 5. Path Intellisense

**Purpose:** Autocompletes filenames in import statements.

- **Features:**
  - Smart path suggestions
  - Works with aliases
  - Supports multiple file types

### 6. GitLens — Git supercharged

**Purpose:** Enhances Git capabilities in VS Code.

- **Features:**
  - See who changed what and when
  - Blame annotations
  - Compare branches
  - Visualize commit history

### 7. Live Server

**Purpose:** Launches a development local server with live reload.

- **Features:**
  - Auto-refresh on save
  - Works with static and dynamic pages
  - No configuration needed

**Usage:**
1. Right-click HTML file
2. Select "Open with Live Server"

### 8. Thunder Client

**Purpose:** Lightweight REST API Client for testing APIs.

- **Features:**
  - Test API endpoints
  - Save requests
  - Environment variables
  - Response formatting

### 9. MongoDB for VS Code

**Purpose:** Connect to MongoDB databases directly from VS Code.

- **Features:**
  - Browse collections
  - Run queries
  - View documents
  - Export data

### 10. Error Lens

**Purpose:** Improves error highlighting and displays inline.

- **Features:**
  - Inline error messages
  - Warning highlights
  - Customizable colors

## How to Install Extensions

### Method 1: From VS Code Interface

1. Open VS Code
2. Click Extensions icon in Activity Bar (or `Ctrl+Shift+X`)
3. Search for extension name
4. Click "Install"

### Method 2: From Command Line

```bash
# Install extension by ID
code --install-extension extension-id
```

Example:
```bash
code --install-extension esbenp.prettier-vscode
```

## Managing Extensions

### View Installed Extensions
```bash
# List all installed extensions
code --list-extensions
```

### Update Extensions
1. Go to Extensions view
2. Click "..." menu
3. Select "Check for Extension Updates"

### Disable/Enable Extensions
- Click gear icon next to extension
- Select "Disable" or "Enable"

## Recommended Settings

Add these to your `settings.json` for a better experience:

```json
{
  // Format on save
  "editor.formatOnSave": true,
  
  // Default formatter
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  
  // Auto save
  "files.autoSave": "afterDelay",
  "files.autoSaveDelay": 1000,
  
  // Tab size
  "editor.tabSize": 2,
  
  // Word wrap
  "editor.wordWrap": "on",
  
  // Minimap
  "editor.minimap.enabled": false,
  
  // Font
  "editor.fontFamily": "Fira Code, Consolas, 'Courier New', monospace",
  "editor.fontLigatures": true
}
```

## Tips

1. **Don't overinstall** - Too many extensions can slow down VS Code
2. **Keep updated** - Regularly update extensions for bug fixes
3. **Disable unused** - Disable extensions you're not using
4. **Sync settings** - Use Settings Sync to backup your configuration

## Key Takeaways

- Prettier and ESLint are essential for code quality
- React snippets speed up development
- Live Server provides instant preview
- GitLens enhances version control workflow
- Choose extensions wisely to maintain performance