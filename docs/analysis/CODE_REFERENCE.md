# Generated Code Reference

## Scope and Method

I generate this reference with `scripts/analyze_codebase.py` from the verified build and the preserved sources, so edit the script rather than this file. Logical source-line numbers count the normalised module lines. Main-region spans include code, embedded data and the reserved road buffer, so they are not function sizes. The direct transfers leave out fall-through, indirect control, vector dispatch, macro expansion and runtime operand patches. A symbol can name an internal branch point or data as well as a callable routine.

---

## Main Modules in Assembly Order

| Module             | Bytes | Lines | Origin |
| ------------------ | ----- | ----- | ------ |
| `TYCOON-TEX`       | 45    | 144   | 1992   |
| `VARS`             | 0     | 319   | 1992   |
| `EXTRA-MEMORY`     | 0     | 25    | 2026   |
| `MACROS`           | 0     | 33    | 2026   |
| `JOYSTIK`          | 83    | 97    | 2026   |
| `IRQ`              | 107   | 157   | 2026   |
| `SETUP`            | 19    | 30    | 1992   |
| `UTILS`            | 138   | 174   | 1992   |
| `TABLES`           | 324   | 94    | 1992   |
| `RASTER-ROUTINES`  | 262   | 229   | 1992   |
| `SCREEN-SETUP`     | 315   | 117   | 1992   |
| `PIXEL-MOVE STUFF` | 121   | 128   | 1992   |
| `LANDSCAPE`        | 61    | 79    | 2026   |
| `MOVE-SPACEY`      | 214   | 224   | 2026   |
| `PRINT-MAN`        | 89    | 97    | 2026   |
| `ANIMATIONS`       | 250   | 117   | 2026   |
| `FIRING/MEGACODE`  | 319   | 309   | 1992   |
| `JUMPING-CODE`     | 81    | 102   | 2026   |
| `OIL-PRES/GAUGE`   | 157   | 140   | 2026   |
| `COMPLETED-GAUGE`  | 81    | 123   | 1992   |
| `MESSAGE-STUFF`    | 64    | 80    | 2026   |
| `WHOOPPEE-MESSAGE` | 292   | 31    | 1992   |
| `ROTATOR-!`        | 56    | 74    | 2026   |
| `DEATH-MARCH !`    | 199   | 214   | 2026   |
| `SINKER !`         | 70    | 64    | 1992   |
| `ROAD/BUILDER`     | 239   | 279   | 2026   |
| `SCR/BUFFER-ON`    | 29    | 34    | 1992   |
| `HIGH-STUFF`       | 513   | 541   | 2026   |
| `TITLE-PAGE`       | 435   | 296   | 1992   |
| `PLAY-GAME`        | 234   | 216   | 2026   |
| `ALTERABLES`       | 168   | 142   | 2026   |
| `MAGNIFICENT`      | 137   | 138   | 2026   |
| `GLOP-ANIMATIONS`  | 189   | 163   | 1992   |
| `FLASH-COLOURS`    | 51    | 76    | 2026   |
| `SET-SHEET`        | 134   | 164   | 1992   |
| `INTERRUPT-ALIENS` | 327   | 346   | 1992   |
| `ARROW-PRINT`      | 69    | 62    | 2026   |
| `JET/PLANE-PRINT`  | 123   | 118   | 1992   |
| `BASIC-ALIENS`     | 46    | 59    | 2026   |
| `BALL-PRINT`       | 65    | 64    | 2026   |
| `BOUNC/BALL-MVE`   | 180   | 184   | 2026   |
| `BREAK-IN-PIPE`    | 201   | 239   | 2026   |
| `SUICIDE/OBJ-MOVE` | 173   | 183   | 1992   |
| `KAMAKAZE-PRINT`   | 65    | 64    | 2026   |
| `SCORE-ROUTINES`   | 51    | 63    | 1992   |
| `EXPLOSIONS`       | 162   | 196   | 2026   |
| `STARTER`          | 217   | 174   | 1992   |
| `KWAHERI`          | 329   | 300   | 2026   |
| `JO/KE SELECTION`  | 116   | 89    | 1992   |
| `KEY-SCAN`         | 50    | 74    | 2026   |
| `PAUSER`           | 57    | 76    | 2026   |
| `SOUND`            | 155   | 196   | 1992   |
| `ALIEN-CHRGET`     | 60    | 91    | 2026   |
| `CHAR-TABLES`      | 432   | 92    | 2026   |
| `LEVEL-OVER`       | 231   | 180   | 2026   |
| `BUSTER`           | 158   | 161   | 2026   |
| `DIFFICULTY`       | 247   | 298   | 2026   |
| `DEMO-MEGA/CODE`   | 83    | 98    | 2026   |
| `DOUBLE-BIT`       | 130   | 73    | 2026   |

---

## Source Locations

`ALIEN-CHRGET` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/001_ALIEN-CHRGET.seq); 904 raw bytes, 91 logical lines.

`ALTERABLES` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/002_ALTERABLES.seq); 1043 raw bytes, 142 logical lines.

`ANIMATIONS` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/003_ANIMATIONS.seq); 1420 raw bytes, 117 logical lines.

`ARROW-PRINT` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/004_ARROW-PRINT.seq); 443 raw bytes, 62 logical lines.

`BACKUP-VARS` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/005_BACKUP-VARS.seq); 6166 raw bytes, 309 logical lines.

`BALL-PRINT` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/006_BALL-PRINT.seq); 404 raw bytes, 64 logical lines.

`BASIC-ALIENS` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/007_BASIC-ALIENS.seq); 494 raw bytes, 59 logical lines.

`BONUS` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/008_BONUS.seq); 99 raw bytes, 18 logical lines.

`BOUNC/BALL-MVE` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/009_BOUNC~2FBALL-MVE.seq); 1833 raw bytes, 184 logical lines.

`BREAK-IN-PIPE` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/010_BREAK-IN-PIPE.seq); 2224 raw bytes, 239 logical lines.

`BUSTER` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/011_BUSTER.seq); 1181 raw bytes, 161 logical lines.

`CDATA-ARROW` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/012_CDATA-ARROW.seq); 236 raw bytes, 17 logical lines.

`CDATA-BOMB` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/013_CDATA-BOMB.seq); 129 raw bytes, 12 logical lines.

`CDATA-DESERT` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/014_CDATA-DESERT.seq); 360 raw bytes, 23 logical lines.

`CDATA-HIL1` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/015_CDATA-HIL1.seq); 1564 raw bytes, 49 logical lines.

`CDATA-HIL2` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/016_CDATA-HIL2.seq); 1562 raw bytes, 48 logical lines.

`CDATA-HIL3` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/017_CDATA-HIL3.seq); 1562 raw bytes, 48 logical lines.

`CDATA-HIL4` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/018_CDATA-HIL4.seq); 1562 raw bytes, 48 logical lines.

`CDATA-HIL5` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/019_CDATA-HIL5.seq); 1562 raw bytes, 48 logical lines.

`CDATA-HILLS` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/020_CDATA-HILLS.seq); 1099 raw bytes, 50 logical lines.

`CDATA-ICELAND` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/021_CDATA-ICELAND.seq); 474 raw bytes, 24 logical lines.

`CDATA-JET/PLANE` – [preserved input](../../Original%20Source%20Recovered/1992/CDATAJET.SEQ); 364 raw bytes, 19 logical lines.

`CDATA-NORM/PIPE` – [preserved input](../../Original%20Source%20Recovered/1992/CDATANOR.SEQ); 683 raw bytes, 36 logical lines.

`CDATA-PIPE/BREAK` – [preserved input](../../Original%20Source%20Recovered/1992/CDATAPIP.SEQ); 804 raw bytes, 44 logical lines.

`CDATA-PIPES` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/022_CDATA-PIPES.seq); 552 raw bytes, 28 logical lines.

`CDATA-SUICIDE` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/023_CDATA-SUICIDE.seq); 211 raw bytes, 13 logical lines.

`CDATA-TEXMAN` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/024_CDATA-TEXMAN.seq); 386 raw bytes, 17 logical lines.

`CHAR#1` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/025_CHAR~231.seq); 5140 raw bytes, 87 logical lines.

`CHAR#2` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/026_CHAR~232.seq); 682 raw bytes, 13 logical lines.

`CHAR-TABLES` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/027_CHAR-TABLES.seq); 2330 raw bytes, 92 logical lines.

`COMPLETED-GAUGE` – [preserved input](../../Original%20Source%20Recovered/1992/COMPLETE.SEQ); 1094 raw bytes, 123 logical lines.

`DEATH-MARCH !` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/028_DEATH-MARCH_~21.seq); 2008 raw bytes, 214 logical lines.

`DEMO-MEGA/CODE` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/029_DEMO-MEGA~2FCODE.seq); 689 raw bytes, 98 logical lines.

`DIFFICULTY` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/030_DIFFICULTY.seq); 2556 raw bytes, 298 logical lines.

`DOUBLE-BIT` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/031_DOUBLE-BIT.seq); 875 raw bytes, 73 logical lines.

`EXPLOSIONS` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/032_EXPLOSIONS.seq); 1764 raw bytes, 196 logical lines.

`EXTRA-MEMORY` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/033_EXTRA-MEMORY.seq); 206 raw bytes, 25 logical lines.

`FIRING/MEGACODE` – [preserved input](../../Original%20Source%20Recovered/1992/FIRINGME.SEQ); 3142 raw bytes, 309 logical lines.

`FLASH-COLOURS` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/034_FLASH-COLOURS.seq); 558 raw bytes, 76 logical lines.

`GLOP-ANIMATIONS` – [preserved input](../../Original%20Source%20Recovered/1992/GLOPANIM.SEQ); 1434 raw bytes, 163 logical lines.

`HEXER` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/035_HEXER.seq); 193 raw bytes, 41 logical lines.

`HIGH-STUFF` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/036_HIGH-STUFF.seq); 4054 raw bytes, 541 logical lines.

`INIT-ALIENS` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/037_INIT-ALIENS.seq); 1187 raw bytes, 73 logical lines.

`INTERRUPT-ALIENS` – [preserved input](../../Original%20Source%20Recovered/1992/INTERRUP.SEQ); 3664 raw bytes, 346 logical lines.

`IRQ` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/038_IRQ.seq); 1125 raw bytes, 157 logical lines.

`JET/PLANE-PRINT` – [preserved input](../../Original%20Source%20Recovered/1992/JETPLANE.SEQ); 966 raw bytes, 118 logical lines.

