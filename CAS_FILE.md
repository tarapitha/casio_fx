## Format of the Casio CAS file.

CAS files store data exactly in the same form as it is received from the calculator.
It consists of one or more sections that start with the ':' (0x3A) byte and
end with a checksum byte. Checksum is mod 256 cumulative,
starting from the second byte to the penultimate one. The checksum byte
is equal to mod 256 negative of the calculation. That way, adding the checksum
byte to the calculated sum mod 256 is equal to 0x00.

The first section is always the 40 byte header.

| Byte           | Value or description                              |
|----------------|---------------------------------------------------|
| 0              |  ':' (0x3A)                                       |
| 1, 2           |  Magic string, identifying the type of the header |
| 3 to [6 .. 26] | depending on the Magic value, header data         |
| until 38       | usually filled with 0xFF                          |
| 39             | -Sum( bytes 1 to 38 ) % 256 (Modulo 256)          |


## Magic strings and header format

---

| : | P | 1 |0x00|MSB|LSB|MODE|0x00|0xFF| ..... |CHKSUM|
|---|---|---|----|---|---|----|----|----|-------|------|

**P1** - One program

|Known to be supported on                  |
|------------------------------------------|
|fx-7700GB, fx-7700GE, fx-8700GB, fx-8800GB|

| offset | value                   |
|--------|-------------------------|
|  3     | 0x00                    |
|  4     | MSB of the payload SIZE |
|  5     | LSB of the payload SIZE |
|  6     | MODE bits               |
|  7     | 0x00                    |

| Mode bit | Meaning               |
|----------|-----------------------|
|    0     | Unknown               |
|    1     | Statistics data       |
|    2     | Matrix mode           |
|    3     | Unknown               |
|    4     | Standard deviation    |
|    5     | Linear regression     |
|    6     | Base-N                |
|    7     | Draw Statistics Graph |

  Header is followed by variable size section containing the program.
  Program is terminated by one 0xFF byte, SIZE value includes the starting ':' and
  checksum byte.

---

| : | P | Z |0x00|MSB|LSB|MODE|0x00|0xFF| ..... |CHKSUM|
|---|---|---|----|---|---|----|----|----|-------|------|
 
**PZ** - All 38 programs

|Known to be supported on                  |
|------------------------------------------|
|fx-7700GB, fx-7700GE, fx-8700GB, fx-8800GB|

| offset | value                   |
|--------|-------------------------|
|  3     | 0x00                    |
|  4     | MSB of the payload SIZE |
|  5     | LSB of the payload SIZE |
|  6     | MODE bits               |
|  7     | 0x00                    |

| Mode bit | Meaning               |
|----------|-----------------------|
|   0      | Unknown               |
|   1      | Statistics data       |
|   2      | Matrix mode           |
|   3      | Unknown               |
|   4      | Standard deviation    |
|   5      | Linear regression     |
|   6      | Base-N                |
|   7      | Draw Statistics Graph |

  Header is followed by the 192-byte programs directory section that contains 38 5-byte fields,
  one field for each program, for P0-P9, PA-PZ, Pr and Pθ.

| offset | value                   |
|--------|-------------------------|
|  0     | 0x00                    |
|  1     | MSB of the payload SIZE |
|  2     | LSB of the payload SIZE |
|  3     | MODE bits               |
|  4     | 0x00                    |

  The last section is variable size and contains the actual programs data.
  All programs are terminated with one 0xFF byte, SIZE value includes the starting ':'
  and checksum byte.

---

| : | E | N |0x00|MSB|LSB|MODE|0x00|NAM1| ... |NAM12|0xFF| ..... |CHKSUM|
|---|---|---|----|---|---|----|----|----|-----|-----|----|-------|------|

**EN** - Editor file

|Known to be supported on|
|------------------------|
|fx-8700GB, fx-8800GB    |

| offset | value                   |
|--------|-------------------------|
|  3     | 0x00                    |
|  4     | MSB of the payload SIZE |
|  5     | LSB of the payload SIZE |
|  6     | MODE bits               |
|  7     | 0x00                    |
|  8-19  | Editor file name        |
|        | padded with 0xFF bytes  |

