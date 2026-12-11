# HẮC NHẬT — Progression Rules V1.3 (Lean Implementation)

**Status: OWNER AUTHORIZED 2026-10-20.** Minimal practical update. Supersedes future loot, mastery, RNG and branch progression clauses of V1.2 when conflict exists. Historical T194 and its +24 souls correction are APPEND-ONLY, untouched. **No T195 game action performed.**

This is a narrative GM game with a small pure Python calculation helper, `story/progression.py`, not an always-running engine. The GM invokes it when needed, records receipts and updates public state at existing checkpoint cadence. Never claim automatic tool execution or a live scheduler.

## Canon and confidentiality

- GitHub public `state/current.json` is authority for revealed numeric player state and gameplay history. No hidden combat skills or unread storyline secrets should be placed in public GitHub.
- Private GM note: Notion workspace-private draft `https://app.notion.com/p/3ff864d295ce81aa8a84cc628b21ef2a`. It is a separate *reference for undisclosed GM-specific fields*, not an overwrite authority for HP/quests or a deployed secure backend. Owner can access it. Restrict link sharing, and do not promise provider-level privacy beyond draft state.
- Before future new encounters with actual hidden mechanics, prepare and save a concrete locked GM template, commit its `SHA256(domain||canonical_json||nonce)` hash in public canon BEFORE resolving consequential gameplay. Freeze template/instance data. If private storage or verification fails, do not claim hidden template was committed or manufacture ungrounded abilities. No multi-repo database, jobs, agent dispatcher or background sync.

## Soul and Encounter rules

First valid loot of unique defeated corpse/essence grants `S=ceil((2*L_reward+2)*R*D)`. L_reward is a **predeclared** threat-equivalent reward level; do NOT claim it reveals biological level. R: normal1, enhanced1.5, elite2.5, mini_boss4, boss6, world_boss12. D from `L_reward - Vô Danh level at kill`: delta<=-5 ->0.5; -4..-3 ->0.75; -2..+2 ->1; +3..+4 ->1.25; delta>=+5 ->1.5. Use `story.progression.soul_yield` for arithmetic. Formula is future-facing: do not reprice A/B T194 correction (two 12 soul claims, current balance29).

Encounter Bonus: 0%, 10%, 15%, 25% of summed eligible BASE soul claims, floored once; bonus must have a **predeclared** encounter ID and documented challenge condition. Claim after encounter has fully closed, once per encounter, and do not retroactively award to currently ongoing A/B/C legacy scene. Normal self-induced difficulty cannot inflate bonus. `encounter_bonus` only computes a number: GM enforces eligibility and records one-time encounter claim id.

Tử Huyết only from confirmed TH-bearing source. Pending rank/source-specific positives cannot be invented. A/B:0TH. C: source UNVERIFIED -> positive yield NOT AUTHORIZED. TH cap20, actual overflow dropped and explicitly receipted; BLOOD and TH remain distinct. Loot once per corpse for Soul; physical fangs/materials use separate evidence receipts, not automatically granted by Soul claim. `claim_loot` pure helper accepts registered corpse id, source-approved TH; it returns a new state and per-corpse claim. Retried ID must not pay again. Actual GitHub writes still require read-modify-write concurrency/revision checks; the helper itself is not network-atomic.

## Minimal M1: legacy Linh Cẩu C

At end T194 C remains HP100/100, ~12m at western opening of NE shed, detected player, did not attack. Old A/B corpse Soul claims already fully paid. **M1 reward-only migration** before T195 uses same-species A/B ordinary level-calibration `L_reward=5`, `rank=normal`, D1 for player Lv6, so **potential 12 souls only upon C's future confirmed first corpse loot**; NEVER immediately. Legacy Encounter Bonus0, no retrospective bonus to A/B. C's actual true level/alpha abilities/ATK/DEF remain unverified; no hidden elite powers shall be invented or claimed preregistered. Private registry draft records calibration and reveals precommit hash `78aba9f325e62df78aa662a7750609a8d16993332453c6f6f7f4d95f67388e3c` (nonce private until reveal). This commit reflects **reward-only** agreement, NOT a fully specified secret combat template.

