# ghlite.nvim

Neovim plugin to work GitHub PRs quickly.

Main idea of this plugin to have tools that augment GitHub PR review using web
instead of replacing it like other plugins do.

[![ghlite.nvim intro](https://img.youtube.com/vi/TwzA3bhLrE4/0.jpg)](https://www.youtube.com/watch?v=TwzA3bhLrE4)

## Requirements

- nvim 0.10+

- [GitHub CLI (gh)](https://cli.github.com/)

- [async.nvim](https://github.com/lewis6991/async.nvim)

- If you are using fzf-lua or telescope you might want to checkout how to
  override UI select. E.g. `vim.cmd('FzfLua register_ui_select')`

- [Diffview.nvim](https://github.com/sindrets/diffview.nvim) (optional, for enhanced diff viewing)

- [codediff.nvim](https://github.com/esmuellert/codediff.nvim) (optional, alternative for enhanced diff viewing)

## Installation

Using lazyvim.

NOTE: default config here. You can skip all the settings if you are OK with defaults.

```lua
  {
    'daliusd/ghlite.nvim',
    dependencies = { 'lewis6991/async.nvim' },
    config = function()
      require('ghlite').setup({
        debug = false, -- if set to true debugging information is written to ~/.ghlite.log file
        view_split = 'vsplit', -- set to empty string '' to open in active buffer, use 'tabnew' to open in tab
        diff_split = 'vsplit', -- set to empty string '' to open in active buffer, use 'tabnew' to open in tab
        diff_tool = 'auto', -- 'diffview', 'codediff', or 'auto' - which tool to use for GHLitePRDiffview
        comment_split = 'split', -- set to empty string '' to open in active buffer, use 'tabnew' to open in tab
        comment_wrap = false, -- set to true for soft wrapping in the comment editor; false inherits the window setting
        comment_hunk = true, -- show GitHub diff hunks in loaded PR comment diagnostics and quickfix entries
        comments_quickfix = 'fill', -- GHLitePRLoadComments: 'jump' fills the quickfix list and jumps to the first comment, 'fill' only fills it, false skips it
        open_command = 'open', -- open command to use, e.g. on Linux you might want to use xdg-open
        refresh_interval = 0, -- seconds between background refreshes of the PR list, PR view and loaded comments; 0 disables
        merge = {
          approved = '--squash',
          nonapproved = '--auto --squash',
        },
        html_comments_command = { 'lynx', '-stdin', '-dump' }, -- command to render HTML comments in PR view
        default_review = 'github', -- review GHLitePRStartReview starts without an argument: 'github' or 'agent'
        -- markdown export of review comments for coding agents (GHLitePRExportComments)
        agent = {
          base = nil, -- ref local changes are compared against without a PR; nil tries origin/HEAD, origin/main, origin/master, main, master
          intro = 'I reviewed your code and have the following comments. Please address them.', -- false to leave it out
          output = 'clipboard', -- 'clipboard', 'buffer' or function(markdown, export)
          github_threads = 'unresolved', -- review threads to export: 'unresolved', 'all' or false
          github_comments = true, -- export review summaries and PR conversation comments
          exclude_authors = {}, -- logins whose comments are left out, e.g. noisy bots
        },
        -- custom shell commands runnable from the PR view, output opens in a new buffer
        pr_commands = {
          {
            name = 'AI Review', -- shown in the PR view keymap hints
            cmd = 'pi -p "review this PR"', -- run in the repository root
            key = 'cr', -- set to '' to disable the keymap
          },
        },
        -- override default keymaps with the ones you prefer
        -- set keymap to false or '' to disable it
        keymaps = {
          diff = {
            open_file = 'gf',
            open_file_tab = '',
            open_file_split = 'o',
            open_file_vsplit = 'O',
            approve = 'cA',
            request_changes = 'cR',
          },
          comment = {
            send_comment = 'c<CR>', -- this one cannot be disabled
            resolve = 'cS',
            unresolve = 'cU',
          },
          pr = {
            approve = 'cA',
            request_changes = 'cR',
            merge = 'cM',
            comment = 'ca',
            diff = 'cp',
            diffview = 'cl',
            checkout = 'co',
            refresh = 'r',
            open_commit = 'cs', -- open commit view for the commit under the cursor (<CR> works too)
            toggle_viewed = 'cv', -- toggle viewed state of the changed file under the cursor
            export = 'ce', -- export PR comments for coding agents (GHLitePRExportComments)
          },
          commit = {
            open_file = 'gf',
            open_file_split = 'o',
            open_file_vsplit = 'O',
            diff = 'cp',
            next_commit = ']c',
            prev_commit = '[c',
            yank_sha = 'y',
            open_in_browser = 'gx',
            refresh = 'r',
            close = 'q',
          },
        },
      })
    end,
    keys = {
      { '<leader>us', ':GHLitePRList<cr>',          silent = true, desc = 'PR List' },
      -- { '<leader>us', ':GHLitePRSelect<cr>',        silent = true, desc = 'PR Select' },
      { '<leader>uo', ':GHLitePRCheckout<cr>',      silent = true, desc = 'PR Checkout' },
      { '<leader>uv', ':GHLitePRView<cr>',          silent = true, desc = 'PR View' },
      { '<leader>uu', ':GHLitePRLoadComments<cr>',  silent = true, desc = 'PR Load Comments' },
      { '<leader>ux', ':GHLitePRExportComments<cr>', silent = true, desc = 'PR Export comments' },
      { '<leader>up', ':GHLitePRDiff<cr>',          silent = true, desc = 'PR Diff' },
      { '<leader>ul', ':GHLitePRDiffview<cr>',      silent = true, desc = 'PR Diffview' },
      { '<leader>ua', ':GHLitePRAddComment<cr>',    silent = true, desc = 'PR Add comment' },
      { '<leader>ua', ':GHLitePRAddComment<cr>',    mode = 'x',    silent = true,             desc = 'PR Add comment' },
      { '<leader>uc', ':GHLitePRUpdateComment<cr>', silent = true, desc = 'PR Update comment' },
      { '<leader>ud', ':GHLitePRDeleteComment<cr>',    silent = true, desc = 'PR Delete comment' },
      { '<leader>ur', ':GHLitePRResolveComment<cr>',   silent = true, desc = 'PR Resolve comment thread' },
      { '<leader>uR', ':GHLitePRUnresolveComment<cr>', silent = true, desc = 'PR Unresolve comment thread' },
      { '<leader>uw', ':GHLitePRToggleFileViewed<cr>', silent = true, desc = 'PR Toggle file viewed' },
      { '<leader>ug', ':GHLitePROpenComment<cr>',      silent = true, desc = 'PR Open comment' },
    }
  }
```

## Development

Run the test suite with:

```bash
make test
```

The test target bootstraps [mini.nvim](https://github.com/echasnovski/mini.nvim) into `.tests/` and runs `mini.test` in headless Neovim.

## PR Review using ghlite.nvim

### Quick PR review

If you want to make quick PR review without checking out PR code to your repo
you can do it this way:

- Run `:GHLitePRSelect` and select PR you want to review. PR view will open.
  You can open `:GHLitePRView` anytime later to refresh/reopen PR view.

- Run `:GHLitePRDiff` to see diff of PR so you could review it in single
  window. Comments that can be displayed in diff view are loaded as well as
  diagnostics. Navigate comments using `vim.diagnostic.jump` or
  `vim.diagnostic.goto_\*` functions (latter is for older neovim versions) or
  keys you have mapped to those functions.

- Run `:GHLitePRAddComment` to comment in existing conversations or start the
  new one directly in diff view. Alternatively you can use
  `:GHLitePROpenComment` to open comments in browser.

- Run `:GHLitePRApprove` to approve PR if everything is OK. you can use
  `ca` in diff and pr views.

- Run `:GHLitePRRequestChanges` to request changes on PR if something is wrong.
  you can use `cr` in diff and pr views.

### Thorough PR review

However it might be that you want to make thorough PR review by looking not
only at diff, but at surrounding code as well.

- Run `:GHLitePRSelect` or `:GHLitePRCheckout` and select PR you want to
  review. PR view will open. You can open `:GHLitePRView` anytime later to
  refresh/reopen PR view. You can skip this step if you have locally branch
  checked out that is related to PR. In that case plugin will resolve PR
  number from git branch.

- Run `:GHLitePRDiff` to see diff of PR so you could review it in single
  window. Use `gf` in this buffer to go to specific file and line if you want
  to see more context. If you have run `:GHLitePRSelect` initially and PR
  branch is not checked out plugin will ask if you want to checkout branch.
  Comments as diagnostics will be show in opened files as well.

- Run `:GHLitePRLoadComments` to review all comments in the code if diff view
  is not enough. List of comments is loaded to quickfix and shown in file as
  diagnostic messages.

- Run `:GHLitePRAddComment` to comment in existing conversations or start the
  new one. Alternatively you can use `:GHLitePROpenComment` to open comments in
  browser.

- Run `:GHLitePRApprove` to approve PR if everything is OK. you can use
  `ca` in diff and pr views.

- Run `:GHLitePRRequestChanges` to request changes on PR if something is wrong.
  you can use `cr` in diff and pr views.

If you are leaving several comments, run `:GHLitePRStartReview` first. Comments and
replies you add afterwards are held in a pending review that nobody else can see, and
`:GHLitePRApprove`, `:GHLitePRRequestChanges` or `:GHLitePRSubmitReview` publish all of
them at once. `:GHLitePRDiscardReview` throws the pending review away.

### Review with a coding agent

An agent review works like a GitHub pending review, but its comments stay on your machine
and are exported as markdown for a coding agent instead of being published:

- Run `:GHLitePRStartReview agent` (or set `default_review = 'agent'`).

- Comment as usual with `:GHLitePRAddComment`, in the diff view or in any file of the
  repository, using visual mode for ranges. While the agent review takes comments, new
  ones stay local even on lines with GitHub threads; the comment prompt shows `[agent]`.
  Drafts show up as `GHLite agent` diagnostics and `:GHLitePRUpdateComment` /
  `:GHLitePRDeleteComment` edit them. They are saved per repository, so they survive
  restarts, and follow edits to their file: lines you add above a draft move it along,
  and the new position is saved when you write the file.

- Run `:GHLitePRSubmitReview`, type an optional summary and the review is exported to
  `agent.output` (the clipboard by default) and ended. `:GHLitePRExportComments` exports
  without ending it, `:GHLitePRDiscardReview` drops the drafts.

When a PR is selected the export also carries its open GitHub feedback, so one paste
gives the agent both your notes and the reviewers' threads. A GitHub review and an
agent review can be open at the same time: new comments join the one started last,
and running `:GHLitePRStartReview github` or `:GHLitePRStartReview agent` again
switches between them. Comments only go to GitHub while the selected PR still has the
pending review; after switching to another PR or submitting the review elsewhere they
stay in the agent review. This way you can, for example, collect public comments in the
GitHub review while sending questions you want checked first to the agent.

#### Without a PR

An agent review does not need a PR, so you can review your own branch, or what an agent
wrote on it, before pushing anything:

1. `:GHLitePRStartReview agent`.
2. `:GHLitePRDiff` shows the local changes when no PR is selected or found for the
   branch: the working tree, staged and unstaged changes included, against the merge
   base of `agent.base` and HEAD. Without `agent.base` the first of `origin/HEAD`,
   `origin/main`, `origin/master`, `main` and `master` that exists is used; on that
   branch itself only uncommitted changes are left. Untracked files are included unless
   git ignores them. `:GHLitePRDiffview` opens the same changes in your diff tool; comment on its
   working-tree side, the base side has no file lines to attach comments to.
3. Comment in the diff or jump to files with `gf` and comment there, with LSP at hand.
4. `:GHLitePRSubmitReview` hands the comments to the agent. The export starts with what
   was reviewed, e.g. `Reviewing local changes against origin/HEAD (merge base a1b2c3d),
   including uncommitted changes and untracked files`.
5. Let the agent fix them, run `:GHLitePRStartReview agent` and `:GHLitePRDiff` again
   for the next round, and push once you are happy.

#### With a PR

With a PR selected the export carries its open GitHub feedback too:

1. `:GHLitePRSelect` (or check the branch out) and `:GHLitePRLoadComments`.
2. Resolve the threads you have handled or reject with `cS`, so they are left out.
3. Optionally `:GHLitePRStartReview agent` and add your own instructions, e.g. which
   suggestion to follow.
4. `:GHLitePRExportComments` (`ce` in the PR view), or `:GHLitePRSubmitReview` when you
   added drafts, and give the result to the agent.
5. Reply to and resolve the threads once the agent has pushed its fixes.

## Background refresh

With `refresh_interval` set, ghlite periodically re-fetches whatever is visible in the
current tab: the PR list, PR views, and the diagnostics of comments loaded with
`GHLitePRLoadComments` or shown in a PR view. Buffers are only redrawn when the data
changed and the cursor stays put. Comment polling uses conditional requests, so an
unchanged response does not count against the GitHub rate limit; the PR list and PR
view go through `gh pr list`/`gh pr view` and cost one request per refresh.

## Commands

### GHLitePRList

Opens a reusable buffer containing the same pull requests as `GHLitePRSelect`. Each PR is shown across several lines with its number, title, author, creation/update dates, draft/review status, labels, and a summary of its GitHub status checks.

Supported key bindings:

- `cs` or `<CR>` opens the PR under the cursor
- `co` checks out and opens the PR under the cursor
- `r` refreshes the list
- `q` closes the list

### GHLitePRSelect

This command shows selection of active PRs and selects PR for other operations.
You can use this command if you want to review PR without checking it out.

### GHLitePRCheckout

This command shows selection of active PRs and checkouts selected PR.

### GHLitePRView

This command shows PR information (wrapper for `gh pr view`). Each PR has one view
buffer; running the command again reloads it in place.

Supported key bindings:

* `cA` to approve PR

* `cM` to merge PR (see `GHLitePRMerge` for details)

* `ca` to write a top-level PR comment, or quote a PR/review comment when the cursor is on its body

* `cp` to open diff view

* `cl` to open the PR in the configured diff tool (Diffview.nvim or codediff.nvim)

* `co` to checkout the PR (only shown when the PR isn't already checked out)

* `cs` or `<CR>` to open the commit view for the commit under the cursor (see
  `GHLiteCommitView`)

* `cv` to toggle the viewed state of the changed file under the cursor

* `ce` to export the PR comments for a coding agent (see `GHLitePRExportComments`)

* `r` to refresh the PR view

* `cr` to run the AI review command (see `pr_commands` below)

The view lists the PR's GitHub status checks under a `## Checks` heading, then
its commits under `## Commits`, followed by changed files, PR comments and
review comments. Each changed file is prefixed with its viewed state as shown on
GitHub: `[x]` viewed, `[ ]` not viewed, `[~]` changed since viewed. When the cursor is on a review
PR or review comment body, `ca` preloads it as a quote in a new comment;
elsewhere it writes a top-level PR comment.

#### Custom commands

`pr_commands` lets you run arbitrary shell commands against the PR from the PR
view. Each entry has a `name`, a `cmd` and a `key`, and every configured entry
gets its own key binding and is listed in the PR view key binding hints.

By default a single AI review entry is configured, bound to `cr`:

```lua
pr_commands = {
  { name = 'AI Review', cmd = 'pi -p "review this PR"', key = 'cr' },
}
```

Use it to plug in whatever tool you prefer, for example:

```lua
pr_commands = {
  { name = 'AI Review', cmd = 'claude -p "review this PR"', key = 'cr' },
  { name = 'Tests',     cmd = 'make test',                  key = 'ct' },
}
```

The command is run through the shell (so pipes, quoting and redirects work)
from the repository root, and its output opens in a new read-only buffer using
`view_split`. AI reviews can take a while, so a spinner with the elapsed time
is notified while the command runs, and Neovim is not blocked meanwhile. The
notification asks to be updated in place, so with a notifier plugin installed
(nvim-notify, snacks.nvim, fidget.nvim) you get a single updating notification;
the built-in `vim.notify` shows one message per second instead. Because the
plugin passes no PR context, the command is expected
to work it out itself, e.g. via `gh pr diff` or `git diff`, which rely on the
PR branch being checked out. For that reason the PR must be checked out before
a command runs: if it isn't, you are asked to check it out first, and the
command is not run if you decline. Set an entry's `key` to `''` to keep the
command configured without binding a key.

Note: You can use default vim shortcuts as well, like `gx` to open links in
this view.

HTML comments is the thing too and they look bad in text. To render HTML as
text `html_comments_command` settings can be used to specify command. You can
use any command here that accepts html via stdin and outputs text to stdout. By
default `lynx` is used, but if something works better for you feel free to use
it.

Plugin searches for html tag and only then passes comment through
`html_comments_command`. You can disable this functionality by setting
`html_comments_command` as `false`.

### GHLitePRStartReview

`:GHLitePRStartReview [github|agent]`

Without an argument this command starts the review set by `default_review`
(`'github'`). `agent` starts an agent review (see
[Review with a coding agent](#review-with-a-coding-agent)); running the command for a
review that is already open makes it the one new comments join.

`github` starts a pending review on the selected PR. While it is open,
`GHLitePRAddComment` adds comments and replies to that review instead of posting them
immediately, so the author is notified once instead of once per comment. GitHub allows
a single pending review per PR, so a review left over from an earlier session or started
in the web UI is picked up on its own and comments keep batching after a restart.

### GHLitePRSubmitReview

`:GHLitePRSubmitReview [github|agent]`

Without an argument this command submits the review new comments join. An agent
review asks for an optional summary, exports the review like `GHLitePRExportComments`
and ends it.

A GitHub review is submitted as `COMMENT`, `APPROVE` or `REQUEST_CHANGES`.
GitHub requires a summary for everything except `APPROVE`, so you are asked for one.

### GHLitePRDiscardReview

`:GHLitePRDiscardReview [github|agent]`

This command deletes the pending review and the comments held in it. Without an
argument it discards the review new comments join. Discarding an agent review that
holds comments asks for confirmation first, as they exist nowhere else.

### GHLitePRApprove

This command approves selected PR. When a pending review is open it is submitted as the
approval, so the comments you collected are published with it.

### GHLitePRRequestChanges

This command request changes on PR. When a pending review is open it is submitted with
the requested changes.

### GHLitePRMerge

This command merges selected PR. Approved and non-approved PRs use different
options when running `gh pr merge` command. Check `gh pr merge -h` for
available options and use them in config's `merge` section if defaults are not
working for you.

### GHLitePRAddPRComment

This command allows to comment on PR at top level (vs commenting on the code).

### GHLitePRLoadComments

This command loads PR comments. Only non-outdated review comments are loaded,
PR comments are not loaded. Comments are loaded to quickfix list and to buffer
diagnostics on buffer load. Navigate quickfix list using `cnext` and `cprev`
(assumption here that you are using quickfix list in general).

Comments held in a pending review are loaded too and marked `(pending)`, with the same
lines and ranges they will have once the review is submitted.

NOTE: You must checkout git branch related to PR either using
`:GHLitePRCheckout` or using other tools.

### GHLitePRExportComments

This command exports review comments as markdown for a coding agent: the drafts
of an open agent review plus the selected PR's review summaries, PR conversation
comments and unresolved review threads with their replies, links and diff hunks
(`comment_hunk`). The agent review stays open; `GHLitePRSubmitReview` exports and
ends it. Paste the result into your
agent, or hand it over directly with `agent.output`.

The layout follows the one [tuicr](https://tuicr.dev/) and
[review.nvim](https://github.com/georgeguimaraes/review.nvim) export, so prompts
written for them keep working:

```markdown
I reviewed your code and have the following comments. Please address them.

Reviewing pull request #34: Add export
URL: https://github.com/daliusd/ghlite.nvim/pull/34
Head: a1b2c3d

## Reviews

- @alice (CHANGES_REQUESTED) - Please add tests.

## Review threads

1. `lua/ghlite/comments.lua:80-88` @alice - Can this be simpler?
   <https://github.com/daliusd/ghlite.nvim/pull/34#discussion_r123>
   - @bob - Agree, there is a helper in utils.
```

Resolve threads you have handled or rejected first and they are left out
(`agent.github_threads = 'all'` keeps them). `agent.github_comments = false`
skips review summaries and conversation comments, `agent.exclude_authors`
drops comments by the given logins, e.g. bots.

`agent.output` decides where the markdown goes: `'clipboard'` (default) copies
it to the `+` register, `'buffer'` opens it in a scratch buffer, and a function
receives the markdown and the structured data, e.g. to send it to a tmux pane
running the agent:

```lua
agent = {
  output = function(markdown)
    -- bracketed paste, so newlines do not submit the prompt early
    vim.system({ 'tmux', 'load-buffer', '-' }, { stdin = markdown }):wait()
    vim.system({ 'tmux', 'paste-buffer', '-p', '-t', 'agent' })
  end,
},
```

### GHLitePRDiff

This command loads PR diff that you can review. This command shows diff of
selected PR. If no PR is selected then PR number is resolved from git branch
associated with PR. Comments are loaded and shown as diagnostics in this view
as well.

With an agent review open and no PR, it shows the local changes instead (see
[Without a PR](#without-a-pr)); `gf` then opens the files directly and the PR keymaps
are left out.

Supported key bindings:

* `gf` go to file from PR diff. `gf` command will not work if you use
  `:GHLitePRSelect` command and branch is not checked out or you have different
  branch checked out.

* `cA` to approve PR

### GHLitePRDiffview

This command shows PR diff using either
[Diffview.nvim](https://github.com/sindrets/diffview.nvim) or
[codediff.nvim](https://github.com/esmuellert/codediff.nvim), depending on the
`diff_tool` configuration option:

- `diff_tool = 'auto'` (default): Uses diffview.nvim if installed, otherwise
  codediff.nvim. If both are installed, diffview.nvim is preferred.
- `diff_tool = 'diffview'`: Always uses diffview.nvim (shows error if not
  installed)
- `diff_tool = 'codediff'`: Always uses codediff.nvim (shows error if not
  installed)

With an agent review open and no PR, it opens the local changes against the merge base
instead (see [Without a PR](#without-a-pr)).

This command will not show correct diff sometimes if you have gh older than
2.63.0 (details here https://github.com/cli/cli/pull/9938).

### GHLitePRAddComment

This command opens buffer where you can write your comment. If the cursor line
has loaded comment threads (using `GHLitePRLoadComments` command), you first
pick the thread to reply to, or `New thread`.

If you want to create multi-line comment then select multiple lines using
visual mode.

Supported key bindings:

* c-enter: sends the comment.

### GHLitePRUpdateComment

This command updates selected comment. Agent review drafts on the cursor
line are offered next to your GitHub comments there.

### GHLitePRDeleteComment

This command deletes selected comment. Agent review drafts on the cursor
line are offered next to your GitHub comments there.

### GHLitePRResolveComment / GHLitePRUnresolveComment

Resolve or reopen the review-comment thread under the cursor. If several threads
are attached to the line, prompts for one. In the built-in diff and PR views,
these are bound to `keymaps.comment.resolve` (`cS`) and
`keymaps.comment.unresolve` (`cU`).

### GHLitePRToggleFileViewed

Toggles the GitHub "Viewed" checkbox of the current file: the file under the
cursor in the PR view, the file of the cursor line in the diff view, or the file
in the current buffer. A file changed since it was viewed is marked viewed again.

### GHLitePROpenComment

Opens comment under cursor in browser using `open_command` command (default
`open`).

### GHLiteCommitView

Shows a single commit: `:GHLiteCommitView <sha>`. Usually you don't type it -
press `cs` or `<CR>` on a commit in the PR view instead, which also enables
commit-to-commit navigation.

The view shows the SHA, author (and committer, when it differs), parent
commits, the commit message, signature status, CI check runs, the changed files
with their `+`/`-` counts, any review comments left on that commit, and the
commit diff.

Supported key bindings:

* `gf`, `o`, `O` to open the file under the cursor (in the current window, a
  split or a vertical split) at the line the diff points at

* `cp` to open the commit in `diffview.nvim`/`codediff.nvim`

* `]c` and `[c` to move to the next/previous commit of the PR (only when opened
  from the PR view)

* `y` to yank the full SHA

* `gx` to open the commit on GitHub using `open_command`

* `r` to refresh, `q` to close

The commit is fetched from the GitHub API, so it works for PRs that are not
checked out. Opening a file, however, opens the file in your working tree - if
the PR isn't checked out you may land in unrelated code.