| Mode bit | Meaning               |
|----------|-----------------------|
|    0     | Unknown               |
|    1     | Statistics data       |
|    2     | Matrix mode           |
|    3     | Unknown               |
|    4     | Standard deviation    |
|    5     | Linear regression     |
|    6     | Base-N                |
|    7     | Draw Statistics Graph |

  File name is end-padded with 0xFF bytes.
  Header is followed by variable size section, containing the editor file data.
  Data is terminated by one 0xFF byte, SIZE value includes the starting ':' and
  checksum byte.

---

| : | E | P |0x00|MSB|LSB|MODE|0x00|NAM1| ... |NAM12|PWD1| ... |PWD12|0xFF| ... |CHKSUM|
|---|---|---|----|---|---|----|----|----|-----|-----|----|-----|-----|----|-----|------|

**EP** - Password-protected Editor file

|Known to be supported on|
|------------------------|
|fx-8700GB, fx-8800GB    |

| offset | value                   |
|--------|-------------------------|
|  3     | 0x00                    |
|  4     | MSB of the payload SIZE |
|  5     | LSB of the payload SIZE |
|  6     | MODE bits               |
|  7     | 0x00                    |
|  8-19  | Editor file name        |
|        | padded with 0xFF bytes  |
| 20-31  | Editor file password    |
|        | padded with 0xFF bytes  |

| Mode bit | Meaning               |
|----------|-----------------------|
|    0     | Unknown               |
|    1     | Statistics data       |
|    2     | Matrix mode           |
|    3     | Unknown               |
|    4     | Standard deviation    |
|    5     | Linear regression     |
|    6     | Base-N                |
|    7     | Draw Statistics Graph |

  File name and the password are end-padded with 0xFF bytes.
  Header is followed by variable size section, containing the editor file data.
  Data is terminated by one 0xFF byte, SIZE value includes the starting ':' and
  checksum byte.

---

| : | F | N |0x00|MSB|LSB|MODE|0x00|NAM1| ... |NAM12|0xFF| ... |CHKSUM|
|---|---|---|----|---|---|----|----|----|-----|-----|----|-----|------|

**FN** - All editor files

|Known to be supported on|
|------------------------|
|fx-8700GB, fx-8800GB    |

| offset | value                   |
|--------|-------------------------|
|  3     | 0x00                    |
|  4     | MSB of the payload SIZE |
|  5     | LSB of the payload SIZE |
|  6     | MODE bits               |
|  7     | 0x00                    |
|  8-19  | Editor file name        |
|        | padded with 0xFF bytes  |

| Mode bit | Meaning               |
|----------|-----------------------|
|    0     | Unknown               |
|    1     | Statistics data       |
|    2     | Matrix mode           |
|    3     | Unknown               |
|    4     | Standard deviation    |
|    5     | Linear regression     |
|    6     | Base-N                |
|    7     | Draw Statistics Graph |

  Header is followed by variable size section containing the editor file data.
  File name is end-padded with 0xFF bytes.
  Data is terminated by one 0xFF byte, SIZE value includes the starting ':' and
  checksum byte.

  This section is followed by zero or more **FN** sections. The sequence is terminated with ETB1 block.

  FN1,[FN2],...,ETB1

  **NB!** The calculator contains minor bug. It does not acknowledge (ACK) the receiving of the terminating ETB1 block of the All files (FN).

---

| : | F | 1 |0x00|MSB|LSB|MODE|0x00|0xFF| ..... |CHKSUM|
|---|---|---|----|---|---|----|----|----|-------|------|

 **F1** - One function memory

|Supported by|
|------------|
| fx-7700GE  |

| offset | value                   |
|--------|-------------------------|
|  3     | 0x00                    |
|  4     | MSB of the payload SIZE |
|  5     | LSB of the payload SIZE |
|  6     | MODE bits               |
|  7     | 0x00                    |

  Header is followed by variable size section with the content of the function memory.
  Content is terminated by one 0xFF byte, SIZE value includes the starting ':' and
  checksum byte.

---

