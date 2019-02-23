# BASIC STRUCTURE
Consists of a string of 42 binary bits, with the first bit being a special length (unclear if this is required)
**zero:**
* transmit for  150000 nanoseconds / 0.15 milliseconds
* wait for 650000 nanoseconds / 0.65 milliseconds

**one:**
* transmit for 730000 nanoseconds / 0.73 milliseconds 
* Wait for 70000 nanoseconds / 0.07 milliseconds

**'S' (special starting 'one' bit)**
* transmit for 1300000 nanoseconds / 1.30 milliseconds
* wait for 70000 nanoseconds / 0.07 milliseconds

these three elements are assembled into a string of 42 bits

**Note** - these timings are based on code not measurement of signals. they are likely mostly accurate but don't rely on them if it's critical

# Sequence

<opening bits (S1)>
<mode(4 bits)>
<channel(3 bits)>
<ID SEQUENCE (11 bits)>
<power level (7 bit binary encoding of number)>
<Inverse  mode (4 bits)>
<inverse channel (3 bits)>
<closing bits(00)>

### opening bits
Length: 2 bits
changes?: NO
sequence: `S1` (special starting bit, one bit)

### mode
length: 4 bits
changes: YES
sequence:
for 'flash' mode, `1000`
for 'beep' mode, `0100`
for 'vibrate' mode, `0010`
for 'shock' mode, `0001`

### channel
length: 3 bits
changes: YES
sequence:
for channel 1, `000`
for channel 2, `111`

### remote ID
length: 11 bits
changes: NO (unique to remote)
sequence:
11 bits, seems to be random based on remote?
for example `00101100101001010`

### power level
length: 7 bits
changes: YES
sequence:
decimal integer between 0 and 100 encoded in a 7 bit binary number 
binary space would allow for 127 to be encoded but unclear what will occur when numbers above 100 given.

### inverse channel
length: 3 bits
changes: YES
sequence:
for channel 1, `111`
for channel 2, `000`

### inverse mode
length: 4 bits
changes: YES
sequence:
for 'flash' mode, `1110`
for 'beep' mode, `1101`
for 'vibrate' mode, `1011`
for 'shock' mode, `0111`




