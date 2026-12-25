# Win-Sam-Parser
Utility for auditing and inspection Windows SAM flags. 
# Origin and Motivation 
This project was inspired by a recovery made when a new installation of a windows machine locked out the user(consequence of using a brand new Microsoft account) with no access to the account. Therefore the pc itself I decided to use the **Windows Recovery Environment(WinRE)**. 
Loading into the `SAM registry` hive and into the administrator profile(**`000001F4`**)
![Registry Hex Viewer 000001F4 ] (images/Windows 10 -2026-12-25-00-39-45.png)
Inside the **F** binary value at offset **`0x38`** sat **`0x11`** / **`0001 0001`** in binary, using **`ACCOUNT_DISABLE(1U << 0`**
bit. Flipping the least significant bit (**`0x11`** -> **`0x10`** in doing so, unlocking administrator profile, and recovering OS.



**Sample Code of bitwise math**
```c
#define ACCOUNT_DISABLE (1U << 0)
uint8_t sam_flag_bytes = 0x11; // 0001 0001
//bitwise AND & (One's Complement) 0001 0001 -> 1110 1110 -> 0001 00000  
sam_flag_bytes &= ~ACCOUNT_DISABLE;
```
