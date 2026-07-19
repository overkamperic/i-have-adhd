# i-have-adhd (adapted for Eric)

Shapes Claude Code output for an ADHD reader: action first, numbered steps,
state restated every turn, wins made visible, no preamble/recap/closers.

Adapted from github.com/ayghri/i-have-adhd (MIT). One change vs upstream: a
Precedence section that yields to Eric's saved reasoning-first and
assumption-audit rules when he invokes them.

## Install from this repo (works on any computer)

    claude plugin marketplace add <your-github-username>/i-have-adhd
    claude plugin install i-have-adhd@i-have-adhd

`marketplace add` accepts the `owner/repo` shorthand for a public GitHub repo.
Run both once per machine. To update later: `claude plugin marketplace update i-have-adhd`.

## Use / disable inside Claude Code

    /i-have-adhd
    /plugin disable i-have-adhd