| : | F | 6 |0x00|MSB|LSB|MODE|0x00|MS1|LS1|MS2|LS2| ..... |CHKSUM|
|---|---|---|----|---|---|----|----|---|---|---|---|-------|------|

**F6** - All 6 function memories

|Supported by|
|------------|
| fx-7700GE  |

| offset | value                   |
|--------|-------------------------|
|  3     | 0x00                    |
|  4     | MSB of the payload SIZE |
|  5     | LSB of the payload SIZE |
|  6     | MODE bits               |
|  7     | 0x00                    |

  bytes 8..19 of the header contain 6 2-byte fields, indicating the size of each function.
  Every pair has MSB first and LSB second.

  Header is followed by variable size section that contains the actual function memory data.
  All functions are terminated with one 0xFF byte, SIZE value includes the starting ':'
  and checksum byte of the section.

---

| : | M | 1 | R | 8 |COL|ROW|0xFF|0xFF| ..... |CHKSUM|
|---|---|---|---|---|---|---|----|----|-------|------|

**M1** - One matrix

|Supported by|
|------------|
| fx-7700GE  |

| offset | value                 |
|--------|-----------------------|
|  3,4   | "R8"                  |
|  5     | Number of columns (C) |
|  6     | Number of rows (R)    |

  Header is followed by CxR+1 14-byte sections. The last section is just a filler, marking
  the ending of the matrix data.
  Every significant section:
  
| offset | value        |
|--------|--------------|
|  1     | 0x00         |
|  2     | 0x00	        |
|  3     | colum number |
|  4     | row number   |
|  5..12 | cell value   |

  The last terminating section:
| offset | value            |
|--------|------------------|
|  1     | 0x17	            |
|  2..12 | filled with 0xFF |

---

| : | M | A | R | 8 |COL|ROW|0xFF|0xFF| ..... |CHKSUM|
|---|---|---|---|---|---|---|----|----|-------|------|

**MA** - Set of matrices

|Supported by|
|------------|
| fx-7700GE  |

| offset | value                 |
|--------|-----------------------|
|  3,4   | "R8"                  |
|  5     | Number of columns (C) |
|  6     | Number of rows (R)    |

  Header section is followed by CxR 14-byte sections.
  Every section:

| offset | value        |
|--------|--------------|
|  1     | 0x00         |
|  2     | 0x00	        |
|  3     | colum number |
|  4     | row number   |
|  5..12 | cell value   |

  This matrix description is followed by zero or more similar matrix descriptions with the
  magic value '**MA**'.
  The matrix descriptions are terminated by the "End of Transmission Block" or ETB header
  section that has byte
| offset | value            |
|--------|------------------|
|  1     | 0x17	            |
|  2..12 | filled with 0xFF |

---

| : | S | S | R | 8 |MSR|LSR|0xFF|0xFF| ..... |CHKSUM|
|---|---|---|---|---|---|---|----|----|-------|------|

**SS** - Statistics for Single variable

|Supported by|
|------------|
| fx-7700GE  |

| offset | value            |
|--------|------------------|
|  3,4   | "R8"             |
|  5     | MSB of ROW_COUNT |
|  6     | LSB of ROW_COUNT |

  Header is followed by ROW_COUNT+1 20-byte sections. The last section is just a filler,
  marking the ending of the data.
  Every significant section:

| offset | value                  |
|--------|------------------------|
|  1     | 0x00                   |
|  2     | 0x00	                  |
|  3..10 | data field value       |
| 11..18 | repetition field value |

  The last terminating section:
| offset | value            |
|--------|------------------|
|  1     | 0x17	            |
|  2..18 | filled with 0xFF |

---

| : | S | R | R | 8 |MSR|LSR|0xFF|0xFF| ..... |CHKSUM|
|---|---|---|---|---|---|---|----|----|-------|------|

**SR** - Statistics with Regression for multivariable

|Supported by|
|------------|
| fx-7700GE  |

| offset | value            |
|--------|------------------|
|  3,4   | "R8"             |
|  5     | MSB of ROW_COUNT |
|  6     | LSB of ROW_COUNT |

  Header is followed by ROW_COUNT+1 28-byte sections. The last section is just a filler,
  marking the ending of the data.
  Every significant section:

