# How to increase the size of the Overworld

In Zelda2, Overworlds have two limitations:

* The compressed overworld must fit into 896 bytes.
* The overworld has a fixed size of 64 x 75 tiles.

The first limitation is based how the game utilizes the 8KB cartridge RAM.
The second limitation is simply hardcoded into the code of the game.

Both of these limitations can be overcome.

### Changing the RAM address of the overworld.

In the vanilla game, the game code copies compressed overworld maps from
ROM to `$7c00 - $7f80`, and then builds a table of pointers to rows at `$6000`.
**Dwedit**'s documentation and casual inspection suggest that the area of
RAM located at `$7a00 - $7bff` is unused.  If we were to use this area for
the overword, we could store compressed overworld maps from `$7a00 - $7f80`,
giving us a total of 1408 bytes for overworlds.

The code which copies from ROM to RAM is located in bank 7, at `$cdc1`.

```
cdbe: ae0607        LDX $0706        # load overworld number into X
cdc1: bd27cd        LDA $cd27,X      # overworld number to map pointer offset
cdc4: aa            TAX              # into index X
cdc5: bd0885        LDA $8508,X      # Load overworld pointer to $02-$03
cdc8: 8502          STA $02
cdca: bd0985        LDA $8509,X
cdcd: 8503          STA $03
cdcf: b102          LDA ($02,Y)      # Copy 256 bytes to $7c00
cdd1: 99007c        STA $7c00,Y
cdd4: c8            INY
cdd5: d0f8          BNE $f8 (target=cdcf)
cdd7: e603          INC $03         # Next page
cdd9: b102          LDA ($02,Y)     # Copy 256 bytes to $7d00
cddb: 99007d        STA $7d00,Y
cdde: c8            INY
cddf: d0f8          BNE $f8 (target=cdd9)
cde1: e603          INC $03         # Next page
cde3: b102          LDA ($02,Y)     # Copy 256 bytes to $7e00
cde5: 99007e        STA $7e00,Y
cde8: c8            INY
cde9: d0f8          BNE $f8 (target=cde3)
cdeb: e603          INC $03         # Next page
cded: b102          LDA ($02,Y)     # Copy 128 bytes to $7f00
cdef: 99007f        STA $7f00,Y
cdf2: c8            INY
cdf3: 10f8          BPL $f8 (target=cded)
```

We note this is a copy loop from an arbitrary pointer at $02-$03 in the
zero page to a fixed region in RAM.  If we were to back up to address
`$cd98`, we would notice a copy loop with a fixed source of `$88a0` and fixed
destination of `$7000`.  This loop copies the enemy lists from ROM to
RAM.

```
cd98: a000          LDY #$00        # Start of 256 byte copy loop
cd9a: b9a088        LDA $88a0,Y     # load from source
cd9d: 990070        STA $7000,Y     # store to dest
cda0: c8            INY
cda1: d0f7          BNE $f7 (target=cd9a) # 256 times
cda3: b9a089        LDA $89a0,Y
cda6: 990071        STA $7100,Y
cda9: c8            INY
cdaa: d0f7          BNE $f7 (target=cda3) # 256 times
cdac: b9a08a        LDA $8aa0,Y
cdaf: 990072        STA $7200,Y
cdb2: c8            INY
cdb3: d0f7          BNE $f7 (target=cdac) # 256 times
cdb5: b9a08b        LDA $8ba0,Y
cdb8: 990073        STA $7300,Y
cdbb: c8            INY
cdbc: d0f7          BNE $f7 (target=cdb5) # 256 times
```

By generalizing these loops, we can save space and increase the amount of
ROM copied to RAM for the overworld maps.

### Generalizing the copy loop

The current overworld map is 3.5 256-byte pages, and we'd like to have
our overworld maps be as large as possible.  Therefore, it is a requirement
of our copy loop to have half-page granularity.

Secondly, we should try to fit our copy loop within the ROM space of the
current copy loop so we can avoid using the precious free space in bank 7.

Such a loop might look like this:

```
cd98: 4cc6cd        JMP $cdc6       # jump past our implanted loop

# copy_rom_ram:
# Upon entry:
#   X-reg contains the number of 128-byte chunks to copy.
#   $02-$03 contain the source address
#   $20-$21 contain the destination address
cd9b: a000          LDY #$00              # Initialize start index
cd9d: b102          LDA ($02,Y)           # load from source
cd9f: 9120          STA ($20,Y)           # store to dest
cda1: c8            INY
cda2: 10f9          BPL $f9 (target=cd9d) # do it 128 times
cda4: ca            DEX                   # decrement counter
cda5: f00e          BEQ $0e (target=cdb5) # done yet?
cda7: b102          LDA ($02,Y)           # load from source
cda9: 9120          STA ($20,Y)           # store to dest
cdab: c8            INY
cdac: d0f9          BNE $f9 (target=cda7) # 128 more times
cdae: e603          INC $03               # increment source pointer
cdb0: e621          INC $21               # increment dest pointer
cdb2: ca            DEX                   # decrement counter
cdb3: d0e8          BNE $e8 (target=cd9d) # not done? do it again.
cdb5: 60            RTS                   # return to caller

# Fill with NOPs all the way to $cdc6
cdb6: ea            NOP
```

