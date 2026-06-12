# How to Use the CAP Sandbox Template

This guide explains how developers should use the **CAP Sandbox Template** to create their own local SAP CAP development sandbox.

Template repository:

```text
https://github.com/acebe/cap-sandbox-template
```

---

## 1. Intended Usage

Use this template when you want a ready-to-use local CAP development environment with:

- macOS
- Visual Studio Code
- Docker Desktop
- VS Code Dev Containers
- JavaScript CAP sample project
- TypeScript CAP sample project
- No Node.js or CAP tooling installed directly on the host

This template is best suited for:

- Learning SAP CAP
- Testing CAP development tooling
- Creating a personal CAP sandbox
- Creating an internal team sandbox baseline
- Quickly validating JavaScript and TypeScript CAP project setup

This template is not intended to be a productive CAP application repository.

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

For productive CAP applications, create a dedicated repository with its own `.devcontainer` folder:

```text
productive-cap-app/
  .devcontainer/
  package.json
  db/
  srv/
  app/
```

---

## 3. Create a New Repository from the Template

Open:

```text
https://github.com/acebe/cap-sandbox-template
```

Click:

```text
Use this template
Create a new repository
```

Choose a repository name, for example:

```text
cap-sandbox
my-cap-sandbox
team-cap-sandbox
```

Choose visibility:

```text
Private
```

Private is recommended if the sandbox may contain company-specific notes, examples, service configuration, or internal test projects.

---

## 4. Clone Your New Repository

Using SSH:

```bash
cd ~/Developer
git clone git@github.com:<your-user>/<your-new-repo>.git cap-sandbox
cd cap-sandbox
code .
```

Using HTTPS:

```bash
cd ~/Developer
git clone https://github.com/<your-user>/<your-new-repo>.git cap-sandbox
cd cap-sandbox
code .
```

---

## 5. Open in Dev Container

In VS Code:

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

---

## 6. Verify the JavaScript Sample

Inside the Dev Container terminal:

```bash
cd /workspaces/cap-sandbox/projects/bookshop-js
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

## 7. Verify the TypeScript Sample

Open a second terminal inside the Dev Container:

```bash
cd /workspaces/cap-sandbox/projects/bookshop-ts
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

## 8. Why Different Ports?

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

---

## 9. Create a New JavaScript CAP Project

```bash
cd /workspaces/cap-sandbox/projects
cds init my-app-js --nodejs
cd my-app-js
cds add sample
npm install
cds watch --port 4006
```

---

## 10. Create a New TypeScript CAP Project

```bash
cd /workspaces/cap-sandbox/projects
cds init my-app-ts --nodejs --add typescript,sample
cd my-app-ts
npm install
npm add @cap-js/cds-types
cds watch --port 4007
```

---

## 11. What Should Be Committed?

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
*.sqlite
*.db
.env
default-env.json
.cdsrc-private.json
service-key*.json
*.pem
*.key
```

---

## 12. Updating the Template Later

If you created your own repository from this template, it will not automatically receive future changes from `acebe/cap-sandbox-template`.

Recommended approach:

- Use your own sandbox repository for local work.
- Keep productive CAP projects in their own repositories.
- Check the original template repository manually when you want to adopt improvements.

---

## 13. Recommended Workflow

1. Create your own repository from the template.
2. Clone it to `~/Developer/cap-sandbox`.
3. Open it in VS Code.
4. Reopen it in the Dev Container.
5. Run `bookshop-js` on port `4004`.
6. Run `bookshop-ts` on port `4005`.
7. Add your own CAP experiments below `projects/`.
8. Keep productive applications outside this sandbox.