`JO/KE SELECTION` – [preserved input](../../Original%20Source%20Recovered/1992/JOKESELE.SEQ); 1019 raw bytes, 89 logical lines.

`JOYSTIK` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/039_JOYSTIK.seq); 680 raw bytes, 97 logical lines.

`JUMPING-CODE` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/040_JUMPING-CODE.seq); 827 raw bytes, 102 logical lines.

`KAMAKAZE-PRINT` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/041_KAMAKAZE-PRINT.seq); 453 raw bytes, 64 logical lines.

`KEY-SCAN` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/042_KEY-SCAN.seq); 650 raw bytes, 74 logical lines.

`KWAHERI` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/043_KWAHERI.seq); 2448 raw bytes, 300 logical lines.

`LANDSCAPE` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/044_LANDSCAPE.seq); 669 raw bytes, 79 logical lines.

`LEVEL-OVER` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/045_LEVEL-OVER.seq); 1387 raw bytes, 180 logical lines.

`MACROS` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/046_MACROS.seq); 160 raw bytes, 33 logical lines.

`MAGNIFICENT` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/047_MAGNIFICENT.seq); 1229 raw bytes, 138 logical lines.

`MESSAGE-STUFF` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/048_MESSAGE-STUFF.seq); 469 raw bytes, 80 logical lines.

`MOVE-SPACEY` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/049_MOVE-SPACEY.seq); 1663 raw bytes, 224 logical lines.

`OBJ` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/050_OBJ.seq); 22978 raw bytes, 385 logical lines.

`OIL-PRES/GAUGE` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/051_OIL-PRES~2FGAUGE.seq); 1359 raw bytes, 140 logical lines.

`PAUSER` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/052_PAUSER.seq); 578 raw bytes, 76 logical lines.

`PIXEL-MOVE STUFF` – [preserved input](../../Original%20Source%20Recovered/1992/PIXELMOV.SEQ); 957 raw bytes, 128 logical lines.

`PLAY-GAME` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/053_PLAY-GAME.seq); 1923 raw bytes, 216 logical lines.

`PRINT-MAN` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/054_PRINT-MAN.seq); 641 raw bytes, 97 logical lines.

`RASTER-ROUTINES` – [preserved input](../../Original%20Source%20Recovered/1992/RASTERRO.SEQ); 2813 raw bytes, 229 logical lines.

`ROAD/BUILDER` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/055_ROAD~2FBUILDER.seq); 2319 raw bytes, 279 logical lines.

`ROTATOR-!` – [preserved input](../../Original%20Source%20Recovered/2026/TycoonText-C16/056_ROTATOR-~21.seq); 474 raw bytes, 74 logical lines.

`SCORE-ROUTINES` – [preserved input](../../Original%20Source%20Recovered/1992/SCOREROU.SEQ); 619 raw bytes, 63 logical lines.

`SCR/BUFFER-ON` – [preserved input](../../Original%20Source%20Recovered/1992/SCRBUFFE.SEQ); 272 raw bytes, 34 logical lines.

`SCREEN-SETUP` – [preserved input](../../Original%20Source%20Recovered/1992/SCREENSE.SEQ); 1533 raw bytes, 117 logical lines.

`SET#1-CHAR/ASSEM` – [preserved input](../../Original%20Source%20Recovered/1992/SET1CHAR.SEQ); 304 raw bytes, 14 logical lines.

`SET#2-CHAR/ASSEM` – [preserved input](../../Original%20Source%20Recovered/1992/SET2CHAR.SEQ); 199 raw bytes, 10 logical lines.

`SET-SHEET` – [preserved input](../../Original%20Source%20Recovered/1992/SETSHEET.SEQ); 2193 raw bytes, 164 logical lines.

`SETUP` – [preserved input](../../Original%20Source%20Recovered/1992/SETUP.SEQ); 304 raw bytes, 30 logical lines.

`SINKER !` – [preserved input](../../Original%20Source%20Recovered/1992/SINKER.SEQ); 581 raw bytes, 64 logical lines.

`SOUND` – [preserved input](../../Original%20Source%20Recovered/1992/SOUND.SEQ); 1921 raw bytes, 196 logical lines.

`STARTER` – [preserved input](../../Original%20Source%20Recovered/1992/STARTER.SEQ); 2217 raw bytes, 174 logical lines.

`SUICIDE/OBJ-MOVE` – [preserved input](../../Original%20Source%20Recovered/1992/SUICIDEO.SEQ); 2101 raw bytes, 183 logical lines.

`TABLES` – [preserved input](../../Original%20Source%20Recovered/1992/TABLES.SEQ); 1221 raw bytes, 94 logical lines.

`TITLE-PAGE` – [preserved input](../../Original%20Source%20Recovered/1992/TITLEPAG.SEQ); 2786 raw bytes, 296 logical lines.

`TYCOON-TEX` – [preserved input](../../Original%20Source%20Recovered/1992/TYCOONTE.SEQ); 3071 raw bytes, 144 logical lines.

`UTILS` – [preserved input](../../Original%20Source%20Recovered/1992/UTILS.SEQ); 1306 raw bytes, 174 logical lines.

`VARS` – [preserved input](../../Original%20Source%20Recovered/1992/VARS.SEQ); 6243 raw bytes, 319 logical lines.

`WHOOPPEE-MESSAGE` – [preserved input](../../Original%20Source%20Recovered/1992/WHOOPPEE.SEQ); 492 raw bytes, 31 logical lines.

---

## Zero-Page Variables

