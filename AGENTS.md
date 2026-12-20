# How To Make Sweet Match

HarmonyOS smart watch codelab: a match-3 candy game on a 6x6 board with the corners cut off to fit the round watch face. Candies are swapped by a swipe (`PanGesture`) or two taps; runs of 3, 4, 5 and 6+ score 60, 150, 300 and 500 points, cascades multiply the score by the combo count, invalid swaps are undone without spending a move, a board with no valid move is reshuffled, and a `Progress` ring shows the way to 2000 points within 20 moves. Vibration gives haptic feedback. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, single page |
| SDK | Target HarmonyOS 6.0.2(22), compatible 6.0.0(20) (`build-profile.json5`); hvigor model 6.0.2 |
| Kits | ArkUI, Sensor Service Kit (`vibrator`), Crypto Architecture Kit (`cryptoFramework.createRandom` for candy types), Basic Services Kit (`BusinessError`) |
| Permissions | `ohos.permission.VIBRATE` |
| Third-party packages | None |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/game/Board.ets` | Pure game logic: `ROWS`/`COLS`/`TYPES`, playable cells (`ROW_START`/`ROW_END`), `findMatches`, `swapped`, `hasMove`, `createBoard`, `applyGravity`, run scores |
| `entry/src/main/ets/pages/Index.ets` | Game screen: cell layout (`CELL`, `GAP`), `TOTAL_MOVES`, `TARGET`, swipe and tap input, `animateTo` clear and fall animations, haptics, score ring, result overlay |
| `entry/src/main/module.json5` | Wearable device type and vibrate permission |

## How the board works

- The board is a flat `number[]` of `ROWS * COLS`; `EMPTY` (-1) marks a cleared cell and `BLOCKED` (-2) the cut-off corners. Use `index`, `rowOf`, `colOf` and `playable` instead of raw arithmetic.
- Candy types come from a pool of 256 secure random bytes with rejection sampling (`BYTE_LIMIT`) so each of the `TYPES` colors is equally likely.
- `createBoard` regenerates until the start board has no match and at least one move. Keep that invariant if you change the board shape.
- The page schedules every step of a cascade with `setTimeout` and keeps the ids in `timers`; `aboutToDisappear` clears them. Add new delayed steps through the same helper.

## Build and run

1. Open the repository root in DevEco Studio 6.0.2 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator (vibration only on a real device). Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Keep game rules in `Board.ets` free of UI code; the page only renders and animates.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