## Skill EXP & natural level-up

Existing 13 learned skills tracked from T195, no XP backfill. One meaningful effective activation +2 Skill EXP; one valid failure +1; invalid/idle/spam0. Effectively used skills receive ONE 25% roll for bonus +5 via Public Deterministic RNG. Per-activation receipt ID, never per sword strike (Nhị Liên = one activation) or per passive heal tick. Anti-farm: within equivalent `practice_context_id`, grant no more than 3 meaningful repeated uses without a genuine new test (enemy phase shift/attack pattern or certified training); restating the same action, harmless target or self-injury is not novel. Legitimate challenging encounters and distinct exam drills may count as fresh contexts, evidence required.

Common thresholds by from-level 1:40, 2:90, 3:160. Rare 1:60, 2:135, 3:240. Carry XP excess. Never infer rarity or level for currently `UNVERIFIED` skills. Upon threshold, level-up only from independently approved and versioned next-level contract; missing contract -> `BLOCKED_PENDING_CONTRACT` with EXP preserved, no invented buff.

**V1.3 level-up contracts approved with this amendment for future qualification only:**
- `GatKiemCanChien` Common Lv2->3 at90 Skill EXP: Parry reaction STA7→6 per legal attempt; no extra reactions, counters, stuns, invincibility, or increased automatic success.
- `HuyetTramNhiLien` Rare Lv2->3 at135 Skill EXP: first melee strike125%→130%, second100%→105%; cost12HP+25STA and CD3 unchanged, exactly two independently resolved sword hits; Huyết Nha +7 BLOOD still only for ordinary landed strikes and Hấp Huyết still capped5HP/combat turn.
- Other rank effects remain `BLOCKED_PENDING_CONTRACT`, no auto boost.

Evolution branches remain **not unlocked** for any skill at T194. To open a branch: (1) prerequisite skill mastery level, (2) evidenced authentic combat feat, (3) insight/discovery or trainer, each registered before grant. No existing skill automatically evolves. Only one active branch; `respec_branch` calculates cost3×skill_level×rankFactor (Common1/Rare2) and requires unlocked destination, outside combat, 60 verified safe minutes, enough souls. Respec retains EXP/cooldowns and cannot be used during T194 showdown. Branch modifiers for Phản Kiếm/Huyết Thủ and Nhị Liên evolution are **not yet activated** absent dedicated branch-effect contracts.

## Public Deterministic RNG V1.3

Public seed and version in `state/current.json` must exist BEFORE first RNG-enabled action. `rerollable_draw(seed,action_key)` hashes UTF-8 bytes `b'HN-RNG-V1.3\0' + uint32_BE(len(seed_bytes)) + seed_bytes + uint32_BE(len(action_key_bytes)) + action_key_bytes` using SHA-256; reads first4 bytes uint32 big-endian. Bonus if `draw < 2**30` (25% of uniform 32-bit outputs). The calculation helper uses action key `skill_id + '/' + use_id`. Reference test vector: public seed from current.json and action key `HuyetTramNhiLien/T195/A1` produce draw `0x04dbe634`; this is ONLY a dry-run vector, not a T195 action or earned reward. Action ID assigned by T### + sequential action ordinal *before* computing draw. No random action ID rerolls. Same ID on retry returns same receipt (idempotent). A public seed allows future outcomes to be predicted; **this is NOT commit-reveal and not anti-forecast protection**. No executed helper/no valid seed => baseline EXP only, bonus `PENDING_UNROLLED`, never fake a roll.

## Fast Mode receipt contract and checks

At a game turn, adjudicate real action, call the pure helper when relevant, show concise `HP/STA/BLOOD/TH/Souls/EXP; enemy HP; skill EXP Δ; source claim/roll if relevant`. Keep compact top-down battle SVG and practical prose. Continue GitHub checkpoint at10 turns since verified last base or earlier on major/irreversible durable event. No Notion sync for ordinary combat. Use `python -m unittest discover -s verification -p 'test_*.py'` when modifying code; do not claim tests passed without actually running them. Treat legacy `verification/check_state.py` as a historical T153 fixture, not a current-state validator.