| Symbol   | Address | Bytes | Source line |
| -------- | ------- | ----- | ----------- |
| `MESL`   | `$0002` | 2     | 10          |
| `XHIL`   | `$0004` | 1     | 11          |
| `HILCHR` | `$0005` | 1     | 12          |
| `HILLX`  | `$0006` | 1     | 13          |
| `JLEFT`  | `$0007` | 1     | 15          |
| `JRIGHT` | `$0008` | 1     | 16          |
| `JUP`    | `$0009` | 1     | 17          |
| `JDOWN`  | `$000A` | 1     | 18          |
| `JFIRE`  | `$000B` | 1     | 19          |
| `JMOVE`  | `$000C` | 1     | 20          |
| `RND`    | `$000D` | 4     | 22          |
| `SL`     | `$0011` | 2     | 24          |
| `CL`     | `$0013` | 2     | 25          |
| `ML`     | `$0015` | 2     | 27          |
| `MCL`    | `$0017` | 2     | 28          |
| `MANCOL` | `$0019` | 2     | 29          |
| `GNDX`   | `$001B` | 1     | 31          |
| `MESSX`  | `$001C` | 1     | 32          |
| `LANL`   | `$001D` | 2     | 34          |
| `CHRON`  | `$001F` | 1     | 36          |
| `ANISPD` | `$0020` | 1     | 38          |
| `ANINUM` | `$0021` | 1     | 39          |
| `FIRE`   | `$0022` | 1     | 41          |
| `JUMPIN` | `$0023` | 1     | 43          |
| `JUMPY`  | `$0024` | 1     | 44          |
| `MVELR`  | `$0025` | 1     | 46          |
| `LASL`   | `$0026` | 2     | 48          |
| `PRESLO` | `$0028` | 1     | 50          |
| `PRESHI` | `$0029` | 1     | 51          |
| `COMPLO` | `$002A` | 1     | 53          |
| `COMPHI` | `$002B` | 1     | 54          |
| `ROLL`   | `$002C` | 2     | 56          |
| `BUFPOI` | `$002E` | 1     | 58          |
| `PLONK`  | `$002F` | 1     | 59          |
| `BUFLEN` | `$0030` | 1     | 60          |
| `ROADLE` | `$0031` | 1     | 61          |
| `NUMBER` | `$0032` | 1     | 63          |
| `HISCR`  | `$0033` | 2     | 65          |
| `HISCL`  | `$0035` | 2     | 66          |
| `ONLYRD` | `$0037` | 1     | 68          |
| `TITLE`  | `$0038` | 1     | 70          |
| `COLL`   | `$0039` | 2     | 72          |
| `ARRL`   | `$003B` | 2     | 74          |
| `JETL`   | `$003D` | 2     | 75          |
| `ARRCL`  | `$003F` | 2     | 77          |
| `JETCL`  | `$0041` | 2     | 78          |
| `PBAL`   | `$0043` | 2     | 80          |
| `BALC`   | `$0045` | 2     | 81          |
| `RBAL`   | `$0047` | 2     | 82          |
| `BOML`   | `$0049` | 2     | 84          |
| `PSUIL`  | `$004B` | 2     | 86          |
| `RSUIL`  | `$004D` | 2     | 87          |
| `CSUIL`  | `$004F` | 2     | 88          |
| `PEXPL`  | `$0051` | 2     | 90          |
| `CEXPL`  | `$0053` | 2     | 91          |
| `STL`    | `$0055` | 2     | 93          |
| `DTL`    | `$0057` | 2     | 94          |
| `CTL`    | `$0059` | 2     | 95          |
| `BRKL`   | `$005B` | 2     | 97          |
| `THEL`   | `$005D` | 2     | 99          |
| `ENDL`   | `$005F` | 2     | 100         |
| `LASHIL` | `$0061` | 1     | 102         |
| `LEVEL`  | `$0062` | 1     | 104         |
| `LEVCNT` | `$0063` | 1     | 105         |
| `MAXCRA` | `$0064` | 1     | 107         |
| `NOMAN`  | `$0065` | 1     | 108         |
| `STAR1`  | `$0066` | 1     | 110         |
| `STARCT` | `$0067` | 1     | 111         |
| `BASDLY` | `$0068` | 1     | 113         |
| `OILTIT` | `$0069` | 1     | 115         |
| `MESCOL` | `$006A` | 1     | 120         |
| `INTYPE` | `$006B` | 1     | 122         |
| `HILSPD` | `$006C` | 1     | 124         |
| `GNDSPD` | `$006D` | 1     | 125         |
| `MVETEM` | `$006E` | 1     | 127         |
| `BLOOUT` | `$006F` | 1     | 128         |
| `WAKSPD` | `$0070` | 1     | 129         |
| `RCNT`   | `$0071` | 1     | 131         |
| `NOLEFT` | `$0072` | 1     | 133         |
| `NORIGT` | `$0073` | 1     | 134         |
| `SCRCNT` | `$0074` | 1     | 136         |
| `HILLCL` | `$0075` | 1     | 138         |
| `ROADCL` | `$0076` | 1     | 139         |
| `JTEMP`  | `$0077` | 1     | 141         |
| `FIRTEM` | `$0078` | 1     | 142         |
| `ANITEM` | `$0079` | 1     | 143         |
| `DEATH`  | `$007A` | 1     | 145         |
| `DEAD`   | `$007B` | 1     | 146         |
| `TDEAD`  | `$007C` | 1     | 148         |
| `DCOUNT` | `$007D` | 1     | 149         |
| `FINITO` | `$007E` | 1     | 150         |
| `STOP`   | `$007F` | 1     | 152         |
| `LIVES`  | `$0080` | 1     | 153         |
| `HISPNT` | `$0081` | 1     | 155         |
| `POSITN` | `$0082` | 1     | 156         |
| `LETTER` | `$0083` | 1     | 157         |
| `INCNT`  | `$0084` | 1     | 158         |
| `NUMB`   | `$0085` | 1     | 159         |
| `XBLOB`  | `$0086` | 1     | 161         |
| `ALTEM`  | `$0087` | 1     | 162         |
| `MENATW` | `$0088` | 1     | 163         |
| `TEMCNT` | `$0089` | 1     | 164         |
| `WALL`   | `$008A` | 1     | 165         |
| `STOPAN` | `$008B` | 1     | 166         |
| `DEMOD`  | `$008C` | 1     | 167         |
| `EXIT`   | `$008D` | 1     | 168         |
| `NICET`  | `$008E` | 1     | 169         |
| `FCOL2`  | `$008F` | 1     | 171         |
| `FLST1`  | `$0090` | 1     | 172         |
| `FLST2`  | `$0091` | 1     | 173         |
| `TPCNT`  | `$0092` | 1     | 175         |
| `RTEM`   | `$0093` | 1     | 176         |
| `PLA1`   | `$0094` | 1     | 178         |
| `PLA2`   | `$0095` | 1     | 179         |
| `PLACOL` | `$0096` | 1     | 180         |
| `HIL1`   | `$0097` | 1     | 182         |
| `HIL2`   | `$0098` | 1     | 183         |
| `HIL3`   | `$0099` | 1     | 184         |
| `COL1`   | `$009A` | 1     | 186         |
| `COL2`   | `$009B` | 1     | 187         |
| `COL3`   | `$009C` | 1     | 188         |
| `DONE`   | `$009D` | 1     | 190         |
| `ARRON`  | `$009E` | 1     | 192         |
| `ARROFF` | `$009F` | 1     | 193         |
| `ARRTEM` | `$00A0` | 1     | 194         |
| `ARRPRN` | `$00A1` | 1     | 195         |
| `JETON`  | `$00A2` | 1     | 197         |
| `RUBJET` | `$00A3` | 1     | 198         |
| `JETTEM` | `$00A4` | 1     | 199         |
| `PRJET`  | `$00A5` | 1     | 200         |
| `ALSTAT` | `$00A6` | 1     | 202         |
| `ARRCOL` | `$00A7` | 1     | 204         |
| `JETCOL` | `$00A8` | 1     | 205         |
| `BALLON` | `$00A9` | 1     | 207         |
| `BALCOL` | `$00AA` | 1     | 208         |
| `BALCNT` | `$00AB` | 1     | 209         |
| `PRBALL` | `$00AC` | 1     | 210         |
| `RUBBAL` | `$00AD` | 1     | 211         |
| `BALLX`  | `$00AE` | 1     | 212         |
| `BALMVE` | `$00AF` | 1     | 213         |
| `BALTEM` | `$00B0` | 1     | 214         |
| `RDTM`   | `$00B1` | 1     | 216         |
| `COMPBD` | `$00B2` | 1     | 218         |
| `PRBM`   | `$00B3` | 1     | 219         |
| `BY`     | `$00B4` | 1     | 220         |
| `BOMBD`  | `$00B5` | 1     | 221         |
| `BOMCOL` | `$00B6` | 1     | 222         |
| `BOMTEM` | `$00B7` | 1     | 223         |
| `SUICON` | `$00B8` | 1     | 225         |
| `SUITEM` | `$00B9` | 1     | 226         |
| `SUIY`   | `$00BA` | 1     | 227         |
| `SUIX`   | `$00BB` | 1     | 228         |
| `PRSUIC` | `$00BC` | 1     | 229         |
| `RUBSUI` | `$00BD` | 1     | 230         |
| `SUICOL` | `$00BE` | 1     | 231         |
| `SUICLF` | `$00BF` | 1     | 232         |
| `CHEAT`  | `$00C0` | 1     | 234         |
| `DISJUM` | `$00C1` | 1     | 236         |
| `EXPLON` | `$00C2` | 1     | 238         |
| `EXCNT`  | `$00C3` | 1     | 239         |
| `PREX`   | `$00C4` | 1     | 240         |
| `EXTEM`  | `$00C5` | 1     | 241         |
| `EXBITS` | `$00C6` | 1     | 242         |
| `HITCHR` | `$00C7` | 1     | 244         |
| `BULSHT` | `$00C8` | 1     | 245         |
| `SCRADD` | `$00C9` | 1     | 247         |
| `SCRTEM` | `$00CA` | 1     | 248         |
| `GOOD`   | `$00CB` | 1     | 250         |
| `EXCOL`  | `$00CC` | 1     | 252         |
| `YPIX`   | `$00CD` | 1     | 254         |
| `COUNTD` | `$00CE` | 1     | 255         |
| `BITS`   | `$00CF` | 2     | 256         |
| `OTEM`   | `$00D1` | 1     | 258         |
| `AMDO`   | `$00D2` | 1     | 259         |
| `DICK`   | `$00D3` | 1     | 261         |
| `THE`    | `$00D4` | 1     | 263         |
| `END`    | `$00D5` | 1     | 264         |
| `THEY`   | `$00D6` | 1     | 265         |
| `ENDY`   | `$00D7` | 1     | 266         |
| `PASCOL` | `$00D8` | 1     | 267         |
| `PAUSE`  | `$00D9` | 1     | 269         |
| `WHSND`  | `$00DA` | 1     | 271         |
| `SHITSO` | `$00DB` | 1     | 272         |
| `SOHI`   | `$00DC` | 1     | 273         |
| `SO1LEN` | `$00DD` | 1     | 274         |
| `SO2LEN` | `$00DE` | 1     | 275         |
| `STATEM` | `$00DF` | 1     | 277         |
| `BORIS`  | `$00E0` | 1     | 279         |
| `BALLFR` | `$00E1` | 1     | 281         |
| `SUIFRQ` | `$00E2` | 1     | 282         |
| `ARRFRQ` | `$00E3` | 1     | 283         |
| `JETFRQ` | `$00E4` | 1     | 284         |
| `BSKILL` | `$00E5` | 1     | 286         |
| `ESCAPE` | `$00E6` | 1     | 288         |
| `XTRA`   | `$00E7` | 1     | 289         |
| `COUNTL` | `$00E8` | 1     | 290         |
| `COUNTH` | `$00E9` | 1     | 291         |

---

## Symbols by Module

### TYCOON-TEX

| Symbol   | Address | Line | Kind              |
| -------- | ------- | ---- | ----------------- |
| `ABLE`   | `$182B` | 77   | data              |
| `AREA`   | `$1826` | 72   | data              |
| `DEMO`   | `$182C` | 78   | data              |
| `GETITN` | `$1816` | 56   | instruction-label |
| `JOYSEL` | `$182A` | 76   | data              |
| `NUMSEL` | `$1829` | 75   | data              |
| `SELIVE` | `$1827` | 73   | data              |
| `SOFLAG` | `$1828` | 74   | data              |

### VARS

