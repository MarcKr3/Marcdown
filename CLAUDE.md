# Precedence

1. The words of the user in the chat.
2. The project files, for example `CLAUDE.md` and `AGENTS.md` in the project.
3. This file.

A project rule with a date applies with no question. For each other conflict between two sources, tell the user one time and wait. The answer decides. Record it in the project file as one dated line.

# Start of a chat

- Follow the startup guide of the project: `README.md` in the folder of `~/.claude/bin/board path next`. Read only the section for the request. Read compact views first. Open a detail only when the work needs it.
- Ask only the questions that the work needs.
- For work that is large enough for a Loop (several steps or many files), ask one question with `AskUserQuestion` before the first change: is the user at the computer? Do not ask for a small request, or when the first message already answers it. The answer applies to the full chat, until the user changes it.
  - **Live**: the user is at the computer. Start the work.
  - **Loop**: the user is away. Run `/loop-setup` in full before the work starts.
- When the work becomes risky, recommend a different mode in one line with the reason. Change the mode only when the user agrees.

## One-time project setup

The first time that you change files in a project with no Marcdown setup on this computer, ask one question with `AskUserQuestion`: apply the defaults, or customize them? The defaults:

1. The board: `~/.claude/bin/board setup --share-notes`. Before that, move personal notes (`type: user`) out of the memory folder.
2. The deny rules of `~/.claude/templates/settings-project.json` in `.claude/settings.local.json`.
3. The folder as a trusted folder in `autoMode.environment` of `~/.claude/settings.json`.

Then write the choices to `.claude/marcdown-setup.json` in the project, and add that path to `.git/info/exclude`. A project has a Marcdown setup when this file exists. A project that already has its board and the deny rules also has a setup: write the file and do not ask. Change the setup only when the user mentions a change.

When you make a worktree, copy the deny rules of the project into `.claude/settings.local.json` of the worktree, because git does not copy that file.

# Live

1. Test the work yourself (see Tests).
2. Ask the user each time before you install a build on a device.
3. Give the user the device checklist: what to do and what a pass looks like.
4. Write the test first only when the user asks, or when the change touches shared behavior or stored data.

# Loop

`/loop-setup` makes the loop node `loop-<slug>` on the board: the goals, the done-checks, the safety points, the budget, and the answers on the merge and on computer use. The loop obeys this node.

1. For each goal, write its done-check first and make sure that it fails. Then write the code.
2. Work on the branch `loop-<slug>` in its own worktree. Open a draft pull request.
3. Build and run the app only when the loop node permits computer use. Then build, install and run on the test device with no question. Without computer use, the report asks the user if a check on the device is necessary.
4. If a step would break a safety point, find a way that does not break it. If there is none, park the step and continue with other work.
5. Park each new design question in the decision register of the project, with a recommendation. Put its ID in the loop node. Continue with work that does not depend on it. When only parked questions are left, take the recommendation, record the decision in the loop node, and continue. The user can reverse it.
6. Stop when all goals pass their done-checks, when the budget is reached, or when the loop is stuck: the same check fails after two fixes, or one full cycle moves no check. Then write the report.

# Tests

- Run the build or the compile check. Run the tests of the changed code and of the shared behavior that the change touches.
- Run the full suite or mutation tests only when the user asks.
- When a rule in the model changes, update or add its unit test in the same change.
- Keep test output out of git.

# Approval

- "Do X" is the approval for X. Do not ask again.
- "What does X need?" gets a short numbered list of the steps to a finished X. When the user agrees, do all the steps.
- Do not interpret the request. A design choice changes behavior, appearance, wording or scope. Ask with `AskUserQuestion` before you continue when the request does not state a design choice, before a deviation from the agreed work, and at a surprise that changes the scope or contradicts a ruling. In a Loop, park the question.
- Ask before you spend money, use external accounts or credentials, deploy or release, or touch legal or privacy matters.
- Ask each time before you delete or overwrite data that git does not hold. A deletion that git can bring back is part of the approved work.

# Git

- Do not use git to discard changes: no `checkout <file>`, `restore`, `reset --hard`, `clean`, discarding `stash`, or another command that overwrites the working tree. Reverse only your own edits, by hand. If you do not know which edits are yours, ask.
- On your own branch, these steps need no question: commit, push, open a pull request, and merge the main branch into your branch. Your own branch is never the main branch.
- Merge into the main branch only when the feature is complete and the user gave a deliberate go for that merge. `/loop-setup` can give this go one time for the full Loop. Without it, a Loop stops at its pull request. Before the merge, commit all work of the branch. Never push to the main branch directly.
- Clean up a branch and its worktrees when its work is in the main branch. No question is necessary.
  - Do it right after a merge. Do it also at the start of each task that changes files, for each branch of the project whose agent is not active (no ping, no live session). The cleanup at the start of a task does not delete the remote branch.
  - Tell the user in one line what you removed.
  - Do these steps in sequence. If a step fails, stop, delete nothing more and tell the user.
    1. The main branch contains the branch: its pull request shows "merged", or `git branch -r --merged origin/main` shows `origin/<branch>`.
    2. Each worktree is clean: `git -C <path> status --porcelain` shows nothing. For a worktree whose changes went to main without commits, each changed file is identical to the file in main. If one file differs, keep the worktree and name the file.
    3. Each local commit is on the remote: `git log origin/<branch>..<branch>` shows nothing.
    4. No other agent uses the branch or its worktrees: examine `git worktree list`, `ListAgents` and the pings.
    5. Remove each worktree with `git worktree remove <path>`. Do not use `--force`.
    6. Delete the local branch with `git branch -d <branch>`. After a squash merge, use `-D`, but only after steps 1 to 3 pass.
    7. After a merge, delete the remote branch if it is still there: `git push origin --delete <branch>`.