**Non-retcon T194 facts:** current Vô Danh Lv6 EXP205/400 HP90/170 STA53/110 BLOOD21/50 TH0/20 souls29, 2/3 fang pairs; hyenas A/B killed and claimed; C alive100/100, alert~12m; next T195 not played. Nothing is automatically looted, no extra EXP/quest payout, and V1.3 does not retroactively re-roll past actions.


## Owner amendment T363 — Fast Mode (effective immediately)
Periodic GitHub checkpoint is **20 completed unsaved turns since the most recent verified GitHub save**, replacing prior operational 10-turn cadence, including sliding-window delta retention. Ordinary combat, skill use and stat changes do not trigger individual commits. Save earlier only on explicit user request or session handoff/imminent context loss to avoid losing progress. For this interactive game, this owner amendment overrides conflicting older cadence statements and the legacy optional story/engine.py helper; no automatic runtime hook is installed. First checkpoint under this rule T375; next periodic T395. Reset counter only after successful commit and readback. Preserve historical references to actual past checkpoints. No gameplay turn is advanced by this amendment.


## Character level ruling at T372 (GM-disclosed)
At Lv6 EXP400/400, user requested level-up at T372: consume400 EXP, Lv7, 3 unallocated attribute points, EXP0/500. Historical T63/T95 allocation precedent supports a three-point grant but does not establish a universal formula. 500 is an explicit new GM threshold for Lv7→8, not a recovered historical rule; subject to owner correction. No automatic stat allocation, max-resource changes or refill. This is distinct from skill mastery.

## Owner amendment T438 / specialization T440
Effective qualifying skill use +5 EXP from T438, superseding +2; failure+1 and verified25% bonus+5 unchanged, no retroactivity. Independent qualifying drill beats allowed; anti-farm remains. T440 Huyết Lưu Nhị Liên exclusive specialization replaces Nhị Liên cost12HP25STA with6HP18STA; damage coefficients and CD3 unchanged, including cost retention at Lv3. T437 Huyết Mạc learned, see state and event ledger. Hấp Huyết Lv2 not approved merely by threshold.

## Owner amendment T484 and learned contracts T488–495
Batch Action Turn: feasible sequential noncombat actions in one user turn, elapsed time and resource consumption tracked; combat economy unchanged; stop on material blocking event. Checkpoint every20 completed turns. Effective mastery +5 (T438); no fabricated bonus. Hấp Huyết Lv2 15% actual qualifying living melee damage, floor min1 cap8/combat turn, threshold60 spent T488; surplus14. New learned skills and exact costs in state/current.json and events/0476-0495.md. T495 Phệ Linh is one passive extraction channel for Epic sword, requires >=20 actual melee sword damage on compatible confirmed finite source, +1TH per combat turn, cap3 per entity, subtract prior extraction from remaining corpse TH, no duplicate innate reward. Epic progression proposals and other next-level proposals T493–494 NOT approved. No automatic new TH regeneration or skill promotion.

## Owner T497 amendment and T515 learned contracts
Player TH resource superseded by MANA0/50 T497 only; world death energy unchanged. Class Huyết Ma Kiếm Sư, weapon Huyết Ma Song Mạch and Ma Vương Vaelthar same identity. Mana safe rest +10/full hour, no combat regeneration. Converted skills as in state; finite source extraction +3 MANA/turn cap9/entity with actual melee damage≥20, subtract previous absorption from corpse loot; no duplicate or retroactive gain. Huyết Lôi and Ma Kiếm Khí learned T498. T515 Ma Mạch Khai Mở +15 max MANA (65), no refill; Ma Tức Tuần Hoàn replaces safe rest +10 with +15/full hour. Each ritual consumes 1 Rare core,10MANA,15STA,60min; no passive mastery award from unlock. +80 EXP for T513 mini-boss assigned T514 as encounter-specific disclosed GM adjudication, not universal historical threshold. No new hidden template or random bonus claimed; Xung Kích actual34 T512, full formula unknown. Future proposals not learned. Checkpoint20 turns, next T535.

