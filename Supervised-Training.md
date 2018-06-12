The supervised training functionality is back!

https://github.com/dkappe/lczero

The supervise branch of this forked repo has a working lczero with --supervise flag. You build it just as described in the original repo (https://github.com/LeelaChessZero/lczero). Info on the training sw can be found here: https://github.com/LeelaChessZero/lczero-training

A few notes:
1. The training sw is expecting 1 game per training file. That means if you have a pgn file of 500k games, you will get 500k files in a directory.
2. The pgn parser is very fragile. You need to scrub those pgn's. If it fails, you may be able to figure out the game number in the pgn where it failed, but probably not the reason.
3. It will accept FEN headers. I wanted to feed it endgames, so that was a must.
4. It wants a network weights file, but it doesn't do anything with it.
5. It should probably be split out from the engine, but easier said than done.

An example of running it is

`./lczero -w networks/weights_394.txt.gz --supervise pgn/endgames.pgn

This will produce a file called **supervise-endgames** in the current dir, filled with training data files.

Best of luck.