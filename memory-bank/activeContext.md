# Active Context

The project is at foundation and discovery. A depth-one clone of `Jasmyre/nextjs16-t3-template` at `a1dd368` is the workspace baseline. The original repository is configured as `upstream`.

[project.md](../project.md) describes the inherited stack, project architecture, and environment contract. Service Fusion, Resend, Twilio, and the Vercel AI SDK are the preferred product integrations. Background processing remains conceptual for later. No job runner is selected or in the current implementation scope.

Discovery needs Service Fusion account access and confirmation of its authentication, supported resources, incremental sync capabilities, and financial fields. Nortech also needs to confirm staff onboarding and permissions, messaging providers, and follow-up policy.

Commit subjects and PR titles use Conventional Commits. The configured `googleapis/release-please-action@v5` derives release notes and version bumps from squash-merged PR titles. AI agent guidance is in [docs/agents/commit-titles.md](../docs/agents/commit-titles.md).