## T516–T535 active additions and owner pacing amendment
T516 Ma Mạch Cường Hóa passive applies ceil(0.8 * original MANA cost), only MANA. Ma Vương Chi Mạch Epic1 +3 MANA end of actual combat turn conscious, cap30/encounter; independent of Hấp Nạp, no farming or overcap; Epic1 mastery threshold90; no further rank contracts implied. T524 Hắc Viêm Bạo 140% magic range12m radius3m (friendly fire), 12MANA10STA CD3; Ma Lực Hộ Thuẫn shield40 after defense,3 turns,8MANA8STA CD4 nonstack Huyết Mạc; Ma Kháng Cường Thể +10 MR no immunity. No auto mastery from learning. T522 golem contracts as in state, separate normal combat action economy, finite energy and repair, T533 dock12MANA/hr observation, no tested external recharge. T531 authority/title grants no attributes/EXP/Souls. Owner T526: living world, slow progression, preserve research backlog and accepted learned state, no retroactive nerf, no forced optimization. Emphasize geography/ecology/NPC agency/diverse quests, independent world events and uneven difficulty; no fixed content probability. New power branches only when grounded and meaningful. No hidden precommit claimed for T517–535; no combat occurred. T555 next checkpoint.

## T553–T555 character level adjudication
Lv7 EXP490+25=515 at T553; consume500 and carry15 to Lv8. T554 GM grants3 points and sets next threshold600 by T372 precedent, not universal formula. Owner allocates all3 VIT T555 under T376 contract, VIT18 maxHP200 maxSTA125, no current recovery or STR/ATK/DEF/MR change. T544–553 Ma Vương Chi Mạch live test, seven genuine combat turns actual +3 each (21/30); no reset on surrender or local rest; no fictional RNG bonuses. T555 2h local safe rest with Maela on watch, +40STA/+21 actual MANA cap, no HP/BLOOD. T549 heal mastery not explicitly narrated, T554 +5 recorded only. T548/T554 loot first valid claims based on player level7 at kills. No hidden template claimed; combat stats public before use. No changes to skill contracts or progression pacing. Next save T575.

## T556–T575 amendments
T561 Sareth Lv10 mini-boss EXP90 instance-specific. T564 Tinh Lực Dược +40 STA cap, T569 buy 10 Rare arrows40% DEF penetration nonstack max, HP potion12 Souls STA potion10 Souls prices for this transaction. T571/T572 forge payments and planned effects, no stat grant before collection. T567 actual exit ends intrusion regen budget30/30; next combat starts0. T573 fusion designs only, actual dual costs B=M after existing discount, no double discount. Owner correction: Liên Trảm no burn, only Bạo Hỏa Lôi burn. Source skills not retired before learning. T575 Huyết Lôi60/60 blocked pending approved Lv2 contract; Hắc26/60, burn not stabilized. T575 no mastery from cyclic replenishment. No change to approved current skill contracts, no hidden bonus or fabricated RNG. Checkpoint T595 next.


## T578–595 adjudications
Bạo Hỏa Lôi Epic1 learned T578; source Lôi/Hắc retired; actual 15B15M12STA, CD4, 220% primary/110% secondary magic range15 R3, conditional 35% magic burn next3 nonstack, MR each tick, friendly fire, no lifesteal/absorption. Only this fusion burns. No bonus RNG granted. Autonomous settlement T585–586 separate funds, observed in-game changes only. Ally Brann independent, one action per actor; unverified ally healing not cast T595. Public encounter contracts retained in event ledger.


## T600 / T604 / T615 amendments
T600 streamline related noncombat actions, no repetitive verification; preserve cost/action economy. T604 Ma Mạch Hợp Nhất replaces four source passives: max80, rest20/h, combat4 cap40, ceil(.75*base M) excluding fixed fusion costs. T615 Bạo Hỏa Lôi burn only: max(0,floor(.35*ATK)-ceil(.2*MR)), next three turns, nonstack and resistance unchanged; no retroactive application. Huyết Ma Liên Trảm remains no burn.

