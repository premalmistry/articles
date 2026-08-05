# Optimize Claude Code with RTK: Reduce Terminal Output, Not Productivity

*Transform verbose terminal output into cleaner, AI-friendly context.*

When using Claude Code, we often focus on writing better prompts. But there is another way to improve the experience: reduce the amount of unnecessary terminal output Claude has to process.

Commands such as these are part of my daily iOS development workflow:

```bash
git diff
git status
git log
rg
find
swift test
```

Some commands can produce far more output than Claude needs. Every extra line consumes context and contributes to token usage.

This is the problem **RTK (Rust Token Killer)** is designed to solve.

## What Is RTK?

RTK is an open-source CLI proxy written in Rust. It filters and compresses shell-command output before that output reaches an AI coding agent such as Claude Code.

RTK does not delete project files or clean your repository. It runs the original command, processes its output, and returns a more compact representation containing the information the agent is most likely to need.

The RTK project reports reductions of up to 90% in Bash output for supported workflows. It is important to be precise about that claim: RTK reduces **command-output tokens**, not necessarily your total Claude Code bill by the same percentage.

Your prompt, conversation history, system instructions, tool calls, and Claude's response also contribute to overall token usage.

## How RTK Works

Without RTK, Claude Code executes a shell command and receives its raw output. With RTK enabled, a Claude Code hook rewrites supported commands so their output is processed before it enters the model's context.

```
WITHOUT RTK                         WITH RTK

Claude Code                         Claude Code
     │                                   │
     ▼                                   ▼
 git diff                            git diff
     │                                   │
     ▼                                   ▼
Raw Terminal Output                  RTK
                                     │
                                     ├─ Filter
                                     ├─ Deduplicate
                                     ├─ Group
                                     └─ Compress
     │                                   │
     ▼                                   ▼
3,842 tokens (example)             486 tokens (example) 
     │                                   │
     ▼                                   ▼
Claude spends context              Claude focuses on
parsing noise                      meaningful changes
```


RTK applies command-specific optimizations such as:

- **Smart filtering:** removes noise and unnecessary boilerplate.
- **Grouping:** combines related information.
- **Truncation:** preserves useful context while reducing excessive output.
- **Deduplication:** collapses repeated lines and reports them more concisely.

For example, RTK can compact `git status`, reduce verbose Git history, and collapse passing test output while preserving failures.

## Installing RTK

On macOS, install RTK with Homebrew:

```bash
brew install rtk
```

Verify the installation:

```bash
rtk --version
```

Then enable the global Claude Code integration:

```bash
rtk init --global
```

The shorter equivalent also works:

```bash
rtk init -g
```

Restart Claude Code after initialization.

Once the hook is installed, supported Bash commands can be rewritten automatically. For example:

```text
git status → rtk git status
```

You do not need to remember to prefix every command with `rtk`.

## RTK in My Daily Workflow

Rather than benchmarking a single command, I looked at RTK's cumulative impact across my normal Claude Code workflow.

```text
Total commands:    4657
Input tokens:      8.6M
Output tokens:     3.2M
Tokens saved:      5.5M (63.5%)
Total exec time:   145m48s (avg 1.9s)
Efficiency meter: ███████████████░░░░░░░░░ 63.5%
```

Across **4,657 commands**, RTK estimated that raw command output would have consumed **8.6 million tokens**. After filtering, the output was estimated at **3.2 million tokens**—a reduction of approximately **5.5 million command-output tokens**, or **63.5%**.

Some of the biggest contributors were:

| Command | Count | Estimated Tokens Saved | Average Reduction |
|---|---:|---:|---:|
| `rtk grep` | 2,031 | 3.9M | 31.0% |
| `rtk find` | 172 | 631.6K | 5.4% |
| `rtk git branch -a` | 18 | 67.6K | 89.8% |
| `rtk git branch -vv` | 4 | 42.2K | 83.4% |
| `rtk git status` | 210 | 17.7K | 51.4% |
| Large `rtk git diff` | 1 | 23.2K | 77.2% |

The takeaway is not that every command saves 60–90%. The reduction depends on how verbose and repetitive the original output is.

The more meaningful result is that the savings compound across thousands of commands. In my workflow, RTK reduced estimated terminal-output tokens by **63.5% overall**.

To inspect your own RTK measurements, run:

```bash
rtk gain
```

To view recent command history:

```bash
rtk gain --history
```

![RTK Gain Statistics](./images/rtk_gain.png)

RTK's token counts are estimates derived from command-output size. They should be interpreted as a practical measure of output reduction—not as an exact measurement of total Claude Code usage or billing.

## Where RTK Fits into an iOS Workflow

As an iOS engineer, I regularly use Claude Code for tasks such as:

- Reviewing changes with `git diff`
- Checking repository state with `git status`
- Searching the codebase with `rg` and `find`
- Inspecting Git history
- Running Swift tests

RTK works best when a command produces verbose or repetitive output. A concise command may show only modest savings, while a large search result, Git history, or test run can produce a much larger reduction.

The key benefit is that RTK runs as part of the Claude Code workflow. Once the hook is configured, it can optimize supported commands without requiring a new habit for every session.

## Final Thoughts

RTK does not make Claude Code smarter. It helps Claude spend less of its context window reading verbose terminal output.

For engineers who use Claude Code throughout the day, even modest reductions can compound across hundreds or thousands of commands. In my own workflow, RTK reduced an estimated **5.5 million command-output tokens** across **4,657 commands**.

Install it once, enable the Claude Code hook, and let it work by default.

## References

- [RTK installation guide](https://www.rtk-ai.app/docs/getting-started/installation/)
- [RTK documentation](https://www.rtk-ai.app/docs/getting-started/quick-start/)
- [RTK GitHub repository](https://github.com/rtk-ai/rtk)

