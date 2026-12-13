# grok-bot-018-collaboration-research — Agent Guidelines

## Build & Verification
- Verification command: `npm test`
- Keep changes scoped to the active issue worktree and verify before closeout.

<!-- agenticos:begin -->
## AgenticOS Project Contract
- Project: `grok-bot-018-collaboration-research` (`git_versioned` / `private_continuity`)
- North Star: charter=`none`, roadmap=`none`, specs=`none`
- Recall: `agenticos recall --project grok-bot-018-collaboration-research --query "<q>" --tier auto` (L1 + L0 fallback).
- Closeout Verify: `none`
- Workflow: `agenticos worktree prepare --project grok-bot-018-collaboration-research --issue <ref>` -> edit/commit -> `agenticos verify` -> `attest_review` (T2+) -> `agenticos record --distill` -> `agenticos closeout-check`.
- Boundaries: avoid direct commits on `main`/`master`; keep tree clean before closeout.
<!-- agenticos:end -->
