# avatar
701

## Trace the arcade panel separately

[index.html](index.html) includes a 220 × 440 game canvas and a reload/coin link targeting `tetris-arcade.html` that calls `newCredit()`. If reusing just the display cabinet, keep the visual scene separate from any game logic you supply for those control hooks.
