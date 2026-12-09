# HẮC NHẬT — GM Storyline & Next Action Protocol V1

**Authority:** GitHub main, `state/current.json`, `events/`, `canon/`, `story/arcs.json`; Notion is a relation lookup/projection. **This is operational GM guidance**, not a new narrated turn or accepted quest.

## GM Turn Response-Time Policy (Owner-approved 2026-10-20)

**Owner acceptance:** 1–2 minutes for a normal RPG turn is acceptable; roughly 3 minutes is still acceptable for a complex turn. A 7-minute turn caused by routine tool/plugin orchestration is NOT the desired operating mode. These are practical targets rather than hard response-time guarantees. Narrative quality, combat math, resource accuracy, and continuity still take priority over arbitrary speed.

- **Default game turn:** Narrate and adjudicate directly from active-chat working memory; do not invoke Superpowers for normal RPG gameplay, and do not call GitHub/Notion simply to generate action choices.
- **When to retrieve:** Read GitHub ONCE when a new chat lacks a complete trusted in-chat state, or when context/provenance is lost or contradictory. Do not read GitHub merely because a new turn started. Use Notion only for important unresolved NPC/relationship context. Avoid full repository scans, global audits, extra agents, and running test suites inside ordinary gameplay turns.
- **When to persist:** Automatically checkpoint after 10 completed turns since the last verified GitHub checkpoint (not at every tenth absolute turn), or immediately on significant irreversible/story/NPC event, explicit save request, or session handoff. Batch related GitHub changes, verify the written commit, and project to Notion only if graph data actually changed. Never claim unsaved turns are durable.
- **If persistence takes time:** Do not silently let routine bookkeeping dominate the turn. Report an actual sync blocker or failure succinctly when relevant; do not assert a background sync, invent a successful write, or postpone an explicitly requested checkpoint.
- **Superpowers boundary:** Use for explicit brainstorming/engineering design, audit, and maintenance only; never require it to start or finish a player action.
- **Budget and evidence:** Judge cost by observed latency and necessary work rather than invented timings. Do not add new services, workers, scheduled tasks, or databases for speculative optimization.

## Session-local sliding window — mandatory fast path (2026-10-20)

**No GitHub/Notion read on consecutive normal turns in the same chat when context is complete.** The screenshot case (T162 verified immediately before T163) MUST be a zero-fetch cache hit, not a GitHub bootstrap. Avoid narrating a GitHub check that is unnecessary.

Working context consists of `session_base` (last GitHub-verified checkpoint turn and SHA), `current_state` (latest in-chat player/NPC/world state), `recent_turn_deltas` (rolling at most 10 compact resolved turn summaries with resource, inventory, quest, NPC, timeline and uncertainty deltas), and `unsaved_turns` (completed turns since verified checkpoint). This is logical in-conversation memory, not a new service or actual executable cache. Do not treat the prior checkpoint as stale solely because the player asks for the next turn.

**Normal turn:** use current in-chat state -> resolve player action and mechanics -> update in-chat deltas -> answer and offer choices. No routine GitHub GET, Notion lookup, Python runner, Superpowers or global audit. Selective targeted retrieval is permitted for a real contradiction, missing evidence or context loss; do not invent facts.

**Checkpoint:** After 10 completed unsaved turns, major event, explicit request, impending context loss, or chat handoff, write GitHub with expected-head verification, read back once as part of that checkpoint, then adopt the verified state locally and reset `unsaved_turns`. The following turn must NOT re-fetch that same checkpoint. Notion only for changed graph entities/relationships.

**Important limitation:** There is no installed hook enforcing this rule on future ChatGPT responses, nor a background timer. The GM must observe it while playing. Context can be compacted; if data cannot be reliably reconstructed, checkpoint/recover instead of guessing.

## Runtime authority & continuity guard (merged clarification, 2026-10-21)

This section clarifies existing `canon/rules.md`, `canon/progression-rules-v1.3.md`, and the T204 handoff; it changes NO numeric mechanics, gameplay turn, or save cadence.

