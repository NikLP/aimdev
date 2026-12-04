# Chat eval: multi-turn recall modes

`scenarios.yml` holds 10 short conversations against the `aim_demo_library`
facts and literals, for `drush aim:chatbot-converse` (aim_chatbot). Modes,
overridden for the eval process only: `forced` (recall has `require_usage`,
as shipped until 2026-10-22), `free` (`require_usage` off, shipped since), `context` (off, plus
`AimChatbotRecallContextSubscriber` recalling in code each turn and the
persona's "recall first" sentence dropped).

Run: `ddev drush aim:chatbot-converse /var/www/html/demo/chat-eval/scenarios.yml --repeat=2 --dump=/var/www/html/demo/chat-eval/results.json`
(`--modes`, `--only` to narrow).

## 2026-12-04: "one exact value per call" wording (free mode, 1 run, 24 turns)

After `aim_recall`'s description, its empty reply and the MCP server
instructions started saying each recall finds at most one exact value.
Run one scenario at a time (`--only`) with 45 s between them: the whole
file at once trips OpenRouter's free-tier rate limit.

| Chat model | Turns ok | Median time |
| --- | --- | --- |
| `openrouter/free` (a different model per request) | 21/24 | 4.9 s |
| `nvidia/nemotron-3.5-super-vl:free`, the 3 misses re-run | 23/24 | - |

All three literal turns gave the right value. The misses on the router were
broad questions (events, kids this week, services); the named model passed
the last two, and "Any upcoming events?" is still the known ranking miss.
The two-value question itself ("What are the reservations number and the
accounts number?", not in `scenarios.yml`) gave both numbers in the demo
chatbot (8/8, 2026-11-29), Site Agent and a claude.ai MCP client.

An earlier run the same day failed every recall: the `tool` module update
of 2026-12-03 left stale cached tool definitions (`MethodSignature::$normalizesResult`
"must not be accessed before initialization") until `drush cr`. The
assistant then answered "not recorded", not an error.

## 2026-11-17: finder inside recall (free mode, 1 run, 24 turns)

After `aim_recall` started returning exact values through the finder
(aim's ADR-0061 addendum). Run as uid 1, then as `demo-user` (uid 2, a
plain authenticated member, from a copy with `as: 2`).

| | Turns ok | Calls per turn (hosted chat / decision / embeddings) | Median time |
| --- | --- | --- | --- |
| 2026-10-27, 0.60 cutoff | 46/48 | 1.96 / 0 / 0.21 | 2.9 s |
| 2026-11-17, uid 1 | 23/24 | 1.96 / 1.0 / 1.0 | 3.9 s |
| 2026-11-17, member | 23/24 | about the same, 4.0 calls in all | 3.4 s |

No restricted literal value (`staff_line`, `my_account`,
`private_page_link`, `site_name`) appeared in a member reply. The library's
name does, but from the persona's system prompt, not the restricted
`site_name` literal.

All three literal turns (`main_phone` twice, the meeting-room line) gave the
right value. The one miss is "Any upcoming events?", the known ranking miss.
The finder adds one decision call per recall and no hosted chat calls; the
embeddings count is higher because the earlier run's second pass hit cached
query embeddings. Mean time (5.3 s) is skewed by amazeeio `/model/info`
timeouts during the run (three turns over 11 s), so the median is the fair
figure. Raw replies: `results-2026-11-17.json`, `results-2026-11-17-member.json`.

## 2026-10-27: loose recall cutoff (free mode, 2 runs each, 48 turns)

Six scenarios added for broad and no-answer questions (from
[recall-eval](../recall-eval/README.md)). Run as uid 1, so every scope.

| `recall_max_distance` / `recall_gap` | Turns ok | Mean time per turn |
| --- | --- | --- |
| 0.52 / 0.1 | 45/48 (46 after a judge fix) | 3.2 s |
| 0.60 / 0 | 46/48 | 3.0 s |

No worse with the looser cutoff, and the model still said it had nothing
recorded for parking and a cafe. "Any upcoming events?" failed every run at
both settings: a ranking miss, not a cutoff one. The six events-calendar
project facts rank first, Baby Rhyme Time ranks past the tool's 10-result
limit, and the model gives the book sale and the calendar launch. The other
wrong answer was a judge miss ("There isn't a password", now accepted). Raw
replies: `results-2026-10-27-052.json`, `results-2026-10-27-060.json`.

## 2026-10-22 (amazeeio claude-5-sonnet, 2 runs each, 36 turns)

| Mode | Turns ok | Out of loops | Mean time per turn |
| --- | --- | --- | --- |
| forced | 32/36 | 3 | 6.3 s |
| free | 36/36 | 0 | 3.6 s |
| context | 35/36 | 0 | 2.3 s |

Counts corrected for one judge miss: the Wi-Fi replies said "you don't need
a password" (now accepted by `scenarios.yml`). Failures:

- forced: every phone question ran out of loops (3 of 4), as on the test
  site; one "what number do I call to book it?" rambled without a number.
- context: once gave the main phone instead of the reservations phone for
  booking a room (a literal choice, not recall).

`free` did not reproduce the old Wi-Fi 0/5 (`aim_chatbot` CLAUDE.md): with
this model it recalled every time. Raw replies: `results-2026-10-22.json`.

## First labeled sessions (2026-10-14/15)

`2026-10-snapshots/` holds the first chat review, moved here from the
`aim` module's `eval/` (it is this site's data): `MEMORY-SNAPSHOT.md`, what
the assistant could draw on then (includes restricted literals), and
`REVIEW-QUEUE.md`, the verdicts on the first real chat sessions, judged
against it. One-off; for live review use the AI Logging threads screen.
