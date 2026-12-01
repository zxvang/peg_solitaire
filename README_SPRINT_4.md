# CS449 Project Sprint 4

GitHub link: https://github.com/zxvang/peg_solitaire

Video link: [add link](https://umsystem.hosted.panopto.com/Panopto/Pages/Viewer.aspx?id=dfdde275-d86b-4ccc-afa6-b51301498b1e)

## What's new

You can now record a game to a text file and replay it later.

- **Record:** Check "Record game" before starting. When the game ends, it saves to the recordings folder.
- **Replay:** Click "Replay" and pick a saved file. The game plays back one step at a time and ends on the same final board as the original game.

This works for manual games, manual games with randomize, and automated games.

## 1. Demonstration

| # | Feature | Shown in video |
| ---: | --- | --- |
| 1 | Manual game without randomize is recorded | Yes |
| 2 | Manual game without randomize is replayed | Yes |
| 3 | Manual game with randomize is recorded | Yes |
| 4 | Manual game with randomize is replayed | Yes |
| 5 | Automated game is recorded | Yes |
| 6 | Automated game is replayed | Yes |

## 2. User Stories

| ID | Name | Description | Priority | Effort (hours) |
| ---: | --- | --- | --- | ---: |
| 20 | Record a game | As a player, I want to record my game to a text file so I can watch it again later. | High | 4 |
| 21 | Replay a game | As a player, I want to replay a recorded game so I can see every move again. | High | 5 |

## 3. Acceptance Criteria

### Story 20: Record a game

| AC | Scenario | Given | When | Then | Status |
| --- | --- | --- | --- | --- | --- |
| 20.1 | Record a manual game (no randomize) | Manual mode and "Record game" are on | I play until no moves are left | A file is saved with the board settings and every move in order | completed |
| 20.2 | Record a manual game with randomize | Manual mode and "Record game" are on | I randomize during the game and play to the end | The file also saves the new board layout each time I randomize | completed |
| 20.3 | Record undo | A manual game is being recorded | I click Undo | The undo is saved in the file | completed |
| 20.4 | Record an automated game | Automated mode and "Record game" are on | The computer plays until no moves are left | A file is saved with every computer move | completed |
| 20.5 | Recording is off | "Record game" is not checked | A game ends | No file is saved | completed |
| 20.6 | Don't overwrite files | A file with the same name already exists | Another game is saved | The new file gets a different name | completed |

### Story 21: Replay a game

| AC | Scenario | Given | When | Then | Status |
| --- | --- | --- | --- | --- | --- |
| 21.1 | Replay a manual game (no randomize) | A saved manual game file | I click Replay and pick the file | It starts from the same board, plays each move, and ends on the same final board | completed |
| 21.2 | Replay a manual game with randomize | A saved file that used randomize | I replay it | The board changes to the exact saved layout at each randomize and ends on the same final board | completed |
| 21.3 | Replay an automated game | A saved automated game file | I replay it | The saved moves play back (not new random ones) and it ends on the same final board | completed |
| 21.4 | No clicking during replay | A replay is running | I click a peg, Undo or Randomize | Nothing happens | completed |
| 21.5 | Broken file | A file with a bad line or illegal move | I try to replay it | An error message shows and the game doesn't crash | completed |
| 21.6 | Stop a replay | A replay is running | I click Start Game | The replay stops and a new game starts | completed |

## 4. Example recording file

```
MODE Manual
SIZE 7
TYPE English
MOVE 3,1 3,3
RANDOMIZE 0,2;0,3;0,4;...
UNDO
```
