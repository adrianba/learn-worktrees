# Learn Git worktrees

A learning workspace for running parallel AI agents on the same codebase using Git worktrees, Worktrunk, and Rex.

## Get started

1. Clone the repository and enter it:

   ```sh
   git clone https://github.com/adrianba/learn-worktrees.git
   cd learn-worktrees
   ```

2. Open `lessons/0001-what-a-worktree-is.html` in a web browser. It includes a short lesson and exercises with feedback. GitHub displays the HTML source rather than the rendered lesson, so open the local file in your browser.
3. Use the linked [quick reference](reference/0001-worktree-basics.html) for a summary. Ask your AI agent about anything that is unclear.

After the first lesson, continue with `lessons/0002-create-and-inspect.html` to create and inspect a practice worktree, then `lessons/0003-create-with-worktrunk.html` to do so with Worktrunk.
Next, `lessons/0004-worktrees-in-rex.html` walks through matching separate Rex terminals to separate worktrees.
`lessons/0005-shared-services.html` covers coordinating services that worktrees don't isolate.
`lessons/0006-rex-worktrunk-options.html` compares Rex layouts and the optional rex-worktrunk integration.

To continue with an AI teacher, start an agent in this directory and ask it to continue the course using [MISSION.md](MISSION.md) and the existing learning records. If your Copilot CLI has the `teach` skill installed, you can invoke `/teach` to continue. The skill is not included in this repository.

## What's here

- [`lessons/`](lessons/) — short, self-contained HTML lessons.
- [`reference/`](reference/) — printable quick references.
- [`MISSION.md`](MISSION.md) — the learning goal and starting point.
- [`learning-records/`](learning-records/) — established prior knowledge and insights.
- [`RESOURCES.md`](RESOURCES.md) — trusted sources and communities.
- [`research/`](research/) — research notes, including an [assessment of rex-worktrunk](research/rex-worktrunk.md).
- [`assets/`](assets/) — shared lesson styling.
