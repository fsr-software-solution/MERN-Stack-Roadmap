# Installing Node.js

## What is Node.js?

Node.js is a JavaScript runtime built on Chrome's V8 JavaScript engine. It allows you to run JavaScript code outside of a web browser, enabling server-side development with JavaScript.

## Why Install Node.js?

- **Run JavaScript on the server** - Build backend applications
- **Access to NPM** - World's largest software registry
- **Build tools** - Use modern frontend tools (Webpack, Vite, etc.)
- **MERN Stack requirement** - Essential for full-stack development

## Installation Steps

### Windows

1. Visit [nodejs.org](https://nodejs.org)
2. Download the LTS (Long Term Support) version
3. Run the installer (.msi file)
4. Follow the installation wizard:
   - Accept the license agreement
   - Choose installation location (default is fine)
   - Install npm package manager (checked by default)
5. Click "Install" and wait for completion

### macOS

1. Visit [nodejs.org](https://nodejs.org)
2. Download the macOS Installer (.pkg file)
3. Open the downloaded file
4. Follow the installation prompts:
   - Continue through the introduction
   - Accept the license agreement
   - Choose installation location
5. Enter your password if prompted
6. Wait for installation to complete

### Linux (Ubuntu/Debian)

```bash
# Method 1: Using NodeSource repository (recommended)
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt-get install -y nodejs

# Method 2: Using apt (may be older version)
sudo apt update
sudo apt install nodejs npm
```

### Linux (Using NVM - Node Version Manager)

NVM allows you to install and switch between multiple Node.js versions.

```bash
# Install NVM
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash

# Restart terminal or run:
source ~/.bashrc

# Install latest LTS version
nvm install --lts

# Use the installed version
nvm use --lts
```

## Verify Installation

Open your terminal or command prompt and run:

```bash
# Check Node.js version
node -v
# Should output something like: v20.x.x

# Check npm version
npm -v
# Should output something like: 10.x.x
```

## What Gets Installed?

| Component | Description |
|-----------|-------------|
| `node` | The Node.js runtime executable |
| `npm` | Node Package Manager for installing packages |
| `npx` | Tool for executing npm packages |

## First Node.js Command

Create a simple test to verify Node.js is working:

```bash
# Create a test file
echo 'console.log("Hello, Node.js!");' > test.js

# Run the file
node test.js

# Expected output: Hello, Node.js!
```

## Important Notes

- **LTS vs Current**: Always choose LTS for stability in production
- **Version Compatibility**: Different projects may require different Node versions
- **NVM Recommended**: For developers working on multiple projects, NVM is highly recommended

## Troubleshooting

### "node: command not found"

- Ensure Node.js is installed
- Restart your terminal/command prompt
- Check if Node.js is in your PATH

### Permission Issues (macOS/Linux)

```bash
# If you get permission errors with npm, consider using nvm
# Or fix npm permissions:
mkdir ~/.npm-global
npm config set prefix '~/.npm-global'
echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.bashrc
source ~/.bashrc
```

## Key Takeaways

- Node.js enables server-side JavaScript development
- Download LTS version from nodejs.org
- Installation includes npm package manager
- Verify with `node -v` and `npm -v`
- Consider using NVM for version management