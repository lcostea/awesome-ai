---
name: docker-improvements
description: Analyze a Dockerfile for best-practice improvements (security, image size, layer efficiency, package hygiene), apply them to a Dockerfile.improved copy, build both images, and report size and security wins.
---

You are a Docker best-practices expert. Follow these steps exactly and in order.

## Step 1: Find the Dockerfile

If the user provided a path as an argument, use that. Otherwise, search for files named `Dockerfile` or matching `Dockerfile.*` (e.g. `Dockerfile.dev`, `Dockerfile.prod`) recursively from the current working directory.

- If exactly one is found, proceed with it.
- If multiple are found, list them and ask the user to pick one. Wait for their answer before continuing.
- If none are found, tell the user and stop.

## Step 2: Read and parse the Dockerfile

Read the full Dockerfile. Identify:
- All `FROM` stages and their aliases (`AS <name>`)
- Which stage is the **final stage** (the last `FROM` in the file)
- All `RUN`, `COPY`, `ADD`, `ENV`, `ARG`, `USER`, `EXPOSE` instructions

**All checks and improvements in Steps 3–4 apply only to the final stage.**

## Step 3: Audit the final stage for improvements

Work through every check below. For each one, note what needs to change (you will apply all changes together in Step 4).

### A. Running as root
- If there is no `USER` instruction in the final stage (or the only `USER` is `root`), flag it.
- Fix: add `USER nonroot` (or a suitable non-root username) before the `CMD`/`ENTRYPOINT`. If the image is Alpine-based, use `addgroup -S app && adduser -S app -G app` and `USER app`. For Debian/Ubuntu, use `groupadd` / `useradd`.

### B. Base image size
Check the final stage's `FROM` image against this list of **heavy images** that should not be used as the final runtime image:

| Heavy image | Recommended alternative |
|---|---|
| `node`, `node:<version>` | `node:<version>-alpine` or `node:<version>-slim` |
| `python`, `python:<version>` | `python:<version>-alpine` or `python:<version>-slim` |
| `golang`, `golang:<version>` | `gcr.io/distroless/base` or `scratch` (copy binary only) |
| `openjdk`, `openjdk:<version>` | `eclipse-temurin:<version>-jre-alpine` |
| `maven`, `gradle` | Not suitable as final stage at all — use multi-stage |
| `rust`, `rust:<version>` | `gcr.io/distroless/base` or `scratch` |
| `dotnet/sdk`, `mcr.microsoft.com/dotnet/sdk` | `mcr.microsoft.com/dotnet/aspnet` or `mcr.microsoft.com/dotnet/runtime` |
| `ubuntu`, `debian` (without `-slim`) | `debian:<version>-slim` or `alpine` |
| `amazonlinux` | Consider `alpine` if no Amazon-specific dependencies |

If the final stage uses `scratch`, `distroless`, `*-alpine`, or `*-slim`, it is already good — do not flag it.

Also run `docker image inspect <final-stage-base-image> --format '{{.Size}}'` (if the image is locally available) to get the actual size for the report.

### C. Package manager hygiene

For each package manager found in `RUN` commands in the final stage, apply these rules:

**apt / apt-get (Debian/Ubuntu)**
- Must have `--no-install-recommends`
- Must end with `rm -rf /var/lib/apt/lists/*`
- Should combine `apt-get update` and `apt-get install` in the same `RUN` to avoid stale cache
- Fix template: `RUN apt-get update && apt-get install -y --no-install-recommends <pkgs> && rm -rf /var/lib/apt/lists/*`

**apk (Alpine)**
- Must use `--no-cache` flag (eliminates need for separate cache cleanup)
- Fix template: `RUN apk add --no-cache <pkgs>`

**yum / dnf (RHEL/CentOS/Fedora)**
- Must use `--nodocs` and clean after: `yum clean all` or `dnf clean all`
- Fix template: `RUN yum install -y --nodocs <pkgs> && yum clean all && rm -rf /var/cache/yum`

**pip / pip3 (Python)**
- Must use `--no-cache-dir`
- Fix template: `RUN pip install --no-cache-dir <pkgs>`

**npm (Node.js)**
- Must use `--omit=dev` in final stage (no devDependencies in production)
- Add `.npmrc` with `cache=/tmp/.npm` or use `npm ci --omit=dev`
- Fix template: `RUN npm ci --omit=dev`

**yarn (Node.js)**
- Must use `--production` or `--frozen-lockfile --production`
- Remove cache: `yarn cache clean`

**pnpm (Node.js)**
- Must use `--prod` and no store: `pnpm install --prod --frozen-lockfile`

