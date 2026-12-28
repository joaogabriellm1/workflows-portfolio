# CI and deployment workflows — portfolio case study

A collection of reusable workflow patterns designed to make build and deployment behavior more consistent across web projects.

> This public repository contains a portfolio write-up only. It does not include the private workflow files, host names, user accounts, paths, secrets, or company infrastructure details.

## The challenge

Projects use different frameworks and build tools, but teams still need a reliable way to validate changes and deliver releases. Maintaining one-off pipelines creates repeated setup and makes it harder to keep deployment steps understandable.

## Approach

The internal collection organizes workflow patterns around common project stacks and package managers. The documented scope covers static front ends and Node.js services, including Astro, Express, Fastify, Next.js, Vite, and projects using Prisma or Drizzle.

A typical pipeline separates dependency installation, validation/build, artifact preparation, and deployment. Environment-specific values belong in the CI provider's protected secrets and configuration, not in repository files. Reusable patterns are adapted to each project's runtime and deployment environment.

## Engineering focus

- **Repeatability:** align validation and deployment steps across repositories.
- **Stack awareness:** account for different build commands and server frameworks.
- **Maintainability:** keep pipeline stages readable and easier to review.
- **Secret handling:** inject credentials through protected CI settings.
- **Operational clarity:** separate build failures from deployment failures.

## Technology context

GitHub Actions, JavaScript tooling, and workflows for common web stacks. Deployment targets and credentials are intentionally omitted from this public case study.

## My role

I assembled and maintained shared workflow patterns within Criativiarte to reduce duplicated CI and deployment setup across projects. This public document describes the engineering problem and approach without exposing the company's infrastructure or copying internal workflow definitions.

## Public-copy contents

Only this README is included. The private workflow templates, deployment scripts, secrets, infrastructure identifiers, and organization-specific configuration are not present.
