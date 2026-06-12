# CAP Sandbox Template

A reusable **SAP CAP development sandbox template** for macOS, Visual Studio Code, Dev Containers, Docker, and Docker Desktop.

This repository provides a ready-to-use containerized development workspace for experimenting with SAP CAP applications without installing Node.js, npm, `@sap/cds-dk`, TypeScript, or CAP tooling directly on the macOS host.

Repository target:

```text
https://github.com/acebe/cap-sandbox-template
```

> This repository is intended as a public GitHub template.
>
> Developers can use it to quickly create their own CAP sandbox workspace with JavaScript and TypeScript sample projects already included.

---

## 1. Purpose

The goal of this template is to help developers quickly start a local SAP CAP development environment with:

- Visual Studio Code
- Docker Desktop
- VS Code Dev Containers
- Node.js inside the container
- SAP CAP tooling inside the container
- JavaScript CAP sample project
- TypeScript CAP sample project
- A clean separation between sandbox experiments and productive CAP applications

This repository is not intended to be a productive CAP application template. It is a **development environment template**.

---

## 2. Repository Structure

```text
cap-sandbox-template/
  .devcontainer/
    devcontainer.json
    Dockerfile

  .vscode/
    extensions.json

  projects/
    bookshop-js/
      app/
      db/
      srv/
      package.json
      package-lock.json

    bookshop-ts/
      app/
      db/
      srv/
      package.json
      package-lock.json
      tsconfig.json

  .dockerignore
  .gitignore
  LICENSE
  README.md
  TEMPLATE_USAGE.md
```

The `.devcontainer` folder belongs to the sandbox root, not to a single CAP project.

This means:

- One shared development container is used for the sandbox.
- Multiple CAP projects live below `projects/`.
- Each CAP project keeps its own `package.json`, `package-lock.json`, dependencies, CDS models, service handlers, and project-specific configuration.
- Productive CAP applications should usually keep their own `.devcontainer` configuration inside their own repositories.

---

## 3. Included Sample Projects

This template includes two sample CAP projects so developers can verify the environment immediately after opening the Dev Container.

### JavaScript sample

```text
projects/bookshop-js
```

This is a JavaScript-based CAP Bookshop sample project.

### TypeScript sample

```text
projects/bookshop-ts
```

This is a TypeScript-based CAP Bookshop sample project.

The sample projects are intentionally included in the template so that a developer can quickly check whether the complete environment works.

---

## 4. Host Prerequisites

Install these tools on macOS:

- Docker Desktop
- Visual Studio Code
- VS Code Dev Containers extension
- Git

Do not install the following tools on the host for this sandbox:

- Node.js
- npm
- `@sap/cds-dk`
- `mbt`
- TypeScript
- `ts-node`
- `tsx`

These tools are installed inside the Dev Container.

---

## 5. Install Host Tools

### 5.1 Install Visual Studio Code

```bash
brew install --cask visual-studio-code
```

Enable the `code` command:

```text
Cmd + Shift + P
Shell Command: Install 'code' command in PATH
```

### 5.2 Install Docker Desktop

Install Docker Desktop for macOS and verify it:

```bash
docker version
docker compose version
```

### 5.3 Install the VS Code Dev Containers Extension

Install the extension on the host VS Code:

```bash
code --install-extension ms-vscode-remote.remote-containers
```

This extension is required on the host because it allows VS Code to open the repository inside a Docker container.

The extension is also recommended in:

```text
.vscode/extensions.json
```

> Important:
>
> `ms-vscode-remote.remote-containers` is a host-side extension. It should not be added to the container-side extension list in `devcontainer.json`.

---

## 6. Create a Sandbox from This Template

You can use this repository in two ways.

### Option A: Use GitHub Template

Open:

```text
https://github.com/acebe/cap-sandbox-template
```

Then:

```text
Use this template
Create a new repository
```

Recommended target repository names:

```text
cap-sandbox
my-cap-sandbox
company-cap-sandbox
```

Clone your newly created repository into any folder you prefer:

