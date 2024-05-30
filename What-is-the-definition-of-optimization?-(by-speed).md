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

### If mem[C] was nop
1. When C was begin_nonnop begin_nonnop++
2. When C was end_nonnop end_nonnop--

### If you wrote mem[D] this step
1. When D < begin_nonnop and mem[D] became nonnop: begin_nonnop := D
2. When D >= end_nonnop and mem[D] became nonnop: end_nonnop := D+1

### Finally increment C (and D)
1. When C < begin_nonnop C := begin_nonnop
2. When C < end_nonnop C += 1
3. When C >= end_nonnop C := begin_nonnop

## What is considered to be halt
mem[C] is 33 or mem[C] os 124 and A is 59048

## What is infinite loop without I/O
1. begin_nonnop >= end_nonnop
2. No A reader and A writer and mem reader and mem writer, is it?

## Tbh
Can't I have a mapping set of group where next nonnop locates?