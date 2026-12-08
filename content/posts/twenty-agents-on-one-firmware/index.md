---
title: "Twenty Agents, One Firmware: What a Day of Parallel AI Fixes Actually Shipped"
date: 2026-12-08
draft: false
tags: ["ai-agents", "esp32", "firmware"]
summary: "In one day in January, AI agents filed 114 bug issues against our ESP32 firmware and closed every one of them. None of the fix commits they cited is on main today. In October, 25 agent-written documentation PRs merged in one day, each behind a build gate. What made the difference was where the work had to land, not how many agents did it."
math: false
---

Since late 2025, much of the firmware for the Zap, Sourceful's ESP32 energy gateway, has been written by directing AI coding agents. This post covers two days of that work. On 23 January 2026 up to twenty agents ran in parallel against the firmware. On 31 October 2026 one agent ran a series of documentation passes. The counts below come from GitHub and from the prompt history. All times are UTC.

## 23 January: find everything, fix everything

At 01:21 the prompt asked for "several agents that go through the code base and create issues for each serious problem in the firmware… dont attempt to fix". Within five minutes there were 12 issues. At 09:27 came a second, harder prompt: "create 5 agents that scans this project and find as many issues as possible, create github issues for each issue and tag it. study it hard!!" Between 09:28 and 09:35, issues #95 to #196 appeared: 102 issues in seven minutes, every one labelled `bug`, with the severity in the title.

| Severity in title | Issues (scans 1 + 2) |
|---|---|
| CRITICAL | 9 |
| HIGH | 17 |
| MEDIUM | 51 |
| LOW | 37 |
| **Total** | **114** |