## T621–635 prospective equipment/progression addendum
Owner-directed Maela one-time rebalance T621 Lv8 HP180 ATK53–64 EXP0/600, same participating combat EXP, +10 maxHP +3 ATK per level, no retroactive XP or enemy scaling. AP max-only for bow, ammo and skill; Epic bow intrinsic20%, Brann Epic fist skill15%, Legendary Huyết Nha physical sword20%. Huyết Nha ordinary eligible living melee +12B, no auto magic or extra skill BLOOD. Phá Giáp Rare2 retains60% DEF, cost unchanged. T635 armor design not active. Preserve narrated combat outcomes, including prior adjudicated rounding, no retroactive damage/mastery. T600 lean pacing remains.

## T636 equipment addendum
Hắc Nham Ma Hành Ngoa extends equipped Huyết Ảnh Bộ range from 4 m to 5 m; not a skill level-up. Increased resource maxima do not refill current pools. No other skill, mastery or progression change established in T636.


## T637–655 gameplay addendum
New Huyết Mạch Hợp Nhất T645, Huyết Ma Thiên Trảm T647 (owner-approved cone design replaces earlier straight proposal), Huyết Ma Hộ Giới T648 active contracts in state/current.json and events/0637-0655.md. Source skills retired only upon successful fusion. T653 level9 threshold700, T654 3 VIT; no current resource refill from max increases. T655 periodic checkpoint, next T675. Legendary ring/armor and Phệ Linh still designs; no retroactive RNG. Preserve all accepted narrated outcomes. T656 not played.


## T656–675 gameplay addendum
T661 shared HP boss body, independent head durability; single HP deduction, head destruction disables head-specific skills, any head loss disables resonance. T674 Legendary ring refund contract in current state/event log, distinct from passive regen. Brann Lv12 threshold900 from T671; companion gifts T675 do not confer automatic advancement. Current T675 roster and funds in state; next T676 unplayed. Next periodic T695. No replay or retroactive random awards.


## T676–695 addendum
T682 approved Ma Mạch Hợp Nhất Epic2 threshold90: base maxM90 rest25/h combat5 cap50 pure magic cost ceil(.7*original), fixed fusion exempt, no refill. Lv3 contract absent. T677 narrated Maela Xuyên Giáp Rare2 130% AP35% max-only CD3 threshold135; no further auto promotions. T694 Brann Hắc Nham Ma Thể Epic1 replaces old intrinsic, incremental +50 maxHP +10 DEF +8 MR knockback20%, no stack/refill; consent/core consumed. Separate world/ally/player funds, no auto XP or unobserved output. T695 knight public contract in state/event. T696 unplayed; next checkpoint T715. No retroactive RNG.


## T696–715 addendum
T706 owner approved Huyết Mạch Epic2 maxB100 rest20 combat4 cap40 pureB ceil(.85*base), replaced T708. T708 owner-approved Huyết Ma Thần Mạch Legendary1 replaces both Epic2: maxB110/M125 with ring, rest25B30M/h, combat5B6M cap50/60, pure B/M cost ceil(.8/.65*base), fixed fusion exempt; ring remains independent; no automatic HP/refill. Trial30B30M30STA4h and Epic core consumed; mastery10 at T715, next threshold unknown. T712 Lv10 3 points next EXP800; T713 3 VIT→24 maxHP290 maxSTA175 no refill. T715 stageIII simulated siege not activated; wave/ally contracts and pending reward in state/events; ordinary orders no extra cost, one action per actor, no interwave refill, no individual simulation loot/XP. Publish full enemy stats/layout before first combat action. Next T735. No RNG replay.


## T716–735 addendum
Siege concluded T729; narrated outcomes preserved, no individual simulated loot/XP, quest200EXP awarded. T731 U Minh Tàn Vương contracted local governor, anchor2 raw mana/day no salary, cannot leave. T730 Epic formation repair/recharge per unit ceil(HP/50) refined iron / ceil(MANA/20) raw mana, rates100/50 per bay,3 repair1 manufacturing. T733 repaired all 3 golems. T735 owner approved formation upgrade24h and Vương Khôi48h queued, exact contracts in events/state; first project cost consumed, second gross reserve only, conditional safe compatibility trial, no cloning or destruction of anchor before success. No actual upgrade, soul transfer, automatic production or new passive activated. Next T755.


