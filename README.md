# Win-Sam-Parser
Utility for auditing and inspection Windows SAM flags. 
# Origin and Motivation 
This project was inspired by a recovery made when a new installation of a windows machine locked out the user(consequence of using a brand new Microsoft account) with no access to the account. Therefore the pc itself I decided to use the **Windows Recovery Environment(WinRE)**. 
Loading into the `SAM registry` hive and into the administrator profile(**`000001F4`**)

![Registry Hex Viewer 000001F4](image/Windows_10_unedited.png)


Inside the **F** binary value at offset **`0x38`** sat **`0x11`** / **`0001 0001`** in binary, using **`ACCOUNT_DISABLE(1U << 0`**
bit. Flipping the least significant bit (**`0x11`** -> **`0x10`** in doing so, unlocking administrator profile, and recovering OS.

![**EDITED** Registry Hex Viewer 000001F4](image/Windows10_edited.png)

This tool formalizes that low-level hex edit into clean, portable C11 code—demonstrating binary file I/O, little-endian decoding, and bitwise masking (&, |, ~, <<).

**Sample Code of bitwise math**
```c
#include <stdint.h>
#define ACCOUNT_DISABLE (1U << 0)
uint8_t sam_flag_bytes = 0x11; // 0001 0001
//bitwise AND & (One's Complement) 0001 0001 -> 1110 1110 -> 0001 00000  
sam_flag_bytes &= ~ACCOUNT_DISABLE;
```





# Disclaimer:
**This project is built strictly for educational, forensic analysis, and authorized system recovery purposes. Always test against isolated virtual machines or synthetic binary samples, and never modify system hives on machines you do not own or have explicit permission to administer.**

