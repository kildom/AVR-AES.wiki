```

#define INSTR 0x23

const uint8_t program = {
    INSTR(ROTSUB, ST, 0, 0, 4),
    INSTR(ROTSUB, ST, 0, 1, 4),
    //...
};

void rot(uint8_t* src, uint8_t* dst, uint8_t opt, uint8_t srcIndex, uint8_t dstIndex)
{
    // read 4 times: src[srcIndex] -> src[srcIndex] step by dstIndex with sign
    // sbox if opt
}

void accmul(uint8_t* src, uint8_t* dst, uint8_t opt, uint8_t srcIndex, uint8_t dstIndex)
{
    // dst[3 * opt] ^= dstIndex *GF2MUL* src[srcIndex]
}

void colcopy(uint8_t* src, uint8_t* dst, uint8_t opt, uint8_t srcIndex, uint8_t dstIndex)
{
    // copy column from src to dest. If opt set xor with destination
}

void setptr(uint8_t* src, uint8_t* dst, uint8_t opt, uint8_t srcIndex, uint8_t dstIndex)
{
    // assumtion dst == aux
    uint8_t** ptr_pointer = ((uint8_t**)dst) - (AUX_OFFSET - PTR_PTR_OFFSET);
    *ptr_pointer = src + srcIndex;
}

/*

ROWSUB:
    ROTSUB 0 @ST, 4
    ROTSUB 1 @ST, 4
    ROT    1 @ST, 4
    ROTSUB 14 @ST, -4
    ROT    14 @ST, -4
    ROTSUB 15@ST, -4
    RET

MIXCOLS:
    SETPTR 0 @ST
    CALL   4, MIXONECOL
    RET

MIXONECOL:
    COPYCOL 0 @PTR > 0 @AUX
    CALL    4, POLY
    SETPTR  4 @PTR
    RET

POLY:
    ACCMUL 2, 0 @AUX > 0 @PTR
    ACCMUL 3, 1 @AUX > 0 @PTR
    ACCMUL 1, 2 @AUX > 0 @PTR
    ACCMUL 1, 3 @AUX > 0 @PTR
    ROT    0 @PTR, 1  // or 3 @PTR, -1
    ROT    0 @AUX, 1  // or 3 @AUX, -1
    RET

ADDKEY:
    XORCOL 0 @KEY > 0 @ST
    XORCOL 4 @KEY > 4 @ST
    XORCOL 8 @KEY > 8 @ST
    XORCOL 12 @KEY > 12 @ST
    RET

INCADDKEY:
    CALL    1, ADDKEY
    COPYCOL 12 @KEY, 0 @AUX
    ROTSUB  0 @AUX, 1
    ACCMUL  2, 4 @AUX > 0 @AUX
    XORCOL  0 @AUX > 0 @KEY
    XORCOL  0 @KEY > 1 @KEY
    XORCOL  1 @KEY > 2 @KEY
    XORCOL  2 @KEY > 3 @KEY
    XORCOL  0 @AUX > 0 @AUX
    ACCMUL  2, 4 @AUX > 3 @AUX
    ROT     1 @AUX, 1
    RET

ROUND:
    CALL 1, ROWSUB
    CALL 1, MIXCOLS
    CALL 1, INCADDKEY
    RET

CIPHER:
    CALL 1, INCADDKEY
    CALL 9, ROUND
    CALL 1, ROWSUB
    CALL 1, ADDKEY
    RET

VM_STATE:
    0 1 aes state ptr
    2 3 aes key ptr
    4 5 aux ptr
    6 7 ptr ptr
    8...AUX
 */

void call(uint8_t* src, uint8_t* dst, uint8_t opt, uint8_t srcIndex, uint8_t dstIndex)
{
    // assumtion src == aux
    uint8_t* state = src - AUX_OFFSET;
    uint8_t addr = ((opt & 0x7) << 1) | (dstIndex << 4);
    while (srcIndex)
    {
        vm_internal(state, addr);
        srcIndex--;
    }
}

void vm(uint8_t pc, uint8_t* state, uint8_t* key)
{
    uint8_t* vm_state[8] = { state, key };
    vm_state[2] = &vm_state[4];
    // TODO: set Rcon in state
    vm_internal(vm_state, pc);
}

void vm_internal(uint8_t** vm_state, uint8_t pc)
{
    while (1) {
        uint8_t instr = program[pc++];
        if (instr == 0x00) break; // call with src != aux 
        uint8_t param = program[pc++];
        uint8_t code = instr >> 5;
        uint8_t* src = pointers[(instr & 0x18) >> 3];
        uint8_t* dst = pointers[(instr & 0x06) >> 1];
        uint8_t srcIndex = (param & 0xF0) >> 4;
        uint8_t dstIndex = param & 0xF0;
        instr_funcs[code](src, dst, code, srcIndex, dstIndex);
    }
}
```