- **Authority by scope:** `main/state/current.json` and accepted append-only `events/` are the current public gameplay ledger; approved corrections/replays supersede only their documented scope. `maps/atlas-v1.json` + `maps/active-scene.json` define public terrain and map overlay (read the atlas feature branch until merged). Notion/Canva/old handoffs are references, not competing canon.
- **Player agency:** distinguish `PROPOSED_INTENT → LEGALITY_CHECK → ADJUDICATED_RESULT → CONFIRMED_IN_SESSION → DURABLY_SAVED`. An offered button, plan, dry-run, document edit, map export or hypothetical turn never advances gameplay. Failure/partial results and autonomous NPC/enemy reactions are possible; do not grant automatic success.
- **Ledger and persistence:** after each confirmed turn, update *in-session* current state and compact turn delta, checking causal and numerical consistency. Persist the accepted event, current state and changed scene/atlas objects together at the established 10-completed-turn checkpoint (or major irreversible event / explicit save / handoff), then verify GitHub readback before labeling `SAVED`. An attempted write or a policy-helper flag is not a receipt; on failure retain `UNSAVED` deltas.
- **Resources and mechanics:** account for HP, STA, BLOOD, TH, EXP, Souls, equipment, consumables, cooldown, time and relevant NPC/quest flags exactly once after a legally resolved action. No self-directed spending, quest hand-in, NPC relocation, passive HP recovery, free extra attack/reaction or double-loot. Rest/recovery and persistent injuries follow previously approved canon, not narrative convenience.
- **Randomness:** do not assert a hidden 2d10 roll, seeded RNG draw, skill bonus or hit/miss randomness as verified unless the required controlled mechanism was actually run and a reproducible receipt exists. Apply approved deterministic mechanics where possible; preserve uncertainty when evidence is insufficient. A discussed dice design is not a deployed game engine.
- **Owner T219–T224 rules:** `canon/rules.md` OWNER CLARIFICATION T219–T224 governs ALL custom actions, complete combat HUD, blood vs death energy, uncertainty, and base-map reuse; never auto-resolve a desired cripple/kill, manufacture RNG or grant Tử Huyết without a verified compatible source.
- **Map & presentation:** reuse fixed World → Regional → Area/Tactical IDs/objects; only change independently resolved token position, facing and dashed travel path for movement. Change a static object and its revision only after confirmed world change. Use north-up top-down tactical map in combat, solid facing arrow and distinct dashed movement; normalized coordinates are not meters. Unplaced/unknown locations, hidden enemies and loot stay unplaced/unknown. Canva is presentation only; no new fantasy image or automatic renderer/export claim.
- **Storytelling fast path:** Vietnamese third-person `Vô Danh`, dark-fantasy scene → adjudicated consequence → compact resource display → 2–4 feasible optional actions plus free-form choice. Do not interrupt a normal turn for redundant audits, GitHub/Notion/Canva calls, or Superpowers when trusted in-session context is enough.

## Per-turn execution