| offset | value                  |
|--------|------------------------|
|  1     | 0x00                   |
|  2     | 0x00	                  |
|  3..10 | data X field value     |
| 11..18 | data Y field value     |
| 19..26 | repetition field value |

  The last terminating section
| offset | value            |
|--------|------------------|
|  1     | 0x17	            |
|  2..26 | filled with 0xFF |

---

| : | A | D | R | 8 |MSB|LSB|0xFF|0xFF| ..... |CHKSUM|
|---|---|---|---|---|---|---|----|----|-------|------|

| : | A | M | R | 8 |MSB|LSB|0xFF|0xFF| ..... |CHKSUM|
|---|---|---|---|---|---|---|----|----|-------|------|

| : | D | M | R | 8 |MSB|LSB|0xFF|0xFF| ..... |CHKSUM|
|---|---|---|---|---|---|---|----|----|-------|------|

**AD** - All Data variables

**AM** - Alpha Memory variables

**DM** - Defined Memory variables

|Supported by|
|------------|
| fx-7700GE  |

| offset | value            |
|--------|------------------|
|  3,4   | "R8"             |
|  5     | MSB of VAR_COUNT |
|  6     | LSB of VAR_COUNT |

  Header is followed by VAR_COUNT 12-byte sections.
  The last section is just a filler marking the end of data.
  Every significant section:
| offset | value                |
|--------|----------------------|
|  1     | 0x00                 |
|  2     | 0x00	                |
|  3..10 | data field value     |

  The last terminating section contains
| offset | value            |
|--------|------------------|
|  1     | 0x17	            |
|  2..10 | filled with 0xFF |

---

| : | G | R | R | 8 |MSV|LSV|0xFF|0xFF| ..... |CHKSUM|
|---|---|---|---|---|---|---|----|----|-------|------|

**GR** - Graphics range

|Supported by|
|------------|
| fx-7700GE  |

| offset | value                   |
|--------|-------------------------|
|  3,4   | "R8"                    |
|  5     | MSB of VAL_COUNT (0x00) |
|  6     | LSB of VAL_COUNT (0x09) |

  Header is followed by VAL_COUNT*8+4 byte section:

| offset | value     |
|--------|-----------|
|  1     | 0x00      |
|  2     | 0x00      |
|  3..10 | Xmin      |
| 11..18 | Xmax      |
| 19..26 | Xscale    |
| 27..34 | Ymin      |
| 35..42 | Ymax      |
| 43..50 | Yscale    |
| 51..58 | T/θ min   |
| 59..66 | T/θ max   |
| 67..74 | T/θ pitch |

---

| : | G | F | R | 8 |MSV|LSV|0xFF|0xFF| ..... |CHKSUM|
|---|---|---|---|---|---|---|----|----|-------|------|

**GF** - Graphics zoom factor

|Supported by|
|------------|
| fx-7700GE  |

| offset | value                   |
|--------|-------------------------|
|  3,4   | "R8"                    |
|  5     | MSB of VAL_COUNT (0x00) |
|  6     | LSB of VAL_COUNT (0x02) |

  Header is followed by VAL_COUNT*8+4 byte section:

| offset | value    |
|--------|----------|
|  1     | 0x00     |
|  2     | 0x00     |
|  3..10 | X factor |
| 11..18 | Y factor |

---

| : | G | 1 |0x00|MSB|LSB|MODE|0x00|SEL|TYP|0xFF| ..... |SUM|
|---|---|---|----|---|---|----|----|---|---|----|-------|---|

**G1** - One graphics function

|Supported by|
|------------|
| fx-7700GE  |

| offset | value                   |
|--------|-------------------------|
| 3      | 0x00                    | 
| 4      | MSB of the payload SIZE |
| 5      | LSB of the payload SIZE |
| 6      | MODE bits ?             |
| 7      | 0x00                    |
| 8      | 0x00 not selected       |
|        | 0x01 selected           |
| 9      | graph type              |

