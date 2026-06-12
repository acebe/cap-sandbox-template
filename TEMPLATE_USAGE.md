# How to Use the CAP Sandbox Template

This guide explains how to use the **CAP Sandbox Template** to create a local SAP CAP development sandbox with Visual Studio Code, Dev Containers, Docker Desktop, JavaScript, and TypeScript sample projects.

Template repository:

```text
https://github.com/acebe/cap-sandbox-template
```

---

## 1. What This Template Is For

Use this template when you want a ready-to-use local CAP development environment with:

- macOS
- Visual Studio Code
- Docker Desktop
- VS Code Dev Containers
- JavaScript CAP sample project
- TypeScript CAP sample project
- CAP tooling installed inside the Dev Container
- No Node.js or CAP tooling installed directly on the host

This template is suitable for:

- Learning SAP CAP
- Testing CAP development tooling
- Creating a personal CAP sandbox
- Creating an internal team sandbox baseline
- Quickly validating JavaScript and TypeScript CAP project setup

This template is **not** intended to be a productive CAP application repository.

For productive CAP applications, create a dedicated project repository with its own `.devcontainer` folder.

---

## 2. Recommended Usage Models

### Personal sandbox

Use this if you want your own local CAP sandbox:

```text
github.com/<your-user>/cap-sandbox
```

### Company sandbox

Use this if you want an internal team sandbox:

```text
git.company.com/<team>/cap-sandbox
```

### Productive CAP application

Do not use the shared sandbox structure directly for productive applications.

For productive CAP applications, prefer this structure:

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

Each productive project should define its own runtime, dependencies, service bindings, deployment configuration, and development container.

---

## 3. Prerequisites

Install these tools on your macOS host:

- Docker Desktop
- Visual Studio Code
- VS Code Dev Containers extension
- Git

Install the Dev Containers extension on the host VS Code:

```bash
code --install-extension ms-vscode-remote.remote-containers
```

Do not install the following tools on the host just for this sandbox:

- Node.js
- npm
- `@sap/cds-dk`
- `mbt`
- TypeScript
- `ts-node`
- `tsx`

These tools are provided inside the Dev Container.

---

## 4. Create a New Repository from the Template

Recommended approach:

1. Open the template repository:

   ```text
   https://github.com/acebe/cap-sandbox-template
   ```

2. Click:

   ```text
   Use this template
   Create a new repository
   ```

3. Choose a repository name, for example:

   ```text
   cap-sandbox
   my-cap-sandbox
   team-cap-sandbox
   sandbox
   ```

4. Choose visibility.

   For personal experiments, public or private can be used.

   For company or team sandboxes, private is recommended because the sandbox may later contain internal notes, service configuration, test projects, or company-specific examples.

---

## 5. Clone Your New Repository

Clone the repository into any folder you prefer.

Example with a simple local sandbox name:

```bash
cd ~/Developer
git clone git@github.com:<your-user>/<your-new-repo>.git cap-sandbox
cd cap-sandbox
code .
```

Example with a more structured local path:

```bash
mkdir -p ~/Developer/sdev/cap
cd ~/Developer/sdev/cap
git clone git@github.com:<your-user>/<your-new-repo>.git sandbox
cd sandbox
code .
```

The template is designed to work regardless of the local folder name.

---

## 6. Repository Remote After Cloning

The Git remote depends on how you created or cloned the repository.

### Case A: You used GitHub's "Use this template" button

If you created your own repository from the template and cloned your own repository, no remote change is required.

Check the remote:

```bash
git remote -v
```

Expected result:

```text
origin  git@github.com:<your-user>/<your-new-repo>.git (fetch)
origin  git@github.com:<your-user>/<your-new-repo>.git (push)
```

In this case, continue normally.

### Case B: You cloned the original template directly

If you cloned the original template repository directly, your `origin` remote still points to the original template repository.

Example:

```text
origin  git@github.com-acebe:acebe/cap-sandbox-template.git (fetch)
origin  git@github.com-acebe:acebe/cap-sandbox-template.git (push)
```

Before pushing your own changes, change the remote to your own repository.

Using SSH:

```bash
git remote set-url origin git@github.com:<your-user>/<your-new-repo>.git
```

Using HTTPS:

```bash
git remote set-url origin https://github.com/<your-user>/<your-new-repo>.git
```

For a company Git server:

```bash
git remote set-url origin git@COMPANY_GIT_HOST:GROUP/cap-sandbox.git
```

Verify again:

```bash
git remote -v
```

Only push after `origin` points to your own repository:

```bash
git push -u origin main
```

### Case C: You want to keep the original template and create a separate internal sandbox

If you want to keep the original template repository unchanged and create a separate company or personal sandbox repository, use a separate local folder.

Example:

