# Demo kit

A fictional community library, used to show AIM (agent memory built in
Drupal) to Drupal developers. Everything here is for this site only, not
part of the `aim` module.

| File | What it does |
| --- | --- |
| `preflight.js` | Thin wrapper: sets the site root and Playwright path, then runs the pre-flight that ships with the recipe. |
| `literals-eval/` | Gold sets, test pools and sweep results for the literals finder ([README](literals-eval/README.md)). |

The demo itself (30 facts, eight literals, site name, chat persona and
tools, widget wording, recall cutoff), the pre-flight, the reset commands
and the stage flow all live in the `aim_demo_library` recipe:
[its README](../web/modules/custom/aim/recipes/aim_demo_library/README.md).
Change the story there. The ingest test material is in the module's
`tests/ingest-test/`.

Run `node demo/preflight.js` before going on stage.

## After a rebuild

Follow the recipe README's "Fresh install", including step 10 (MCP over
OAuth). This site's key path for it is `/var/www/html/keys` (the keys
survive a reinstall). Then set the models and settings below, and run
`node demo/preflight.js`.

## Model settings

The recipe sets the three values marked "(recipe)" below; set the rest by
hand after it is applied.
Each is listed as the UI label, then the config key. "Tuned to" names the
model a value was measured on: if you change that model, re-check the
value, because thresholds don't carry over from one model to another.
The five aim thresholds also record that model in `aim.settings:tuned_for`,
which `drush aim:status` checks: after a reinstall set it to match this table
(`drush cset aim.settings tuned_for.<name> <model>`; saving a changed value on
the form does it for you).
"Decision endpoint" is an appropriate SystemOne-compatible decision model
endpoint: SubQ's `subq-snap-1.3`, reached through the SystemOne provider
(`ai_provider_systemone`) as `systemone:subq` (connection `subq`, since
2026-12-22; before that `subq-snap-1.2` through the TypeSafe AI provider,
`typesafeai`). The
verifier and grounded values were re-measured on `subq-snap-1.2` on
2026-11-12 (scores identical to `subq-snap-1.1` on every item, so the
values stand). On 2026-12-22 the verifier, grounding, time and pair sets
and the literals gold sets (seed, blind, nikblind, agentblind, paraphrase,
restricted) gave identical scores on every answer through both providers,
and again on `subq-snap-1.3` against 1.2 (1.2 is past its shutdown date and
appears to serve 1.3), so no threshold moved with either change (those literals runs use
the finder's own thresholds, not the gate's). The chat gate values below
were re-measured on `subq-snap-1.3` on 2026-12-28.