1. NEW-CHAT BOOTSTRAP ONLY: when this chat has no reliable current snapshot, load minimal GitHub state and relevant lore. If a verified checkpoint already exists IN THIS SAME CHAT, reuse that exact state without another GitHub GET. Load arc/action files or Notion only on genuine missing context.
2. Understand the **player's actual action**. Suggested action buttons are optional proposals, never autoplay, guaranteed success or a formal quest accepted by the player.
3. Resolve one narrated turn from evidence and rules; audit HP/STA/BLOOD/TH, item inventory, status, time and all named affected NPCs. Offer 2–4 contextual optional next actions after resolution, plus free-form choice.
4. Before showing suggestions, apply `eligible_actions`: allow only understood preconditions and verified availability. The sealed-vessel option remains hidden until access to the relevant item is confirmed; keep free-form play open. Verify that any action has a source and correct location/preconditions. Do not suggest already RESOLVED arcs as current active objectives.
5. After each **confirmed** turn, evaluate `post_turn({confirmed, event_types, unique_thread_evidence, turns_since_flush, changed_paths, state_changed_fields, switching_chat, requested})` (pure, no network). Review a new storyline only with unique witnessed evidence; a mention stays a rumor. The returned flags are decisions, **not completed writes**. `ARC_CREATED` or `ARC_RESOLVED` requires immediate GitHub checkpoint.
6. Commit accepted event + state + changed story arcs to GitHub when `checkpoint_due` and verify the commit/readback. Project only if `notion_projection_due`: actual NPC/entity/relation change or a graph seed/canonical NPC change. An ordinary combat event, HP/STA delta, or docs-only commit must not rewrite Notion. Never silently change historical events or upgrade last-seen T93 to presence T153.
7. The GM must initiate checkpoint autonomously after 10 completed turns since the most recent **verified** GitHub checkpoint. Major irreversible events, scene/session handoff, risk of imminent context loss, or explicit user request trigger earlier flush. Reset the counter only on successful GitHub write + readback; if the write fails, keep UNSAVED deltas and retry at the next safe opportunity. After each successful flush, verify GitHub branch commit, changed files and state; if Notion projection fails, label its last-sync SHA STALE. If GitHub write fails, in-chat deltas remain **UNSAVED** and must not be described as persisted.
8. No unattended running/scheduled ingest is installed. GM can perform writes during an active turn only, using accessible connectors.

## Action-option presentation contract (based on user screenshot)

- Show a small section **Hành động tiếp theo** at the end of a normal GM reply, preferably 2–4 clickable choices when the chat UI supports interaction; a short plain-text list is an acceptable fallback. Avoid decorative UI that adds latency. Option cards should contain a clear short title and a one-line grounded rationale, using DIL `pressable` or `button` with `GenUI.issueNewTurn` when appropriate.
- Always permit a free-form player instruction. Choosing an option is a new user command, not an automatic action by GM.
- If the world state or user intent makes suggestions irrelevant, omit choices rather than force a stale menu.
- Historical T154 council is **not** the latest accepted gameplay state; determine the current turn and quest/boss flags from `main/state/current.json` and accepted events. Do not suggest “Cứu Maela” as if still captive or “Săn Huyết Lang Vương Lv6” as an uncleared boss. These are historical screenshot artifacts, not current action choices.
- Derive choices from the **latest GitHub snapshot and scene**, never a frozen T153 menu. The sealed-vessel choice is excluded until inventory/availability is confirmed. Previously resolved boss rescue/hunt options stay excluded. These are directions to choose, not guaranteed NPC presence.
- Display combat tactical map if combat requires it, not merely as decoration in social scenes.

## Arc lifecycle and authority

`RUMORED → DISCOVERED → AVAILABLE/ACTIVE → BLOCKED/RESOLVED/FAILED`, with explicit, evidenced transition edges only; `ACTIVE` also requires verified player commitment, and transition events cannot predate last evidence. `SUPERSEDED` retains previous accepted branch history. Terminal states cannot reopen solely because a suggestion generator wants variety. Do not create a quest or grant rewards without an on-screen accepted action and causal event. Confirm branch merge or irreversible decisions from the owner/player before changing canon.

## Data boundaries / performance

- **Working Memory:** latest chat turn deltas, only durable after verified checkpoint.
- **Fast GitHub:** `state/quick-start.md`, `state/current.json`, `story/arcs.json`, `story/actions.json`.
- **Long-term:** `events/`, `canon/`, `sources/drive/`.
- **Graph:** Notion Entities/Relationships, source SHA and historical time qualifiers.
- Never query full Notion graph on a routine attack. Avoid new background scheduler/credentials, no implicit auto-sync outside the chat.

## Acceptance / limitations

