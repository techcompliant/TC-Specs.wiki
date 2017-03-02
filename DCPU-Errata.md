# DCPU Errata

This page describes obscure details of the DCPU spec, in order to keep the [main spec](https://github.com/techcompliant/TC-Specs/tree/master/CPU/DCPU.md) simple.

## Operand Combinations

This can be a confusing point, but the principle is simple: operands are evaluated right to left, and the `b` operand might be both read and written.

The order is always:

1. Read `a`
2. Read `b`
3. Write to `b`
4. Write extra registers (`EX`; `I` and `J` for `STI` and `STD`)

Where some of those steps might be omitted, depending on the instruction being executed.

This principle can guide us through all the tricky combinations, mostly involving `EX` and the stack:

```
set push, pop    ; No effect.

set push, 6
set push, peek ; Duplicates the top argument,
               ; so there are two 6s on the stack now.

jsr pop   ; Pops the target address first, then pushes the PC.

set push, 5
set push, 9
add push, pop   ; Leaves 14 alone on the stack.
; View this as popping 5 and 9, adding them, and pushing 14.
```

In general, `push` in the `b` slot of a math operation that both reads and writes `b` (`ADD`, `SHL`, etc.) is equivalent to `peek` - it pops and then pushes the value, so the stack depth does not change.

For instructions that only read their arguments, like `IFE`, nothing gets pushed back onto the stack.

```
set push, 5
set push, 7
ife pop, pop   ; Some assemblers may insist on spelling this as "ife push, pop"
  set pc, foo  ; Would not run. Both the 5 and 7 have been popped off the stack.
```

Similarly, referencing `SP` follows the order above:

```
; Suppose SP is 0xffee right now.
set push, sp   ; Now SP is 0xffed, and [0xffed] contains 0xffee.

set sp, pop    ; This sets SP to [SP]. SP gets incremented first,
               ; but then gets overwritten.

; Suppose SP is 0xffee and [0xffee] is 7.
add sp, pop    ; This pops the 7 and increments SP to 0xffef.
               ; Then we add 7 to 0xffef, yielding 0xfff6, and set SP to 0xfff6.
```

`PICK n` is relative to the current `SP` at that place in the order:

```
; These two are equivalent:
set pick 0, a
set peek, a

set push, 6
set push, 3
set push, pick 1 ; Reaches back to the 6 and pushes another 6.
                 ; So the stack is now (6 3 6).

; Using that same stack of (6 3 6):
add pick 1, pop  ; Pops a 6, reads the other, then overwrites it with 12.
; Stack now contains (12 3) - 3 is on top.

; Nobody said the argument to PICK had to be small, or positive.
set PICK -2, 3   ; Works fine. Some assemblers might insist on PICK 0xfffe.
```

Finally, there are permutations involving `EX`. These are mostly straightforward: `EX` is always written last.

```
set ex, 5
add ex, 3 ; Adds 5 to 3 to produce 8, and sets EX to 8 -
          ; but then EX is set to 0 because no overflow.

set ex, 0x8400
add ex, ex ; That adds to 0x800, which is overflow, so EX is set to 1.

set ex, 324
set a, 19
adx a, ex    ; ADX is b = b + a + EX, so A is set to:
             ; 19 + 324 + 324 = 667. EX is set to 0.
```

## Signed Division

Consider the division identity: if `b / a = q`, with remainder `r`, we must have `b = a * q + r`.

What is `-7 / 2`? With floating point, the true answer is `-3.5`, but with integers there are two answers that satisfy the division identity:

1. `-3` remainder `-1`: `-7 = 2 * (-3) - 1`
2. `-4` remainder `1`: `-7 = 2 * (-4) + 1`

The DCPU is specified to always round quotients towards 0, which corresponds to (1) above.

Considering all four combinations of signs, we have:

1. `7 / 2 = 3 R 1`; `7 = 2 * 3 + 1`
    - Note that this is always the case for unsigned `DIV` and `MOD`.
2. `(-7) / 2 = -3 R -1`; `7 = 2 * (-3) - 1` as above.
3. `7 / -2 = -3 R 1`; `7 = (-2) * (-3) + 1`
4. `(-7) / -2 = 3 R -1`; `7 = (-2) * 3 - 1`

So in all four cases, the division identity is satisfied, and so is the property
that the quotient is positive **iff** the signs of the operands match.                                                           