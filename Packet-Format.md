ChirunoMod uses a packet format different from HzMod. It's similar, but arranged in a more intentional way that should be more extendable and easier to parse.

**Contents**
* [Packet general layout](#packet-general-layout)
* [Packet types](#packet-types)
  * ``01`` = [Image](#image)
  * ``02`` = [Init](#init)
  * ``03`` = [Disconnect](#disconnect)
  * ``04`` = [Settings](#settings)
  * ``FF`` = [Debug](#debug)
* [Format-Breaking Version Differences](#format-breaking-version-differences)



# Packet general layout

**Byte layout:**
```
┌───┬───┬───┬───┬───┬───┬───┬───┬───┬──
│ T │ A │ B │ C │ L │ L │ L │ L │ D │...
└───┴───┴───┴───┴───┴───┴───┴───┴───┴──
```
* ``T`` = Packet type (1 byte)
* ``A, B, C`` = Packet sub-types (3 bytes total)
* ``L`` = Length of the 'Data' field (32-bit unsigned int, Little-Endian) (4 bytes)
* ``D`` = Data (variable length; $Length bytes)

Note: If subtypes A, B, or C are unused for a given packet type, the unused subtypes should be set to $00.



# Packet types

* ``01`` = [Image](#image)
* ``02`` = [Init](#init)
* ``03`` = [Disconnect](#disconnect)
* ``04`` = [Settings](#settings)
* ``FF`` = [Debug](#debug)



## Image

These packets are sent from ChirunoMod to the client.

The 'Data' field is a series of bytes following the standard of the specified image format (JPEG or TGA).

**Sub-type A:**
```
┌───┬───┬───┬───┬───┬───┬───┬───┐
│ 0 │ P │ I │ S │ J │ F │ F │ F │
└───┴───┴───┴───┴───┴───┴───┴───┘
```
* ``F`` = Color Format (uint) (3 bits)
* ``J`` = Image Format; 0 = JPEG, 1 = TGA (1 bit)
* ``S`` = Screen; 0 = top, 1 = bottom (1 bit)
* ``I`` = Interlaced flag (1 bit)
* ``P`` = Interlacing Parity; 0 = Even (e.g. lines 2-240), 1 = Odd (e.g. lines 1-239) (1 bit)

**Sub-type B:**
```
┌───┬───┬───┬───┬───┬───┬───┬───┐
│ 0 │ 0 │ 0 │ 0 │ I │ F │ F │ F │
└───┴───┴───┴───┴───┴───┴───┴───┘
```
* ``I`` = Fractional Screen flag (1 bit)
* ``F`` = Screen Fraction / Part number; ranges from 0 to 7, indicates which eighth of the screen this part is. (uint) (3 bits)

**Notes**
* For debugging purposes, removing the packet header (the first 8 bytes) will yield a standard JPEG or TGA image file. For Chokistream specifically, with log level set to "Extreme", the series of bytes in the log will already have the packet header removed. Then the series of bytes can be copied into a hex editor like HxD and saved as a standard image file.



## Init

Init packets are sent from the client to ChirunoMod, to tell ChirunoMod to start streaming frames.

The 'Data' field is expected to be empty, and likewise the 'Length' field is expected to be 0. If the data length is not 0, it should be handled fine and the data will be ignored.



## Disconnect

A Disconnect packet can be sent from ChirunoMod to the client and vice-versa. It is a request to disconnect.

The 'Data' field is expected to be empty, and likewise the 'Length' field is expected to be 0. If the data length is not 0, it should be handled fine and the data will be ignored.

**Notes**
* If ChirunoMod receives a Disconnect packet, it will disconnect from the client and perform the standard procedure for connecting / reconnecting.
* If the client receives a Disconnect packet, it should generally try to honor the request.
* Sending a Disconnect packet is not strictly required from either the client or from ChirunoMod. A client should generally be able to handle a sudden disconnect from ChirunoMod.
* Currently, ChirunoMod will never send a Disconnect packet to the client.



## Settings

A Settings packet is sent from the client to ChirunoMod while running to change settings.

Sub-type A indicates which option in the settings is to be changed.
The 'Data' field is expected to be 1 byte, which is the value to be written.

In the following table, an "ID" is a byte which is a possible value for Sub-type A, and a "possible value" is a byte which is a valid value for the corresponding setting in that row.

**Sub-type A:**
| ID | setting description | possible values | additional notes |
| -: | --- | --- | --- |
| 01 | Image Quality | $00 - $64 (0-100 in decimal) | This setting is used for JPEG images, and is ignored for TGA images. |
| 02 | CPU Cap | N/A | Function not yet implemented. |
| 03 | Screen Selection | $01 = top-only <br> $02 = bottom-only <br> $03 = both screens | |
| 04 | Image Format | $00 = JPEG <br> $01 = TGA | |
| 05 | Interlaced mode | $00 = off<br> $01 = on | ignored in some cases for stability |

**Notes**
* ChirunoMod generally expects to receive Settings packets at startup, but otherwise will use default settings which are stable and somewhat sensible.
* ChirunoMod settings are not saved anywhere on the 3DS upon shutdown.
* Any extra data should be handled but will be ignored.
* If an invalid value is requested for a given option, ChirunoMod will handle it elegantly. But this behavior is not strictly defined, so please don't rely on it.



## Debug

A debug packet is used to send miscellaneous data, usually with the only specific purpose of being written to the console and/or log file.

**Sub-type A:**
* ``01`` = Raw binary data (output as a series of bytes in Chokistream)
* ``02`` = ASCII encoded text
* ``03`` = UTF-8 encoded text

**Notes**
* Currently, ChirunoMod will only properly decode debug packets which are encoded as UTF-8.



# Format-Breaking Version Differences

The packet format is designed with forwards- and backwards-compatibility in mind. One should be able to use an old version of a client with a new version of ChirunoMod, and vice-versa. Any breaking changes between versions of the standard are detailed below.

* none so far :)