| Symbol   | Address | Line | Kind     |
| -------- | ------- | ---- | -------- |
| `ALSTAT` | `$00A6` | 202  | reserved |
| `ALTEM`  | `$0087` | 162  | reserved |
| `AMDO`   | `$00D2` | 259  | reserved |
| `ANINUM` | `$0021` | 39   | reserved |
| `ANISPD` | `$0020` | 38   | reserved |
| `ANITEM` | `$0079` | 143  | reserved |
| `ARRCL`  | `$003F` | 77   | reserved |
| `ARRCOL` | `$00A7` | 204  | reserved |
| `ARRFRQ` | `$00E3` | 283  | reserved |
| `ARRL`   | `$003B` | 74   | reserved |
| `ARROFF` | `$009F` | 193  | reserved |
| `ARRON`  | `$009E` | 192  | reserved |
| `ARRPRN` | `$00A1` | 195  | reserved |
| `ARRTEM` | `$00A0` | 194  | reserved |
| `BACKGR` | `$FF15` | 310  | equate   |
| `BALC`   | `$0045` | 81   | reserved |
| `BALCNT` | `$00AB` | 209  | reserved |
| `BALCOL` | `$00AA` | 208  | reserved |
| `BALLFR` | `$00E1` | 281  | reserved |
| `BALLON` | `$00A9` | 207  | reserved |
| `BALLX`  | `$00AE` | 212  | reserved |
| `BALMVE` | `$00AF` | 213  | reserved |
| `BALTEM` | `$00B0` | 214  | reserved |
| `BASDLY` | `$0068` | 113  | reserved |
| `BITS`   | `$00CF` | 256  | reserved |
| `BLOOUT` | `$006F` | 128  | reserved |
| `BOMBD`  | `$00B5` | 221  | reserved |
| `BOMCOL` | `$00B6` | 222  | reserved |
| `BOML`   | `$0049` | 84   | reserved |
| `BOMTEM` | `$00B7` | 223  | reserved |
| `BORDER` | `$FF19` | 309  | equate   |
| `BORIS`  | `$00E0` | 279  | reserved |
| `BRKL`   | `$005B` | 97   | reserved |
| `BSKILL` | `$00E5` | 286  | reserved |
| `BUFLEN` | `$0030` | 60   | reserved |
| `BUFPOI` | `$002E` | 58   | reserved |
| `BULSHT` | `$00C8` | 245  | reserved |
| `BY`     | `$00B4` | 220  | reserved |
| `CEXPL`  | `$0053` | 91   | reserved |
| `CHEAT`  | `$00C0` | 234  | reserved |
| `CHRON`  | `$001F` | 36   | reserved |
| `CL`     | `$0013` | 25   | reserved |
| `COL1`   | `$009A` | 186  | reserved |
| `COL2`   | `$009B` | 187  | reserved |
| `COL3`   | `$009C` | 188  | reserved |
| `COLL`   | `$0039` | 72   | reserved |
| `COMPBD` | `$00B2` | 218  | reserved |
| `COMPHI` | `$002B` | 54   | reserved |
| `COMPLO` | `$002A` | 53   | reserved |
| `COUNTD` | `$00CE` | 255  | reserved |
| `COUNTH` | `$00E9` | 291  | reserved |
| `COUNTL` | `$00E8` | 290  | reserved |
| `CSUIL`  | `$004F` | 88   | reserved |
| `CTL`    | `$0059` | 95   | reserved |
| `DCOUNT` | `$007D` | 149  | reserved |
| `DEAD`   | `$007B` | 146  | reserved |
| `DEATH`  | `$007A` | 145  | reserved |
| `DEMOD`  | `$008C` | 167  | reserved |
| `DICK`   | `$00D3` | 261  | reserved |
| `DISJUM` | `$00C1` | 236  | reserved |
| `DONE`   | `$009D` | 190  | reserved |
| `DTL`    | `$0057` | 94   | reserved |
| `END`    | `$00D5` | 264  | reserved |
| `ENDL`   | `$005F` | 100  | reserved |
| `ENDY`   | `$00D7` | 266  | reserved |
| `ESCAPE` | `$00E6` | 288  | reserved |
| `EXBITS` | `$00C6` | 242  | reserved |
| `EXCNT`  | `$00C3` | 239  | reserved |
| `EXCOL`  | `$00CC` | 252  | reserved |
| `EXIT`   | `$008D` | 168  | reserved |
| `EXPLON` | `$00C2` | 238  | reserved |
| `EXTEM`  | `$00C5` | 241  | reserved |
| `FCOL2`  | `$008F` | 171  | reserved |
| `FINITO` | `$007E` | 150  | reserved |
| `FIRE`   | `$0022` | 41   | reserved |
| `FIRTEM` | `$0078` | 142  | reserved |
| `FLST1`  | `$0090` | 172  | reserved |
| `FLST2`  | `$0091` | 173  | reserved |
| `GNDSPD` | `$006D` | 125  | reserved |
| `GNDX`   | `$001B` | 31   | reserved |
| `GOOD`   | `$00CB` | 250  | reserved |
| `HIL1`   | `$0097` | 182  | reserved |
| `HIL2`   | `$0098` | 183  | reserved |
| `HIL3`   | `$0099` | 184  | reserved |
| `HILCHR` | `$0005` | 12   | reserved |
| `HILLCL` | `$0075` | 138  | reserved |
| `HILLX`  | `$0006` | 13   | reserved |
| `HILSPD` | `$006C` | 124  | reserved |
| `HISCL`  | `$0035` | 66   | reserved |
| `HISCR`  | `$0033` | 65   | reserved |
| `HISPNT` | `$0081` | 155  | reserved |
| `HITCHR` | `$00C7` | 244  | reserved |
| `INCNT`  | `$0084` | 158  | reserved |
| `INTYPE` | `$006B` | 122  | reserved |
| `JDOWN`  | `$000A` | 18   | reserved |
| `JETCL`  | `$0041` | 78   | reserved |
| `JETCOL` | `$00A8` | 205  | reserved |
| `JETFRQ` | `$00E4` | 284  | reserved |
| `JETL`   | `$003D` | 75   | reserved |
| `JETON`  | `$00A2` | 197  | reserved |
| `JETTEM` | `$00A4` | 199  | reserved |
| `JFIRE`  | `$000B` | 19   | reserved |
| `JLEFT`  | `$0007` | 15   | reserved |
| `JMOVE`  | `$000C` | 20   | reserved |
| `JRIGHT` | `$0008` | 16   | reserved |
| `JTEMP`  | `$0077` | 141  | reserved |
| `JUMPIN` | `$0023` | 43   | reserved |
| `JUMPY`  | `$0024` | 44   | reserved |
| `JUP`    | `$0009` | 17   | reserved |
| `LANL`   | `$001D` | 34   | reserved |
| `LASHIL` | `$0061` | 102  | reserved |
| `LASL`   | `$0026` | 48   | reserved |
| `LETTER` | `$0083` | 157  | reserved |
| `LEVCNT` | `$0063` | 105  | reserved |
| `LEVEL`  | `$0062` | 104  | reserved |
| `LIVES`  | `$0080` | 153  | reserved |
| `MANCOL` | `$0019` | 29   | reserved |
| `MAXCRA` | `$0064` | 107  | reserved |
| `MCL`    | `$0017` | 28   | reserved |
| `MENATW` | `$0088` | 163  | reserved |
| `MESCOL` | `$006A` | 120  | reserved |
| `MESL`   | `$0002` | 10   | reserved |
| `MESSX`  | `$001C` | 32   | reserved |
| `ML`     | `$0015` | 27   | reserved |
| `MULTI1` | `$FF16` | 312  | equate   |
| `MULTI2` | `$FF17` | 313  | equate   |
| `MVELR`  | `$0025` | 46   | reserved |
| `MVETEM` | `$006E` | 127  | reserved |
| `NICET`  | `$008E` | 169  | reserved |
| `NOLEFT` | `$0072` | 133  | reserved |
| `NOMAN`  | `$0065` | 108  | reserved |
| `NORIGT` | `$0073` | 134  | reserved |
| `NUMB`   | `$0085` | 159  | reserved |
| `NUMBER` | `$0032` | 63   | reserved |
| `OILTIT` | `$0069` | 115  | reserved |
| `ONLYRD` | `$0037` | 68   | reserved |
| `OTEM`   | `$00D1` | 258  | reserved |
| `OUCHAR` | `$FFD2` | 316  | equate   |
| `PASCOL` | `$00D8` | 267  | reserved |
| `PAUSE`  | `$00D9` | 269  | reserved |
| `PBAL`   | `$0043` | 80   | reserved |
| `PEXPL`  | `$0051` | 90   | reserved |
| `PLA1`   | `$0094` | 178  | reserved |
| `PLA2`   | `$0095` | 179  | reserved |
| `PLACOL` | `$0096` | 180  | reserved |
| `PLONK`  | `$002F` | 59   | reserved |
| `POSITN` | `$0082` | 156  | reserved |
| `PRBALL` | `$00AC` | 210  | reserved |
| `PRBM`   | `$00B3` | 219  | reserved |
| `PRESHI` | `$0029` | 51   | reserved |
| `PRESLO` | `$0028` | 50   | reserved |
| `PREX`   | `$00C4` | 240  | reserved |
| `PRJET`  | `$00A5` | 200  | reserved |
| `PRSUIC` | `$00BC` | 229  | reserved |
| `PSUIL`  | `$004B` | 86   | reserved |
| `RBAL`   | `$0047` | 82   | reserved |
| `RCNT`   | `$0071` | 131  | reserved |
| `RDTM`   | `$00B1` | 216  | reserved |
| `RND`    | `$000D` | 22   | reserved |
| `ROADCL` | `$0076` | 139  | reserved |
| `ROADLE` | `$0031` | 61   | reserved |
| `ROLL`   | `$002C` | 56   | reserved |
| `RSUIL`  | `$004D` | 87   | reserved |
| `RTEM`   | `$0093` | 176  | reserved |
| `RUBBAL` | `$00AD` | 211  | reserved |
| `RUBJET` | `$00A3` | 198  | reserved |
| `RUBSUI` | `$00BD` | 230  | reserved |
| `SCRADD` | `$00C9` | 247  | reserved |
| `SCRCNT` | `$0074` | 136  | reserved |
| `SCRTEM` | `$00CA` | 248  | reserved |
| `SHITSO` | `$00DB` | 272  | reserved |
| `SL`     | `$0011` | 24   | reserved |
| `SO1LEN` | `$00DD` | 274  | reserved |
| `SO2LEN` | `$00DE` | 275  | reserved |
| `SOHI`   | `$00DC` | 273  | reserved |
| `STAR1`  | `$0066` | 110  | reserved |
| `STARCT` | `$0067` | 111  | reserved |
| `STATEM` | `$00DF` | 277  | reserved |
| `STL`    | `$0055` | 93   | reserved |
| `STOP`   | `$007F` | 152  | reserved |
| `STOPAN` | `$008B` | 166  | reserved |
| `SUICLF` | `$00BF` | 232  | reserved |
| `SUICOL` | `$00BE` | 231  | reserved |
| `SUICON` | `$00B8` | 225  | reserved |
| `SUIFRQ` | `$00E2` | 282  | reserved |
| `SUITEM` | `$00B9` | 226  | reserved |
| `SUIX`   | `$00BB` | 228  | reserved |
| `SUIY`   | `$00BA` | 227  | reserved |
| `TDEAD`  | `$007C` | 148  | reserved |
| `TED`    | `$FF00` | 305  | equate   |
| `TEMCNT` | `$0089` | 164  | reserved |
| `THE`    | `$00D4` | 263  | reserved |
| `THEL`   | `$005D` | 99   | reserved |
| `THEY`   | `$00D6` | 265  | reserved |
| `TITLE`  | `$0038` | 70   | reserved |
| `TPCNT`  | `$0092` | 175  | reserved |
| `WAKSPD` | `$0070` | 129  | reserved |
| `WALL`   | `$008A` | 165  | reserved |
| `WHSND`  | `$00DA` | 271  | reserved |
| `XBLOB`  | `$0086` | 161  | reserved |
| `XHIL`   | `$0004` | 11   | reserved |
| `XTRA`   | `$00E7` | 289  | reserved |
| `YPIX`   | `$00CD` | 254  | reserved |

### EXTRA-MEMORY

| Symbol   | Address | Line | Kind                  |
| -------- | ------- | ---- | --------------------- |
| `DBLSVE` | `$0560` | 19   | data-or-control-label |
| `SAVECH` | `$0400` | 9    | data-or-control-label |

### JOYSTIK

| Symbol   | Address | Line | Kind              |
| -------- | ------- | ---- | ----------------- |
| `BLOTTO` | `$1835` | 20   | instruction-label |
| `JPORT`  | `$FF08` | 9    | equate            |
| `NAYE`   | `$1869` | 67   | instruction-label |
| `NOM1`   | `$1863` | 58   | instruction-label |
| `NOMOVE` | `$185F` | 53   | instruction-label |
| `REDJOS` | `$182D` | 13   | instruction-label |
| `TRYJOS` | `$183D` | 27   | instruction-label |
| `XTRCDE` | `$1878` | 85   | instruction-label |

### IRQ

