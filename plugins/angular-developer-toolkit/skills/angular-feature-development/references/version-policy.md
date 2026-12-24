# Angular version policy

This plugin targets the latest stable Angular release, not prerelease `next` builds. As of 2026-12-24, Angular's official release schedule lists the 22.x line as actively supported and 21.x as LTS. Exact patch releases move frequently; always verify the current stable version and compatibility before recommending an upgrade.

Official references:
- https://angular.dev/reference/releases
- https://angular.dev/reference/versions
- https://angular.dev/update

For any existing project, use its installed Angular, CLI, Node.js, TypeScript, and RxJS versions as the immediate compatibility constraints. Do not upgrade as an incidental part of feature work.