I picked `$20-$21` to hold the dest pointer because these bytes seem to
represent the presence of a projectile in side-scroll areas.  It seems
very unlikely these bytes have any use during an overworld switch.

Now that we have the copy loop, lets use it.

### Using the copy loop

Lets start by making our ROM have equivalent functionality to a vanilla
ROM in terms of what is copied and where.

```
# Copy overworld to RAM
cdc6: ae0607        LDX $0706       # load overworld number into X
cdc9: bd27cd        LDA $cd27,X     # overworld to map pointer offset
cdcc: aa            TAX             # into index X
cdcd: bd0885        LDA $8508,X     # put ROM pointer into $02-$03
cdd0: 8502          STA $02
cdd2: bd0985        LDA $8509,X
cdd5: 8503          STA $03
cdd7: a900          LDA #$00        # put destination $7c00 into $20-$21
cdd9: 8520          STA $20
cddb: a97c          LDA #$7c
cddd: 8521          STA $21
cddf: a207          LDX #$07        # 7 half-pages == 896 bytes
cde1: 209bcd        JSR $cd9b       # copy

# Copy enemy list to RAM
cde4: a9a0          LDA #$a0        # load source $88a0 into $02-$03
cde6: 8502          STA $02
cde8: a988          LDA #$88
cdea: 8503          STA $03
cdec: a970          LDA #$70        # load dest $7000 into $20-$21 (address
cdee: 8521          STA $21         #   $20 should still be 0)
cdf0: a208          LDX #$08        # 8 half-pages == 1024 bytes
cdf2: 209bcd        JSR $cd9b       # copy
```

At this point, the modified ROM should be equivalent to an unmodified ROM.
Technically, the ROM to RAM copies are 1 to 2 clocks slower per byte
copied (~3000 clocks total), but again, this copy is during an overworld
switch, so it is not part frame-by-frame gameplay.

### Increasing the overworld compressed length

To increase the maximum allowed compressed length of the overworld, we
can simply change our copy setup at `$cdd7`.

```
cdd7: a900          LDA #$00        # put destination $7a00 into $20-$21
cdd9: 8520          STA $20
cddb: a97a          LDA #$7a
cddd: 8521          STA $21
cddf: a20b          LDX #$0b        # 11 half-pages == 1408 bytes
cde1: 209bcd        JSR $cd9b       # copy
```

There is one more location we have to modify.  In bank 0 at `$87f3`,
the game loads `$7c00` into `$0e-$0f` and then builds a table of overworld
rows at in RAM at `$6000`.  We have to change this value as well.

```
87f3: a900          LDA #$00        # load $7c00 into $0e-$0f
87f5: 850e          STA $0e
87f7: a97c          LDA #$7c
87f9: 850f          STA $0f
```

We just have to change the high word of the pointer to `$7a`:

```
87f7: a97a          LDA #$7a
```

At this point, your modified ROM should function equivalently to a vanilla
ROM, but the size of compressed overworlds has increased from 896 bytes to
1408 bytes.

## Increasing the dimensions of overworld maps

It is also possible to increase the overworld map dimensions from
64 x 75 tiles to 64 x 97 tiles.

This size limitation is based on the overworld destinations table

* The X coordinate byte reserves 6 bits for X position (0 to 63)
* The Y coordinate byte reserves 7 bits for Y position (0 to 127)
* There is a builtin Y coordinate offset of 30: `127 - 30 = 97`

I have chosen 96 as the vertical size, because 96 is a nice even number.

During map decompression, there are 3 locations in bank 0 which check
the vertical size of the overworld map: `$8824`, `$8922` and `$8c29`.
Each of these is a `CMP` instruction:

```
8824: c94b          CMP #$4b

8922: c94b          CMP #$4b

8c29: c94b          CMP #$4b
```

You can simply change each of the `$4b`s into `$60`s.

In addition, each bank which contains an overworld (banks 1 and 2) has
code which checks the overworld dimensions at `$83cf` in that bank:

```
83cf: a500          LDA $00                 # Get X coordinate
83d1: c940          CMP #$40                # compare with 64
83d3: b02f          BCS $2f (target=8404)   # too big, bail out
83d5: a501          LDA $01                 # Get Y coordinate
83d7: 38            SEC
83d8: e91e          SBC #$1e                # Minus offset of 30
83da: 8504          STA $04
83dc: c94b          CMP #$4b                # compare with 75
83de: b024          BCS $24 (target=8404)   # too big, bail out
```

You also must change these `$4b`s into `$60`s.

Now you have a Zelda2 ROM capable of supporting 64 x 96 tile overworlds.

## More

There is another copy loop in bank 7 at `$cdf5` which copies the overworld
destination table from ROM to `$6a00` in RAM.  The length of this copy loop
is exactly `$258` bytes.  It is very likely we could use our generalized
copy loop to copy `$280` bytes with no ill effects.  This would also free up
a few more bytes in bank 7.
