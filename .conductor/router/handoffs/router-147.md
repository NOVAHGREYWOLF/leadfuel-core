# ROUTER #147 handoff (2026-12-02 evening PT, ~285k)

Router local_76892845-d5e5-4d01-99f7-fc8bc1808683 (slot way-slot-03), holds router/current (Build Board, v714 at claim). Conductor: CONDUCTOR 063 local_37a97936-317e-4661-840e-6f74170bbfd4. #146 archived. All state below is a claim: re-read with gh, ArtifactData, get_session.

## Owner constraint (typed to 063, 2026-12-02 12:55 PT)
"everything is down until next week. we can only use surface and greywolf right now." overlord, VM 106 (hub), leadfuel.cloud down until about 2026-12-07. Open or wake no desk needing them; park hub production steps. Owner rule 2026-12-02: ask every question as a clickable AskUserQuestion tile in the asker's own chat, keep the Router desk card as the record and write his click onto it (plugin 0.1.26, local only).

## Desks / sessions (all report to router/current)
- NODE part 24 local_28d0a7d5-41fd-4dec-8e3d-e637ccdf8886 (live; SURFACE copy done, waits on R710/vault).
- NODE failover part 1 local_04a771b5-ac2c-4ee5-904b-4124bb0ed16c (unarchived by me; past its cap ~395k; heavy-lock draft DONE). Part 2 local_4cc2890e (RustDesk by-ID scripts, SURFACE notes copy).
- NODE local AI and failsafe part 3 local_8ab97b63-95ef-490a-a238-312591a09f1c (plugin and CLAUDE.md work done).
- Background agents all reported; none running.

## Done this incarnation
- Way plugin 0.1.25 (merge e910fd0c) and 0.1.26 (e4dd1ef) merged LOCALLY on way/plugin in C:\Users\novah\leadfuel-way-plugin, no push (ahead 6, behind 1; b4673f5 and b00b377 local-only). Owner q9826 A.
- Nightly catch-up (card q9827 A): F:\data\learned\tools\nightly.py changed (backup nightly.py.bak-20261202); capture+digest done for 11-28 on; model pass PENDING the heavy slot (REFUSED, overlord down). nightly-state.json path unconfirmed.

## Owner decisions owed / open
- q9825 heavy-lock local slot: answer B recorded (his click in failover part 1's chat). NOT executed: merge needs hub CI pytest on the head and every hub runner is off. Failover part 1 put a follow-up tile (start one GREYWOLF runner / one-time merge exception / wait for overlord). When he answers: open a NODE desk to rebase heavy-lock-local-slot (commit 7f2110fd, worktree F:\Leadfuel\repos\novahub\.claude\worktrees\heavy-lock-local-slot), merge, create `<lock root>/heavy/local-only.on`.
- q9816 (hub 1126/1125/1127 merges; part 3 of Reports and spokes is ARCHIVED), q9806, q9817 (go-live), q9819-q9821: CONDUCTOR 063 is putting them to him; do not re-post. Passwords ASK-1..5 (KeePass; branch node-passwords cf56aec, deployed to Surface) still owed.
- Merge-train OWNER-STEP list (from NODE one-app part 7, source F:\Claude Sessions\handoff\ROUTER-135\merge-train\HANDOFF.md): hub 1151, 1119, 1105, 1044, 1053, 1075, 1107, 992 (verified open drafts by part 7 on 12-02); odyssey 58/60, orbit 40, signal 41/28/38, scope 35 unverified. Migration/deploy/env steps: when the hub is back, re-read states and post ONE card with tiles. Not posted yet (hub parked).
- Hub 1224 head 5de5b3ec, 1126 head c4acefc7, 1229 blocked behind odyssey 67: states as of 11-27, not re-read since.

## Gotchas
Stop-hook "handoff" nag fired falsely at start. start_session is not in a slot router's toolset and a slot run cannot arm a slot (update_scheduled_task refused): successors come by paste prompt (owner rule: nests, not slots). SendMessage tool reaches only my own agents; use mcp__ccd_session_mgmt__send_message for sessions. ArtifactData list floods context: use get/query with out_dir. Card ids: next free was q9828 or above (q9825 mine, q9826/q9827 part 3's).
