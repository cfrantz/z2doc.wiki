# Understanding and Moving Hidden Overworld Spots

In Zelda II, there are two special hidden spots in Eastern Hyrule: New Kasuto
and the Hidden Palace aka P6.  Moving New Kasuto and Hidden Palace is tricky.

## The Connector table for Hidden Spots

The real overworld connector table at `{ bank:2 address:0x861f }` uses
connection 49 for New Kasuto and connection 53 for Hidden Palace.  Since these
spots require special action from Link to unlock them, the game encodes their
Y coordinate as zero, which keeps them off of the overworld map until they
are activated.

The game stores actual Y coordinate in a special hidden connections table
at `{ bank:7 address:0xdf66 }`.  Recall that in the normal connections table,
the Y coordinate encodes the `external_world` flag in bit 7 and includes
an offset of 30; the `hidden_y_coordinate` is the same encoding.

```
hidden_connections_table:
    db $35, $31
hidden_y_coordinate:
    db $e6, $d1
```

Detecting that Link can activate the hidden connection is basically hardcoded
into the game.  In order to change the locations of the hidden spots, you must
change the hardcoded parameters.

Both New Kasuto and Hidden Palace have similar sets of hardcoded parameters:

* The overworld on which the spot is located.
* The Y coordinate of the activation spot.
* The X coordinate of the activation spot.
* The Y coordinate to return Link to when he exits the area.
* New Kasuto only: an X-coordinate discriminator.
* Hidden Palace only: a PPU macro to draw the Palace tile to the screen.

## New Kasuto

For New Kasuto, the relvant bit of hardcoding is at `{ bank:7 address:0xdf8b }`.

Studying *LemmyPi*s analysis, we deduce: 

* The overworld comparison is at `$df91`.
* The Y coordinate comparison is at `$df9b`, and is the true Y coordinate, not
  including the y-offset that is normally stored in the connection table.
* The X coordinate is at `$dfa1`, and seems to be one more than the actual X
  coordinate of New Kasuto.

```
bank7_Related_to_Hidden_Town_revealed                                          ;
txa                                    ; $DF8B 8A                      ;
beq      LDFBD                         ; $DF8C F0 2F                   ;
lda      $0706                         ; $DF8E AD 06 07                ; Current Region
cmp      #$02                          ; $DF91 C9 02                   ; Region 02 = East Hyrule
bne      LDFD1                         ; $DF93 D0 3C                   ; if NOT 02, return
cpx      #$03                          ; $DF95 E0 03                   ;
bne      LDFB9                         ; $DF97 D0 20                   ;
lda      $04                           ; $DF99 A5 04                   ; Y Units Offset in Overworld
cmp      #$33                          ; $DF9B C9 33                   ; Y Coordinate of Hidden Kasuto ???
bne      LDFD1                         ; $DF9D D0 32                   ;
lda      L0000                         ; $DF9F A5 00                   ;
cmp      #$3E                          ; $DFA1 C9 3E                   ; X Coordinate of Hidden Kasuto ???
bne      LDFD1                         ; $DFA3 D0 2C                   ;
```

The game also hardcodes the Y position to which Link should return when exiting
to the overworld. This Y coordinate includes the overworld offset and
is stored at `{ bank:7 address:0xccca }`, immediately after the *discrimator*.

The *discriminator* is located at `{ bank:7 address:0xccc3 }`.  Recall
that this contains the true X coodinate.  The *discriminator* allows the game
to determine if the special return-to-overworld is from New Kasuto or from
Hidden Palace.

```
lda      #$3D                          ; $CCC3 A9 3D                   ; A = 3D
cmp      $6A3F,y                       ; $CCC5 D9 3F 6A                ; Area Byte 1 (X Position)
bne      LCCAF                         ; $CCC8 D0 E5                   ;
lda      #$51                          ; 0x1ccda $CCCA A9 51                   ; A = 51
```

## Hidden Palace

For Hidden Palace, the relevant bit of hardcoding is at `{ bank:2 address:0x8368 }`:


Studying *LemmyPi*s analysis, we deduce: 

* The overworld comparison is at `$836b`.
* The Y coordinate comparison is at `$8371`. This is the Y coordinate of the
  **call spot**, and includes the overworld Y offset.