```text
~/Developer/acebe/cap-sandbox-template
  -> original public template repository

~/Developer/sdev/cap/sandbox
  -> your own sandbox repository
```

This keeps template development and sandbox usage separate.

---

## 7. Git Identity

Use the correct Git identity before committing.

Check the active identity:

```bash
git config --show-origin --get user.name
git config --show-origin --get user.email
```

For company machines, avoid using a single global identity for everything if you also use personal repositories.

A clean approach is to use folder-based Git configuration.

Example:

```text
~/Developer/
  -> company repositories

~/Developer/acebe/
  -> personal GitHub repositories
```

Then configure Git so company and personal repositories use different identities.

For a single repository only, you can also set the identity locally:

```bash
git config --local user.name "Your Name"
git config --local user.email "your-email@example.com"
```

Local Git config affects only the current repository.

---

## 8. Open the Project in the Dev Container

Open the repository in VS Code:

```bash
code .
```

Then in VS Code:

```text
Cmd + Shift + P
Dev Containers: Reopen in Container
```

The first startup builds the Docker image.

After the container is ready, verify the tooling:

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

## 9. Workspace Path and Portability

This template intentionally does not require a hardcoded `workspaceFolder`.

Developers may clone the repository into different locations, for example:

```text
~/Developer/cap-sandbox
~/Developer/sdev/cap/sandbox
~/Projects/cap-lab
```

Because of this, commands in this document use relative paths from the workspace root:

```bash
cd projects/bookshop-js
```

Avoid hardcoding paths such as:

```bash
cd /workspaces/cap-sandbox/projects/bookshop-js
```

This keeps the template portable and safe to clone under any folder name.

---

## 10. Verify the JavaScript Sample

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

## 11. Verify the TypeScript Sample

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

## 12. Why Different Ports?

Both CAP sample projects run inside the same Dev Container.

Only one process can use a port at the same time. Therefore:

```text
bookshop-js -> 4004
bookshop-ts -> 4005
```

For additional projects, use additional ports:

```text
my-app-js -> 4006
my-app-ts -> 4007
```

Example:

```bash
cds watch --port 4006
```

VS Code can auto-forward ports when a running process exposes them.

---

## 13. Create a New JavaScript CAP Project

From the workspace root:

```bash
cd projects
cds init my-app-js --nodejs
cd my-app-js
cds add sample
npm install
cds watch --port 4006
```

---

## 14. Create a New TypeScript CAP Project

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

## 15. What Should Be Committed?

Commit:

```text
.devcontainer/
.vscode/extensions.json
projects/*/package.json
projects/*/package-lock.json
projects/*/db/
projects/*/srv/
projects/*/app/
README.md
TEMPLATE_USAGE.md
.gitignore
.dockerignore
LICENSE
```

Do not commit:

```text
node_modules/
gen/
dist/
coverage/
*.sqlite
*.db
.env
default-env.json
.cdsrc-private.json
service-key*.json
*.pem
*.key
*.p12
*.pfx
```

The sample projects are included in the template, but their dependencies and generated runtime outputs should not be committed.

---

## 16. Updating Your Sandbox from the Original Template

If you created your own repository from this template, it will not automatically receive future changes from `acebe/cap-sandbox-template`.

Recommended approach:

- Use your own sandbox repository for local work.
- Keep productive CAP projects in their own repositories.
- Check the original template repository manually when you want to adopt improvements.
- Apply template improvements carefully instead of blindly overwriting your own sandbox.

---

## 17. Troubleshooting

### Dev Container opens but commands start in an unexpected folder

Run:

```bash
pwd
ls
```

Then navigate to the project using relative paths:

```bash
cd projects/bookshop-js
```

### Port already in use

Use another port:

```bash
cds watch --port 4006
```

### Wrong Git remote

Check:

```bash
git remote -v
```

Fix:

```bash
git remote set-url origin git@github.com:<your-user>/<your-new-repo>.git
```

or for a company Git server:

```bash
git remote set-url origin git@COMPANY_GIT_HOST:GROUP/cap-sandbox.git
```

### Wrong Git identity

Check:

```bash
git config --show-origin --get user.name
git config --show-origin --get user.email
```

Set local identity if required:

```bash
git config --local user.name "Your Name"
git config --local user.email "your-email@example.com"
```

---

## 18. Recommended Workflow

1. Create your own repository from the template.
2. Clone it to your preferred local folder.
3. Open it in VS Code.
4. Reopen it in the Dev Container.
5. Verify the JavaScript sample on port `4004`.
6. Verify the TypeScript sample on port `4005`.
7. Add your own CAP experiments below `projects/`.
8. Keep productive applications outside this sandbox.
9. Commit only source, configuration, and documentation files.
10. Do not commit generated files, local databases, secrets, or dependencies.