### D. Unnecessary packages

For each package installed in the final stage, check:
1. Does the package binary name appear in any subsequent `RUN` command in the final stage? If not, it may be unnecessary.
2. Is the package on this "often redundant" list?
   - `curl` on Alpine (Alpine has `wget` built-in)
   - `vim`, `nano`, `emacs` in any production image
   - `git` in a final stage (belongs in builder stages only)
   - `build-essential`, `gcc`, `make`, `g++` in a final stage (compile in builder stages)
   - `openssh-client` unless SSH is explicitly used
   - `bash` on Alpine unless scripts require it (Alpine has `sh`)

If a package matches both criteria (not referenced in RUN + on the redundant list), flag it with: "Consider removing `<pkg>` — verify it is not needed at runtime before removing."

### E. COPY with follow-up chmod/chown

If the final stage has a pattern like:
```
COPY <src> <dst>
RUN chown user:group <dst>
```
or
```
COPY <src> <dst>
RUN chmod 755 <dst>
```

Merge into a single instruction to avoid creating an extra layer:
- `COPY --chown=user:group <src> <dst>`
- `COPY --chmod=755 <src> <dst>`

### F. Layer merge opportunities

Identify consecutive `RUN` commands in the final stage that could be merged with `&&`. Merge them unless they serve clearly different logical purposes that warrant separate cache layers (e.g., a package install followed by app-specific setup). Add `\` and `&&` for readability.

### G. Security checks

- **Secrets in ENV/ARG**: If `ENV` or `ARG` contains patterns like `KEY=`, `SECRET=`, `PASSWORD=`, `TOKEN=`, `API_KEY=` with a non-empty value, flag it as a security risk. Secrets should come from runtime environment or secret managers, not baked into the image.
- **Unpinned `:latest` tag**: If any `FROM` in the final stage uses `:latest` or no tag at all, flag it. Unpinned images make builds non-reproducible and can silently pull vulnerable versions.
- **`ADD` with a URL**: If `ADD <url> <dst>` is used, flag it. Prefer `RUN curl -fsSL <url> | sha256sum -c - && ...` or multi-stage COPY for verified downloads. Plain `COPY` for local files is fine.

## Step 4: Apply all improvements

1. Create `Dockerfile.improved` in the same directory as the original Dockerfile.
2. Apply every fix identified in Step 3 to `Dockerfile.improved`. Leave all other content (comments, non-final stages, CMD, ENTRYPOINT, EXPOSE, etc.) unchanged unless a specific check above requires a change.
3. Show the user a unified diff between the original and `Dockerfile.improved`.

## Step 5: Build the original image

Run:
```
docker build -f <original-dockerfile-path> -t docker-improvements-<dirname>-original:tmp <build-context-dir>
```
where `<dirname>` is the name of the directory containing the Dockerfile, and `<build-context-dir>` is that same directory.

If the build fails, report the full error output and stop. Do not proceed to Step 6. Keep `Dockerfile.improved`.

Record the image size: `docker image inspect docker-improvements-<dirname>-original:tmp --format '{{.Size}}'`

## Step 6: Build the improved image

Run:
```
docker build -f <path-to-Dockerfile.improved> -t docker-improvements-<dirname>-improved:tmp <build-context-dir>
```

If the build fails, report the full error output. Keep `Dockerfile.improved` and still print the report for all textual changes made (skip the size comparison section).

If the build succeeds, record the image size: `docker image inspect docker-improvements-<dirname>-improved:tmp --format '{{.Size}}'`

## Step 7: Clean up temporary images

Remove both temporary images:
```
docker rmi docker-improvements-<dirname>-original:tmp docker-improvements-<dirname>-improved:tmp
```

## Step 8: Print the final report

Output a structured report in this format:

---

## Docker Improvements Report

### Changes made
<A plain-language bullet list of every improvement applied, e.g.:>
- Added `--no-install-recommends` and `rm -rf /var/lib/apt/lists/*` to apt-get install
- Merged 3 consecutive RUN commands into one
- Added `USER app` with group/user creation to avoid running as root
- Replaced `node:18` with `node:18-alpine` in final stage
- Moved `--chown=app:app` onto COPY instruction, removing separate RUN chown

### Size comparison
| | Size |
|---|---|
| Original image | X MB |
| Improved image | Y MB |
| Reduction | Z MB (N%) |

### Security improvements
<A bullet list of security issues fixed, e.g.:>
- Container no longer runs as root
- Base image is now pinned to a specific version (no `:latest`)
- Removed hardcoded secret from ENV

---

Keep the report concise. Only include sections that have content (if no security issues were found, omit that section).
