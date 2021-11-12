## Current Register Dump command format
The current command format was added in version 0.6

### Format Description

| Command Number | Command Description  | Command Value | arg1 | arg2 |
| ------------- | ------------- | ------------- | ------------- |  ------------- |
| 1 | write data to high register 0xxxxxxx | %0xxxxxxx   | Data  |  |
| 2 | wait for x frames | 0x80   | x frames |  |
| 3 | go to next bank| 0xA0   |  |  |
| 4 | Write data to 0xFFxy (LDH xy ij)| 0xB0   | Address xy | Data ij  |
| 5 | Loop to loop address and bank | 0xC0 |  |  |
| 6 | End song | 0xD0 |  |    |

#### Notes
- command 1 used for Sound registers (0xFF10 (NR10) - 0xFF26 (NR52))
- If bit7 is a 0, then the command byte actually contains the address for a write (aka command 1), otherwise the command is not command 1