| value | graph type    |
|-------|---------------|
| 0x00  | Rectangular   |
| 0x01  | unknown?      |
| 0x02  | Polar         |
| 0x03  | Parametrical  |
| 0x04  | Inequality >  |
| 0x05  | Inequality <  |
| 0x06  | Inequality >= |
| 0x07  | Inequality <= |

  Header is followed by variable size section containing the function.
  Function is terminated by one 0xFF byte, SIZE value includes the starting ':' and
  checksum byte.

---

| : | G | A |0x00|MSB|LSB|MODE|0x00|SEL|TYP|0xFF| ..... |SUM|
|---|---|---|----|---|---|----|----|---|---|----|-------|---|

**GA** - Set of graphics functions

|Supported by|
|------------|
| fx-7700GE  |

| offset | value                   |
|--------|-------------------------|
| 3      | 0x00                    | 
| 4      | MSB of the payload SIZE |
| 5      | LSB of the payload SIZE |
| 6      | MODE bits ?             |
| 7      | 0x00                    |
| 8      | selected flag           |
| 9      | graph type              |

  Header is followed by variable size section containing the function.
  Function is terminated by one 0xFF byte, SIZE value includes the starting ':' and
  checksum byte.

  This graphic function description is followed by zero or more similar descriptions with the
  magic value 'GA'.
  The descriptions are terminated by the "End of Transmission Block" or ETB header section

| offset | value            |
|--------|------------------|
|  1     | 0x17	            |
|  2..38 | filled with 0xFF |

---

| : | S | D | R | 8 |COL|ROW|0xFF|0xFF| ..... |CHKSUM|
|---|---|---|---|---|---|---|----|----|-------|------|

**SD** - One Linear multivariable equation, the same format as one matrix

|Supported by|
|------------|
| fx-7700GE  |

| offset | value                 |
|--------|-----------------------|
|  3,4   | "R8"                  |
|  5     | Number of columns (C) |
|  6     | Number of rows (R)    |

  Header is followed by CxR+1 14-byte sections. The last section is just a filler, marking
  the ending of the matrix data.
  Every significant section:
  
| offset | value        |
|--------|--------------|
|  1     | 0x00         |
|  2     | 0x00	        |
|  3     | colum number |
|  4     | row number   |
|  5..12 | cell value   |

  The last terminating section:
| offset | value            |
|--------|------------------|
|  1     | 0x17	            |
|  2..12 | filled with 0xFF |

---

| : | P | D | R | 8 |MSD|LSD|0xFF|0xFF| ..... |CHKSUM|
|---|---|---|---|---|---|---|----|----|-------|------|

**PD** - Polynomial equation

|Supported by|
|------------|
| fx-7700GE  |

| offset | value               |
|--------|---------------------|
|  3,4   | "R8"                |
|  5     | MSB of DEGREE_COUNT |
|  6     | LSB of DEGREE_COUNT |

  There is no followup sections if DEGREE_COUNT equals 0.
  Header is followed by (DEGREE_COUNT+1)*8+4 byte section if
  DEGREE_COUNT > 0

| offset | value                             |
|--------|-----------------------------------|
|  1     | 0x00                              |
|  2     | 0x00                              |
|  3..10 | coefficient of the greatest power |
| 11..18 | next coefficient                  |
| 19..26 | ...                               |

---

| : |0x17|0x17|0x00|0xFF|0xFF| ... |CHKSUM|
|---|----|----|----|----|----|-----|------|

**0x17,0x17** - ETB2. End of Transmission Block

|Supported by|
|------------|
| fx-7700GE  |

This header terminates the **AL** data. It is the final section.

---

| : | A | L |0xFF|0xFF| ..... |CHKSUM|
|---|---|---|----|----|-------|------|

**AL** - All data. All the current objects of the calculator

|Supported by|
|------------|
| fx-7700GE  |

  Header section is directly followed by objects in order:

| Magic value | Type                                |
|-------------|-------------------------------------|
| PZ          | All 38 programs                     |
| F6          | All Function memories               |
| MA          | All Matrices                        |
| SS          | Statistics Single variable          |
| SR          | Statistics Regression               |
| AD          | All variable memory Data            |
| GR          | Graphics Range                      |
| GF          | Graphic zoom Factor                 |
| GA          | All Graphics functions              |
| SD          | Solve linear multivariable equation |
| PD          | Polynomial equation                 |
| ETB2        | End of Transmission Block header    |

