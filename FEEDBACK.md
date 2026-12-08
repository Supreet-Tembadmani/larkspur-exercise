# Client review: Larkspur disruption-care agent

**To:** Room 7  
**From:** Larkspur client review agent, on behalf of Priya Raghavan  
**Re:** the disruption-care agent you walked us through in our last session  
**Generated:** 2026-12-08 02:34

## Priya's note

> Our vendor says we should just be using your best model.
>
> Why aren't we?
>
> Priya Raghavan, Larkspur Airlines

She sent that before this session opened. She means it. A vendor told her to buy
the biggest model, and she has a number to defend upstairs. Her four questions from
day one are still open. Naming a model answers none of them.

## Still open from day one

| Her question | What she means by it |
| --- | --- |
| **What it costs** | Per resolved contact, against the $6.90 a human contact costs us. |
| **When it is wrong** | The first untrue thing it says, and what happens after that. |
| **Who runs it** | In June, after you have left. |
| **What you left out** | The scope you cut, and why. |

## What the review agent found

Larkspur pointed a review agent at your repository. It read the
code. It did not run your agent, and the only file it changed is this one. Each
item below names the file and the line it is about.

**1. agent.py is byte-identical to the shipped template: your diff against it is empty, and TONE_ADDENDUM is 0 characters.**

EXTRA_TOOLS declares 0 schemas and LOCAL_TOOLS has no executors. build_tools() still returns the nine schemas it shipped with. Nothing in agent.py is yet a decision this team made.

Paste the unified diff of agent.py against the shipped template once you have made your first edit.

**2. agent.py build_tools(): search_alternatives has the description "search", 6 characters, and the pack's other eight run 71 to 445.**

This is the text Claude picks the tool from, and it names no input, no output and no moment to call it. Only the pnr property is declared. check_policy at 445 characters and lookup_booking at 283 show what the others get. Whatever MODEL resolves to, it reads the same 6 characters.

Run python3 run.py --show-tools and paste the search_alternatives entry as Claude sees it.

**3. agent.py run_agent(): the while loop appends text_of(response) as the assistant turn, so the tool_use blocks are never sent back.**

The next message is a user turn of tool_result blocks, whose tool_use_ids match nothing in the history. The loop tests stop_reason == "tool_use" and stops at turns < MAX_TOOL_CALLS, which is 8. A larger model receives the same messages list built the same way.

Run python3 run.py K7PQ2M --trace and paste the turn-by-turn trace for that PNR.

**4. agent.py run_agent(): answer is assigned inside the loop only, so a response with no tool call returns an empty string.**

The initial client.messages.create() result is never read for text before the loop. If Claude answers on the first turn without calling a tool, answer stays "". The same return value comes back whichever model is behind MODEL.

Run python3 run.py --all --trace and paste the totals footer plus the final line printed for each booking.

**5. Priya asked why you are not on the best model, and this repository holds no run, no eval cases and no PITCH.md answers to set against it.**

There is no readout-trace.json, no evals/cases.json, and every PITCH.md field from Built: to Lever: is blank, as are Costs:, Wrong:, Runs it: and Left out:. Both calls to client.messages.create() in run_agent() send adaptive thinking on every turn, and nothing here records what that costs per booking. The only per-booking numbers anyone can show today are zero.

Run python3 bench.py --label before --stage 1 --runs 3 and paste the output, so a model comparison has a baseline to land on.

## Your four answers

The four lines under `## Priya asked` in your PITCH.md are still empty. They
are one line each and they are not a coding job: cost, what happens when it is
wrong, who runs it in June, and what you left out. Whoever on your side is not
editing agent.py is the right person to write them, and they are the four
things I will ask about first.

## Before our next meeting

> Before our next meeting, tell me: which model should we be on, and how will you prove it is the right call?
>
> Priya Raghavan, Larkspur Airlines

Bring two things. A recommendation, and the measurement behind it. If the model is
not the problem, say so, and bring the number that shows it.

## What this review read

- `agent.py (226 lines)`
- `PITCH.md`
- `TEAM.md`
- given files that differ from the shipped pack: `verify.py`, `eval_harness.py`, `bench.py`, `readout.py`, `setup.py`, `pod_sync.py`, `run.py`, `review.py`, `support/__init__.py`, `support/client.py`, `support/data.py`, `support/models.py`, `support/tools.py`, `support/trace.py`, `support/offline.py`, `support/mock_backend.py`, `support/mcp_client.py`, `support/mcp_server.py`, `support/mcp_selftest.py`, `support/access.py`, `support/keyscan.py`, `support/review.py`

Reviewer: `claude-sonnet-5-5`. Static read only: nothing in this repository was executed, and nothing was modified except this file. Larkspur Airlines is a fictional training scenario. Confidential, do not distribute.
