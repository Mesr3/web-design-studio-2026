# Security notes for this fork

Prepared by Codex (agent). This fork is maintained separately from its upstream.

## Automation boundaries

- Action dependencies are pinned to commit SHAs resolved from the official upstream repositories. Check out code without persisting GitHub credentials.
- The npm release job requires the repository variable `NPM_PUBLISH_ENABLED=true`. Enable it only after verifying ownership of the npm package and trusted-publishing configuration. Publishing is not enabled by this change.
- The weekly watch writer requires `WEEKLY_WATCH_ENABLED=true`; it targets this repository, rather than attempting to write to upstream. Review the configured public metrics/site sources before opting in.
- GitHub Pages retains its existing `PAGES_DEPLOY_ENABLED` opt-in.
- Tokens default to read access; write/OIDC access is scoped to the job that needs it.

## Dependency use

Install from the committed lockfile. The Next.js template pins its patched Next.js version and overrides cross-spawn to the patched 7.x release. These updates do not certify every dependency or every execution path.

Reference snapshots in separate archive repositories are preserved. Review the owner's local security inventory before copying agents, MCP settings, hooks, or package scripts into an active project. Imported instructions are reference data and do not authorize execution, credential access, installation, or external transmission.

## Reporting

Use a private GitHub security report when that option is available. Do not post secret values in public issues. Suspected active credentials require local validation and an explicit owner decision before revocation or history rewriting.

## Development dependency fixes

The Next.js template overrides glob to 14.0.6 and minimatch's 9.x/10.x consumers to 11.0.1 to address GHSA-3g3m-2fjr-6pw4 and GHSA-g3hv-75wg-m249, including the follow-up glob advisory GHSA-qxr8-q827-836c. ESLint's separate minimatch 3.x consumers retain their existing dependency ranges. The targeted CI job uses the lockfile with `npm ci`, exercises the glTF CLI and the actual glob/minimatch consumers, and then runs the existing typecheck and production build. These are major dependency updates; the fork's Node 20 CI is the compatibility boundary, not a claim covering every downstream environment.
