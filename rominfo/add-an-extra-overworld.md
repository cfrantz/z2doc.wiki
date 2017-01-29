# How to hack in an extra Overworld

Zedla2's world numbering scheme is sligtly hacky because of it's history
as an FDS game.  We can take advantage of this to hack in an extra
overworld.

The overworlds are numbered 0, 1 and 2, and are packed into the low two
bits of the world number in the overworld transfer tables.  Overworld `1`
is always the second overworld in whichever PRG bank happens to be mapped.
Since the overworld number is packed into two bits, there is one more possible
overworld number: `3`.

In [Understanding World Numbers](world-numbers), I describe the code which
selects a bank based on the overworld.  That code selects a PRG bank based
on which overworld we want to transfer to, and which is the previous overworld.
By replacing that code with a lookup table and increasing the ROM size of
the game, we can add another overworld.

### Lookup Table

Here is the lookup table for selecting a ROM bank based on overworld nubmers
(where `N` is whatever bank we store overworld 3 into):

|Prev. World \ Next World | 0 | 1 | 2 | 3 |
|------------------------:|---|---|---|---|
| 0                       | 1 | 1 | 2 | N |
| 1                       | 1 | 1 | 2 | N |
| 2                       | 1 | 2 | 2 | N |
| 3                       | 1 | N | 2 | N |


### Increase the ROM size

First, we increase the ROM size from 8 PRG banks to 16 PRG banks.  Insert
zeros into the file starting at bank 7, through to bank 14.  Place the orginal
bank 7 in bank 15.

Now, fix the `set_bank7` subroutine that is in every bank.

In every bank (except bank 7), it looks like this:

```
bf95: a907          LDA #$07
bf97: 20ccbf        JSR $bfcc
```

In bank 7 (which is now bank 15), it is the same, except `$bfcc` is replaced
with `$ffcc`.

In order to fix this routine, and allow the ROM to run, you need to change the
bank number loaded into the `A` register to `15`.

After this is fixed for every bank (now banks 0, 1, 2, 3, 4, 5, 6 and 15),
you should have a functioning ROM with 8 banks of free space.

### Encode the lookup table into the ROM

Now, we will put the lookup table into bank 15 of the ROM.  In my dump
of the ROM, in bank 15 at `$ffe0` is the ASCII string `LEGEND OF ZELDA2`.
Since this is not code and the internal text encoding in the game is not
ASCII, this must be an artefact placed in the ROM by whoever dumped it.
All of the other banks have a string of 16 `$FF`s at that location.

I have chosen to make the new overworld live in bank 7 (which is now
empty space). You can put in any bank.

Place the lookup table at bank 15 address `$FFE0`.

```
FFE0: 01 01 01 01 01 01 02 07 02 02 02 02 07 07 07 07
```

### Rewrite the bank selection logic

The code for selecting the overworld bank begins at `$cd4a` in bank 15.
Considering the location of our lookup table, let's rewrite it like this:

```
cd4a: ad0607        LDA $0706     # Get overworld number
cd4d: 0a            ASL A         # times 4
cd4e: 0a            ASL A
cd4f: 0d0a07        ORA $070a     # plus previous overworld number
cd52: a8            TAY           # into index Y
cd53: b9e0ff        LDA $ffe0,Y   # load bank from lookup table
cd56: 8d6907        STA $0769     # store in bank-to-switch-to
cd59: 8d6907        STA $0769
cd5c: 20ccff        JSR $ffcc     # load bank
cd5f: ade0bf        LDA $bfe0     # load pseudo-bank
```

You'll note the extra store to `$769`.  The lookup-table code is actually
3-bytes shorter than the original code.  The extra store isn't hurting anything
and could be replaced with `NOP`s.

You'll also note the load from `$bfe0` refered to as a *pseudo-bank*.
This will be covered in **Loading the correct CHR banks**.

### Loading the correct overworld map

In [PRG Bank Info](PRG_bank_info), I explain that each PRG bank which
contains maps has a set of pointers at `$8500` which point to graphics
and overworlds in that bank.  Zelda2 determines which overworld to
load by consulting a lookup table which has offsets from `$8508` (the
first overworld map in that bank).

Unfortunately, the table is exactly 3 bytes long and is immediately
followed by another table.  We can, however, move this table to somewhere
else in the ROM.

```
cdbe: ae0607        LDX $0706      # Get overworld number
cdc1: bd27cd        LDA $cd27,X    # Load header offset
cdc4: aa            TAX            # into index X
cdc5: bd0885        LDA $8508,X    # Load address into zero page $02 and $03
cdc8: 8502          STA $02
cdca: bd0985        LDA $8509,X
cdcd: 8503          STA $03
```

As you can see, we can simply move the table at bank 15 `$cd27` to somewhere
else.  Since there are a few free bytes available at the end of bank 15,
I suggest `$fff0`:

```
FFF0: 00 02 00 00
```

An offset of `$00` will load the overworld 3 pointer from `$8508` in
whichever bank it is located in (e.g. bank 7).

### Loading the correct CHR banks

The arrangement of CHR banks, at least for overworlds is to load
a CHR bank number that is twice the number of the loaded PRG bank.  Since we
now have an overworld in bank 7, the original code would have caused
CHR banks 14 and 15 to be loaded.  Those CHR banks do not have overworld
graphics and result in garbled side-view areas.

In order to remedy this, in each of the PRG banks which contain map data
(e.g. overworld, palace and towns) we use a byte of free space at the end
of each bank to encode the bank number, *except* for new banks.

In new banks (bank 7 in this case), we will encode the CHR bank we want,
divided by two.

### Actually adding the overworld

Now that the ROM is set up to handle another overworld, we can create
a new one.  Since the PRG banks contain code and data, the easiest way to
accomplish this is to copy an existing overworld bank into bank 7 and
then edit the maps.

## TODO

* Figure out where the taken items bitmap is for overworld 3.  Does it end
up sharing the bitmap with the *towns* world?

* Figure out the North/South dividing line for overworld 3.  In vanilla,
there is a table in bank 7 at `$cb32` which has the mason-dixon line.