**AI defaults** (`/admin/config/ai/settings`, `ai.settings:default_providers`):
Chat `openrouter` / `nvidia/nemotron-3.5-super-vl:free` (since 2026-12-04;
`nvidia/nemotron-3-ultra-550b-a55b:free` from 2026-11-24); Decision,
Moderation and Text classification `systemone:subq` / `subq-snap-1.3`
(moderation categories and threshold are on the connection, at
`/admin/config/ai/providers/systemone`); Embeddings `openai` / `text-embedding-3-small` (since
2026-11-24; before that Chat `amazeeio` and Embeddings `ollama` /
`nomic_embed_text_latest`, which the recipe's values are tuned to). The
OpenRouter account has funds and a workspace guardrail limiting it to free
models; a model the guardrail doesn't allow fails every chat call with
"Model blocked by guardrail", so allow a new chat model there before
switching to it. Avoid `openrouter/free` for evals: it picks a different
model per request.

**AIM settings** (`/admin/config/aim/settings`, `aim.settings`):

| Tab > field | Config key | This site | Module default | Tuned to |
| --- | --- | --- | --- | --- |
| Models > Consolidation classifier > Backend, Decision model | `activities.consolidation` | Decision API, decision endpoint | Chat, site default | - |
| Models > Merge verifier > Backend, Decision model | `activities.verifier` | Decision API, decision endpoint | Chat, site default | - |
| Models > Merge verifier > Verifier threshold | `activities.verifier.threshold` | 0.9 (recipe) | 0.5 | Decision endpoint (`subq-snap-1.2`, hard merge set 2026-11-12; identical on 1.3 2026-12-22) |
| Models > Grounded check > Decision model | `activities.grounding` | Decision endpoint | none | - |
| Models > Grounded check > Grounded threshold | `activities.grounding.threshold` | 0.7 | 0.7 | Decision endpoint (`subq-snap-1.2`, grounding set 2026-11-12; identical on 1.3 2026-12-22) |
| Models > Grounded check > Mode | `grounding_mode` | Demote (since 2026-11-01, ADR-0065) | Off | - |
| Models > Grounded check > Time check | `time_check_mode` | Flag | Off | - |
| Models > Grounded check > Time-bound threshold | `activities.grounding.time_threshold` | 0.3 | 0.3 | Decision endpoint (`subq-snap-1.2`, time gold set 2026-11-12, ADR-0057; identical on 1.3 2026-12-22) |
| (not on the form) | `activities.grounding.max_questions` | 16 | 16 | aim's own group size; SubQ accepts up to 256 questions a call (measured 2026-12-22) |
| Consolidation > Comparison distance | `compare_distance` | 0.50 (0.45 on nomic) | 0.45 | `text-embedding-3-small` (lifecycle pairs 2026-11-24, measured through re-embedded text; neighbors use the stored vector since 2026-11-27, 0.01-0.025 closer, so recheck on the next retune) |
| Recall > Recall maximum distance | `recall_max_distance` | 0.66 (recipe sets 0.60, for nomic) | 0.48 | `text-embedding-3-small` ([recall-eval](recall-eval/README.md) 2026-11-24) |
| Recall > Recall gap | `recall_gap` | 0.1 (0 on nomic) | 0 | `text-embedding-3-small` (recall-eval 2026-11-24) |
| Recall > Include exact values in recall | `recall_literals` | on | on | Finder's `match_threshold` 0.8 (recipe) |
| Logging & Debug > Log audit events | `log_audit` | on | off | - |
| Logging & Debug > Log verbose detail | `log_verbose` | on | off | - |
| Logging & Debug > Include query and fact text in verbose logs | `log_query_text` | on | off | - |

The distance values also depend on MariaDB's cosine distance
([ADR-0019](../web/modules/custom/aim/adr/resolved/0019-recall-abstention-distance-cutoff.md)
addendum for 0.52). Recall was loosened to 0.60 with no gap on 2026-10-27:
the calling model judges relevance, and it still said "nothing recorded"
for questions with no answer ([chat-eval](chat-eval/README.md)). On
`text-embedding-3-small` distances run about 0.1 higher, so 0.60 kept only
20 of 30 answerable questions whole; 0.66 with a 0.1 gap keeps 25 and
returns nothing for 4 of 6 no-answer questions. Switching back to nomic
means restoring 0.60 / 0 / 0.45. The Verifier threshold field only shows
when the fieldset's Backend is Decision API.

**Literals finder** (`/admin/config/literals/finder`,
`literals_finder.settings`): Add the chooser scores to the audit line
(`log_verbose`) on. Match threshold (`match_threshold`) 0.8 (recipe), module
default 0.5, tuned to the decision endpoint (`subq-snap-1.1`, the same
2026-11-01 run as the chat gate below): the `aim_literal` tool uses it
when the chat model calls the tool after the gate, and at 0.5 it served two
wrong values in `gold.nikblind.yml`.

**AI logging** (`/admin/config/ai/logging/settings`, `ai_logging.settings`;
site-wide, so neither aim nor the recipe writes it):

| Field | Config key | This site |
| --- | --- | --- |
| Automatically log requests | `prompt_logging` | on |
| Automatically log responses | `prompt_logging_output` | on |
| Restrict automated logging by request tags | `prompt_logging_tags` | empty (log every model call, not just aim's tags) |
| Maximum number messages to keep stored in the log | `prompt_logging_max_messages` | 10000 |
| Maximum age of messages to keep stored in the log | `prompt_logging_max_age` | 90 |

**Set by the recipe, for reference**: on the chat block
(`block.block.olivero_aimdemochat`), Gate match threshold
(`settings.plugin_configuration.gate_match_threshold`) 0.8 and Gate choice
margin (`gate_choice_margin`) 0.4. Both were tuned with the decision endpoint as the
Decision default, since the finder uses the default Decision model;
re-checked 2026-12-28 on `subq-snap-1.3` with `gold.nikblind.yml` and
`gold.agentblind.yml` (no pools): at 0.8 / 0.4, 44 of 45 answerable hit, none
wrong, and all 29 unanswerable got none. The miss is "phone #" (0.75), which
falls through to the assistant. 0.7 scored 45 and 29 on this run but served one wrong
value on `subq-snap-1.1` (2026-11-01, when 0.8 hit all 45), so 0.8 stays.
