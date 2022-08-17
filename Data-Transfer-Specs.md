# Data Transfer Specifications

Note, most or all things on this page will be indexed beginning at zero. This is to make it especially easy to compare to sample data in HxD or other hex editor software.

### From 3DS to PC:

```
Byte  | Meaning                   | Options
   00 | Packet Type               | 01 = Error Packet (?)
      |                           | 02 = Mode Packet (Arguably safe to ignore)
      |                           | 03 = Image Data (Targa / TGAHz format)
      |                           | 04 = Image Data (JPEG format)
      |                           | FF = Debug Packet (???)
01-03 | Packet Length (in bytes)  | xx (Note: exclude bytes 00-03 when calculating length.)
04-xx | Data                      | xx (Data!)
```

### From PC to 3DS:

```
Byte  | Meaning                   | Options
   00 | Packet Type               | 00 = Connect with default settings (legacy, unused, but should work)
      |                           | 01 = Error / Force-Disconnect (legacy, unused)
      |                           | 7E = Configuration input
   01 | Packet Length (in bytes)  | xx (Note: exclude bytes 00-03 when calculating length.)
02-03 | empty; 00                 | 00
   04 | cfgblk Offset (Type 7E)   | 00-FF (At what index in the cfgblk[] array do we want to write bytes?)
05-07 | empty; 00                 | 00
08-xx | Input Data (Type 7E)      | xx (Data to be copied to cfgblk, starting at the specified offset.)
```