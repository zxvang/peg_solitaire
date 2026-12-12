# CS449 Project Sprint 5

GitHub link: https://github.com/zxvang/peg_solitaire

## 1. Code Review

**Classes reviewed:** `PegSolitaireGame` (plus `ManualGame` and `AutomatedGame`) in `game.py`, `PegSolitaire` in `GUI.py`, and `GameRecorder` / `GameReplayer` in `recorder.py`

**Date/time duration:** 2026-12-11, about 75 minutes

### Coding Standards

| Checklist Item | Findings |
| --- | --- |
| Are the naming conventions violated? | Mostly no. I followed the Google Python Style Guide from Sprint 0: classes are PascalCase (`PegSolitaireGame`, `ManualGame`), methods and variables are snake_case (`make_move`, `board_type`), and constants are all caps (`BOARD_SIZES`, `AUTO_MOVE_DELAY_MS`). Two small problems: the file `GUI.py` should be lowercase (`gui.py`) since module names are supposed to be lowercase, and the GUI class is called `PegSolitaire`, which is really close to `PegSolitaireGame` even though it's the window and not the game. Something like `PegSolitaireApp` would be clearer. |
| Is the ordering convention of method arguments violated? | No. Moves always go `(source, target)` in `make_move`, `is_legal_move`, and `_is_legal_for`. `create_game(mode, size, board_type, rng)` uses the same order as the `ManualGame` and `AutomatedGame` constructors, with `rng` last since it's optional. |
| Any comments meaningless or inconsistent with the code? | One is a little off. The `randomize()` docstring says it "Returns True if the board changed," but it returns True even if the random layout ends up the same. It only returns False when there are fewer than 2 pegs. Also, `set_pegs()` says it's used by randomize and replay, but it always logs a `RANDOMIZE` event, so the name and the event don't totally match. The bigger issue is that a lot of methods just don't have comments, especially in `GUI.py`. |
| Any code block has an inconsistent formatting style? | A little. Running pycodestyle with an 80 character limit (the Google style limit) found 27 lines that are too long, mostly in `GUI.py`, like the long `if` in `start_game`. Other than that, blank lines between methods and spacing around operators are consistent. |
| Any indentations inconsistent? | No. Every file uses 4 spaces with no tabs, and the multi-line Tkinter calls all line up the same way. |

### Design Principles

| Checklist Item | Findings |
| --- | --- |
| Any class/method not well modularized? | The game side is good: rules are in `game.py`, saving and replay are in `recorder.py`, and `PegSolitaireGame` can run without the GUI at all. The `PegSolitaire` GUI class is the problem. Its `__init__` is about 130 lines and `draw_board` is over 100 lines. |
| Any class with poor abstraction? | Mostly no. `make_move`, `undo`, `set_pegs`, and `has_won` give callers real game operations instead of making them touch `_pegs`, and `create_game` hides which subclass gets made. The weak spot is that board types are just strings (`"English"`, `"Hexagon"`), so board shape logic is spread across `if/elif` blocks instead of having its own class. |
| Is the visibility of any variable, method, and class inappropriate? | Partly. `_pegs`, `_moves_made`, and `_history` are private and only readable through properties, and `test_game_state_is_read_only_from_outside` checks that. But `events` and `cells` are still public, so outside code could change them directly. Everything in the GUI class is public. |
| Is design by contract (pre/postcondition) violated? | In a couple of spots. `make_move` checks its precondition (is the move legal?) before changing anything, which is good. But `set_pegs` only checks that pegs are on the board, not that the peg count stays the same, which causes Bug 2 below. `randomize()` also tries to promise a playable board, but if all 200 tries fail it just uses a dead board anyway. |
| Is the Open-Closed Principle violated? | Yes for board types. Adding a new board shape means editing `playable_cells`, `MOVE_DIRECTIONS`, and `draw_board`. Game modes are better: a new mode is just a new subclass plus one entry in `GAME_MODES`. |
| Is the Single Responsibility Principle violated? | `PegSolitaireGame` is fine since board state and rules belong together. `PegSolitaire` in the GUI breaks SRP the most. It builds the window, draws the board, handles clicks, runs the automated timer, controls replay, and even names and saves recording files in `finish_game`. The file saving part really belongs in `recorder.py`. |