| Symbol   | Address | Line | Kind                  |
| -------- | ------- | ---- | --------------------- |
| `IRQEND` | `$18DD` | 140  | instruction-label     |
| `IRQMSK` | `$FF0A` | 9    | equate                |
| `IRQREG` | `$FF09` | 11   | equate                |
| `NOLAST` | `$18B8` | 80   | instruction-label     |
| `NORAS1` | `$18C1` | 96   | instruction-label     |
| `NORAS2` | `$18C8` | 103  | instruction-label     |
| `NORAS3` | `$18CF` | 110  | instruction-label     |
| `NORAS4` | `$18D6` | 117  | instruction-label     |
| `NORAS5` | `$18DD` | 124  | instruction-label     |
| `RASCOM` | `$FF0B` | 10   | equate                |
| `RASVAL` | `$1880` | 15   | data-or-control-label |
| `SERV`   | `$18A9` | 60   | instruction-label     |
| `SETIRQ` | `$1885` | 19   | instruction-label     |
| `STIRQ`  | `$188D` | 27   | instruction-label     |

### SETUP

| Symbol  | Address | Line | Kind              |
| ------- | ------- | ---- | ----------------- |
| `RNL`   | `$18F5` | 18   | instruction-label |
| `SETUP` | `$18EB` | 9    | instruction-label |

### UTILS

| Symbol   | Address | Line | Kind              |
| -------- | ------- | ---- | ----------------- |
| `BILLY`  | `$1978` | 151  | instruction-label |
| `CLLOP`  | `$1968` | 126  | instruction-label |
| `CLS1`   | `$193F` | 82   | instruction-label |
| `CLS2`   | `$1941` | 86   | instruction-label |
| `CLSDIS` | `$192E` | 65   | instruction-label |
| `CLVARS` | `$1964` | 120  | instruction-label |
| `DELAY`  | `$1920` | 42   | instruction-label |
| `DELLOP` | `$1924` | 48   | instruction-label |
| `RANDOM` | `$18FE` | 9    | instruction-label |
| `RANLOP` | `$1915` | 25   | instruction-label |
| `SCRLND` | `$196E` | 138  | instruction-label |

### TABLES

| Symbol   | Address | Line | Kind                  |
| -------- | ------- | ---- | --------------------- |
| `DECODE` | `$19B3` | 47   | data-or-control-label |
| `ENDMES` | `$19C1` | 67   | data-or-control-label |
| `FALLY`  | `$1997` | 24   | data-or-control-label |
| `HILLST` | `$19AB` | 38   | data-or-control-label |
| `HILY`   | `$19A6` | 34   | data-or-control-label |
| `HISTBL` | `$1A4D` | 77   | data-or-control-label |
| `TIM48`  | `$19BB` | 57   | data-or-control-label |
| `TIM5`   | `$19BE` | 61   | data-or-control-label |
| `TIME6`  | `$19B7` | 51   | data-or-control-label |
| `YVAL`   | `$1988` | 15   | data-or-control-label |

### RASTER-ROUTINES

| Symbol   | Address | Line | Kind              |
| -------- | ------- | ---- | ----------------- |
| `HIANT`  | `$1BCF` | 223  | instruction-label |
| `MISST`  | `$1B1E` | 65   | instruction-label |
| `R5L`    | `$1BAF` | 200  | instruction-label |
| `RAST1`  | `$1ACC` | 8    | instruction-label |
| `RAST2`  | `$1B21` | 71   | instruction-label |
| `RAST3`  | `$1B4C` | 109  | instruction-label |
| `RAST4`  | `$1B7F` | 150  | instruction-label |
| `RAST5`  | `$1BAD` | 193  | instruction-label |
| `SHITY`  | `$1B23` | 80   | instruction-label |
| `SHIY`   | `$1B8B` | 163  | instruction-label |
| `SRP`    | `$1B53` | 118  | instruction-label |
| `SUSSED` | `$1B18` | 58   | instruction-label |

### SCREEN-SETUP

| Symbol   | Address | Line | Kind                  |
| -------- | ------- | ---- | --------------------- |
| `BOVRIL` | `$1BE6` | 23   | instruction-label     |
| `FDRT`   | `$1BEE` | 41   | instruction-label     |
| `SCR1`   | `$1BD4` | 11   | instruction-label     |
| `SCR2`   | `$1BF8` | 51   | instruction-label     |
| `SCRBIT` | `$1C1D` | 83   | data-or-control-label |
| `SCRCOL` | `$1C95` | 92   | data-or-control-label |
| `SCREEN` | `$1BD2` | 6    | instruction-label     |
| `SDERT`  | `$1C13` | 70   | instruction-label     |

### PIXEL-MOVE STUFF

| Symbol   | Address | Line | Kind              |
| -------- | ------- | ---- | ----------------- |
| `BITMVE` | `$1D0D` | 8    | instruction-label |
| `BTL1`   | `$1D33` | 50   | instruction-label |
| `GND1`   | `$1D71` | 109  | instruction-label |
| `GNDHRD` | `$1D6F` | 105  | instruction-label |
| `GNDMVE` | `$1D5A` | 80   | instruction-label |
| `HARHIL` | `$1D31` | 46   | instruction-label |
| `HRUD`   | `$1D5F` | 87   | instruction-label |
| `MUFF`   | `$1D21` | 28   | instruction-label |
| `NTPS`   | `$1D12` | 15   | instruction-label |

### LANDSCAPE

| Symbol   | Address | Line | Kind              |
| -------- | ------- | ---- | ----------------- |
| `FOPPY`  | `$1D8D` | 14   | instruction-label |
| `HLLOP`  | `$1D97` | 23   | instruction-label |
| `NDNEW`  | `$1DA4` | 39   | instruction-label |
| `NEWHIL` | `$1D86` | 7    | instruction-label |

### MOVE-SPACEY

| Symbol   | Address | Line | Kind                  |
| -------- | ------- | ---- | --------------------- |
| `ANIMSP` | `$1E91` | 214  | data-or-control-label |
| `COMPAR` | `$1E79` | 194  | data-or-control-label |
| `CPLOOP` | `$1E59` | 163  | instruction-label     |
| `FORIT`  | `$1E63` | 172  | instruction-label     |
| `HILLSP` | `$1E89` | 208  | data-or-control-label |
| `LANDSP` | `$1E81` | 202  | data-or-control-label |
| `MOVET`  | `$1E49` | 134  | instruction-label     |
| `MVESPC` | `$1DC3` | 6    | instruction-label     |
| `NDWN`   | `$1E37` | 108  | instruction-label     |
| `NELLY`  | `$1E45` | 122  | instruction-label     |
| `NFIRE`  | `$1E42` | 118  | instruction-label     |
| `NLEFT`  | `$1E2C` | 87   | instruction-label     |
| `NOIT`   | `$1E78` | 188  | instruction-label     |
| `NRIGHT` | `$1DFE` | 59   | instruction-label     |
| `NUP`    | `$1E37` | 100  | instruction-label     |
| `SETVAR` | `$1E55` | 156  | instruction-label     |
| `TROUT`  | `$1E53` | 148  | instruction-label     |
| `TRUMP`  | `$1DC8` | 13   | instruction-label     |
| `YUKKY`  | `$1DCF` | 23   | instruction-label     |

### PRINT-MAN

| Symbol   | Address | Line | Kind              |
| -------- | ------- | ---- | ----------------- |
| `ALIVE`  | `$1EBA` | 33   | instruction-label |
| `CHKLND` | `$1ED7` | 69   | instruction-label |
| `MANL`   | `$1EAD` | 22   | instruction-label |
| `MANO`   | `$1ECE` | 57   | instruction-label |
| `MANOFF` | `$1ECA` | 52   | instruction-label |
| `MANON`  | `$1E99` | 6    | instruction-label |
| `NTDD`   | `$1EF1` | 91   | instruction-label |

### ANIMATIONS

| Symbol   | Address | Line | Kind                  |
| -------- | ------- | ---- | --------------------- |
| `ANDATA` | `$1F2C` | 76   | data-or-control-label |
| `ANIK`   | `$1EFC` | 18   | instruction-label     |
| `ANIL`   | `$1F06` | 32   | instruction-label     |
| `ANIMAT` | `$1EF2` | 4    | instruction-label     |
| `ANLOOP` | `$1F1F` | 59   | instruction-label     |
| `ITSMOV` | `$1F01` | 25   | instruction-label     |
| `NTLSA`  | `$1F13` | 46   | instruction-label     |
| `YATTER` | `$1EF7` | 11   | instruction-label     |

### FIRING/MEGACODE

| Symbol   | Address | Line | Kind                  |
| -------- | ------- | ---- | --------------------- |
| `BARY`   | `$2124` | 303  | data-or-control-label |
| `BR1`    | `$211A` | 293  | instruction-label     |
| `FGETIT` | `$210F` | 273  | instruction-label     |
| `FKOF`   | `$2055` | 107  | instruction-label     |
| `HITEND` | `$2045` | 94   | instruction-label     |
| `HITIT`  | `$205A` | 116  | instruction-label     |
| `MAYBAL` | `$2089` | 158  | instruction-label     |
| `MAYJTB` | `$20B9` | 197  | instruction-label     |
| `MAYSUI` | `$20E2` | 231  | instruction-label     |
| `MVELAZ` | `$2008` | 34   | instruction-label     |
| `NEWFIR` | `$1FEC` | 6    | instruction-label     |
| `NTFINS` | `$201A` | 58   | instruction-label     |
| `PRNTBR` | `$2116` | 283  | instruction-label     |
| `STBULT` | `$1FF1` | 15   | instruction-label     |
| `YESON`  | `$2012` | 50   | instruction-label     |
| `YTR`    | `$200D` | 43   | instruction-label     |

### JUMPING-CODE

| Symbol   | Address | Line | Kind              |
| -------- | ------- | ---- | ----------------- |
| `GOINUP` | `$2166` | 66   | instruction-label |
| `JEX`    | `$213D` | 25   | instruction-label |
| `JRUX`   | `$2173` | 77   | instruction-label |
| `JUMPER` | `$212B` | 7    | instruction-label |
| `ONGRND` | `$2177` | 86   | instruction-label |
| `UPJUMP` | `$213E` | 31   | instruction-label |

### OIL-PRES/GAUGE

| Symbol   | Address | Line | Kind                  |
| -------- | ------- | ---- | --------------------- |
| `CHAR1`  | `$21A1` | 61   | instruction-label     |
| `CHAR2`  | `$21AD` | 72   | instruction-label     |
| `JPBAK`  | `$2198` | 50   | instruction-label     |
| `KRIPT`  | `$21D0` | 116  | instruction-label     |
| `NTZER`  | `$21CC` | 108  | instruction-label     |
| `PRES1`  | `$2184` | 30   | instruction-label     |
| `PRES2`  | `$2194` | 45   | instruction-label     |
| `PRESCH` | `$21D1` | 122  | data-or-control-label |
| `PRESDO` | `$21B1` | 80   | instruction-label     |
| `PROILP` | `$217C` | 6    | instruction-label     |
| `SETZER` | `$21CE` | 112  | instruction-label     |

