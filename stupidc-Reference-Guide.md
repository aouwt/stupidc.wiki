# Built in

## Statements

`<comment>`

`include(&library or #"filename");`

`system(&BE_6502);`

`if(condition, { code if true });`

`if(condition, { code if true }, { code if not true });`

`while(condition, { code } );`

`def(%variable);`

`mem(%variable, #elements);`

`data(:label, #value(s) or &*);`

`set(%variable, value);`

`asm(&"Assembly source to insert");`

`sub($subroutine, { code });`

`func(*function, { code });`

`return(value);`

`inline(~inline, { code });`

`reset({ code });`

`irq({ code });`

`nmi({ code });`

`irq(&on or off);`

`halt();`

## Functions

`.and(value, value)`

`.or(value, value)`

`.xor(value, value)`

`.not(value)`

`.sum(value, value)`

`.diff(value, value)`

`.rotl(value, value)`

`.rotr(value, value)`

`.shiftl(value, value)`

`.shiftr(value, value)`

`.pullarg()`

## Booleans

`?eq(value, value)`

`?ne(value, value)`

`?not(value)`

`?lt(value, value)`

`?gt(value, value)`

---

# stupidc.scl

## Inline subroutines

`~push(value);`

## Functions

`*b2s(value)`

`*i2s(value)`

`*pull(value)`

---

## lcd.scl

## Subroutines

`$lcd.init(initcommand);`

`$lcd.print(string);`

`$lcd.print.chr(character);`

## Functions

`*isready()`

---

# via.scl

*timer is not supported currently*

## Inline subroutines

`~via.a.io(I/O modes);`

`~via.a(status);`

`~via.b.io(I/O modes);`

`~via.b(status);`

## Symbols

`:via.a`

`:via.a.io`

`:via.b`

`:via.b.io`