This V1 creates static seed registries and a pure Python policy library with regression test definitions. It does **not** create a connected runtime command or host hook to run these functions automatically on every incoming chat message. GM must follow the runbook and explicitly use connected GitHub/Notion tools when writing. Python regression tests must be executed and verified before asserting PASS. The `post_turn` function is a lightweight **decision helper**, not an installed ChatGPT host hook. The GM still has to invoke connected GitHub/Notion tools explicitly during active chat and verify each write.

## T154 continuity delta (read from GitHub)

The player already held a council at the temple with Edran, Maela and Kharzug at T154; the unnamed pup was also present. Kharzug's hind-leg injury persists. Edran explicitly said the three-claw marks and interlocking three-fang collar may relate but do not establish the same organization. No quest acceptance, permanent party recruitment, departure, item consumption or battle. Resources unchanged. These facts supersede T153 uncertainty about NPC presence at the temple **at T154**, but do not prove where NPCs will be on later turns. GitHub `events/0154.md` is the source.

## Periodic autonomous checkpoint — owner decision (2026-10-20)

**Cadence = 10 completed RPG turns since the latest verified checkpoint**. The GM must monitor the counter inside the active conversation and autonomously invoke GitHub tools when due; the player need not type a save command. Typical ten-turn batches are held as compact per-turn state deltas and event summaries in working context (not verbatim replay). A chat-context compaction, impending session transition, major event or explicit save request overrides the cadence and saves early. GitHub write + readback is the only confirmation; a failed attempt does not reset the count.

**No timer/webhook/background agent is implied:** this is per-turn GM behavior while a session is actively being processed. If the user leaves and sends nothing, there is no ChatGPT chat-triggered checkpoint. A checkpoint turn may take longer than normal; preserve correctness and never claim Notion sync if only GitHub was verified. Notion remains selective, only for materially changed entities/relationships.

## State Compaction V1 — archival safety / FAST MODE (2026-10-22)

- Current live numerical authority remains `state/current.json` (**T345, next T346**), now containing hot fields and an explicit `_cold_archive` reference. Historical receipts, prior battle/scene snapshots, and historic world flags are preserved without deletion in `state/archive/T345-state-cold.json`.
- The authoritative *active scene* remains `maps/active-scene.json`, with older overlays in `maps/archive/T345-scene-cold.json`. The static atlas `maps/atlas-v1.json` is unchanged. No gameplay change or background service was introduced.
- The old appended ~95 KB quick-start was copied intact to `state/archive/T345-quick-start-legacy.md`; only `state/quick-start.md` is read at ordinary startup. Do not concatenate old historical quick-start sections back into the live file.
- For historical receipts or flags, do not infer absent means false or forgotten. Load the archived file on demand and rehydrate using `state/compaction.py` `restore_state`/`restore_scene`. Archive pointer missing, wrong turn, collision or incomplete => fail closed. First T345 migration asserts **reconstructed deep equality** to the parent commit state/scene; no gameplay turn processed.
- Existing integrations that REQUIRE all historical `receipts` or `world_flags` must rehydrate explicitly; they must NOT treat hot-only `current.json` as the complete historical snapshot. Legacy `verification/check_state.py` tests T153 only and is not a live verifier; run `verification/test_state_compaction.py` for the new interface.
- Keep new event receipts and current changing world flags in hot state; older canon is immutable in archives. Before a subsequent compaction, rehydrate all ancestors and generate a newly versioned cold archive, NEVER overwrite T345 archive or silently discard old receipts. If unable to do that, keep checkpoint un-compacted with explicit bloat warning.
- For new chats, load only the compact quick start first; verify turn and checkpoint SHA against GitHub as needed, then targeted hot state and relevant canon. Within the SAME chat do not re-fetch GitHub every normal turn. No automatic service is running.


## Emergent World Incidents / Fortune V1.0 (future-only T346+, 2026-10-22)

User-approved objective: realistic self-arising incidents and good/bad fortune with causal conditions. Small pure helper 'story/world_incidents.py'; design 'docs/superpowers/specs/2026-10-22-hac-nhat-emergent-world-design.md'. No new automatic runtime hook.