## T736–755 — WORLD
Owner approved World Expansion V2 rules and V3 visual geography, WORLD title and Khởi Nguyên display aliases, stable IDs. No exact new distances/discovery or retroactive geography. Independent ecology, resource supply and factions; squad warfare separate from existing personal combat. Auto checkpoint20 restored, next T775. Two territories ordinary budget autonomy under Serath/Mira, no personal/Legendary spending or war without owner; no routine ma thú reports. U Minh Thống Linh Pháp learned T737; Đại Xưởng Legendary active T738; Vương Khôi completed safely T748, skill contracts and production recipes in events/0736-0755.md. No automatic production, leveling, loot or HP/MANA beyond narrated outcomes. T755 expedition purchases and inventory confirmed in hot state.


## T756–775 — WORLD progression and Long Điện
Owner approved Level System V2 effective Lv11 (T767), +5 free attributes, +15HP +5STA +2 ATK/DEF/MR +5B/+5M per level; no refill or retroactive Lv1–10, no enemy scaling. Milestones Lv15 class I,20 body,25 class II,30 breakthrough,40+ advanced; specific Cổ Long Thể Lv15 proposal distinct. Maela balance T767 +10maxHP +6ATK once, future +15HP/+4ATK, Xuyên Giáp Rare2 145% AP45%; T772 learned Ma Mạch Xạ Thủ and Long Ma Tiễn, +5M per future level. Brann Lv12 T766, Long Ma Chấn learned T773. Long Điện I claimed T771, neutral II reached T775. All specific contracts, inventory and decisions in events/0756-0775.md and hot state. T775 periodic, next T795. Preserve narrated outcomes and uncertainty; no retroactive rolls or auto loot. Long Nguyên Tinh reserved owner Cổ Long Thể; no auto spend. 


## T776–795 — GM pacing and equipment progression
Owner requires diversification of exploration and independent world systems, no repetitive boss-inheritance-golem-skill-territory loop, keep canon. Legendary scarcity, no guaranteed tailored loot. T789 ordinary economy autonomy and reinvestment approved, personal and Legendary assets protected, meaningful reports only. T790 Legendary Giáp Cổ Long equipped; T793 Epic gloves and boots+1, move5/Huyết Ảnh Bộ6. T795 Bạo90/90, promotion BLOCKED_PENDING_CONTRACT until owner accepts proposed Lv2; Thần Mạch45 proposed threshold150 and L2 not approved. No artificial combat regeneration, no random award. T794 city visit superseded by training. Next checkpoint815. Details events/0776-0795.md.


## T796–815 — combat extensions and frontier campaign
Owner approved Bạo II T796, Thiên II T799, Thần Mạch II prospective threshold150 and Linh Thuẫn II prospective90. T798 Siêu Tải, T800 Linh Thuẫn, T802 Cường Thể, T807 Huyết Ma Bộ learned; exact costs, cooldowns, caps, geometry and promotion in events/0796-0815.md and state. One main action/actor; pre-main modifier allowed, one defensive reaction (Ảnh Thiểm or parry), residual automatic shield independent; no free attack or artificial combat regen/refund; no extra mastery solely from overload. T808 economy settled. T811 S border contract, T812 advance75, T815 service starts at HQ, seven days, mission not yet selected. No automatic loot or enemy scaling. Next periodic checkpoint835.


## T816–835 — Bạch Hà field campaign
Actual war engagement, not siege simulation. Shared participating party EXP Normal10 in this encounter, Kral Elite40 instance-specific; exclude army-only kills. Souls first valid unique corpse claim only, Brann authorized to loot and stage in rear; 294 earned through T835, 13 eligible corpses still unclaimed. No repeat claims or remote physical transfer. Preserve narrated prior outcomes and disclose uncertain reward levels. One action per actor, orders maintained, no FF immunity. Ring and Thần Mạch caps exhausted for this same engagement. Maela pending postcombat promotion, no auto-refill. See events/0816-0835.md and hot T835 state. Next periodic855.
