**NOTE: This page is currently not complete.  In the meantime, view the `syntax.txt` file in the repository.**

This page contains the documentation for all instructions in CSASM in alphabetical order.  
Instructions with an operand will have the operand's type listed beside it.  
Examples:  `bit <u8>`, `ldelem <i32|^u32>`

When referring to objects on the stack, `A`, `B` and `C` will be used to denote the objects.  They are pushed to the stack in this order:
```
push C
push B
push A
```

- [A](https://github.com/absoluteAquarian/CSASM/wiki/Instructions#abs)
- [B](https://github.com/absoluteAquarian/CSASM/wiki/Instructions#bin)

## abs
Pops `A` (a number) and pushes its absolute value.

## add
Pops `A` and `B`, then pushes `B + A`.  
If either `B` or `A` are of type `str`, then string concatenation will be executed instead: `B.ToString() + A.ToString()`  
Otherwise, the types of `A` and `B` must match.

## and
Pops `A` and `B` (both are integers) then pushes `B & A` (bitwise-AND).  
The types of `A` and `B` must match.

## asl
Pops `A` (an integer), then pushes `A << 1`.

## asr
Pops `A` (an integer), then pushes `A >> 1`.

## bin
Pops `A` (an integer), then pushes a `str` of its binary representation without leading zeroes.

## binz
Pops `A` (an integer), then pushes a `str` of its binary representation with leading zeroes.

## bit \<u8\>
Pops `A` (an integer), then pushes the bit at the zero-based position `<u8>`.  
If the value of the argument exceeds the bit length of `A`, a `0` is pushed instead.

Example usage:
```
push 40   ; 0011 0010
push 5    ;   ^
bit
          ; Value on stack: 32
```

## bits
Pops `A` (an `f32` or `f64`), then pushes an `i32` (if `A` was an `f32`) or an `i64` (if `A` was an `f64`) set to the bit representation of `A`.

Example usage:
```
push 1.9   ; f64
bits
           ; Value on stack:  4611235658464650854
           ; Value in binary: 0011111111111110011001100110011001100110011001100110011001100110
           ; Value type:      i64
```

## br \<label\>
Jumps execution to the label `<label>` unconditionally.

## brfalse \<label\>
Pops `A`.  If any of the following is true, then execution will jump to `<label>`.
- `A` is a `str`, `~arr` or `obj` and is null
- `A` is a `char` and is `\0`
- `A` is a `bool` and is `false`
- `A` is a number and is equal to `0`

## brtrue \<label\>
Pops `A`.  If any of the following is true, then execution will jump to `<label>`.
- `A` is a `str`, `~arr` or `obj` and is not null
- `A` is a `char` and is not `\0`
- `A` is a `bool` and is `true`
- `A` is a number and is not equal to `0`

## bytes
Pops `A`, then pushes an approximation of how many bytes of memory it takes up.