```bash
cd ~/Developer
git clone git@github.com:<your-user>/<your-new-repo>.git cap-sandbox
cd cap-sandbox
code .
```

Another example:

```bash
mkdir -p ~/Developer/sdev/cap
cd ~/Developer/sdev/cap
git clone git@github.com:<your-user>/<your-new-repo>.git sandbox
cd sandbox
code .
```

### Option B: Clone Directly

```bash
cd ~/Developer
git clone git@github.com-acebe:acebe/cap-sandbox-template.git cap-sandbox
cd cap-sandbox
code .
```

For detailed usage instructions, see:

```text
TEMPLATE_USAGE.md
```

---

## 7. Open the Dev Container

In VS Code:

```text
Cmd + Shift + P
Dev Containers: Reopen in Container
```

The first startup builds the container image.

After the container is ready, open a VS Code terminal and verify the environment:

```bash
node --version
npm --version
cds version
mbt --version
tsc --version
tsx --version
sqlite3 --version
```

The terminal should now run inside the container, not on the macOS host.

---

## 8. Dev Container Configuration

The Dockerfile uses a Node.js Dev Container base image:

```dockerfile
FROM mcr.microsoft.com/devcontainers/javascript-node:22-bookworm
```

The container installs:

```text
@sap/cds-dk
mbt
typescript
ts-node
tsx
sqlite3
git
jq
curl
wget
```

The `devcontainer.json` installs the following VS Code extensions inside the container:

```text
SAPSE.vscode-cds
dbaeumer.vscode-eslint
EditorConfig.EditorConfig
humao.rest-client
qwtel.sqlite-viewer
```

### Why is `workspaceFolder` not defined?

This template intentionally does not define a hardcoded `workspaceFolder`.

Developers may clone the repository into different folders, for example:

```text
~/Developer/cap-sandbox
~/Developer/sdev/cap/sandbox
~/Projects/cap-lab
```

If `workspaceFolder` is hardcoded, the Dev Container may try to open a path that does not match the actual cloned folder name inside the container.

Therefore, this template lets VS Code Dev Containers use the default mounted workspace folder automatically.

As a result, commands in this README use **relative paths** such as:

```bash
cd projects/bookshop-js
```

instead of hardcoded container paths such as:

```bash
cd projects/bookshop-js
```

This makes the template portable and safe to clone under any folder name.

### Why no fixed ports are defined?

The template intentionally does not define fixed `forwardPorts`.

VS Code can auto-forward ports when a running process exposes them. When running multiple CAP projects at the same time, start each project on a different port.

---

## 9. Run the JavaScript Sample Project

Inside the Dev Container terminal, from the workspace root:

```bash
cd projects/bookshop-js
npm install
cds watch --port 4004
```

Open:

```text
http://localhost:4004
```

Example endpoint:

```text
http://localhost:4004/odata/v4/catalog/Books
```

---

## 10. Run the TypeScript Sample Project

Open a second terminal inside the same Dev Container.

From the workspace root:

```bash
cd projects/bookshop-ts
npm install
npm add @cap-js/cds-types
cds watch --port 4005
```

Open:

```text
http://localhost:4005
```

Example endpoint:

```text
http://localhost:4005/odata/v4/catalog/Books
```

---

## 11. Running Multiple CAP Projects at the Same Time

Each CAP project must use a different port.

Example:

### Terminal 1

```bash
cd projects/bookshop-js
cds watch --port 4004
```

### Terminal 2

```bash
cd projects/bookshop-ts
cds watch --port 4005
```

This allows both applications to run in the same shared Dev Container.

---

## 12. Create Additional CAP Projects

### JavaScript CAP project

From the workspace root:

```bash
cd projects
cds init my-app-js --nodejs
cd my-app-js
cds add sample
npm install
cds watch --port 4006
```

### TypeScript CAP project

From the workspace root:

```bash
cd projects
cds init my-app-ts --nodejs --add typescript,sample
cd my-app-ts
npm install
npm add @cap-js/cds-types
cds watch --port 4007
```

---

