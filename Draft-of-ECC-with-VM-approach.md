```
X = result
Y = a
Z = b
P = c


CLR carry
MOV index, size
MOVW tmp, X
begin_of_loop:
    LD Y+, a
    LD Z+, b
    ADD a, b
    CLR b
    ROL b
    ADD a, carry
    ADDC b, zero
    ST X+, a
    MOV carry, b
    SUBI index, 1
BRCC begin_of_loop
MOVW X, tmp
MOVW Y, mod

CLR carry
MOV index, size
MOVW tmp, X
begin_of_loop:
    LD Y+, a
    LD Z+, b
    ADD a, b
    CLR b
    ROL b
    ADD a, carry
    ADDC b, zero
    ST X+, a
    MOV carry, b
    SUBI index, 1
BRCC begin_of_loop
MOVW X, tmp
MOVW Y, mod

mod_sub:
    sub r = a - b
    add tmp = r + mod
    if carry: swap tmp, r
    ret

mod_add:
    add r = a + b
    sub tmp = r - mod
    if old_carry || !carry: swap tmp, r
    ret

mod_mul:
    zero res
    forbits b:
        mod_add tmp2 = res + a
        if old_old_carry: swap tmp2, res
        mod_add a = a + a

mod_mul:
    zero res
    forbytes_begin  // push two bytes: 0 index and undefined byte to stack
    forbytes_update b, endloop // increment index on stack, update byte on stack with new one, if no more, jump to label
        mulbyte+1 tmp = a * byte
        add+1 res = res + tmp
        divmod+1 tmp = res / mod, res = res % mod
        mulbyte+1 a = a * 256
        divmod+1 tmp = a / mod, a = a % mod
    endloop

mul+1:
    zero+1 res
    forbytes b:
        mulbyte+1 tmp = a * byte
        add+1 res = res + tmp
        mulbyte+1 a = a * 256

mod_remove_sign:
    add+1 tmp = res + mod
    if carry: swap tmp, res


extended_gcd: old_r, r => old_s
    set s = 0
    set old_s = 1
    loop_begin:
        divmod tmp2 = old_r / r, tmp3 = old_r % r
        mul+1 tmp2 = tmp2 * s
        sub+1 tmp2 = old_s - tmp2
        swap old_s, s
        swap tmp2, s
        swap old_r, r
        swap tmp3, r
        if old_old_carry: goto loop_begin
    mod_remove_sign old_s = old_s % mod

point_m: px py qx qy => res
    sub tmp = px - qx
    if zero: goto equal
        mod_sub tmp = (px - qx) % p
        extended_gcd res = (1 / tmp) % p
        mod_sub tmp = (py - px) % p
        mod_mul res = tmp * res
        ret
    equal:
        mod_add tmp = py * py
        extended_gcd res = (1 / tmp) % p
        mod_mul tmp = px * px
        mod_add tmp = tmp + tmp
        mod_add tmp = tmp + tmp
        mod_add tmp = tmp + curve_a
        mod_mul res = tmp * res

point_add: px py qx qy => rx ry
    TODO: px==qx && py!=py => return Inf
    point_m m = point_m(px py qx qy)
    mod_mul rx = m * m
    mod_sub rx = rx - px
    mod_sub rx = rx - qx
    mod_sub ry = px - rx
    mod_mul ry = m * ry
    mod_sub ry = ry - py


sub       r = a - b
add       r = a + b
divmod    v = a / b, r = a % b, tmp
mulbyte   r = a * ?
gotoif    bit, not, location
ret       remove_stack_elements
call      location, copy_stack_1, copy_stack_2, ...
swap      a, b
set       r = value
forbytes_begin
forbytes_update  a, location

```

Nice example: https://github.com/alexmgr/tinyec/blob/master/tinyec/ec.py