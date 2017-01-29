### Connections

The *Connections* section allows you to control where the exits from
this map lead.

![sideview-exit-list](images/sideview-exit-list.png)

Each exit (Left, Down, Up & Right) has a destination area and
a destination screen.  The destination screen controls where
in the destination area Link will appear.

Typically:

* A left exit will have a destination screen of `3` on the target map, causing
Link to enter that map from the right.
* A right exit will have a destination screen of `0` on the target map, causing
Link to enter that map from the left.
* Up and Down exits will have a destination screen in the middle of the target
map, which corresponds to the location of an elevator or open ceiling on the
target map.

NOTE: Many sideview exits in Zelda 2 do not make sense.  In this example
the right exit goes to `west_hyrule 60`, but it should go `Outside`.
I have no explanation for this.

