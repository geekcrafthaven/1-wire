# PCB

Overview of the pin headers on the 1-Wire EEPROM evaluation board.

```text
 H2           H4                            AD0 AD1
 +-------+    +-------+                     +-+ +-+
 |G G G G|    |G G G G|                    1|V| |V|1
 +-------+    +-------+                     |o| |o|
  1            1                            |G| |G|
 +---+                                      +-+ +-+
 |G o| U13         U7         U8
 |G o|     
 |G o|     
 |G o|1        U3        U4         U17
 +---+                                          U16
        1                                       +-+
 +-------+                                      | |
 |o o o o| U2       0R 0R 0R 0R                 |G|
 |o o o o|                                      |V|1
 +-------+                                      +-+
                                                H9
 U12  U10  U11               U14         U15    +-+
 +-+  +-+  +-+               +-+         +-+    |o|1
 |G|  |G|  |G|               |o|   U1    |o|    |o|
 |o|  |o|  |o|               |o|         |o|    |G|
 |o|1 |o|1 |o|1              |o|1        |o|1   |o|
 +-+  +-+  +-+               +-+         +-+    +-+
```

## H2, H4 GND

8 pins GND.

## U16 - Power

```text
U16
+-+
| |3
|G|2
|V|1
+-+
```

## AD0, AD1 - Bridge I2C Address

  AD0 AD1
  +-+ +-+
 1|V| |V|1
  |o| |o|
  |G| |G|
  +-+ +-+

I2C address of the 1-Wire bridge U1.

## H9 - Bridge IO

```text
H9
+-+
|o|1
|o|2
|G|3
|o|4
+-+
```

1: PCTLZ
2: SDA
4: SCL

## U15 - Bridge bus selector

U1 DS2482 Bridge.

```text
U15 
+-+ 
|o|3
|o|2
|o|1
+-+ 
```

1,2 - DS bus on the bridge.
2,3 - TMP bus on the bridge.

## U2 - U3/TMP1827 Output

```text
 7 5 3 1    
+-------+   
|o o o o| U2
|G G G G|   
+-------+ 
 8 6 4 2
```

## U14 - U4/TMP1827 Bus Mode

```text
U14  
+-+  
|o|  
|o|  
|o|1
+-+  
```

## U10, U11, U12 - U4/TMP1827-Address

```text
 U12  U10  U11  
 +-+  +-+  +-+  
 |G|  |G|  |G|  
 |o|2 |o|2 |o|2 
 |o|1 |o|1 |o|1
 +-+  +-+  +-+  
```

U12/2 U4-Address

| R   | Jumper                    |
| --- | ------------------------- |
| 0k  | U12-2/3                   |
| 10k | U12-1/2, U10-2/2          |
| 20k | U12-1/2, U10-2/1, U11-3/2 |
| 30k | U12-1/2, U10-2/1, U11-1/2 |

## U13 - Bus connector

U7, U8 - DS2431 mit DS-Bus (2) und GND (1).

U7, U8 - DS2431 with DS bus (2) and GND (1).

```text
 U13
 +---+    
8|G G|7
6|o o|5
4|o o|3
2|V V|1
 +---+  
```

3,4 DS-Bus
5,6 TMP-Bus

## Scenarios

### Bridge

Set U15 to 2,3: TMP bus is selected.
Set U15 to 1,2: DS bus is selected.

Communication via I2C: H9, SDA (2), SCL (4), PCTLZ (1)
Pin 3 is GND.

I2C address can be set with U9 (bit 1) and U6 (bit 0):

| Jumper U9 | Jumper U6 | value |
| --------- | --------- | ----- |
| 2,3       | 2,3       | 00    |
| 2,3       | 1,2       | 01    |
| 1,2       | 2,3       | 10    |
| 1,2       | 1,2       | 11    |