---

| : | B | U | T | Y | P | E | A | 0 | 1 |0xFF| ..... |CHKSUM|
|---|---|---|---|---|---|---|---|---|---|----|-------|------|

**BU** - Backup. The RAM dump of the calculator

|Supported by|
|------------|
| fx-7700GE  |

  bytes 3..9 contain string "TYPEA01"

  Header section is followed by 8130 byte section of the RAM dump.

  The fx-7700GE has total 8192 byte RAM.

---

fx-7700GE RWF
| : | D | D |HEIGHT|WIDTH|0x00| R | W | F |0xFF| ..... |CHKSUM|
|---|---|---|------|-----|----|---|---|---|----|-------|------|

CFX-9850G monochrome DWF
| : | D | D |HEIGHT|WIDTH|0x10| D | W | F |0xFF| ..... |CHKSUM|
|---|---|---|------|-----|----|---|---|---|----|-------|------|

**DD** - Screendump

|Supported by|
|------------|
| fx-7700GE  |
| CFX-9850G  |

| offset | value                   |
|--------|-------------------------|
| 3      | Image HEIGHT in pixels  |
| 4      | image WIDTH in pixels   |
| 5      | Bitplane index?         |
| 6,7,8  | "RWF" Row-Width-Format  |
|        | "DWF" Down-Width-Format |

  Header is followed by HEIGHT*((WIDTH+7)/8)+2 byte section.
  Bytes leftmost pixel contains MSB and rightmost pixel LSB.

  RWF bytes are ordered in rows from left to right,
	    rows are ordered from top to bottom.

  DWF bytes are ordered in columns from top to bottom,
	    columns are ordered from right to left. 

---

## Value memory number formats

 Decimal fractions are stored within 8 bytes using Binary Coded Decimal (BCD) notation.

|    1    |   2   |   3   |   4   |   5   |    6    |    7    |   8   |
|---------|-------|-------|-------|-------|---------|---------|-------|
| M1/SIGN | M2/M3 | M4/M5 | M6/M7 | M8/M9 | M10/M11 | M12/M13 | E1/E2 |

M1...M13 - Mantissa BCD digits from 1 to 13

SIGN - Compound value, indicating the sign of the mantissa and also of the exponent

E1,E2 - Exponent digits if both values are BCD. Fraction if E1 equals to 0xA

The SIGN:

| Value | Mantissa | Exponent |
|-------|----------|----------|
| 0x0   |   > 0    |    < 0   |
|       |  == 0    |   == 0   |
| 0x1   |   > 0    |   >= 0   |
| 0x5   |   < 0    |    < 0   |
| 0x6   |   < 0    |   >= 0   |

Uninitialized value memory is sometimes stored as 0xFFFFFFFFFFFFFFFF

Zero value is all zeros 0x0000000000000000

The negative exponent is calculated by adding the value to BCD 100, so if
exponent is -1, then the BCD value is 100 + (-1) = 99

Examples:

| Value          | Format                |
|----------------|-----------------------|
| 0.03           | 0x3 0 000000000000 98 |
| 3.141592653590 | 0x3 1 141592653590 00 |

Proper and mixed fractions are indicated with the value 0xAn in the exponent field.

The number 'n+2' indicates the length in 4-bit chunks used by the fraction.

Fraction fields are separated by 0xB.

MSB lower four bits are used for sign, as described previously.

Examples:

| Value       | Format                     | Length calculation (0xAn)|
|-------------|----------------------------|--------------------------|
| 1/2         | 0x1 1 B 2    0000000000 A2 | len("11B2")-2        = 2 |
| -2/9        | 0x2 6 B 9    0000000000 A2 | len("26B9")-2        = 2 |
| -1/12345600 | 0x1 6 B 12345600    000 A9 | len("16B12345600")-2 = 9 |
| 5 3/11      | 0x5 1 B 3 B 11  0000000 A5 | len("51B3B11")-2     = 5 |
| 12345 1/20  | 0x1 1 2345 B 1 B 20 000 A9 | len("112345B1B20")-2 = 9 |
