\# GGA log 

\## Scores 

| date | version | change | kind | P | h = P_blind x 16/12 | startup s | notes | 

|-------|---------|-------------------|--------|-------|---------------------|-----------|-------| 

| 12-11 | v0 | unchanged fork | normal | 0.000 | - | | 

| | 12-11 | v0 | unchanged fork | blind | 0.000 | 0.000 | | 

\## Pack results (3-min, best_value per game) 

| game | v0 | v1 | winner | 

|------|----|----|--------| 



\## Facts I checked 

\- Per-game value = best / final. Evidence: file, line.

-`Per-game value = BEST (raw_best), normalized (v - idle_floor)/(ref - floor), clamped 0..1. Evidence: gga/[scoring.py](http://scoring.py), summarize_run + normalize.` 

4 samples ids `asteroid_capitalist`, `blarglike`, `cavebots`, `off_line`

 \## Weekly notes -

v0. copied notebook "429+', got 0.358

v0 - blind submission - 0.111



Dec 12

Added blind and checks to dipatch.py

