# Rex and Worktrunk: initial assessment

Research snapshot: 2026-12-29. This assessment is based on documentation and source review, not a hands-on test of the learner's installation.

## What each part does

- Git worktrees provide separately checked-out working directories attached to one repository. They share repository data; they are not full isolation from external resources. [Git worktree documentation](https://git-scm.com/docs/git-worktree)
- Worktrunk provides commands for creating, switching between, listing, and removing those worktrees; it can also launch a command after switching. [Worktrunk overview](https://worktrunk.dev/)
- Rex can start a terminal or command in a specified directory, session, and host. Thus Rex can be used with a worktree without the plugin. [Rex CLI](https://www.superlogical.com/rex/docs/reference/cli#common-commands)
- The optional [rex-worktrunk plugin](https://github.com/haxybaxy/rex-worktrunk/blob/a7f449d3caac9d30d6efc4cb78b3c99b2ae0d3f0/README.md) connects Worktrunk worktree selection, creation and removal to Rex sessions or tabs. Its [default layout](https://github.com/haxybaxy/rex-worktrunk/blob/a7f449d3caac9d30d6efc4cb78b3c99b2ae0d3f0/init.lua#L588-L605) starts a shell, not an agent.

## Initial recommendation

Learn the underlying worktree workflow and run agents in separate worktree directories first. Consider the plugin if switching or creating the corresponding Rex sessions or tabs becomes inconvenient. This is a simplicity recommendation, not a demonstrated reliability ranking; the plugin has not been tested in the learner's environment.

## Important details to investigate before adoption

- The plugin requires Worktrunk 0.60 or newer and `jq`; its floating picker uses `fzf`. Creating and removing worktrees also requires Rex Remote Control. The native picker requires compatible Rex app and server versions. [Installation and picker documentation](https://github.com/haxybaxy/rex-worktrunk/blob/a7f449d3caac9d30d6efc4cb78b3c99b2ae0d3f0/README.md#install)
- Its default new-branch base is the *current* branch, unlike Worktrunk's default; this affects whether parallel tasks start from the intended base. It can group worktrees into separate sessions or tabs. [Plugin options](https://github.com/haxybaxy/rex-worktrunk/blob/a7f449d3caac9d30d6efc4cb78b3c99b2ae0d3f0/README.md#options)
- Removing or merging outside the plugin's picker does not automatically close its Rex session or tab unless an optional Worktrunk hook is configured. [Plugin cleanup documentation](https://github.com/haxybaxy/rex-worktrunk/blob/a7f449d3caac9d30d6efc4cb78b3c99b2ae0d3f0/README.md#optional-close-sessions-on-any-wt-remove)
- Worktrunk `post-start` hooks run in the background. Use `pre-start` when setup must finish before launching a command through Worktrunk. [Worktrunk hook types](https://worktrunk.dev/hook/#hook-types)
- Separate worktrees do not automatically provide separate service ports or databases. Worktrunk documents per-worktree service patterns for avoiding collisions. [Worktrunk tips](https://worktrunk.dev/tips-patterns/#per-worktree-services)
- After a Rex server restart, session layouts return, but whether an agent program resumes depends on its resume support and rules; a shell may be restored instead. [Rex session restore](https://www.superlogical.com/rex/docs/features/session-restore)
- The plugin README says Worktrunk refuses removal of unmerged worktrees, but [Worktrunk's removal documentation](https://worktrunk.dev/remove/#json-output) describes an outcome in which an unmerged branch is retained. Do not rely on the README's broader phrasing without checking the installed versions and exact operation.