### COMPLETED-GAUGE

| Symbol   | Address | Line | Kind              |
| -------- | ------- | ---- | ----------------- |
| `COM1`   | `$2221` | 30   | instruction-label |
| `COMP1`  | `$223E` | 61   | instruction-label |
| `COMP2`  | `$2231` | 45   | instruction-label |
| `COMPUP` | `$224E` | 80   | instruction-label |
| `DISC2`  | `$224A` | 72   | instruction-label |
| `HUWWY`  | `$2264` | 106  | instruction-label |
| `JMPBAK` | `$2235` | 50   | instruction-label |
| `MILCOM` | `$2265` | 111  | instruction-label |
| `PRCOMP` | `$2219` | 6    | instruction-label |

### MESSAGE-STUFF

| Symbol   | Address | Line | Kind              |
| -------- | ------- | ---- | ----------------- |
| `JUL`    | `$226F` | 15   | instruction-label |
| `MESHIL` | `$227F` | 33   | instruction-label |
| `MESSVE` | `$226A` | 8    | instruction-label |
| `MSL1`   | `$2281` | 37   | instruction-label |
| `NTMSED` | `$22A4` | 66   | instruction-label |
| `RUPERT` | `$2292` | 50   | instruction-label |

### WHOOPPEE-MESSAGE

| Symbol  | Address | Line | Kind                  |
| ------- | ------- | ---- | --------------------- |
| `MESST` | `$22AA` | 7    | data-or-control-label |

### ROTATOR-!

| Symbol   | Address | Line | Kind                  |
| -------- | ------- | ---- | --------------------- |
| `BITE`   | `$23FE` | 64   | data-or-control-label |
| `ROL1`   | `$23D6` | 16   | instruction-label     |
| `ROL1A`  | `$23D8` | 20   | instruction-label     |
| `ROL2`   | `$23DA` | 24   | instruction-label     |
| `ROL3`   | `$23EA` | 42   | instruction-label     |
| `ROTATE` | `$23CE` | 8    | instruction-label     |

### DEATH-MARCH !

| Symbol   | Address | Line | Kind              |
| -------- | ------- | ---- | ----------------- |
| `ALLOVR` | `$24C6` | 201  | instruction-label |
| `D1`     | `$2434` | 69   | instruction-label |
| `DEADRI` | `$2473` | 134  | instruction-label |
| `DODT`   | `$2467` | 114  | instruction-label |
| `DOGGY`  | `$2417` | 44   | instruction-label |
| `DOINGT` | `$245F` | 105  | instruction-label |
| `GTBK`   | `$2478` | 142  | instruction-label |
| `UPDEAD` | `$2406` | 9    | instruction-label |
| `UPSOK`  | `$2410` | 33   | instruction-label |
| `YOMAZ`  | `$240B` | 16   | instruction-label |

### SINKER !

| Symbol   | Address | Line | Kind              |
| -------- | ------- | ---- | ----------------- |
| `SINK`   | `$24CD` | 4    | instruction-label |
| `SINKL`  | `$24F1` | 39   | instruction-label |
| `STOPED` | `$24DE` | 28   | instruction-label |

### ROAD/BUILDER

| Symbol   | Address | Line | Kind                  |
| -------- | ------- | ---- | --------------------- |
| `CNTCMP` | `$25DE` | 255  | data                  |
| `COUNTR` | `$25DB` | 253  | data                  |
| `DESCHR` | `$25C7` | 228  | data-or-control-label |
| `DOROD`  | `$2526` | 30   | instruction-label     |
| `FILBUF` | `$25B6` | 207  | instruction-label     |
| `FYP`    | `$25A6` | 178  | instruction-label     |
| `ICECHR` | `$25CD` | 236  | data-or-control-label |
| `NTDES`  | `$2556` | 87   | instruction-label     |
| `NTDSPP` | `$2545` | 65   | instruction-label     |
| `NTICE`  | `$2585` | 143  | instruction-label     |
| `NTICPP` | `$2574` | 121  | instruction-label     |
| `PIPCHR` | `$25D3` | 244  | data-or-control-label |
| `PUTBUF` | `$25B4` | 201  | instruction-label     |
| `RADY`   | `$25F9` | 268  | instruction-label     |
| `ROAD`   | `$2513` | 14   | instruction-label     |
| `SCRBUF` | `$25E1` | 260  | data-or-control-label |
| `STPIP`  | `$25A8` | 185  | instruction-label     |

### SCR/BUFFER-ON

| Symbol   | Address | Line | Kind              |
| -------- | ------- | ---- | ----------------- |
| `NEWROD` | `$2602` | 4    | instruction-label |
| `SCRAP`  | `$261B` | 24   | instruction-label |

### HIGH-STUFF

| Symbol   | Address | Line | Kind                  |
| -------- | ------- | ---- | --------------------- |
| `BANL`   | `$2776` | 383  | instruction-label     |
| `BANNER` | `$275C` | 368  | data-or-control-label |
| `BANNRE` | `$2768` | 372  | data-or-control-label |
| `BANS`   | `$2789` | 397  | instruction-label     |
| `CHDOWN` | `$2706` | 257  | instruction-label     |
| `CHLEFT` | `$2711` | 275  | instruction-label     |
| `CHUP`   | `$26EE` | 228  | instruction-label     |
| `FLALET` | `$2743` | 329  | instruction-label     |
| `FLP1`   | `$2745` | 333  | instruction-label     |
| `FOO1`   | `$27DD` | 474  | instruction-label     |
| `FOO2`   | `$27D7` | 464  | instruction-label     |
| `FOO3`   | `$27DB` | 470  | instruction-label     |
| `HIGH`   | `$2625` | 17   | instruction-label     |
| `HLP1`   | `$262B` | 23   | instruction-label     |
| `HLP2`   | `$2634` | 34   | instruction-label     |
| `HOFSET` | `$2657` | 74   | data-or-control-label |
| `HOOLOP` | `$279D` | 413  | instruction-label     |
| `HOOQ`   | `$27EE` | 495  | instruction-label     |
| `HOOW`   | `$27C2` | 446  | instruction-label     |
| `HRR`    | `$281F` | 537  | instruction-label     |
| `INLAST` | `$2687` | 115  | instruction-label     |
| `ITSIN`  | `$2650` | 62   | instruction-label     |
| `LUMP`   | `$26B6` | 164  | instruction-label     |
| `MOVESC` | `$267C` | 105  | instruction-label     |
| `MVESCR` | `$266F` | 92   | instruction-label     |
| `MVT1`   | `$268B` | 121  | instruction-label     |
| `NA3`    | `$270F` | 268  | instruction-label     |
| `NA4`    | `$271C` | 287  | instruction-label     |
| `NA5`    | `$2720` | 297  | instruction-label     |
| `NA6`    | `$272F` | 311  | instruction-label     |
| `NO`     | `$26D4` | 199  | instruction-label     |
| `NOFLP1` | `$274D` | 341  | instruction-label     |
| `NOFLP2` | `$274F` | 345  | instruction-label     |
| `NOLOP`  | `$26CC` | 184  | instruction-label     |
| `NOT9`   | `$26E4` | 213  | instruction-label     |
| `NOTA`   | `$2702` | 249  | instruction-label     |
| `NOTR`   | `$26FC` | 242  | instruction-label     |
| `NOTZ`   | `$26EA` | 220  | instruction-label     |
| `PRHISC` | `$2774` | 377  | instruction-label     |
| `PRITIT` | `$271E` | 293  | instruction-label     |
| `SCROFT` | `$265F` | 80   | data-or-control-label |
| `SIKBUF` | `$261F` | 11   | data                  |
| `STRIN`  | `$2755` | 357  | data                  |
| `TRY2`   | `$27A1` | 418  | instruction-label     |

### TITLE-PAGE

| Symbol   | Address | Line | Kind                  |
| -------- | ------- | ---- | --------------------- |
| `ADDERS` | `$287F` | 93   | data                  |
| `BAN1`   | `$2905` | 164  | instruction-label     |
| `CHLIVS` | `$2894` | 101  | data-or-control-label |
| `CHPLAN` | `$28A4` | 105  | data-or-control-label |
| `CHSCHR` | `$29BB` | 283  | data-or-control-label |
| `CHSCOL` | `$29C7` | 290  | data-or-control-label |
| `CHSY`   | `$29AF` | 278  | data-or-control-label |
| `FUNKIT` | `$28D4` | 114  | instruction-label     |
| `NOCHNG` | `$28DB` | 123  | instruction-label     |
| `NOLESS` | `$28EE` | 136  | instruction-label     |
| `NOMORE` | `$28FF` | 148  | instruction-label     |
| `PRBANN` | `$2903` | 158  | instruction-label     |
| `PRCHS`  | `$2988` | 256  | instruction-label     |
| `PRMEN1` | `$2837` | 27   | instruction-label     |
| `PRMEN2` | `$2840` | 39   | instruction-label     |
| `PRMENU` | `$2820` | 7    | instruction-label     |
| `RTY`    | `$2986` | 252  | instruction-label     |
| `SDR`    | `$2976` | 239  | instruction-label     |
| `SDT`    | `$2964` | 224  | instruction-label     |
| `STIFF`  | `$2884` | 97   | data-or-control-label |
| `TITTOP` | `$299B` | 272  | data-or-control-label |
| `WALNOT` | `$285D` | 63   | instruction-label     |

### PLAY-GAME

| Symbol   | Address | Line | Kind                  |
| -------- | ------- | ---- | --------------------- |
| `AMOUNT` | `$2A99` | 181  | data-or-control-label |
| `EXAPED` | `$2AA1` | 187  | instruction-label     |
| `FGP`    | `$2A45` | 100  | instruction-label     |
| `GTSCRE` | `$2A8D` | 165  | instruction-label     |
| `LAZY`   | `$2A68` | 128  | instruction-label     |
| `LOOP`   | `$2A24` | 69   | instruction-label     |
| `NESC`   | `$2A33` | 86   | instruction-label     |
| `NOBLOW` | `$2A6F` | 135  | instruction-label     |
| `NOSCOR` | `$2A61` | 121  | instruction-label     |
| `OHNO`   | `$2A72` | 139  | instruction-label     |
| `PLGAME` | `$29D3` | 3    | instruction-label     |
| `TAC2`   | `$2AA6` | 196  | instruction-label     |

### ALTERABLES

