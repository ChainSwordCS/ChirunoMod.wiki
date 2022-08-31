We're working on developing a new packet format. It's similar to HzMod's, but arranged in a more intentional way that should be more extendible and easier to parse. **WIP SPEC**:

Packet bytes:
```
┌───┬───┬───┬───┬───┬───┬───┬──
│ T │ S │ L │ L │ L │ L │ D │...
└───┴───┴───┴───┴───┴───┴───┴──
T: Packet type
S: Packet sub-type
L: Length (4 bytes, LE)
D: Data ($Length bytes)
```

Packet types:
```
0x01: Image
0x02: Init
0x03: Disconnect
0x04: Settings
0xFF: Debug
```

Packet sub-types:
* Image:
```
┌───┬───┬───┬───┬───┬───┬───┬───┐
│ 0 │ P │ I │ S │ J │ F │ F │ F │
└───┴───┴───┴───┴───┴───┴───┴───┘
F (Color Format): From HzMod (need to document in more detail)
J (JPEG/TGA): 0=JPEG, 1=TGA
S (Screen): 0=Top, 1=Bottom
I (Interlacing): 0=Uninterlaced, 1=Interlaced
P (Interlacing Parity): 0=Even, 1=Odd (lines starting at 1)
```
* Settings:
```
0x01: JPEG Quality
0x02: CPU Cap
0x03: Screen (values: (0x01 & top) | (0x02 & bottom)) (essentially, 1 for top, 2 for bottom, 3 for both, and 0 for neither I guess)
0x04: Image format (values: 0x00 = JPEG, 0x01 = TGA)
```
* Debug:
```
0x01: Raw binary data (displayed as hex in Chokistream)
0x02: ASCII-encoded text
0x03: UTF-8-encoded text
```
Other packet types do not yet have defined subtypes. They should be sent with a subtype value of 0 for now.

Init/Disconnect packets are always expected to be length 0, but other lengths should not be an error.

Settings packets are currently always expected to be length 1, but other lengths should be accepted, with the first byte as the setting value.

Init and Settings packets are sent from the client to the mod. Image packets are sent from the mod to the client. Disconnect and Debug packets may be send by either program, although debug packets sent to the mod will likely be entirely ignored.