---
description: Run challonge-sync for a Supabase tournament ID and report what changed in the cache
argument-hint: <supabase tournament id>
allowed-tools: Bash(ssh:*)
---

Organizer command: refresh the Challonge cache after a round was validated
(`knowledge/RUNBOOK.md` §8, step 5). Tournament ID (Supabase `tournaments.id`,
NOT the Challonge id): `$ARGUMENTS`

## Rules

- `$ARGUMENTS` must be a single positive integer. If it is empty or anything
  else, stop and ask for it — never guess, never default to the active
  tournament. Do not interpolate anything but that integer into the script.
- Read `CHALLONGE_SYNC_SECRET` on the VPS only. **Never print it**, never echo
  it back, never write it to a file.
- The sync is an upsert (idempotent) and costs Challonge API calls (free tier:
  500/month). Run it **once** per invocation; do not retry in a loop. On a
  non-200 response, report it and stop.
- Everything below happens in ONE ssh call so the before/after snapshots
  bracket the sync.

## Run

Replace `<ID>` with the validated integer, then run:

```bash
ssh -o BatchMode=yes root@161.97.171.179 'bash -s' <<'REMOTE'
set -u
T=<ID>
cd /opt/supabase
Q() { docker exec "$(docker compose ps -q db)" psql -U postgres -At -F ' | ' -c "$1" </dev/null; }

echo "## TOURNAMENT"
Q "select id, name, is_active, coalesce(challonge_tournament_id,'NOT LINKED'), coalesce(season_id::text,'no season') from tournaments where id=$T"
[ -z "$(Q "select 1 from tournaments where id=$T")" ] && { echo "NO SUCH TOURNAMENT"; exit 1; }

SNAP="select m.challonge_match_id, 'R'||coalesce(m.round::text,'?'), m.state, coalesce(a.ingame_name,'?')||' vs '||coalesce(b.ingame_name,'?'), 'winner='||coalesce(w.ingame_name,'-')
from challonge_matches_cache m
left join challonge_participants_cache a on a.tournament_id=m.tournament_id and m.player1_challonge_id in (a.challonge_participant_id,a.challonge_group_player_id)
left join challonge_participants_cache b on b.tournament_id=m.tournament_id and m.player2_challonge_id in (b.challonge_participant_id,b.challonge_group_player_id)
left join challonge_participants_cache w on w.tournament_id=m.tournament_id and m.winner_challonge_id in (w.challonge_participant_id,w.challonge_group_player_id)
where m.tournament_id=$T order by m.challonge_match_id"
PSNAP="select ingame_name from challonge_participants_cache where tournament_id=$T order by ingame_name"

Q "$SNAP" > /tmp/ots_before_m.txt; Q "$PSNAP" > /tmp/ots_before_p.txt
echo "## BEFORE"; Q "select state, count(*) from challonge_matches_cache where tournament_id=$T group by state order by state"
echo "cache last fetched: $(Q "select coalesce(max(fetched_at)::text,'never') from challonge_matches_cache where tournament_id=$T")"

S=$(grep '^CHALLONGE_SYNC_SECRET=' .env | cut -d= -f2-)
[ -z "$S" ] && { echo "SECRET MISSING in /opt/supabase/.env"; exit 1; }
echo "## SYNC"
curl -s -w '\nHTTP %{http_code}\n' -X POST "https://161-97-171-179.sslip.io/functions/v1/challonge-sync" \
  -H "Content-Type: application/json" -H "x-challonge-sync-secret: $S" \
  -d "{\"tournament_id\": $T}"

Q "$SNAP" > /tmp/ots_after_m.txt; Q "$PSNAP" > /tmp/ots_after_p.txt
echo "## AFTER"; Q "select state, count(*) from challonge_matches_cache where tournament_id=$T group by state order by state"
echo "## MATCH DIFF (< before, > after)"; diff /tmp/ots_before_m.txt /tmp/ots_after_m.txt || true
echo "## PARTICIPANT DIFF"; diff /tmp/ots_before_p.txt /tmp/ots_after_p.txt || true
echo "## OPEN MATCHES NOW (what /ots will resolve)"
grep -E ' \| open \| ' /tmp/ots_after_m.txt || echo "none"
echo "## FREEZE / STANDINGS"
Q "select count(*) from tournament_results where tournament_id=$T"
rm -f /tmp/ots_before_*.txt /tmp/ots_after_*.txt
REMOTE
```

## Report back (short, plain)

1. **Verdict** in one line: HTTP status and `status` field. If not 200/`ok`,
   explain with the error table in RUNBOOK §8.4 (401 secret, 400 not linked,
   404 Challonge id / Community numeric-id rule, 502 Challonge down) and stop.
2. **What changed**: matches that moved state (pending→open, open→complete),
   new winners, new/removed participants, from the diff. If the diff is empty
   say so explicitly — it usually means the round was not validated in
   Challonge before syncing.
3. **Who is playing now**: the `open` matches (pairings `/ots` will serve).
4. **Warnings**: tournament not active (`/ots` will not use it), no season
   (`freeze: no_season` — no points will be frozen), tournament is not the
   one the user probably meant (name looks like a TEST), or a `freeze` result
   other than `no_season`/not-yet-complete that needs attention. Mention
   `tournament_results` rows only if the count is non-zero.
