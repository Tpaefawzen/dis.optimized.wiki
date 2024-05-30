## Dis commands features
* Reads A: `{|`
* Writes A: `>|}`
* Reads C: (every command)
* Writes C: `^`
* Reads D: `*>^|`
* Writes D: `*`
* Reads mem[D]: `*>^|`
* Writes mem[D]: `>|`
* Halts: `!`
* Possibly halts: `{`
* Non-nop: `!*>^{|}`

## When compiled
0. Just compile
1. Set begin_nonnop and end_nonnop so every non-nop command is in `[begin_nonnop, end_nonnop)` so everything out of the range is REALLY NOP.

## When executing
After you step,

### If you wrote mem[D] this step
1. When D < begin_nonnop and mem[D] became nonnop: begin_nonnop := D
2. When D >= end_nonnop and mem[D] became nonnop: end_nonnop := D+1

### Finally increment C (and D)
1. When C < begin_nonnop C := begin_nonnop