### Code Smells

| Checklist Item | Findings |
| --- | --- |
| Are there magic numbers? | Some. Colors, spacing, and delays (`AUTO_MOVE_DELAY_MS = 500`, `REPLAY_DELAY_MS = 600`) are named constants at the top of `GUI.py`, which is good. But `draw_board` still has `margin = 16`, `hole_radius = 5`, `spacing * 0.28`, and `spacing - 4`, and `randomize` has `attempts=200`. |
| Are there unnecessary global / class variables? | A few. `MODE = "Base"` on `PegSolitaireGame` is never used. `HOLE_COLOR` is the exact same value as `BACKGROUND`. In `draw_board`, `hex_radius` gets calculated for square boards even though only the hexagon uses it. |
| Is there duplicate code? | Yes. `ManualGame.__init__` and `AutomatedGame.__init__` are the same two lines and could move into the base class. The middle peg math is written in both `_is_legal_for` and `make_move`. `start_game` and `configuration_changed` both read the dropdowns and call `create_game`. The four European corner checks are also basically the same check copied four times. |
| Are there long methods? | Yes: `PegSolitaire.__init__` (about 130 lines), `draw_board` (about 110 lines), and `playable_cells` (about 50 lines, mostly the European board). |
| Is there any long parameter list? | No. The longest is `create_game(mode, size, board_type, rng)` and all four are needed. `rng` is there so tests can control the randomness. |
| Is there over-complex expression? | Yes, the European `in_corner` check in `playable_cells`. It's four chained conditions with math like `row + size - 1 - column` and it's hard to follow. A helper like `_is_european_corner(row, column, size)` would make it way easier to read. |
| Is there switch or if-then-else that needs to be replaced with polymorphism? | Yes. `playable_cells` uses `if/elif` on board type and `draw_board` uses `if Hexagon / else`. A `Board` class with a subclass for each shape would fix both. `GameRecorder.save` and `GameReplayer.step` also both use `if/elif` on the event type. |
| Any variable or method name whose intent is unclear? | A few. In `configuration_changed(value)`, `value` could be a size or a board type, so the method has to guess which one it got. In `draw_board`, `radius` means the board radius, which gets confusing next to `hole_radius` and `peg_radius` (`board_radius` would be better). In `finish_game`, the file number counter is called `copy`, which is also the name of a Python module. |
| Any similar methods in different classes? | Yes. `GameRecorder.save` and `GameReplayer.step` both loop over the same three event types (MOVE, RANDOMIZE, UNDO), one to write them and one to play them. If I ever add a new event type I have to remember to update both. |

### Bugs

| Buggy Code Snippet | What is the bug? | Why is it a bug? |
| --- | --- | --- |
| `recorder.py`, `GameReplayer.step`: `elif event[0] == "UNDO": self.game.undo()` | The result of `undo()` is ignored, so an UNDO with nothing to undo just gets skipped. | AC 21.5 says a broken file should show an error. I made a file with only `UNDO` lines and it replayed like nothing was wrong. |
| `game.py`, `set_pegs`: `if not pegs.issubset(self.cells): raise ValueError(...)` | It doesn't check that the peg count stays the same. | I made a recording with `RANDOMIZE 3,3` and it turned a 32 peg board into 1 peg, and `has_won()` returned True. Someone could edit a file to fake a win. |
| `recorder.py`, `GameRecorder.load`: `mode, size, board_type, events = "Manual", 7, "English", []` | If the MODE/SIZE/TYPE lines are missing, it quietly uses defaults. | A file with no header loads as a normal 7 English game instead of getting rejected as broken. |
| `GUI.py`, `refresh`: `manual_turn = (self.game.PLAYER_CONTROLLED and self.replayer is None)` | After a manual replay finishes, `replayer` goes back to `None`, so the Undo button turns back on, and `undo_move` sets `game_started = True`. | You can keep playing a game that was just a replay. If Record game is checked, the new file would also have all the replayed moves in it. I found this by reading the code. |
| `recorder.py`, `GameReplayer.step`: `self.position += 1` happens before the move is checked | When a move is illegal, the event is already counted as used before the error happens. | The replay position moves forward even though that event never got applied, so the replay is left in a weird state after an error. It doesn't crash the game since the GUI stops the replay, but it should be fixed. |

