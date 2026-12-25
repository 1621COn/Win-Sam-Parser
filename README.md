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

**Sample Code of bitwise Math**
```c
#include <stdint.h>
#define ACCOUNT_DISABLE (1U << 0)
uint8_t sam_flag_bytes = 0x11; // 0001 0001
//bitwise AND & (One's Complement) 0001 0001 -> 1110 1110 -> 0001 00000  
sam_flag_bytes &= ~ACCOUNT_DISABLE;
```
# Binary Layout & Bitwise Math

In the Windows SAM database (HKLM\SAM\SAM\Domains\Account\Users\<RID>), the F value is an 80-byte (0x50) binary structure storing account metadata and status flags.

- Offset 0x30 (F4 01): Stores the account RID (0x01F4 = 500 in decimal) in little-endian format, identifying the built-in Administrator account.

- Offset 0x38 (11): Stores the 32-bit little-endian UserAccountControl field (0x11 = 0001 0001 in binary), showing the account is currently disabled (0x01).

### Offset `0x38` Low-Byte Bit Breakdown (`0x11` = `0001 0001`)

| Bit Position | Hex Value | Flag Name | State in `0x11` | Meaning |
| :--- | :--- | :--- | :--- | :--- |
| **Bit 0 (LSB)** | `0x01` | `ACCOUNT_DISABLE` | **1 (ON)** | `1` = Locked/Disabled, `0` = Enabled |
| **Bit 1** | `0x02` | `HOMEDIR_REQUIRED` | 0 (OFF) | Home directory required |
| **Bit 2** | `0x04` | `PASSWD_NOTREQD` | 0 (OFF) | No password required |
| **Bit 3** | `0x08` | `TEMP_DUPLICATE` | 0 (OFF) | Local user account for primary domain |
| **Bit 4** | `0x10` | `NORMAL_ACCOUNT` | **1 (ON)** | Default standard user account type |
| **Bit 5** | `0x20` | `MNS_LOGON_ACCOUNT` | 0 (OFF) | Majority Node Set logon account |
| **Bit 6** | `0x40` | `DONT_EXPIRE_PASSWD` | 0 (OFF) | Password never expires |
| **Bit 7 (MSB)** | `0x80` | `ACCOUNT_LOCKOUT` | 0 (OFF) | Account locked due to failed logins |

#### How C Clears `ACCOUNT_DISABLE` (`0x11` → `0x10`)

Rather than overwriting the entire byte—which risks corrupting adjacent flags—the program isolates bit 0 using a left shift (`1 << 0`), inverts it via One's Complement (`~`) to build a `0xFE` mask, and applies a bitwise `AND`:

```c
// Original flags: 0x11 (0001 0001) -> NORMAL_ACCOUNT | ACCOUNT_DISABLE
// Mask: ~(1 << 0) = 0xFE (1111 1110)
flags &= ~(1 << 0); // Result: 0x10 (0001 0000) -> ACCOUNT_DISABLE cleared
```
```c
// 0001 0001 (0x11 - Locked Administrator byte)
// & 1111 1110 (0xFE - Inverted mask: ~(1 << 0))
// -----------
// 0001 0000 (0x10 - Unlocked Administrator byte)

sam_flags_byte &= ~(1U << 0);
```


# Compile directly with gcc or clang:
```b 

gcc -Wall -Wextra -std=c11 -O2 src/uac_parser.c -o uac_parser
```

# 2. Generate a Test Binary
```b
Create a synthetic 80-byte F binary (offset 0x38 = 0x11) without touching live system files:

./uac_parser --generate samples/sample_admin_f.bin
```

# 3. Audit Flags
```b
Inspect an exported F binary file and print its UserAccountControl flag breakdown:

./uac_parser samples/sample_admin_f.bin
```

Example Output:
```text
=== Windows SAM 'F' Value Audit ===
Offset 0x38 (Low Byte) : 0x11
Full 32-bit UAC Field  : 0x00000011
Account Status         : DISABLED (Locked)

Flag Breakdown:
  [X] 0x0001 ACCOUNT_DISABLE
  [ ] 0x0002 HOMEDIR_REQUIRED
  [ ] 0x0004 PASSWD_NOTREQD
  [ ] 0x0008 TEMP_DUPLICATE
  [X] 0x0010 NORMAL_ACCOUNT
  [ ] 0x0040 DONT_EXPIRE_PASSWD
  [ ] 0x0080 ACCOUNT_LOCKOUT

Hex Context (0x30 - 0x3F):
  F4 01 00 00 00 00 00 00 [11] 00 00 00 00 00 00 00
```

# 4. Toggle Account Status 
```b
Write a modified copy to a new output file without mutating the input file in place:
bash
 Clear ACCOUNT_DISABLE (0x11 -> 0x10)
./uac_parser samples/sample_admin_f.bin --enable samples/unlocked_admin_f.bin

 Re-set ACCOUNT_DISABLE (0x10 -> 0x11)
./uac_parser samples/unlocked_admin_f.bin --disable samples/relocked_admin_f.bin
```

# License
**This project is licensed under the MIT License. See the LICENSE file**  





# Disclaimer:
**This project is built strictly for educational, forensic analysis, and authorized system recovery purposes. Always test against isolated virtual machines or synthetic binary samples, and never modify system hives on machines you do not own or have explicit permission to administer.**

