# Future plans

This page tries to track future plans, in terms of the 'language' support. Lots of these are attempts to clean up the syntax. I kinda wish I could move away from trying to be C compatible, but it'd probably help with additional tools.

## ~~Actually handle gotos~~ added

There's absolutely no reason why ``goto`` shouldn't work, just trust the programmer that they're giving a valid label and pop it out. We already create labels when they're injected anyway.

## ~~Optimize call/return branches~~ added

If the only thing that happens in a conditional is a call or return, it can instead be merged with the jump. So something like
```
if (s7 != 0) return;
```
should be
```
compare s7, 0
return Z
```
rather than a jump plus return.

## Handle nonnative comparisons with warnings

Instead of just saying "hey we can't handle greater than with register compares" it might be smart to throw a warning and actually implement it
properly by flipping the register set (convert to ``<=``) and do the jump C/jump Z pair - if you actually need greater than it's kinda stupid
to not allow it.

## Replace ``psm``s with intrinsic functions

The goal here is to make prettier assembly, so sticking assembly in places where it doesn't make sense is just annoying. So just add stuff like
```
__pb_rotateleft(&sX);
__pb_shiftleft_with0(&sX);
__pb_shiftleft_with1(&sX);
__pb_shiftleft_arith(&sX);
```

etc.

## Carry/zero flag access

Using "C/Z" for carry/zero flag tests is simple but I should probably replace it with something that is more explicit and easier to understand. Probably something like:

```
do {
   __pb_rotateleft(&s0);
} while (__pb_carry_condition());
```

## Handle multi-register constants more C-syntactically

More a long term goal, but instead of the "s0.s1" syntax (which sadly I like) it might make sense to define stuff more like

```
uint16_t myValue __attribute__((register("s0,s1")));
```

or maybe just defining a PicoBlaze macro and having a ``kcpsm6`` header to maybe have cleaner syntax like
```
DECLARE_MULTIREGISTER(myValue, s0, s1);
```

## Make fetch and input actually _return_ something

Instead of

```
fetch(RAM_VALUE, &s0)
```
we really want
```
s0 = fetch(RAM_VALUE);
```

## Function arguments??

It'd be nice to actually allow function arguments? Who knows? There are C hacks using initializers which could lead to something like

```
I2C_send3((PicoBlaze) { .s4=0x01, .s5=0x1E, .s6=0x3F });
```
which could be automatically syntactically converted to
```
s4 = 0x01;
s5 = 0x1E;
s6 = 0x3F;
I2C_send3();
```

## abandon C entirely?

the other possibility here would be to abandon C entirely and if we want to do a control-flow graph thing, we just have a separate parser. Who knows.