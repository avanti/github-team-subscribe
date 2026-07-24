# github-team-subscribe

Print Slack `/github subscribe` commands for every repo a GitHub org team can access.

Useful when onboarding a Slack channel to a team's repos without clicking through each one.

## Requirements

- [GitHub CLI](https://cli.github.com/) (`gh`)
- Authenticated: `gh auth login`

## Usage

```bash
./team-subscribe ORG TEAM_SLUG [permission]
```

| Argument | Description |
| --- | --- |
| `ORG` | GitHub organization login |
| `TEAM_SLUG` | Team slug (from the team URL) |
| `permission` | Optional. `any` (default), `admin`, or `push` |

### Examples

All repos the `squads` team can see in the `avanti` org:

```bash
./team-subscribe avanti squads
```

Only repos where the team has push access:

```bash
./team-subscribe avanti squads push
```

Pipe into Slack (or copy/paste the lines):

```bash
./team-subscribe avanti squads
# /github subscribe avanti/foo pulls
# /github subscribe avanti/bar pulls
```

## Install

```bash
sudo install -m 755 team-subscribe /usr/local/bin/team-subscribe
```
