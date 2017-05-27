# Dynamic CHR Banks

## Sending Horsehead home to Palace 5

There has been a meme in the Zelda 2 community lately about sending Horsehead
home to Palace 5.  People who have played the original Japanese version of the
game recall that in Palace 5, Horsehead guards the false wall on the way to
the flute, whereas in the US release, a blue Iron Knuckle guards false wall.

The reason for this change is that Nintendo also changed the boss of Palace 5
from a stronger version of Helmethead to Boss Gooma.  The sprite for Gooma
is huge: a 24x48 pixel sprite (a 3x3 grid of 8x16 pixel sprites).  By
comparison, Horsehead (and Helmethead) are 16x48 pixels (a 2x3 grid of 8x16
pixel sprites).  In order to fit Gooma into the graphics bank, the sprites for
Horse- and Helmet-head had to be removed.

You can see in the two images below the arrangement of Horse- and Helmet-head
sprites and Gooma sprites (sprites `08` to `2c`):

#### CHR banks 0x09 and 0x17
![bank09](images/chr09.bmp)
![bank17](images/chr17.bmp)

Normally, Zelda 2 will load new CHR banks when changing between an overworld
and a sideview area.  When the player enters Palace 5, banks 0x16 and 0x17 are
loaded to display Palace 5.  If we could somehow convince the game to load
bank 0x09 (or any bank with Horsehead sprites in the right positions)
when the player is in the false-wall room, we could put Horsehead back into
Palace 5.

## How to do it

The game actually reloads the CHR banks on every room transition, but no
code in the game changes the CHR bank number on room transitions, so its always
reloading the same bank.  By injecting a short subroutine into the room
transition logic, we can cause the game to load whichever bank we like.

Rather than implement this as a one-off hack to put Horsehead back into P5,
we should develop a generalized techinique so the entire game could be
enhanced with additional graphics in side-view areas.

### Where to inject the hack

By examining *LemmyPis* disassembly, we can see where to hook the sideview
transition logic: in the subroutine `take_side_exit` we notice that the
new sideview area is stored in the `area_code` location:

```
take_side_exit
...
lda      $6AFC,y       ; 0x1cf75 $CF65 B9 FC 6A        ; Connectivity Data Table
pha                    ; 0x1cf78 $CF68 48              ;
and      #$FC          ; 0x1cf79 $CF69 29 FC           ; keep bits xxxx xx..
cmp      #$FC          ; 0x1cf7b $CF6B C9 FC           ;
bne      LCFB2         ; 0x1cf7d $CF6D D0 43           ;

...

LCFB2
lsr                    ; 0x1cfc2 $CFB2 4A              ;
lsr                    ; 0x1cfc3 $CFB3 4A              ;
sta      $0561         ; 0x1cfc4 $CFB4 8D 61 05        ; Area Code
pla                    ; 0x1cfc7 $CFB7 68              ;
```

The `sta` at `$cfb4` stores the new side-view area that we are transitioning
to.

### A general technique

Since every "world" in Zelda 2 can have 64 side-view areas, we should try
to only store information about rooms where we actually want to change the
CHR bank.  To use Horsehead in P5 as an example, we want to load a bank with
Horsehead graphics in the false wall room and the regular P5 bank in all other
rooms.

The false wall room is room `56`.  The room before it (to the left) is room
`55`.  Since there are no alternate routes through palace 5, we can consider
rooms 55 and 56 is gateways which control which graphics we care about.

We can then encode our data as `<room> <bank> [<room> <bank> ...] <terminator>`.

```
0x37 0x16 0x38 0x09 0xff
```

We will have our hack examine this table on each room transition and load a
new CHR bank for matching rooms.

Since each 'world' can have 64 rooms and there are multiple worls in Zelda 2,
we need to make sure we are examining the right data on sideview transition.
The game already has a function to uniquely identify areas,
known in LemmyPis disassembly as
`bank7_FUNCTION_CONVERT_706_and_707_to_Rx5plusW`.  We can use this function
to uniquely identify the relevant table.

Lastly, in order to have enough ROM space to store this table, we should try
to use a bank other than bank 7 (which is nearly full).  I propose we use
bank 0, which has plenty of free space.

### Implementation

Assumptions:

1. We put the code at `$aa40` in bank 0 because its free space.
2. We put the data table from `$ab00` to `$abff` and give 16 bytes to each
unique `Rx5plusW` value (to use P5 as an example `R*5+W` is
`2 (east hyrule) * 5 + 3 == 13`).

```
asm b=0 0xaa40
    jsr $cf30               ; get region*5+world
    asl                     ; 16 bytes per region/world combo
    asl
    asl
    asl
    tax
    lda $ab00,x             ; table at $ab00
    bmi $0f                 ; negative value means end
    cmp $0561               ; equal to room number?
    beq $04                 ; yes, get and load chr bank
    inx                     ; nope, inc pointer
    inx
    bne $f2                 ; check next value
    lda $ab01,x
    sta $076e               ; Sideview graphics CHR bank to load
    jmp $ffc9               ; load bank in $0769 and return
.end
    
# palace 5 is (region 2)*5 + (world 3) --> 13: 0xabd0
# For room 55 (0x37) load banks 0x16 and 0x17
# For room 56 (0x38) load banks 0x08 and 0x09
wbp b=0 0xabd0 0x37 0x16 0x38 0x8
```

### Patch into take_side_exit

```
asm b=7 0xcfb4
    jsr $ff4c               ; Jump to a stub in bank 7
.org $ff4c
    sta $0561               ; store room
    jsr $ffc5               ; load bank 0
    jmp $aa40               ; jump to routine in bank 0
.end
```