## 13. Version Strategy and Rationale

The exact patch versions may change over time because some tools are installed during the Docker image build.

Use these commands inside the Dev Container to check the actual installed versions:

```bash
node --version
npm --version
cds version
mbt --version
tsc --version
ts-node --version
tsx --version
sqlite3 --version
```

### Tool overview

| Tool / Component | Location | Version Strategy | Why It Is Needed |
|---|---|---|---|
| Docker Desktop | Host | Keep updated via Docker Desktop | Provides the Docker engine used by VS Code Dev Containers |
| Visual Studio Code | Host | Keep updated via VS Code | Main IDE |
| Dev Containers extension | Host | `ms-vscode-remote.remote-containers` | Opens the repository inside a Docker-based development container |
| Node.js | Container | Node.js 22 base image | Runtime for CAP Node.js applications |
| Debian Bookworm | Container | From the base image | Stable Linux base for the development environment |
| npm | Container | Comes with Node.js | Package manager for CAP projects |
| `@sap/cds-dk` | Container | Installed globally | Provides the `cds` CLI |
| `mbt` | Container | Installed globally | Useful for MTA build scenarios |
| TypeScript | Container | Installed globally | Enables TypeScript CAP development |
| `ts-node` | Container | Installed globally | Useful for TypeScript execution scenarios |
| `tsx` | Container | Installed globally | Useful for modern TypeScript development flows |
| SQLite CLI | Container | Installed via apt | Useful for local CAP development and database inspection |
| SAP CDS VS Code extension | Container | `SAPSE.vscode-cds` | CDS syntax highlighting, validation, and IntelliSense |
| ESLint VS Code extension | Container | `dbaeumer.vscode-eslint` | JavaScript and TypeScript linting |
| EditorConfig extension | Container | `EditorConfig.EditorConfig` | Consistent editor behavior across systems |
| REST Client extension | Container | `humao.rest-client` | Test OData and HTTP endpoints from VS Code |
| SQLite Viewer extension | Container | `qwtel.sqlite-viewer` | Inspect local SQLite database files |

---

## 14. Git Ignore Rules

The repository intentionally excludes generated, local, and sensitive files.

Important ignored files include:

```text
node_modules/
gen/
dist/
*.sqlite
*.db
.env
default-env.json
.cdsrc-private.json
service-key*.json
*.pem
*.key
```

Sample projects are included, but their `node_modules` folders and generated runtime outputs are not included.

---

## 15. Productive CAP Applications

This template is for local sandbox development.

For productive CAP applications, prefer a project-specific structure:

```text
productive-cap-app/
  .devcontainer/
    devcontainer.json
    Dockerfile

  package.json
  db/
  srv/
  app/
```

Each productive project should own its own:

- Node.js version
- CAP dependency versions
- Dockerfile
- VS Code extension set
- Environment variables
- Service bindings
- Port strategy
- Deployment configuration

---

## 16. References

- GitHub Template Repositories: https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-template-repository
- Creating a Repository from a Template: https://docs.github.com/en/repositories/creating-and-managing-repositories/creating-a-repository-from-a-template
- VS Code Dev Containers: https://code.visualstudio.com/docs/devcontainers/containers
- Dev Container Specification: https://containers.dev/supporting
- SAP CAP Getting Started: https://cap.cloud.sap/docs/get-started/
- SAP CAP CLI: https://cap.cloud.sap/docs/tools/cds-cli
- SAP CAP TypeScript: https://cap.cloud.sap/docs/node.js/typescript
- Apache License 2.0: https://www.apache.org/licenses/LICENSE-2.0

---

## 17. Summary

This template provides a clean and reusable SAP CAP sandbox environment:

- The macOS host stays clean.
- Docker Desktop provides the container runtime.
- VS Code opens the repository inside the Dev Container.
- JavaScript and TypeScript CAP sample projects are included.
- Multiple CAP projects can run at the same time by using different ports.
- The template is portable because it does not hardcode `workspaceFolder`.
- Productive CAP projects remain isolated in their own repositories.
