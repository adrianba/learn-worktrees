# Learn Git worktrees

A learning workspace for running parallel AI agents on the same codebase using Git worktrees, Worktrunk, and Rex.

## Get started

1. Clone the repository and enter it:

   ```sh
   git clone https://github.com/adrianba/learn-worktrees.git
   cd learn-worktrees
   ```

2. Start a local web server from the repository root:

   ```sh
   uv run --no-project python -m http.server 8000 --bind 127.0.0.1
   ```

3. Open the lessons below in your browser. Press Ctrl+C in the terminal to stop the server when you're done.

## Lessons

1. [One repository, multiple worktrees](http://localhost:8000/lessons/0001-what-a-worktree-is.html) — understand the worktree model.
2. [Create and inspect a worktree](http://localhost:8000/lessons/0002-create-and-inspect.html) — practice with Git.
3. [Create a worktree with Worktrunk](http://localhost:8000/lessons/0003-create-with-worktrunk.html) — practice with `wt`.
4. [Give Rex terminals separate worktrees](http://localhost:8000/lessons/0004-worktrees-in-rex.html) — match terminals to worktrees.
5. [Worktrees don't isolate services](http://localhost:8000/lessons/0005-shared-services.html) — coordinate ports and databases.
6. [Choose a Rex worktree layout](http://localhost:8000/lessons/0006-rex-worktrunk-options.html) — compare Rex layouts and the optional integration.

Use the [quick reference](http://localhost:8000/reference/0001-worktree-basics.html) for a summary, and ask your AI agent about anything that is unclear.

To continue with an AI teacher, start an agent in this directory and ask it to continue the course using [MISSION.md](MISSION.md) and the existing learning records. If your Copilot CLI has the `teach` skill installed, you can invoke `/teach` to continue. The skill is not included in this repository.

## What's here

- [`lessons/`](lessons/) — short, self-contained HTML lessons.
- [`reference/`](reference/) — printable quick references.
- [`MISSION.md`](MISSION.md) — the learning goal and starting point.
- [`learning-records/`](learning-records/) — established prior knowledge and insights.
- [`RESOURCES.md`](RESOURCES.md) — trusted sources and communities.
- [`research/`](research/) — research notes, including an [assessment of rex-worktrunk](research/rex-worktrunk.md).
- [`assets/`](assets/) — shared lesson styling.
