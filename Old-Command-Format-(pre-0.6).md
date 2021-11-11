## Old Register Dump command format
Commands are formatted so that each bit is a flag that represents a command. This format was used from version 0.1 to 0.5 and is no longer in use
### Format Description

| Command Description  | Command Value | arg1 | arg2 |
| ------------- | ------------- | ------------- |  ------------- |
| Write 0xij to FFxy (LDH xy ij) | 0x80  | xy address value | Data ij |
| Wait for xy frames | 0x40 | wait time xy |  |
| Go to next ROM bank | 0x20 |  |  |
| Loop to loop adddress and bank | 0x10 |  |  |
| End song | 0x08 |  |  |