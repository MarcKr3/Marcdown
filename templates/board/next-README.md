# {{PROJECT}}: startup guide

This branch (`{{BRANCH}}`) is the board of {{PROJECT}}. It holds only the work that is in progress. It has no app code. Do not merge it into the main branch.

## Where things live

- Future: the backlog of the project. Name the tool here.
- Questions for the user: the decision register of the project. Name the tool here.
- Present: this board. `pings/` on the agents branch, the mailbox branches, `handoffs/`, and the plan and loop nodes in `memory/`.
- Past: the done items of the backlog, and the main branch.
- Facts that the code cannot show: `memory/MEMORY.md`. Notes for one computer: `memory/computers/{name}/`.

## Start

1. Find your task in the backlog. If you have no task, show the user the open items and wait for the choice.
2. Read the pings. Agree with each agent that works on the same files.
3. Write your ping. Delete it when the work is done.

To set up a computer, run `~/.claude/bin/board setup` in a checkout of the project. `board status` shows the sync.