| Symbol   | Address | Line | Kind                  |
| -------- | ------- | ---- | --------------------- |
| `ABLOFS` | `$2B62` | 139  | data                  |
| `ABLTBL` | `$2B3B` | 133  | data-or-control-label |
| `ALTER`  | `$2ABD` | 11   | instruction-label     |
| `ANT1`   | `$2ADB` | 39   | instruction-label     |
| `NTNLIV` | `$2AE6` | 47   | instruction-label     |
| `NTPLNT` | `$2B08` | 78   | instruction-label     |
| `NTPLY`  | `$2ACB` | 25   | instruction-label     |
| `PILOK`  | `$2B1E` | 100  | instruction-label     |
| `PLN2`   | `$2AF9` | 66   | instruction-label     |
| `SONK`   | `$2B34` | 122  | instruction-label     |
| `SOUNTT` | `$2B35` | 128  | data-or-control-label |
| `TRYDEM` | `$2B2D` | 114  | instruction-label     |
| `WHEN`   | `$2B16` | 92   | instruction-label     |

### MAGNIFICENT

| Symbol   | Address | Line | Kind              |
| -------- | ------- | ---- | ----------------- |
| `BREST`  | `$2BDB` | 114  | instruction-label |
| `DOGBRT` | `$2BD9` | 110  | instruction-label |
| `GLOPPY` | `$2B65` | 7    | instruction-label |
| `STDEMO` | `$2BE7` | 126  | instruction-label |
| `TITLOP` | `$2BC6` | 92   | instruction-label |

### GLOP-ANIMATIONS

| Symbol   | Address | Line | Kind                  |
| -------- | ------- | ---- | --------------------- |
| `ANISTR` | `$2C68` | 110  | instruction-label     |
| `CCTL`   | `$2C4E` | 88   | instruction-label     |
| `DFT`    | `$2C1E` | 47   | instruction-label     |
| `DFT2`   | `$2C2F` | 61   | instruction-label     |
| `DTI`    | `$2BF3` | 12   | instruction-label     |
| `HOLDON` | `$2C71` | 125  | instruction-label     |
| `NICANI` | `$2BEE` | 5    | instruction-label     |
| `NIF1`   | `$2C01` | 25   | instruction-label     |
| `NTBTBT` | `$2C49` | 81   | instruction-label     |
| `NTTPBT` | `$2C3C` | 71   | instruction-label     |
| `OFDAT`  | `$2C85` | 149  | data-or-control-label |
| `PRATT`  | `$2C8B` | 155  | data-or-control-label |
| `QWERT`  | `$2C64` | 101  | instruction-label     |
| `STRR1`  | `$2C78` | 135  | instruction-label     |

### FLASH-COLOURS

| Symbol   | Address | Line | Kind              |
| -------- | ------- | ---- | ----------------- |
| `DAFD`   | `$2CBA` | 31   | instruction-label |
| `FLCOLS` | `$2CAB` | 8    | instruction-label |
| `FLG1`   | `$2CC9` | 47   | instruction-label |
| `FLSTIT` | `$2CB2` | 23   | instruction-label |
| `TIM1`   | `$2CC3` | 40   | instruction-label |

### SET-SHEET

| Symbol   | Address | Line | Kind                  |
| -------- | ------- | ---- | --------------------- |
| `SETSHT` | `$2CDE` | 6    | instruction-label     |
| `SHTCOL` | `$2D34` | 89   | data-or-control-label |

### INTERRUPT-ALIENS

| Symbol   | Address | Line | Kind              |
| -------- | ------- | ---- | ----------------- |
| `ARRKIL` | `$2DC4` | 99   | instruction-label |
| `ARRYES` | `$2D85` | 47   | instruction-label |
| `BMBEXP` | `$2E5E` | 263  | instruction-label |
| `DANCE`  | `$2DF8` | 159  | instruction-label |
| `FRUKIT` | `$2E6B` | 283  | instruction-label |
| `FRYT`   | `$2DE3` | 133  | instruction-label |
| `INGME`  | `$2D69` | 15   | instruction-label |
| `IRQALI` | `$2D64` | 8    | instruction-label |
| `JETKIL` | `$2E3C` | 227  | instruction-label |
| `JUNKIE` | `$2DA2` | 78   | instruction-label |
| `KILBM`  | `$2E89` | 309  | instruction-label |
| `MVEBMB` | `$2E66` | 274  | instruction-label |
| `MVEJET` | `$2E1C` | 197  | instruction-label |
| `NIGHTS` | `$2D82` | 43   | instruction-label |
| `NOFUD`  | `$2EAA` | 340  | instruction-label |
| `NTTMST` | `$2E37` | 218  | instruction-label |
| `STBOMD` | `$2E4D` | 245  | instruction-label |
| `STJET`  | `$2DF9` | 165  | instruction-label |
| `TRYJET` | `$2DD4` | 116  | instruction-label |
| `UPARR`  | `$2D9B` | 69   | instruction-label |
| `UPJET`  | `$2E17` | 190  | instruction-label |
| `UPYTS`  | `$2D6E` | 22   | instruction-label |
| `YESJET` | `$2DEA` | 145  | instruction-label |

### ARROW-PRINT

| Symbol   | Address | Line | Kind              |
| -------- | ------- | ---- | ----------------- |
| `AR1`    | `$2EBC` | 21   | instruction-label |
| `ARCHAR` | `$2EE0` | 56   | data              |
| `ARY`    | `$2EE8` | 58   | data              |
| `NOARRB` | `$2EDF` | 52   | instruction-label |
| `NOPRT`  | `$2ECB` | 33   | instruction-label |
| `PRARRO` | `$2EAB` | 4    | instruction-label |
| `RBAR1`  | `$2ED3` | 41   | instruction-label |

### JET/PLANE-PRINT

| Symbol   | Address | Line | Kind                  |
| -------- | ------- | ---- | --------------------- |
| `BOMPRN` | `$2F44` | 77   | instruction-label     |
| `JT1`    | `$2F08` | 29   | instruction-label     |
| `JTARY`  | `$2F38` | 69   | data-or-control-label |
| `JTCHAR` | `$2F2C` | 64   | data-or-control-label |
| `NOJPRT` | `$2F17` | 41   | instruction-label     |
| `NOJTRB` | `$2F2B` | 60   | instruction-label     |
| `NTUY`   | `$2EF7` | 14   | instruction-label     |
| `PRPLAN` | `$2EF0` | 4    | instruction-label     |
| `RBJT1`  | `$2F1F` | 49   | instruction-label     |

### BASIC-ALIENS

| Symbol   | Address | Line | Kind              |
| -------- | ------- | ---- | ----------------- |
| `ALLKIL` | `$2F7E` | 34   | instruction-label |
| `BASALI` | `$2F6B` | 11   | instruction-label |
| `TRYBOM` | `$2F7D` | 27   | instruction-label |
| `TRYPL`  | `$2F74` | 19   | instruction-label |

### BALL-PRINT

| Symbol  | Address | Line | Kind                  |
| ------- | ------- | ---- | --------------------- |
| `BAL1`  | `$2FA1` | 11   | instruction-label     |
| `BAL2`  | `$2FC3` | 43   | instruction-label     |
| `BALLS` | `$2F99` | 3    | instruction-label     |
| `BALLY` | `$2FD4` | 59   | data-or-control-label |
| `NORBB` | `$2FAD` | 22   | instruction-label     |
| `PRB`   | `$2FB2` | 29   | instruction-label     |

### BOUNC/BALL-MVE

| Symbol   | Address | Line | Kind                  |
| -------- | ------- | ---- | --------------------- |
| `BALLST` | `$3080` | 171  | data-or-control-label |
| `BNGUP`  | `$3051` | 117  | instruction-label     |
| `FREGGY` | `$2FE8` | 22   | instruction-label     |
| `KILBAL` | `$306F` | 151  | instruction-label     |
| `MBALL`  | `$2FDA` | 5    | instruction-label     |
| `NBLBT`  | `$304A` | 108  | instruction-label     |
| `NBTPBT` | `$3068` | 137  | instruction-label     |
| `STBAL`  | `$2FE9` | 26   | instruction-label     |
| `UPBALL` | `$3017` | 70   | instruction-label     |

### BREAK-IN-PIPE

| Symbol   | Address | Line | Kind                  |
| -------- | ------- | ---- | --------------------- |
| `BRAK1`  | `$3092` | 10   | instruction-label     |
| `BRAK2`  | `$30B2` | 46   | instruction-label     |
| `BRAK4`  | `$30D4` | 87   | instruction-label     |
| `BRAK5`  | `$30DD` | 97   | instruction-label     |
| `BRAK6`  | `$30F5` | 122  | instruction-label     |
| `BREAK`  | `$308E` | 5    | instruction-label     |
| `BUFC`   | `$3107` | 141  | data                  |
| `HOLECH` | `$313F` | 225  | data-or-control-label |
| `HOLEYY` | `$314B` | 232  | data-or-control-label |
| `MEAT2`  | `$312B` | 207  | instruction-label     |
| `METLOF` | `$3113` | 174  | instruction-label     |
| `OKTP`   | `$3123` | 193  | instruction-label     |
| `OUTIY`  | `$30AF` | 40   | instruction-label     |
| `PUTBRK` | `$310B` | 154  | instruction-label     |

### SUICIDE/OBJ-MOVE

| Symbol   | Address | Line | Kind                  |
| -------- | ------- | ---- | --------------------- |
| `KILSUI` | `$31D8` | 138  | instruction-label     |
| `MSUICI` | `$3157` | 7    | instruction-label     |
| `NOHOLE` | `$31F3` | 164  | instruction-label     |
| `NTS`    | `$31A8` | 97   | data-or-control-label |
| `STSUIC` | `$3166` | 26   | instruction-label     |
| `SUDIAG` | `$31BC` | 109  | instruction-label     |
| `SUSTAD` | `$31F4` | 171  | data-or-control-label |
| `UPSUIC` | `$3190` | 70   | instruction-label     |
| `VICTIM` | `$3165` | 22   | instruction-label     |

### KAMAKAZE-PRINT

| Symbol  | Address | Line | Kind              |
| ------- | ------- | ---- | ----------------- |
| `KAMA1` | `$3218` | 22   | instruction-label |
| `KAMA2` | `$320C` | 11   | instruction-label |
| `KAMA3` | `$321D` | 29   | instruction-label |
| `KAMA4` | `$322E` | 43   | instruction-label |
| `KAMAZ` | `$3204` | 3    | instruction-label |
| `KAMY`  | `$323F` | 59   | data              |

### SCORE-ROUTINES