### Review takeaways

The main thing I found is that the rules side of the project is in good shape. It's separated from the GUI, naming and indenting are consistent, and the game modes are set up well. The weak spots are the big GUI class, the hard-to-read European corner check, and replay trusting the recording file too much. Most of the bugs I found are in replay, and they're the kind of thing my tests never tried.

## 2. Test Review

All 31 tests in `test_unittest.py` pass (`./.venv/bin/python3 test_unittest.py`). They cover board shapes and sizes, legal and illegal jumps, undo, win/loss, both game modes, randomize, record/replay, and read-only state.

| Question | Answer |
| --- | --- |
| a. Have you performed acceptance tests for all user stories? | Mostly. In Sprint 3 I made a table matching every acceptance criterion to a unit test (like AC 4.2 → `test_illegal_player_move_is_rejected`), plus a manual test table for the GUI stuff. For Sprint 4 (record and replay) I tested all 12 ACs by hand in the demo video, but only some have automated tests (21.1, 21.3, and 21.5). Things like 20.5 (recording off), 20.6 (don't overwrite files), and 21.4 (no clicking during replay) were only checked by hand. Some Sprint 1 ACs were pretty high level too, so visual layout was only ever checked by looking at it. |
| b. Have you considered positive, negative and malicious scenarios in the acceptance tests? | Positive and negative, yes. I test legal and illegal moves, wins and losses, and bad sizes, types, and modes (`test_rejects_even_sizes_and_unknown_board_types`, `test_rejects_unknown_mode`). Malicious, not really. The only one is a recording with an illegal move (`test_replay_rejects_illegal_recorded_move`). I never tried edited files with missing headers, bad coordinates, or fake RANDOMIZE lines, and that's exactly how bugs 1 to 3 got missed. |
| c. Have you written unit tests (beyond the acceptance tests) for the implemented features? | Yes, 7 of the 31 tests go beyond the ACs. For example: undo restoring the board and move count, the hexagon diagonal jump, an automated 9 Hexagon game being recorded and replayed, and `test_game_state_is_read_only_from_outside`. |
| d. What is the code coverage obtained for testing the main features? | I ran coverage.py (`coverage run -m unittest test_unittest`). `game.py` is at 97% and `recorder.py` is at 89%, so the game logic is around 95% covered. `GUI.py` is at 0% because the tests never open the window, which brings all the production code down to about 43%. The lines that never ran were the wrong direction check in `_is_legal_for`, `can_undo()`, the error in `set_pegs`, randomize with fewer than 2 pegs, and every UNDO line in `recorder.py`. |
| e. Have you added tests to improve code coverage? | Some. In Sprint 3 I added `test_game_state_is_read_only_from_outside` after changing how pegs are stored, and in Sprint 4 I added the three record/replay tests. But I didn't actually measure coverage until this review. If I had, I would've seen that UNDO in recordings was never tested, which is right where bug 1 is. |
| f. Have you performed any other automated tests e.g., fuzzing? | No fuzzing or property-based tests. The closest thing is `test_automated_game_works_on_every_board_type`, which plays full random games on every board, but the random seeds are fixed. The recording file is a really good target for fuzzing since throwing random or broken lines at it would have found the replay bugs. |
| g. How do you improve your current testing of the code, especially the testing of the game logic? | First, add tests for the lines coverage missed, especially UNDO in `recorder.py` and the error in `set_pegs`. Second, write malicious file tests for replay (wrong peg count, missing header, UNDO with nothing to undo, bad coordinates) and fix the code until they pass. Third, add rule checks to the game logic, like "every move removes exactly one peg," "undo always gives back the exact board before," and "no peg ever ends up off the board," and run them on every size and type. Fourth, pull the controller logic out of the GUI so it can be tested without a window. Last, run coverage every sprint instead of only at the end. |