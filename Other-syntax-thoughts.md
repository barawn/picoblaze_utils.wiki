* Memory and IO as fixed arrays

What if instead of having fetch/store and input/output, we defined

```
uint8_t kport[16];
uint8_t ioport[256];
uint8_t mem[64];
```

Obviously we would throw an error if someone tried to do ``s0 = kport[0]`` but that's not a big deal. Then our functions might look like

```
void init() {
   kport[ BUFFER_CTRL ] = HSK_RESET;
   I2C_init();
   curPtr = I2C_ADDR_SP_START-1;
   curPacket = 0x80;
   do {
      curPtr++;
      sA = mem[curPtr];
      I2C_test();
   } while (!(__shiftright_arith(curPacket)));
   curPacket ^= 0xFF;
   curPacket &= 0x7F;
   mem[scratch_PRESENT] = curPacket;
}
```
   
Dunno. Worth thinking about. 