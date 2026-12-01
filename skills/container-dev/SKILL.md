---
name: container-dev
description: This skill should be used when writing or debugging a Dockerfile, compose file, CI pipeline, or deployment config, and when a container or deployment fails to start. Also use when the user asks to "containerize this", "the image is too big", "the deployment fails", "add a health check", or "why does the container crash".
---
# Container Dev

Build images that are reproducible, run as a normal user, and fail loudly.

## 1. Reproduce the failure

A deployment problem reproduced in a container is a solved deployment problem.

- Get the exact command and the exact error that fails.
- Reproduce locally with the same image and the same config shape.
- Read the full log, including the part before the error. The cause is often earlier than the message.

## 2. Reproducible images

- Pin base images by tag, and by digest where it matters. Never `latest`.
- Pin package versions. Never a floating range in a file meant to be reproducible.
- Do not depend on the state of a shared cache. A cache hit that changes the result is a bug.
- Record the platform if the image must run on more than one architecture.

## 3. Small, layered, ordered

- Copy the manifest first, install dependencies, then copy the source. A source change must not invalidate the dependency layer.
- Use multi-stage builds: build tooling in one stage, runtime artifacts in the final image.
- Keep the final image to what the process needs at runtime.
- Remove build caches, package manager state, and shell history in the same layer that created them.

## 4. Non-root by default

- Create an unprivileged user and run the process as that user.
- Give the process only the filesystem access it needs. Do not run as root "just to write to a path".
- Do not use `--privileged`, host networking, or host PID/IPC namespaces.
- Mount specific paths, not the whole filesystem.

## 5. Secrets stay out

- No secrets in build arguments. Build arguments persist in image history.
- No secrets in `ENV`, in a `COPY`ed file, or in a committed `.env`.
- Read secrets from the environment or a secret manager at runtime.
- Do not print them. Redact in logs.

## 6. Health checks that mean something

- A liveness check answers "is the process alive", not "is it working".
- A readiness check answers "can it serve traffic right now".
- The check must exercise the thing it claims to check. A check that returns success without touching the dependency is theater.

## 7. Startup and shutdown

- Handle `SIGTERM`. Finish in-flight work, then close connections, then exit.
- Set a stop grace period long enough for that to happen.
- Do not depend on a clean shutdown being possible; make restart safe.

## 8. Observability

- Structured logs to stdout. The platform collects them.
- Log the failure, not just the retry.
- Include a correlation or request identifier so a log line can be traced to a request.
- Do not log secrets, tokens, full request bodies, or personal data.

## 9. CI pipelines

- Pin action versions. A floating tag in a workflow is an unreviewed dependency.
- Fail the pipeline on a real failure. Do not add `|| true` to hide a red step.
- Cache dependencies by lockfile hash, and restore the cache before install.
- Run the security and dependency checks before the build, not after.

## 10. Local parity

A container that differs from production is a container that has never been tested. Match the runtime, the config injection, the environment, and the health check path.

## Checklist before delivering

1. Image builds from a clean machine with no hidden state.
2. Runs as non-root, holds no secrets.
3. Health check reflects real readiness.
4. Shutdown is clean and restart is safe.
5. The change was verified by actually building and running the image.
