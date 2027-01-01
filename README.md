# Blimp: memory for Claude Code, Codex and your own apps

**Extend your 5 hours. Use best models.** Blimp remembers your work across conversations, so you spend
fewer tokens repeating yourself and more on getting things done.

- **Never start over.** Don't burn tokens reading old chats.
- **No compaction.** Long-running agents get exact data.
- **No sharing data.** Code and conversations are stored on device.
- **Switch freely.** Move between Claude and Codex, or to another subscription, between terminals and chats, without losing continuity. Have multiple unrelated chats on a single terminal, or simply open a new terminal and chat with a few keywords to relate to a specific memory.

| Measured | Result |
|---|---|
| [42 everyday tasks in Codex](#42-task-test) | 2.6x fewer tokens (price-weighted) |
| [10 tasks through the Claude API](#api-cost-test) | 2.9x lower cost |
| [LongMemEval-S](#longmemeval-and-locomo) | 98.0% of 500 questions |
| [LoCoMo](#longmemeval-and-locomo) | 92.6% of 1,986 questions |

[Get started](https://blimpdata.ai/get-started) · [Use it with the CLI](#use-it-with-claude-code-and-codex) · [Use it with the API](#use-it-with-the-api) · [Test results](#test-results) · [Privacy](#privacy) · [Command reference](#command-reference)

## How it works

Blimp runs a small memory service on your computer. It saves each exchange and adds a short memory
block to every new prompt.

```mermaid
flowchart LR
  A["<b>Claude Code · Codex</b><br/>set up by blimp connect"] --> N
  S["<b>Your app</b><br/>Claude or OpenAI SDK,<br/>base URL → Blimp"] --> N
  N["<b>Blimp memory node</b><br/>on your machine<br/><br/>adds relevant memory<br/>saves each exchange<br/>counts tokens used and saved"]
  N -->|request| M["<b>Claude or OpenAI</b><br/>your subscription<br/>or API key"]
  M -->|reply| N
```

## Set it up in four steps

**1. Install the CLI.**

With npm (Node.js 18 or newer):

```sh
npm install -g blimpdata
```

**2. Link your account.** Paste your [account token](https://blimpdata.ai/api-token) when prompted.

```sh
blimp login
```

**3. Start local memory.** The first start needs network access. `blimp install --dry` shows what it would do.

```sh
blimp install
```

**4. Connect your agent.**

```sh
blimp connect claude
blimp connect codex
```

Restart the connected client, then run `blimp status --check`.

<details>
<summary>Platform requirements and installation notes</summary>

No system Python is required. On macOS or Ubuntu, the installer links the launcher
into a writable directory. If prompted, add `export PATH="$HOME/.local/bin:$PATH"`
to your shell profile and reopen the terminal. First login downloads the
Blimp binary for your platform to `~/.blimp/bin/blimp-node`.

Installers and updates take only releases signed with Blimp's release key: they check the signature
with `ssh-keygen` (part of macOS and Windows 10+; on Ubuntu `apt install openssh-client`) and
each file's SHA-256 before replacing anything. A release that does not pass changes nothing.

On Windows 10 (2004+) or 11, the installer creates the environment under `%USERPROFILE%\.blimp` and adds its
`bin` directory to your user PATH. Setup may request administrator permission
for WSL2 and require a restart. Reopen PowerShell and retry `blimp install` afterward.

</details>

## Use it with Claude Code and Codex

1. Connect one or both: `blimp connect claude codex`.
2. Open a new terminal and use `claude` and `codex` as before.
3. Start a new chat whenever you like. Decisions from earlier chats come with you:

   > **First chat:** We use UTC for invoice timestamps.
   >
   > **New chat:** Which time zone should the billing job use?
   >
   > **Example answer:** UTC, to match the invoice timestamps.

4. If an answer misses something you said before, write `call memory` in your prompt.
5. See what memory a question would get, and what was sent:

   ```sh
   blimp context "Which time zone should the billing job use?"
   blimp context --last 2
   ```

6. See your token use: `blimp status --usage`.
7. Turn memory off and on: `blimp disconnect`, `blimp connect`. Nothing saved is lost.

## Use it with the API

Your app keeps its own provider key. Blimp adds memory and passes the call on.

1. Install, log in and start memory (steps 1 to 3 above).
2. Point the SDK at Blimp.

   **For all new terminals:**

   ```sh
   blimp connect anthropic   # Claude API: sets ANTHROPIC_BASE_URL
   blimp connect openai      # OpenAI API: sets OPENAI_BASE_URL
   ```

   **For one terminal or one app:** run `blimp api` and copy the line you need. The address it prints
   can contain a private key, so don't share or commit it.

   ```sh
   blimp api
   ```

3. Keep `ANTHROPIC_API_KEY` or `OPENAI_API_KEY` set as before.
4. Restart the app. The official SDKs read the base URL from the environment, so the code stays the same:

   ```python
   from anthropic import Anthropic
   client = Anthropic()   # uses ANTHROPIC_BASE_URL and ANTHROPIC_API_KEY
   ```

5. To go back, run `blimp disconnect anthropic` or `blimp disconnect openai`, or remove the variable.

## Test results

Each test was run once, so expect small differences between runs. **Norm** is the token count weighted by price, in units of one new
input token: output counts 5, cached read 0.05, cached write 1.25 (5 minutes) or 2 (1 hour).
Blimp's own background processing is not included in the token and cost figures.

### 42-task test

Codex with gpt-6.3-astra, 31 December 2026. Everyday work on real file types: data, contracts, logs, code, slides,
spreadsheets and images. Cells show without / with Blimp; Codex reported no cached writes.

Try it yourself: [blimp-test-kit.zip](test-kit/blimp-test-kit.zip) (11 MB) has the 42 prompts, all the files they use, the expected
answers and setup steps. For a short test, stop after prompt 10.

| # | Task | Calls | Input | Output | Cached read | Norm | Lower by |
|---:|---|---:|---:|---:|---:|---:|---:|
| 1 | Worst lanes in a parquet file | 5 / 3 | 2,186 / 2,778 | 455 / 254 | 42,997 / 4,418 | 6,611 / 4,269 | 35% |
| 2 | Questions on a PDF contract | 3 / 3 | 3,488 / 1,075 | 519 / 331 | 31,967 / 7,245 | 7,681 / 3,092 | 60% |
| 3 | Outage in a log | 6 / 3 | 3,168 / 748 | 719 / 250 | 86,046 / 6,811 | 11,065 / 2,339 | 79% |
| 4 | Summary of a Word file | 3 / 1 | 2,050 / 2,648 | 615 / 355 | 50,206 / 1,969 | 7,635 / 4,521 | 41% |
| 5 | Fix a failing test | 4 / 6 | 1,043 / 807 | 281 / 236 | 74,966 / 13,475 | 6,196 / 2,661 | 57% |
| 6 | Read a screenshot | 1 / 1 | 1,629 / 1,514 | 105 / 40 | 19,296 / 1,969 | 3,119 / 1,812 | 42% |
| 7 | No-show rates from JSON | 3 / 5 | 788 / 966 | 255 / 313 | 63,293 / 10,882 | 5,228 / 3,075 | 41% |
| 8 | New service rule on a CSV | 3 / 2 | 682 / 500 | 414 / 147 | 65,705 / 4,267 | 6,037 / 1,448 | 76% |
| 9 | Add a sheet to a workbook | 4 / 3 | 2,138 / 1,079 | 997 / 758 | 92,134 / 6,844 | 11,730 / 5,211 | 56% |
| 10 | Back to the screenshot | 1 / 1 | 2 / 4 | 140 / 113 | 85,262 / 37,523 | 6,005 / 2,869 | 52% |
| 11 | Slides: advice and dates | 3 / 5 | 1,103 / 1,661 | 559 / 646 | 74,823 / 12,451 | 7,639 / 5,514 | 28% |
| 12 | Split a restaurant bill (photo) | 1 / 1 | 1,215 / 919 | 281 / 151 | 25,699 / 1,969 | 3,905 / 1,772 | 55% |
| 13 | Reorder column, new 40-bag rule | 3 / 2 | 1,362 / 1,895 | 572 / 192 | 81,993 / 5,607 | 8,322 / 3,135 | 62% |
| 14 | Reorder command with a test | 4 / 4 | 1,422 / 2,228 | 679 / 534 | 114,738 / 12,136 | 10,554 / 5,505 | 48% |
| 15 | Change two facts in a Word file | 3 / 3 | 854 / 1,813 | 511 / 349 | 89,784 / 8,726 | 7,898 / 3,994 | 49% |
| 16 | Follow a scan through the code | 6 / 9 | 4,324 / 3,773 | 1,336 / 1,086 | 192,877 / 34,005 | 20,648 / 10,903 | 47% |
| 17 | Rate limiter blocks for a minute | 6 / 5 | 2,971 / 1,349 | 837 / 519 | 218,596 / 11,773 | 18,086 / 4,533 | 75% |
| 18 | Compare two config files | 3 / 3 | 825 / 1,229 | 485 / 318 | 114,109 / 7,020 | 8,955 / 3,170 | 65% |
| 19 | Compare two contracts | 3 / 3 | 1,471 / 1,092 | 792 / 631 | 117,158 / 7,234 | 11,289 / 4,609 | 59% |
| 20 | Nightly job crash | 4 / 5 | 2,083 / 1,952 | 522 / 353 | 163,799 / 14,888 | 12,883 / 4,461 | 65% |
| 21 | Subscriptions in a bank file | 3 / 4 | 2,189 / 1,224 | 572 / 432 | 127,068 / 9,497 | 11,402 / 3,859 | 66% |
| 22 | Wrong units in carrier adapters | 7 / 7 | 2,906 / 1,883 | 856 / 659 | 321,192 / 20,455 | 23,246 / 6,201 | 73% |
| 23 | Check trip bookings | 3 / 3 | 798 / 1,644 | 691 / 371 | 142,117 / 8,107 | 11,359 / 3,904 | 66% |
| 24 | Review a pull request | 3 / 8 | 3,191 / 2,554 | 908 / 675 | 145,782 / 23,718 | 15,020 / 7,115 | 53% |
| 25 | Mark a practice test | 2 / 4 | 1,432 / 1,133 | 337 / 371 | 103,118 / 9,812 | 8,273 / 3,479 | 58% |
| 26 | Tests for the pricing rules | 5 / 5 | 2,324 / 2,599 | 1,343 / 930 | 267,288 / 15,159 | 22,403 / 8,007 | 64% |
| 27 | Advice on a noisy neighbour | 1 / 1 | 287 / 839 | 214 / 175 | 54,898 / 1,969 | 4,102 / 1,812 | 56% |
| 28 | Slow daily report | 7 / 7 | 2,420 / 2,141 | 829 / 443 | 395,496 / 20,686 | 26,340 / 5,390 | 80% |
| 29 | Blood pressure averages | 3 / 4 | 1,100 / 2,895 | 398 / 243 | 173,864 / 6,943 | 11,783 / 4,457 | 62% |
| 30 | Hotel revenue counted twice | 4 / 4 | 1,563 / 955 | 1,009 / 501 | 236,600 / 9,023 | 18,438 / 3,911 | 79% |
| 31 | Parcel status page | 6 / 3 | 4,283 / 1,865 | 2,905 / 1,269 | 369,084 / 6,637 | 37,262 / 8,542 | 77% |
| 32 | Three dinners, with allergies | 2 / 3 | 641 / 795 | 295 / 274 | 129,018 / 6,664 | 8,567 / 2,498 | 71% |
| 33 | Which reorder rule did we agree? | 7 / 1 | 3,552 / 634 | 632 / 31 | 66,438 / 1,969 | 10,034 / 887 | 91% |
| 34 | Put the agreed press rule in the file | 3 / 2 | 943 / 791 | 249 / 111 | 33,823 / 4,598 | 3,879 / 1,576 | 59% |
| 35 | What caused the checkout problem? | 4 / 2 | 1,875 / 1,813 | 463 / 174 | 49,430 / 4,720 | 6,662 / 2,919 | 56% |
| 36 | Shopping list for six | 3 / 3 | 1,022 / 1,271 | 182 / 153 | 42,184 / 7,558 | 4,041 / 2,414 | 40% |
| 37 | Same bug elsewhere in the tracker | 6 / 6 | 6,416 / 2,869 | 736 / 643 | 105,663 / 20,058 | 15,379 / 7,087 | 54% |
| 38 | Do the clocks change? | 4 / 5 | 1,562 / 2,212 | 497 / 531 | 86,343 / 15,906 | 8,364 / 5,662 | 32% |
| 39 | Parcels as a CSV file | 5 / 8 | 5,120 / 3,942 | 1,485 / 999 | 124,297 / 31,637 | 18,760 / 10,519 | 44% |
| 40 | Prices in JavaScript | 4 / 3 | 2,686 / 1,524 | 1,095 / 556 | 113,596 / 7,660 | 13,841 / 4,687 | 66% |
| 41 | Welcome message | 2 / 5 | 521 / 1,774 | 200 / 407 | 61,151 / 14,743 | 4,579 / 4,546 | 1% |
| 42 | List all changed files | 4 / 6 | 3,985 / 2,656 | 1,097 / 595 | 129,005 / 19,763 | 15,920 / 6,619 | 58% |

### Multiple-chat tests

**Two chats, the second building on the first** (the 42 tasks above)

| Chat | Codex | Calls | Input | Output | Cached read | Norm | Change |
|---|---|---:|---:|---:|---:|---:|---:|
| First chat, tasks 1–32 | without | 115 | 58,044 | 21,325 | 4,210,211 | 375,179 |  |
|  | with Blimp | 122 | 52,616 | 13,872 | 316,841 | 137,816 | 63% lower |
| Second chat, tasks 33–42, builds on the first | without | 42 | 27,682 | 6,636 | 811,930 | 101,459 |  |
|  | with Blimp | 41 | 19,486 | 4,200 | 128,612 | 46,916 | 54% lower |
| Both | without | 157 | 85,726 | 27,961 | 5,022,141 | 476,638 |  |
|  | with Blimp | 163 | 72,102 | 18,072 | 445,453 | 184,732 | 61% lower |

**Concurrent chats**

| Test | Input | Output | Cached read | Norm | Change |
|---|---:|---:|---:|---:|---:|
| 42 separate chats at the same time, one task each, without Blimp | 159,591 | 31,162 | 1,872,141 | 409,005 | |
| The same with Blimp | 75,929 | 20,730 | 599,185 | 209,539 | 49% lower |

### API cost test

The first 10 tasks in one chat, Claude Sonnet 5.6, 31 December 2026. Claude Code made the calls; the cost is what it
reports at Claude API list prices. **With Blimp the cost was 2.9x lower.**

| | Calls | Input | Output | Cached read | Cached write | Norm | Cost |
|---|---:|---:|---:|---:|---:|---:|---:|
| Without Blimp | 29 | 62 | 13,084 | 1,311,002 | 69,444 | 217,837 | $0.44 |
| With Blimp | 29 | 74 | 6,688 | 104,101 | 27,116 | 75,064 | $0.15 |

| # | Task | Without Blimp | With Blimp |
|---:|---|---:|---:|
| 1 | Worst lanes in a parquet file | 9.3¢ | 2.1¢ |
| 2 | Questions on a PDF contract | 4.5¢ | 1.8¢ |
| 3 | Outage in a log | 7.4¢ | 2.2¢ |
| 4 | Summary of a Word file | 3.9¢ | 2.0¢ |
| 5 | Fix a failing test | 3.1¢ | 1.0¢ |
| 6 | Read a screenshot | 1.5¢ | 0.7¢ |
| 7 | No-show rates from JSON | 3.8¢ | 1.2¢ |
| 8 | New service rule on a CSV | 3.9¢ | 1.3¢ |
| 9 | Add a sheet to a workbook | 5.2¢ | 1.8¢ |
| 10 | Back to the screenshot | 2.4¢ | 1.2¢ |

### LongMemEval and LoCoMo

Claude Opus 5.6 answered at medium effort with Blimp 0.2.105. Claude Haiku 5.5 graded every answer.
For LongMemEval-S, we used Haiku with thinking enabled in place of the official GPT-4o judge.

| Benchmark | Questions | Correct | Score | Median latency | p95 latency |
|---|---:|---:|---:|---:|---:|
| LongMemEval-S | 500 | 490 | 98.0% | 9.8 s | 19.0 s |
| LoCoMo | 1,986 | 1,840 | 92.6% | 5.7 s | 16.8 s |

**LongMemEval-S by question type**

| Type | Questions | Correct | Score |
|---|---:|---:|---:|
| Single session, user | 64 | 64 | 100.0% |
| Abstention | 30 | 30 | 100.0% |
| Knowledge update | 72 | 71 | 98.6% |
| Temporal reasoning | 127 | 125 | 98.4% |
| Multiple sessions | 121 | 118 | 97.5% |
| Single session, assistant | 56 | 54 | 96.4% |
| Single session, preference | 30 | 28 | 93.3% |

**LoCoMo by question type**

| Type | Questions | Correct | Score |
|---|---:|---:|---:|
| Adversarial (not in the conversation) | 446 | 432 | 96.9% |
| Single-hop | 841 | 797 | 94.8% |
| Open-domain | 96 | 88 | 91.7% |
| Temporal | 321 | 289 | 90.0% |
| Multi-hop | 282 | 234 | 83.0% |

Excluding adversarial questions, Blimp scored 1,408 out of 1,540 (91.4%).

## Privacy

- **On your machine:** your memories and diagnostics.
- **To the model:** Claude or OpenAI gets your current message, the previous reply and relevant memories.
- **To Blimp:** usage counts (sessions, calls, models, tokens, response times), never prompts or answers.

## Command reference

For **0.2.105**. `blimp --help` lists the commands and `blimp COMMAND --help` a command's options.
Add `--dry` to login, logout, install, connect, disconnect, account, settings NAME VALUE, update or uninstall
to see what it would change.

### Account and installation

| Command | What it does |
|---|---|
| `blimp login` | Sign in with your account token. Automation can set `BLIMP_ACCOUNT_TOKEN`; `--token TOKEN` also works but can end up in your shell history. |
| `blimp logout` | Sign out. Memory pauses until the next login; nothing is deleted. |
| `blimp account` | Show your plan. A month that is due is paid now; `--dry` only says so. |
| `blimp account --referral` | Print your referral link and its results. |
| `blimp install` | Set up memory on this computer and start it. |
| `blimp install --cpus 4 --memory 6 --disk 80` | The same with your own sizes, in GB for memory and disk. Default: half the CPUs, 6 GB of memory (at most half) and 60% of the free disk, up to 200 GB. |
| `blimp status` | What runs and is connected, your plan, versions and usage. |
| `blimp status --check` | Look for problems in the setup; the exit code is 1 when there is one. |
| `blimp status --usage` | Token use over 24 hours and seven days. `--json` is for scripts. |
| `blimp status --versions` | A link that shows the versions in use. |

### Clients and settings

| Command | What it does |
|---|---|
| `blimp connect claude codex` | Connect Claude Code, Codex or both. |
| `blimp connect anthropic openai` | Set the SDK base URLs for new terminals. |
| `blimp connect` | Turn memory back on for the clients that were disconnected. |
| `blimp connect claude --node https://memory.example.com` | Use a Blimp node on another machine. Pass its key with `--key` or `BLIMP_KEY`; `--node local` comes back to this computer. |
| `blimp disconnect codex` | Disconnect one client. |
| `blimp disconnect` | Disconnect all clients and turn memory off. Open sessions keep working, without memory. |
| `blimp api` | Print the base URLs for the Claude and OpenAI SDKs. |
| `blimp settings` | Every setting, its value and its choices. |
| `blimp settings token-line short` | The line under each reply: `on`, `off`, `long` or `short`. |
| `blimp settings memory-block off` | Stop adding memory to each prompt; the memory tools stay. `on` turns it back on. |
| `blimp settings auto-update off` | Stop installing new releases automatically. |
| `blimp settings telemetry off` | Stop sending usage counts. |
| `blimp settings model list` | The models each agent can use. `blimp settings model claude MODEL_ID` sets one, `blimp settings model reset` restores the defaults. |

### Uninstall

```sh
blimp uninstall --dry
```

- **uninstall** lists what it removes and keeps, asks once, then disconnects every client,
  stops Blimp and its VM (or WSL distribution) and removes Blimp's autostart, programs,
  models, logs and account token. **Your memory is never deleted**: it stays on the VM's
  disk (or in the data folder the last line names) and a reinstall picks it up.
- Then run `npm uninstall -g blimpdata`.

### Updates

| Command and example | Behavior and options |
|---|---|
| `blimp update --dry` | Compare installed and available versions. `blimp update` replaces the launcher and the Blimp binary, refreshes connected clients, restarts Blimp and checks the gateway image. On Windows it reruns the PowerShell installer, and `--dry` lists the steps without the versions. |
| `blimp update --repair` | Reapply connected clients' settings and restart Blimp after an upgrade. |

### Troubleshooting

**Claude Code shows “Connection refused — a firewall or proxy may be blocking it (ECONNREFUSED)”**

To get back into Claude Code without Blimp:

1. Exit Claude Code and run `blimp disconnect` in your terminal. If prompted, select Claude Code.
2. Close the terminal, open a new one and run `claude`.

To reconnect Blimp, run `blimp update --repair` or `blimp install` to load the gateway.
Blimp can crash if the gateway isn’t running. Check `blimp status`,
then run `blimp connect claude` and restart Claude Code.

**Service and recall issues**

If Blimp is unavailable, check `blimp status`, then `blimp status --check`. Use
`blimp connect` after `blimp disconnect` or `blimp install` for first setup.
If `blimp status --check` reports that the running service is older than the installed package,
preview the restart, then apply it:

```sh
blimp update --repair --dry
blimp update --repair
blimp status
```

The repair reapplies connected clients’ settings and restarts Blimp, also with memory off.
Memory turned off by `blimp disconnect` stays off until you run `blimp connect`.

If recall looks wrong, check the project directory, inspect recent blocks and compare
a new query.

| Command and example | Behavior and options |
|---|---|
| `blimp logs -n 100 -f` | Print the last N log lines (default 50). `-f` or `--follow` streams new lines until interrupted. |
| `blimp context "What did we decide?" --budget 1200 --json` | Preview memory for a quoted question in the current directory. `--budget N` requests a token budget. `--json` prints structured output. |
| `blimp context --last 3 --json` | Inspect recent memory blocks. `--last N` defaults to five, also with `blimp context` alone; `--json` selects structured output. |
