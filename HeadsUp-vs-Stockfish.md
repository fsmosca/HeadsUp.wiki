## Match Settings

#### A. Engine settings
Engine|No.|Moves|Id name|Backend|Threads|Hash|MinibatchSize|MaxPrefetch|NNCacheSize|Move Overhead|Slow mover
---|---|---|---|---|---|---|---|---|---|---|---
HeadsUp|1|1 to 12|Lc0 v0.25.1|blas|2||8|0|20000000
HeadsUp|2|13 and Up|Stockfish 11||1|128||||100|80
Stockfish|||Stockfish 11||1|128

#### B. Tournament Conditions
Name | Value
--- | ---
Manager | Cutechess-cli, concurrency 2 without adjudications
Time Control | 60s+0.1s
Ponder | ON
Opening set | headsup_50openings.pgn
System | i7-2600K, 3.4 Ghz, 12 GB RAM, 4 cores, 8 threads
OS | Windows 10

#### C. Result

Name | Wins | loses | Draws | Games | Score %
--- | --- | --- | --- | --- | ---
HeadsUp | 16 | 7 | 77 | 100 | 54.5
Stockfish | 7 | 16 | 77 | 100 | 45.5

#### D. Games
[Games records in pgn format](https://github.com/fsmosca/HeadsUp/blob/master/tests/games/ponder_on_test_1_tc_60s%2B0.1s.pgn)
