# test

## Architecture and flow

```mermaid
flowchart LR
N0["Client"] --> N1["Express API"] --> N2["Admin-gated sample engagement routes"]
```

## Actual selected project structure

```text
test/
src/{App.tsx,components/,data/,index.css,main.tsx,services/,types/}
server.js
.env.example
.gitignore
index.html
metadata.json
package.json
tsconfig.json
vite.config.ts
README.md
```

Braces group actual siblings; unexpanded directories omitted.

## Engineering findings

Server has sample post and engagement generation endpoints guarded by requireAdmin. Restrict to synthetic test data; never misrepresent generated engagement as genuine. Review 0.0.0.0 binding, auth and client secret exposure. No lockfile.

## Local verification

Use compatible maintained Node.js and isolated test data.

```powershell
npm.cmd install
npm.cmd run lint
npm.cmd run build
```

Review security findings before startup or deployment. No verified public URL. Genuine screenshots and runtime verification pending; no application changes made.
