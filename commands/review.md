---
description: Audit current git changes in the background using the reviewer subagent
agent: reviewer
subagent: true
---
Review the following git status and diff, plus any extra focus area requested by the user ($ARGUMENTS):

Git Status:
!`git status --short`

Unstaged & Staged Changes:
!`git diff HEAD`
