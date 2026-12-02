# Changelog

## 0.1.6

- Make script paths harness-agnostic: SKILL.md now references `scripts/...` relative to the skill directory (per the Agent Skills spec) instead of the Claude Code-only `${CLAUDE_SKILL_DIR}`, so the skill works in oh-my-pi and Pi as well as Claude Code.
- Use the spec's space-separated format for `allowed-tools`.

## 0.1.5

- Reduce needs-confirmation stops: clear, best-practice, simple, low-deviation fixes with no performance concerns (including small logic changes) now auto-proceed. Public API, dependency, security, large, and disputed changes still require confirmation.

## 0.1.4

- Fix reply-to-comment.sh: post PR review replies via the REST replies endpoint so they are visible immediately instead of stuck in a pending review.

## 0.1.3

- Fix silent GraphQL failures in github-pr-comment-reviewer scripts.