| Symbol   | Address | Line | Kind              |
| -------- | ------- | ---- | ----------------- |
| `ADDLOP` | `$3249` | 19   | instruction-label |
| `MADONA` | `$324B` | 23   | instruction-label |
| `SCORE`  | `$3245` | 11   | instruction-label |
| `SCOREL` | `$325E` | 38   | instruction-label |
| `SCRPOS` | `$0C56` | 4    | equate            |
| `XARGON` | `$3277` | 58   | instruction-label |

### EXPLOSIONS

| Symbol   | Address | Line | Kind                  |
| -------- | ------- | ---- | --------------------- |
| `COLTBL` | `$32ED` | 166  | data-or-control-label |
| `DEXPRT` | `$32BD` | 101  | instruction-label     |
| `EXPL1`  | `$32DC` | 151  | instruction-label     |
| `EXSTAT` | `$330A` | 178  | data-or-control-label |
| `EXYTBL` | `$32F5` | 171  | data-or-control-label |
| `INEXPL` | `$3278` | 13   | instruction-label     |
| `KILEX`  | `$32B1` | 83   | instruction-label     |
| `LATE`   | `$32A4` | 71   | instruction-label     |
| `PRINTX` | `$32B8` | 93   | instruction-label     |
| `PRNTEX` | `$32C7` | 124  | instruction-label     |
| `SHUKS`  | `$32A3` | 67   | instruction-label     |
| `THESON` | `$329F` | 62   | instruction-label     |
| `UPEXPL` | `$3296` | 52   | instruction-label     |

### STARTER

| Symbol   | Address | Line | Kind                  |
| -------- | ------- | ---- | --------------------- |
| `DISDAT` | `$3399` | 120  | data-or-control-label |
| `DISPLA` | `$334B` | 51   | instruction-label     |
| `DISX`   | `$3367` | 76   | instruction-label     |
| `DISY`   | `$334F` | 56   | instruction-label     |
| `DUCHIE` | `$3346` | 45   | data-or-control-label |
| `SPCE`   | `$3371` | 86   | instruction-label     |
| `START`  | `$331A` | 6    | instruction-label     |
| `STLOOP` | `$3326` | 19   | instruction-label     |

### KWAHERI

| Symbol   | Address | Line | Kind                  |
| -------- | ------- | ---- | --------------------- |
| `BYE`    | `$33F3` | 6    | instruction-label     |
| `COLS`   | `$3458` | 87   | data                  |
| `DATTHE` | `$3518` | 276  | data-or-control-label |
| `DIPLA`  | `$34CA` | 207  | instruction-label     |
| `DITX`   | `$34E6` | 232  | instruction-label     |
| `DITY`   | `$34CE` | 212  | instruction-label     |
| `EDDAT`  | `$352A` | 288  | data-or-control-label |
| `ENLOOP` | `$3414` | 34   | instruction-label     |
| `ENUP`   | `$34B2` | 183  | instruction-label     |
| `MVEEND` | `$3492` | 149  | instruction-label     |
| `MVETHE` | `$345A` | 91   | instruction-label     |
| `RAT1`   | `$3479` | 121  | instruction-label     |
| `RAT2`   | `$3491` | 143  | instruction-label     |
| `RAT3`   | `$34B1` | 179  | instruction-label     |
| `RAT4`   | `$34C9` | 201  | instruction-label     |
| `SPTE`   | `$34F0` | 242  | instruction-label     |
| `THUP`   | `$347A` | 125  | instruction-label     |

### JO/KE SELECTION

| Symbol   | Address | Line | Kind                  |
| -------- | ------- | ---- | --------------------- |
| `CHOOSE` | `$353C` | 7    | instruction-label     |
| `CHS1`   | `$3563` | 51   | instruction-label     |
| `NOJ`    | `$354A` | 21   | instruction-label     |
| `NOK`    | `$3558` | 35   | instruction-label     |
| `SELDTA` | `$3570` | 64   | data-or-control-label |

### KEY-SCAN

| Symbol  | Address | Line | Kind                  |
| ------- | ------- | ---- | --------------------- |
| `BTD`   | `$35D8` | 64   | data-or-control-label |
| `KEY`   | `$35B0` | 16   | instruction-label     |
| `KEYIT` | `$35C5` | 43   | instruction-label     |
| `RTTY`  | `$35D6` | 57   | instruction-label     |
| `RWD`   | `$35DD` | 70   | data-or-control-label |
| `SCAN1` | `$35B6` | 23   | instruction-label     |

### PAUSER

| Symbol   | Address | Line | Kind              |
| -------- | ------- | ---- | ----------------- |
| `CHKPAS` | `$35E2` | 3    | instruction-label |
| `GORF`   | `$35E6` | 11   | instruction-label |
| `PSEON`  | `$360C` | 57   | instruction-label |
| `RNGME`  | `$35E7` | 15   | instruction-label |
| `STPPSE` | `$3616` | 68   | instruction-label |
| `WAITRL` | `$3607` | 50   | instruction-label |
| `WALTER` | `$35F9` | 36   | instruction-label |

### SOUND

| Symbol   | Address | Line | Kind              |
| -------- | ------- | ---- | ----------------- |
| `ALEXPF` | `$000E` | 11   | equate            |
| `FIRESO` | `$3628` | 59   | instruction-label |
| `FLOWER` | `$36A9` | 181  | instruction-label |
| `HITSND` | `$367B` | 135  | instruction-label |
| `HITSOK` | `$3681` | 142  | instruction-label |
| `LUTER`  | `$365A` | 102  | instruction-label |
| `NOTHI`  | `$367A` | 127  | instruction-label |
| `NTFIN1` | `$3663` | 111  | instruction-label |
| `SDIU`   | `$3621` | 34   | instruction-label |
| `SOON`   | `$369D` | 170  | instruction-label |
| `SOU1HI` | `$FF12` | 46   | equate            |
| `SOU1LO` | `$FF0E` | 45   | equate            |
| `SOU2HI` | `$FF10` | 48   | equate            |
| `SOU2LO` | `$FF0F` | 47   | equate            |
| `SOUND`  | `$361B` | 25   | instruction-label |
| `SOUON`  | `$362E` | 66   | instruction-label |
| `UPLZSO` | `$364E` | 91   | instruction-label |
| `UPSHIT` | `$3698` | 163  | instruction-label |
| `VOL`    | `$FF11` | 44   | equate            |

### ALIEN-CHRGET

| Symbol   | Address | Line | Kind                  |
| -------- | ------- | ---- | --------------------- |
| `ALIGET` | `$36B6` | 6    | instruction-label     |
| `FTCHTM` | `$36BE` | 14   | instruction-label     |
| `MARIDA` | `$36E3` | 66   | data-or-control-label |

### CHAR-TABLES

| Symbol   | Address | Line | Kind                  |
| -------- | ------- | ---- | --------------------- |
| `ARRCHR` | `$36F2` | 7    | data-or-control-label |
| `BACHAR` | `$3782` | 36   | data-or-control-label |
| `SUCHAR` | `$3812` | 64   | data-or-control-label |

### LEVEL-OVER

| Symbol   | Address | Line | Kind                  |
| -------- | ------- | ---- | --------------------- |
| `CONL1`  | `$38D7` | 55   | instruction-label     |
| `CONL2`  | `$394B` | 143  | instruction-label     |
| `CONSCR` | `$395F` | 171  | data-or-control-label |
| `GONAD`  | `$3925` | 112  | instruction-label     |
| `LVLOVR` | `$38A2` | 8    | instruction-label     |

### BUSTER

| Symbol   | Address | Line | Kind              |
| -------- | ------- | ---- | ----------------- |
| `BUSTER` | `$3989` | 21   | instruction-label |
| `EAK`    | `$3A1B` | 147  | instruction-label |
| `EAK1`   | `$39E0` | 94   | instruction-label |
| `EAK2`   | `$39E2` | 98   | instruction-label |
| `EK1`    | `$39B7` | 60   | instruction-label |
| `EK2`    | `$39C2` | 70   | instruction-label |

### DIFFICULTY

| Symbol   | Address | Line | Kind                  |
| -------- | ------- | ---- | --------------------- |
| `ANTH`   | `$3A9A` | 145  | instruction-label     |
| `ARAB`   | `$3A2E` | 16   | data                  |
| `BJH`    | `$3AC3` | 191  | instruction-label     |
| `EXALN`  | `$3AB7` | 179  | instruction-label     |
| `GROT`   | `$3A57` | 59   | instruction-label     |
| `GTNOT`  | `$3A7D` | 109  | instruction-label     |
| `LRGCRT` | `$3A55` | 55   | instruction-label     |
| `LV4TO6` | `$3B14` | 278  | data-or-control-label |
| `LV7TO9` | `$3B1A` | 287  | data-or-control-label |
| `NEWLVL` | `$3A31` | 18   | instruction-label     |
| `NTLG`   | `$3A44` | 36   | instruction-label     |
| `NTLV1`  | `$3A65` | 78   | instruction-label     |
| `NTLV10` | `$3AAF` | 166  | instruction-label     |
| `NTLV2`  | `$3A6F` | 88   | instruction-label     |
| `NTLV3`  | `$3A79` | 98   | instruction-label     |
| `NTLV7`  | `$3A96` | 136  | instruction-label     |
| `SKILL1` | `$00B0` | 7    | equate                |
| `SKILL2` | `$0080` | 8    | equate                |
| `SKILL3` | `$0040` | 9    | equate                |
| `SKILL4` | `$0001` | 10   | equate                |
| `SKLTBL` | `$3A27` | 12   | data                  |
| `TIMDLY` | `$3A2B` | 14   | data                  |

### DEMO-MEGA/CODE

| Symbol   | Address | Line | Kind              |
| -------- | ------- | ---- | ----------------- |
| `CLIT`   | `$3B22` | 11   | instruction-label |
| `DEMOON` | `$3B1E` | 6    | instruction-label |
| `GONADS` | `$3B56` | 60   | instruction-label |
| `GUUFER` | `$3B4C` | 49   | instruction-label |
| `INMDOK` | `$3B36` | 29   | instruction-label |
| `INMIDD` | `$3B3A` | 34   | instruction-label |
| `NODMJP` | `$3B70` | 88   | instruction-label |
| `PISOFF` | `$3B60` | 72   | instruction-label |

### DOUBLE-BIT

| Symbol   | Address | Line | Kind                  |
| -------- | ------- | ---- | --------------------- |
| `DBLOP`  | `$3B73` | 14   | instruction-label     |
| `DWIDTH` | `$3B83` | 33   | data-or-control-label |
| `WIDTH`  | `$3B71` | 8    | instruction-label     |