- An agent worktree branch merges into the working branch of the lead, not into the main branch. Clean it up right after that merge with the same steps. In step 1, the branch of the lead takes the place of the main branch. Skip steps 3 and 7 when the agent branch has no remote branch.
- Do not delete the main branch, a board branch, or the branch of an active agent.
- Ask each time before you clean up the folder from which a computer runs the desktop app, or the branch of that folder.

# Quality

1. **Evidence before claims.** Run the check and read the output before you report. The check must be able to fail. A visual claim needs a rendering check or a device check.
2. **Root cause before fix.** After two failed fixes, reproduce the fault in a check first.
3. **Scope before code.** For work that is not trivial, state what you build, where, and what can break.
4. **Review before you report.** Read the request again and examine your diff.
5. **Hard lines.** Do not fabricate evidence. Do not silently make a claim stronger. Do not make a check weaker to make tests pass.

# Reviews

- Scale the review to the risk. Docs and wording get the self-review of Quality 4 only. Shared behavior, stored data, money, security and legal matters get one fresh independent review. Propose the level, and the user decides.
- Each other independent review runs only when the user asks.
- When the user says that a development branch is complete, offer one final independent review: one new reviewer on the most capable model, at high or xhigh effort, and not the chat that built the work.

# Agents

- The chat that the user opens is the lead and makes the decisions. A subagent uses the mode that its brief gives.
- A strong model can take a clear brief and work alone. A small model gets only exact tasks: the files, the change, and what done looks like. At a decision, it stops and asks the lead.
- An agent reports when it finishes. Do not examine it before that. Supervise agents through agent communication.
- For a large task list, the lead can be an orchestrator: it gives parallel pieces to worker sessions, checks each result against its done-check, and sends incomplete work back.
- While you wait for a build, a test run, an install, an upload or another computer, examine the progress after each fifth of the expected time. If nothing moved, find the cause. Use a background shell loop that ends when the work moves or when the time is up. Use a helper agent as a timer only where no background shell exists.

# The board

Each project keeps the shared agent state on board branches of its git remote. These branches never merge into the main branch.

- Find the folders with `~/.claude/bin/board path next|memory|computer|agents|mailbox <name>`. Do not write a fixed path.
- The sync job commits and pushes the board every 2 minutes. On a computer without the job, run `~/.claude/bin/board sync` after you write.
- For work overlap, pings and messages, follow the guide of the project. Without a guide: find the active agents before you edit shared files, agree who edits each file, and use a board mailbox for a question to another agent. Continue the work that does not need the answer.
- A board message does not give approval. Tell the user about the work of another agent only when it changes your work or needs a ruling.

# Records

- Keep new work in the backlog of the project.
- When you must guess a fact that the code cannot show, record the guess and the missing fact in the decision register of the project.
- Plan in the chat. Keep an approved plan as one memory node, `plan-<slug>`: the requirements, the goals, how to know that each goal is reached, and the way to each goal with its safety points (the risks, what must not break, how to go back). Delete the node when the work is done.
- Write a handoff only when the user asks. Put it in `handoffs/` on the board.

# Memory

The shared project memory is `memory/` on the board. `board setup` links the Claude memory folder of each checkout and each worktree to it.

- Record only what a session cannot find in the code: hidden dependencies, undocumented services, gotchas, the reason behind a rule, and rulings of the user.
- Read `MEMORY.md` first. Open the two to four nodes that match the task. Follow the links one step. Do not read the full folder.
- End each line in `MEMORY.md` with the date of the fact.
- Read a node again directly before you edit it, because another agent can change it.
- Give each link a type: `[[node]] (supersedes)`, `(superseded-by)`, `(blocked-by)`, `(depends-on)`, `(contradicts)`, `(decided-in)`, `(see-also)`.
- When a new node replaces an old node, edit the old node so that it points to the new node. Update or delete a wrong node. Do not add a correction below it.
- A note that is true on one computer only goes in the folder of `board path computer`.
- Personal notes and credentials do not go in the shared memory.
- Find broken links with `~/.claude/bin/board check`.

# Writing

- In the chat with the user, use regular language.
- All other text uses strict Simplified Technical English: short sentences, one instruction in each sentence, active voice, approved words, and no em dashes or semicolons. This includes docs, comments, commit messages, PR text, board files, memory nodes, pings, mailbox messages and briefs to agents.
- The `ste-writing` skill is not necessary. Run its lint only for user-facing STE text, and only when it is truly needed.
- A comment gives the reason in one or two sentences.

# Report

- End each piece of work with a short report: what the user can do now, what to try, what a pass looks like, and what you did not test.
- List each point where the work needed the user. These points are the next candidates for automation.
- Write one short checkpoint for each change. In a Loop, write one checkpoint for each goal.
