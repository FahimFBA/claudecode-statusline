# Security Policy

## Supported versions

Only the latest release receives security fixes.

| Version | Supported |
| ------- | --------- |
| 2.x     | Yes       |
| 1.x     | No        |

## Why this matters

The installers edit `~/.claude/settings.json`, and Claude Code then runs the
installed hook scripts (`caveman-statusline.js` and friends) on every session
start, prompt and statusline refresh. A flaw in the installers, the settings
merge (`scripts/configure-settings.js`) or the renderer could therefore run
unwanted code or damage a user's settings.

## Reporting a vulnerability

Please do **not** open a public issue for security problems.

Report privately using either option:

1. GitHub private vulnerability reporting: open the repository's **Security**
   tab and choose **Report a vulnerability**.
2. Email fahimbinamin@gmail.com with the subject `claudecode-statusline security`.

Please include:

- what the problem is and which file or script it affects
- steps to reproduce, including OS and Node.js version
- the impact you expect (for example code execution or loss of settings)

You can expect an acknowledgement within a few days. After a fix is released,
the report is credited in the changelog unless you prefer to stay anonymous.
