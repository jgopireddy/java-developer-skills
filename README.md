# Java Developer Skills Marketplace

A GitHub-hosted Claude Code marketplace for Java/Spring and modern Angular development plugins.

## Included plugin

`java-developer-toolkit` provides these Skills:

- `spring-boot-feature`
- `spring-boot-code-review`
- `spring-boot-testing`
- `spring-data-jpa`
- `mysql-schema-and-sql`
- `database-migrations`
- `spring-boot-debugging`

## Angular developer toolkit

`angular-developer-toolkit` targets the latest stable Angular release and provides these Skills:

- `angular-feature-development`
- `angular-code-review`
- `angular-testing`
- `angular-routing`
- `angular-forms`
- `angular-state-management`
- `angular-api-integration`
- `angular-performance`

The Skills emphasize standalone components, signals, RxJS where appropriate, typed reactive forms, functional routing/interceptors, accessibility, security, and measured performance. They inspect each project's installed Angular/TypeScript/tooling versions rather than upgrading dependencies or assuming a fixed stack.

## Install for your user account (all local projects)

Prerequisite: install Claude Code and make sure the `claude` command is available.

```bash
claude plugin marketplace add YOUR_GITHUB_OWNER/java-developer-skills
claude plugin install java-developer-toolkit@java-dev-marketplace --scope user
claude plugin install angular-developer-toolkit@java-dev-marketplace --scope user
```

Replace `YOUR_GITHUB_OWNER/java-developer-skills` with your actual GitHub owner and repository.

Start a new Claude Code session, or run `/reload-plugins` in an existing session.

The skills are namespaced. Examples:

```text
/java-developer-toolkit:spring-boot-feature Add GET /api/v1/customers/{id}
/java-developer-toolkit:mysql-schema-and-sql Review this MySQL query and its index strategy
/java-developer-toolkit:spring-boot-testing Add tests for CustomerService
/java-developer-toolkit:spring-boot-code-review Review my current changes
```

User scope makes the plugin available in every project on this machine. Each developer installs it once per machine.

## Install in VS Code

Open the Claude Code panel in VS Code and run `/plugins`. Add this marketplace on the Marketplaces tab using `YOUR_GITHUB_OWNER/java-developer-skills`, then install `java-developer-toolkit` and `angular-developer-toolkit` as needed. Choose **Install for you** for all local projects.

## Local development and validation

From the repository root:

```bash
claude plugin validate ./plugins/java-developer-toolkit
claude plugin validate ./plugins/angular-developer-toolkit
claude plugin validate .
```

Test without installing:

```bash
claude --plugin-dir ./plugins/java-developer-toolkit
# Or test Angular skills
claude --plugin-dir ./plugins/angular-developer-toolkit
```

Inside that session, invoke one of the namespaced Skills shown above. For Angular, for example:

```text
/angular-developer-toolkit:angular-feature-development Build a customer search page
/angular-developer-toolkit:angular-code-review Review my current changes
/angular-developer-toolkit:angular-testing Add tests for the customer search flow
```

## Update workflow

1. Edit the relevant `SKILL.md` or reference file.
2. Update the relevant plugin version in `plugins/<plugin-name>/.claude-plugin/plugin.json`.
3. Keep that plugin entry version in `.claude-plugin/marketplace.json` in sync.
4. Validate both plugin and marketplace.
5. Commit and push to GitHub.
6. Developers run `claude plugin marketplace update java-dev-marketplace` and `claude plugin update java-developer-toolkit@java-dev-marketplace`, or use `/plugin` to update.

## Add another plugin later

Create another directory under `plugins/`, give it its own `.claude-plugin/plugin.json`, and add an entry to the root `.claude-plugin/marketplace.json`.

## Security and project-specific behavior

These Skills are instructions, not a sandbox or permission boundary. Claude Code tools operate with the user's permissions. Review changes, use least-privilege access, and require explicit approval for destructive SQL, production migrations, secrets, and external side effects.

The Skills are intentionally written to inspect each target repository's real framework/toolchain versions, architecture, security model, and conventions rather than assuming all projects are identical.

## References

- Claude Code plugins: https://code.claude.com/docs/en/plugins/overview
- Create a marketplace: https://code.claude.com/docs/en/plugins/create-marketplace
- Install and manage plugins: https://code.claude.com/docs/en/plugins/install