* The X coordinate is at `$8377`.  Again this is the **call spot**.

```
bank2_Check_for_Hidden_Palace_spot
lda      $0706                         ; $8368 AD 06 07                 ; Current Region
cmp      #$02                          ; $836B C9 02                    ; Region 02 = East Hyrule
bne      L838E                         ; $836D D0 1F                    ; if NOT 02, return
lda      $73                           ; $836F A5 73                    ; Y position on map
cmp      #$64                          ; $8371 C9 64                    ; Y position of Hidden Palace call spot
bne      bank2_Check_for_Spider_in_OW  ; $8373 D0 12                    ;
lda      $74                           ; $8375 A5 74                    ; X position on map
cmp      #$2D                          ; $8377 C9 2D                    ; X position of Hidden Palace call spot
bne      bank2_Check_for_Spider_in_OW  ; $8379 D0 0C                    ;
```

The game also hardcodes the Y position to which Link should return when exiting
to the overworld. This Y coordinate includes the overworld offset and
is stored at `{ bank:7 address:0xccaf }`:

```
lda      #$66                          ; $CCAF A9 66                   ; A = 66
bne      LCCCC                         ; $CCB1 D0 19                   ;
```

Lastly, when Hidden Palace is revealed, a *PPU Macro* is executed.  The
macro simply blits the palace tile onto the map (why this is done differently
from how New Kasuto is blitted onto the map, I have no idea).  The format of the
macro is `<16-bit big-endian PPU addr> <number of bytes> <bytes...>`.
The macro repeats this format until it terminates with an `$FF`.

The macro is at `{ bank:7 address:0xdf6a }`.  In the vanilla game, the macro
is the following sequence of bytes:

```
    db $23,$1A,$02,$60,$62,$23,$3A,$02
    db $61,$63,$23,$F6,$01,$FB,$FF
```

In English:

* At `$231A`, write 2 bytes: `$60, $62`
* At `$233A`, write 2 bytes: `$61, $63`
* At `$23F6`, write 1 byte: `$FB`
* End of macro (`$FF`)

To understand how to modify this macro, understand that the PPU address encodes
the true position where the Palace tiles should appear:

```
    ppu_addr1 = 0x2000 + 2 * (32*(y % 15) + (x % 16)) + 0x800 * (y % 30 / 15)
    ppu_addr2 = ppu_addr1 + 32
```

I did not bother figuring out the computation for the last address -- it
encodes the palette change.  Since the palette portion of PPU RAM is a packed
bitfield, determining what to write requires knowledge of nearby tiles.
I simply punted and ignored this and wrote a terminator byte (`$FF`) into
byte 10 of the macro.

## The Tile Transform Table

If you want to move Hidden Palace or Hidden Kasuto to a location that is not
a desert tile or forest tile (repsectively), you need to update the tile
transfrom table.  At `{ bank:7 address:0xdf5e }` is a pair of 4-byte tables
encoding *from* tiles (the first 4 bytes) and *to* tiles (the second 4 bytes).
When the game transforms the desert or forest tile into the palace or
town tile, it searches for the *from* tile in the table and turns it into the
*to* tile.  If you were to move Hidden Palace to a different type of tile and
neglect to update this table, Hidden Palace won't appear.


From Lemmy's disassembly, these are the vanilla game values:

```
bank7_Table_for_OW_tiles_that_transform_into_another_type
;0E -> 04   Rock   -> Desert
;0F -> 04   Spider -> Desert
;04 -> 02   Desert -> Palace
;06 -> 00   Forest -> Town
.byt    $0E,$0F,$04,$06                ; $DF5E 0E 0F 04 06
bank7_Transform_into_this
.byt    $04,$04,$02,$00                ; $DF62 04 04 02 00
```

## Conclusion

To move the hidden spots:

* Write a `$00` into the real connection table for connections 49 and/or 53.
* Write the value you *would have written* to the connection table into the
  corresponding location of the `hidden_y_coordinate` table.
* Rewrite the operands of the `cmp` instructions which determine if Link can
  activate the spot.  Pay attention to the specific details of each
  spot (is it the true position, does it include the overworld offset, etc)
* Rewrite the return Y coordinate.
* Rewrite the specific bits of each spot: the *discriminator* for New Kasuto,
  and the *PPU macro* for Hidden Palace.