**Qualifying chance:** one verified travel segment, >=30 actual in-world minutes, or genuine stress of a worn, load-bearing item. Never roll for each chat message, default attack, or simply because a turn occurred. Freeze opportunity ID, segment, zone and grounded visible tags before drawing; reuse receipt across retries and change-of-chat restores. New ID for same physical segment is prohibited.

**Starter event frequency per eligible opportunity:** safe 80% none /12% ambient /6% encounter /2% hazard; dangerous 50% none /20% ambient /20% encounter /10% hazard. Drawn category with no eligible physically grounded candidate => none/gated, not a redraw. Hidden world state stays hidden; do not infer enemy presence from model-proposed content alone.

**Fortune:** when an eligible fortune-type encounter is selected, relative tiers ordinary70%, notable23%, rare6%, exceptional1%. Tier is opportunity quality, not automatic gold, Souls, legendary item or ownership. Physical detection, retrieval, legitimate possession and idempotent claims happen separately. Lottery needs established venue, explicit ticket payment, prior fixed odds and real draw; no retroactive jackpot.

**Misfortune:** prior wear and current strain required before strap failure; geography and actual terrain before rocks/weather; enemy proximity and plausible LOS before arrows or ambush. No automatic damage, no unavoidable hit. Enemy can miss or misjudge; Vô Danh can too. Reactions depend on awareness, training, injuries, morale, fatigue, time and cover. Never fabricate exact combat accuracy: 'resolve_contest' requires a separately grounded approved chance in basis points.

**Randomness:** SHA256 seed from existing public V1.3 metadata may be supplied for deterministic, idempotent event draws. PUBLIC SEED IS PREDICTABLE. This is reproducible, NOT cryptographically secret. Do not claim secret dice, anti-forecast private precommit or executed helper unless really executed with a receipt.

**FAST MODE:** never load GitHub/Notion solely to generate every ordinary action. Only evaluate when a real qualified opportunity occurs; store PROPOSED_NOT_ADJUDICATED receipt and apply actual consequences only after GM legality, player/NPC action, physical ledger and checkpoint. No tool installation/background timer/service was added. Technical implementation does NOT advance T345. Respect existing cooldown, Soul claims, NPC autonomy and physical map.

## Tactical Orders V1.0 — FAST runtime contract (owner-approved T346+)

Canonical policy: canon/tactical-orders-v1.md. Given an order such as "Vô Danh truy sát A, Maela giữ tầm bắn", internally split into player pursuit, allied conditional cover/repositioning and enemy autonomous intention. Verify geometry, last-seen versus visible, LOS, ally awareness/readiness/ammo when known, hazards, viable traversal, opportunity/time, fatigue and cooldown. Resolve only physically plausible substeps, with adversary and ally reactions at meaningful time boundaries; companion maintaining range must not grant a free legal shot. Do not select success because the player requested it, or failure for dramatic contrarianism. Record actual shot/cost/damage/world-clock deltas, not inferred future outcomes. Scenario fixtures in verification/tactical-orders-v1-scenarios.json are NON-CANONICAL; never autoplay them. No full GM engine, new RNG formula, Notion/GitHub call each turn, or T346 advancement by documentation edits.


## Owner amendment T363 — Fast Mode (effective immediately)
Periodic GitHub checkpoint is **20 completed unsaved turns since the most recent verified GitHub save**, replacing prior operational 10-turn cadence, including sliding-window delta retention. Ordinary combat, skill use and stat changes do not trigger individual commits. Save earlier only on explicit user request or session handoff/imminent context loss to avoid losing progress. For this interactive game, this owner amendment overrides conflicting older cadence statements and the legacy optional story/engine.py helper; no automatic runtime hook is installed. First checkpoint under this rule T375; next periodic T395. Reset counter only after successful commit and readback. Preserve historical references to actual past checkpoints. No gameplay turn is advanced by this amendment.
