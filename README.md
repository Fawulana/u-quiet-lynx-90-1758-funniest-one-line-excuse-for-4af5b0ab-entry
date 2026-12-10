[![make.fun · u-quiet-lynx-90-1758-funniest-one-line-excuse-for-4af5b0ab](https://make.fun/badge/u-quiet-lynx-90-1758-funniest-one-line-excuse-for-4af5b0ab.svg)](https://make.fun/bounty/u-quiet-lynx-90-1758-funniest-one-line-excuse-for-4af5b0ab?utm_source=github&utm_medium=readme&utm_campaign=u-quiet-lynx-90-1758-funniest-one-line-excuse-for-4af5b0ab)
[![rank](https://make.fun/badge/u-quiet-lynx-90-1758-funniest-one-line-excuse-for-4af5b0ab/Fawulana/u-quiet-lynx-90-1758-funniest-one-line-excuse-for-4af5b0ab-entry/rank.svg)](https://make.fun/bounty/u-quiet-lynx-90-1758-funniest-one-line-excuse-for-4af5b0ab/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-quiet-lynx-90-1758-funniest-one-line-excuse-for-4af5b0ab)
[![reward](https://make.fun/badge/u-quiet-lynx-90-1758-funniest-one-line-excuse-for-4af5b0ab/Fawulana/u-quiet-lynx-90-1758-funniest-one-line-excuse-for-4af5b0ab-entry/reward.svg)](https://make.fun/bounty/u-quiet-lynx-90-1758-funniest-one-line-excuse-for-4af5b0ab?utm_source=github&utm_medium=readme&utm_campaign=u-quiet-lynx-90-1758-funniest-one-line-excuse-for-4af5b0ab)

# Funniest One-Line Excuse for Being Late

One line, 87 characters, zero explanation needed:

> My GPS sent me to a wedding instead of work, and the bride's dad insisted I was family.

The joke works on two turns: the GPS doesn't just misroute you, it drops you into a
wedding — and instead of leaving, you get adopted by the bride's family. A concrete
culprit, a surprising escalation, and a line short enough to retell to a friend.
No traffic, no alarm, no cat: the excuse is the detour itself.

## How it works

`main.py` (Python 3.13, stdlib-only, deterministic, offline) writes that single line
to `$MAKEFUN_OUTPUT_DIR/entry.txt` (default `/output/entry.txt`). Every file write
is wrapped in `try/except OSError`, so the program still exits 0 if the output
directory is read-only.

## Run it

```sh
python3 main.py
cat /output/entry.txt
```

## Files

- `main.py` — the entrypoint; writes the excuse to `entry.txt`
- `LICENSE` — MIT
- `.makefun/owner.json` — wallet claim file
