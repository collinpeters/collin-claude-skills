# collin-claude-skills

A Claude Code plugin marketplace for skills I've built and use. Currently hosts one plugin:

- **`github-pr-comment-reviewer`** — Systematically review and resolve GitHub PR comments: classify threads, apply fixes, commit, and reply.

## Install

### Claude Code

```
/plugin marketplace add collinpeters/collin-claude-skills
/plugin install github-pr-comment-reviewer@collin-claude-skills
```

Once installed, the plugin's skill activates automatically when a PR review task is detected, or you can invoke it explicitly as `github-pr-comment-reviewer:github-pr-comment-reviewer`.

### oh-my-pi (omp)

omp does not read Claude Code's plugin registry (`~/.claude/plugins`), so install through omp's own marketplace. Use the GitHub repo, or a local checkout:

```
omp plugin marketplace add collinpeters/collin-claude-skills   # or: ~/path/to/collin-claude-skills
omp plugin install github-pr-comment-reviewer@collin-claude-skills
```

omp installs a copy into `~/.omp/plugins/cache/`, so changes reach it only after a reinstall. Naming the plugin reinstalls even when the version is unchanged:

```
omp plugin marketplace update collin-claude-skills
omp plugin upgrade github-pr-comment-reviewer@collin-claude-skills
```

### Pi

The root `package.json` declares the skill under `pi.skills`. Install from GitHub, or from a local checkout (used in place, not copied):

```
pi install git:github.com/collinpeters/collin-claude-skills   # or: pi install ~/path/to/collin-claude-skills
```

## Plugins

### github-pr-comment-reviewer

**Requirements:**

- [`gh`](https://cli.github.com/) authenticated against the target repo
- `jq`
- A git repository with write access

**Usage:** give Claude a PR URL or a specific comment URL:

- `Review https://github.com/owner/repo/pull/123`
- `Address https://github.com/owner/repo/pull/123#discussion_r456`

The plugin's skill picks the right workflow based on the URL shape. See `plugins/github-pr-comment-reviewer/skills/github-pr-comment-reviewer/SKILL.md` for the full behavior spec.

## Repo layout

```
.claude-plugin/marketplace.json          Marketplace manifest
plugins/
  github-pr-comment-reviewer/
    .claude-plugin/plugin.json           Plugin manifest
    skills/github-pr-comment-reviewer/
      SKILL.md                           Skill entry point
      scripts/                           Helper bash scripts (gh + jq)
```

## License

MIT