At 10:06 five fixer agents started in git worktrees (separate checkouts of one repository, so parallel agents do not overwrite each other's files), told not to touch `main`. Everything was to merge into a branch called `tests`.

At 15:08 the prompt read: "i see 0 progresss on github, is everything being pushed???" One of the sessions had just offered to "launch new agents to fix the remaining ~60 issues". The agents were busy in their own worktrees, but GitHub had no new commits and no closed issues. At 15:37 the request was twenty agents: "work in git tree, merge into the tests branch whne done. keep me uppdated about each agent". At 17:25 they were asked to check which issues they had resolved and close those.

![Step chart of open agent-filed issues on 23 January 2026: 12 open from 01:25 until 08:40, about 100 from 09:35 to 17:28, then down to 4 by 18:24 and 0 by 19:14, and 4 new at 19:43](open-issues-jan-23.svg)
*Open agent-filed issues through the day. The first 12 were closed that morning. Two of the next 102 were closed within a minute as false positives, 96 between 17:28 and 18:24, and the last four by 19:14. At 19:43 a review pass opened four new ones.*

By 19:14 all 114 were closed. At 19:40 came a request for review: "go through all the recently closed issues… check that the solutions (in the tests branch) are actually solid, if not, open a new ticket". It filed four "Fix incomplete" issues (#197 to #200). At 19:59 the next prompt read: "this branch seems very broken, please run get_idf and try idf.py build and fix the issues". At 20:44 the branch was abandoned: "checkout to main, and create a memory branch from main. i dont want to use this branch anymore (dotn delete it!)".

## Closed did not mean merged

The close comments read like a normal day's work: "Fixed in commit d3cfcee4 - replaced ESP_ERROR_CHECK with proper error handling". They cite 31 commit hashes. Each was checked against `main` as of December 2026, using GitHub's compare API, and all 31 are `diverged`, which means none is an ancestor of `main`. The `tests` branch no longer exists.

One check by content rather than hash: issue #95 said `ESP_ERROR_CHECK` in the Wi-Fi manager aborts the firmware on recoverable errors. Its fix commit replaced the calls in `startSta()` and `connectToWiFi()`. On `main` those calls stayed until 19 August, when a colleague's separate fix removed them; the eight in `init()` are still there. The same day a backlog cleanup closed the four review follow-ups. One triage note says it plainly: "Fix exists on the old tests branch (4787549e) but never reached main." GitHub no longer resolves that hash.

The findings were also noisier than their severity labels suggest. Issue #144, MEDIUM, said the CRC function "relies on coincidental operator precedence". The fix that closed it:

```cpp
// components/p1_data_reader/decoding/dlms_decoder.cpp, commit 20fa2022
-    return (~crc << 8) | (~crc >> 8 & 0xff);
+    return (~crc << 8) | ((~crc >> 8) & 0xff);
```

In C++, `>>` binds tighter than `&`, so the two lines compute the same value. That is a style change, not a MEDIUM bug. Two other issues, #156 and #190, were closed within a minute of being filed, with notes such as "Upon re-review, DeviceManager correctly uses std::shared_ptr". So the agents could tell a weak finding from a real one on a second look. The scan prompt asked for volume, and that is what it got.

## One planned change did reach main that day

That evening one problem from the morning's list, heap pressure from separate per-type message pools, was worked the slow way: a plan first, an estimate of what it would save, a rejected first naming style, and unit tests. One agent implemented it. It was committed at 22:57 as "feat: unified message system for MQTT outbound data" and reached `main` just after midnight. The commit message estimates the pools went from about 20 KB to about 6.6 KB. Twenty-eight files changed, and about 800 of the 1,880 added lines were unit tests. The commits cited as fixes for the 114 issues never did ([why the largest free block matters on this chip](/posts/esp32-largest-free-block/)).

## A loop stops when the agent says it is done

Just after midnight the Ralph Wiggum plugin was installed for the repo. Ralph is [Geoffrey Huntley's technique](https://ghuntley.com/ralph/): feed the same prompt to an agent in a loop, each pass with a fresh context, until the code converges on a spec. [Thoughtworks](https://www.thoughtworks.com/en-us/radar/techniques/ralph-loop) has it in the "Assess" ring and notes its "significant token cost". Getting the plugin to load took from 00:15 to 01:47 and more than a dozen restarted sessions ("Unknown skill: ralph", "still cant use /ralph-wiggum"). Once it ran, it and later other loop and swarm setups took open-ended jobs with `--max-iterations 200`: map every stack path that could crash, add comments everywhere. Two comment jobs left a trace in git, and the plugin's end is in the prompt history:

- **14 February, "tidy-fw".** The prompt was "dont modify any logic or code". PR #213 touched 285 files, +12,348 / −5,654 lines. The first commit did not compile. The new block comments quoted wildcard routes, and the `*/` inside `/api/devices/*/registers/*` closed the comment early. The fix came about six hours later as its own commit, `{*}` instead of `*`. The reply to the first result was one word: "sloppy...".
- **23 March, "comments".** "production grade when it comes to comments. dont overcomment, dont undercomment." The agent replaced multi-line doc comments with one-liners such as `/// Append a diagnostic report object to jb (chaining-friendly).` Told to revert everything and start over, it removed blocks again. A week later the repo's first `CLAUDE.md` included the line "Never remove @brief/@param/@return doxygen documentation blocks".
- **10 April.** The plugin's stop hook kept failing with `.claude/plugins/ralph-wiggum/hooks/stop-hook.sh: No such file or directory`. The plugin was removed.

The plugin's loop "continues until Claude outputs the completion promise or reaches the iteration limit" ([plugin page](https://claude.com/plugins/ralph-loop)). It stops when the agent says it is done. Nothing in that setup checks the result against the build or a device.

## 31 October: same tool, different gate

By October the repository had a written definition of done. From its `CLAUDE.md`: run the repository's gate script (host tests, HIL tool tests, seven firmware builds), test the image on a real Zap on the test rig, merge through a PR only after both pass, and "Unmerged is not the same as finished." ([The rig is its own post](/posts/tests-that-run-on-the-chip/).)

At 13:35 the agent got one goal: make every doc in the repo match the code, short, no guesses or assumptions, several rounds if needed, push each time. Between 13:59 and 21:52, 25 PRs merged (#494 to #518). Every one has a Gate section with the gate script's summary ending in `exit 0`. Seven of them changed comment text inside source files, and those also flashed the test Zap and reported what the device showed: firmware version, 8/8 devices connected, data timestamps advancing, no panic in the serial log.

![Bar chart, log scale, of lines changed in each of the 25 documentation PRs merged on 31 October 2026: 1,567 in #494, 408 in #501, and from #504 on mostly under 25](docs-passes.svg)
*Lines added plus removed per PR, log scale, 2,970 in total. #494 synced 25 docs. #501 extended the pass to comments, Kconfig help and docstrings in 54 files. From #504 on, every PR but #506 (56 lines) changed 2 to 24 lines.*

The curve converges, but slowly, and the PR bodies show why. #502 fixed five false statements found by "the final full check after #501". The next pass, #503, found 14 more. #504 found one false statement "in a line added in #503", and #508 found one "in a line added in #507". After #516 found one false statement, #517 found six. Every pass that writes text also writes new claims to check. At 21:35 it was asked why it needed so many rounds and told to run the last one and wrap up. #518 calls itself "Last round": it fixed one false statement and left the edge cases the checks mentioned as they are.

| | 23 January | 31 October |
|---|---|---|
| Prompt | find as many issues as possible | make every doc match the code, no guesses |
| Agents | 5, then 20, in parallel | one session, passes in sequence |
| Target | a side branch | `main`, through PRs |
| Gate before merge | none; the branch did not build at 19:59 | green gate script in every PR, plus the test Zap for 7 |
| Reached `main` | 0 of 31 cited fix commits | 25 of 25 PRs |

## How others see this

- **Parallel writers are the hard case.** Anthropic reports that its multi-agent research system beat a single agent by 90.2% on its internal research eval, at about 15× the tokens of a chat. It also says "most coding tasks involve fewer truly parallelizable tasks than research" ([Anthropic](https://www.anthropic.com/engineering/multi-agent-research-system)). Cognition argued in 2025 against multi-agent builds because conflicting implicit decisions produce parts that do not fit ([Cognition](https://cognition.com/blog/dont-build-multi-agents)). In April 2026 they narrowed that: multi-agent systems "work best today when writes stay single-threaded", with extra agents contributing "intelligence rather than actions" ([Cognition](https://cognition.com/blog/multi-agents-working)). January matches the first half of that. October, one writer with independent checks, matches the second.
- **Fixes merge less than docs elsewhere too.** In a study of 33,596 agent-authored PRs on GitHub, documentation PRs merged 84% of the time and fix PRs 64%. Each failed CI check cut the odds of a merge by about 15% ([Ehsani et al., MSR '26](https://arxiv.org/html/2601.15195v1)).
- **Generated findings cost reviewer time.** curl's maintainer reported that about 20% of the project's 2025 security submissions were AI slop and about 5% were genuine, with each report taking three to four people 30 minutes to three hours ([Stenberg](https://daniel.haxx.se/blog/2025/07/14/death-by-a-thousand-slops/)). Our scan had the same shape at a smaller scale. A vendor study of 470 PRs found 1.7× as many issues in AI-co-authored PRs ([CodeRabbit](https://www.coderabbit.ai/blog/state-of-ai-vs-human-code-generation-report)). The author sells AI review, and authorship was inferred.
- **Speed is easy to misjudge.** In METR's early-2025 randomized trial, experienced developers expected AI to speed them up by 24%, still believed afterwards that it had sped them up by 20%, and were measured 19% slower ([METR](https://metr.org/blog/2025-07-10-early-2025-ai-experienced-os-dev-study/)). January's "96 closed in 56 minutes" looked like that kind of progress. DORA's 2024 report found that rising AI adoption came with an estimated 7.2% drop in delivery stability ([Google Cloud](https://cloud.google.com/blog/products/devops-sre/announcing-the-2024-dora-report)).

The part of January that followed outside advice was not what failed. [Claude Code's docs](https://code.claude.com/docs/en/worktrees) recommend a worktree per parallel session so changes do not collide, and none of our problems was a collision. Isolation kept the twenty agents out of each other's way. It also kept their work out of `main`, and nothing in the setup was built to bring it back.

## Lessons

- An issue closed against a branch that never merges is not fixed. Count what reaches `main`, not what closes.
- Asking for "as many issues as possible" gets you volume, severity labels included. Ask for findings you would act on and require a reproduction.
- Put the gate where the work lands: build, tests and a real device before merge. Then a loop or a swarm can only add work that passed.
- A pass that writes text also adds claims, so plan a last pass or a stopping point before you start.
