| Header Pin | GPIO Number | Connection |
|------------|-------------|------------|
| J1 P1      | 0           | available  |
| J1 P2      | 1           | available  |
| J1 P3      | 2           | available  |
| J1 P4      | 3           | available  |
| J1 P5      | 4           | available  |
| J1 P6      | 5           | available  |
| J1 P7      | 6           | `g_cart`  [1] |
| J1 P8      | 7           | `g_nmi`   [2] |
| J6 P1      | 8           | gd0        |
| J6 P2      | 9           | gd1        |
| J6 P3      | 10          | gd2        |
| J6 P4      | 11          | gd3        |
| J6 P5      | 12          | gd4        |
| J6 P6      | 13          | gd5        |
| J6 P7      | 14          | gd6        |
| J6 P8      | 15          | gd7        |
| J2 P4      | 16          | `g_dir`     |
| J2 P3      | 17          | `g_halt`    |
| J2 P2      | 18          | `g_slenb`   |
| J2 P1      | 19          | `g_spoon`   |
| J5 P8      | 20          | `g_reset`   |
| J5 P7      | 21          | `g_eclk`    |
| J2 P8      | 22          | `g_wc`      |
| J2 P7      | 26          | `g_rc`      |
| J2 P6      | 27          | `g_wd`      |
| J2 P5      | 28          | `g_rd`      |

[1] Unless you cut JP2, making GPIO 6 available.

[2] Unless you cut JP3, making GPIO 7 available.

Signals gd0-gd7 from the Pico are connected to Coco's data bus D0-D7
via a bidirectional level-shifting tristate buffer.  

Pico output `g_dir` determines the direction of that buffer.
If `g_dir` is HIGH, the buffer inputs the Coco data bus and outputs
to the Pico.  If `g_dir` is low, the buffer inputs from the Pico
and outputs to the Coco data bus (only do this on a Coco Read cycle!).

Pico output `g_spoon` is the active-low Output Enable for
another buffer, whose inputs are `g_halt`, `g_slenb`,
`g_cart`, and `g_nmi`.  When `g_spoon` is LOW, those signals
will be copied to Coco's /HALT, /SLENB, /CART, and /NMI signals.
When `g_spoon` is HIGH, the buffer is turned off, and those
four Coco signals are unaffected.

| Control Port Addrs | Data Port Addrs | How to Config |
|--------------------|-----------------|---------------|
| FF68 & FF69        | FF6A & FF6B     | default [3]   |
| FF60 & FF61        | FF62 & FF63     | [4] ... Pin 1       |
| FF68 & FF69        | FF6A & FF6B     | [4] ... Pin 2       |
| FF70 & FF71        | FF72 & F763     | [4] ... Pin 3       |
| FF78 & FF79        | FF7A & F76B     | [4] ... Pin 4       |

[3] The default address, if you do not cut JP1.

[4] Cut JP1 and connect J5 Pin 5 to the named pin on J5.


