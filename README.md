ft2pently
=========
Famitracker to Pently music converter

ft2pently takes Famitracker's text exports and converts them to the Pently music engine's MML-like format.

Windows binaries are available [on the release page](https://github.com/NovaSquirrel/ft2pently/releases).

Limitations
-----------------------
Because Pently is intended to be small and fast instead of being 1-to-1 with Famitracker, composers have to limit the Famitracker effects they use, or keep in mind that certain effects may not translate in an exact way.
Most effects are unsupported, as are the "pitch" and "hi-pitch" envelopes.
If using 0CC Famitracker, you can get a better approximation of how vibrato sounds in Pently by opening the module properties and changing the pitch mode to "linear pitch".

See also [this list](https://www.nesdev.org/wiki/Audio_drivers#Pently).

Supported effects:
* `0xy` - Arpeggio
* `Bxx` - Set loop point (loop to frame xx)
* `Cxx` - Stop song
* `Dxx` - Pattern cut (xx ignored, always zero)
* `Fxx` - Tempo/speed change
* `Gxx` - Delay note start
* `Sxx` - Delay note cut
* `300` - Disable slur
* `3xx` - Enable slur (if x is nonzero)
* `4xy` - Vibrato of depth Y. X (speed) is ignored; use 5 to approximate Pently's vibrato speed in Famitracker. Valid depths are 0 through 4, where 4 is very strong and 0 is disabled.
* `Qxy` - Portamento up Y semitones, or play note for one row then slur up Y semitones
* `Rxy` - Portamento down Y semitones, or play note for one row then slur down Y semitones

Things to keep in mind:
* Although Famitracker's default duty envelope for pulse instruments is 12.5%, Pently's default is 50%, so you should define a duty envelope on pulse channels.
* An instrument's envelope will only last as long as the volume envelope. If your instrument's arpeggio or duty envelopes are longer than the volume envelope and you want the whole arpeggio/duty envelope to play, then extend the volume envelope to match.
* Although the NES doesn't provide triangle channel volume control, the Pently driver still uses the volume you provide on triangle instruments to determine when it's okay to insterrupt a triangle note with a sound effect.
* Triangle instrument duty must be 50% (or unspecified, which defaults to 50%) or the note will cut prematurely.
* The volume column is supported, but can only do 25%, 50%, 75% and 100% volume rather than the range Famitracker has. Famitracker volume column values 0-6 maps to 25%, 6-9 maps to 50%, A-C maps to 75% and D-F maps to 100%.
* Each X value in the Qxy and Rxy effects is mapped to a specific Pently portamento value. By default, the mapping is 0=EP11, 1=EP14, 2=EP16, 3=EP17, 4=EP17, 5=EP18, 6=EP18, 7=EP19, 8=EP19, 9=EP19, A=EP19, B=EP19, C=EP01, D=EP01, E=EP01, F=EP01.

Attack channel
--------------

Pently supports sharing one channel between two different patterns. To use it in ft2pently, set the module to MMC5 and put notes on the first MMC5 pulse channel. To specify what channel is being interrupted by the attack, put the `Jxx` effect in the track, with 0 for the first pulse channel, 1 for the second pulse channel, or 2 for the triangle channel. The channel being interrupted be changed multiple times during the MMC5 pulse pattern.

Pently will not resume the attack envelope of the instrument that was interrupted, but will resume a decay, so instruments should either be at the end of their attack envelope or in a decay. See the "Auto decay" section in this manual for information on how to use decay.

Drums
-----

Drums are probably the area where Pently differs from Famitracker's model the most, so ft2pently needs some help to convert them. Instead of a generic noise channel, Pently has a "drum" channel that is based around sound effects, allowing the drum patterns to be stored very efficiently. There is a hard limit on 25 drum types, so keep this in mind!

Alongside the space savings, Pently's drum system allows for drums that use two channels at once, most commonly using noise and triangle together. This allows for very good sounding drums even without DPCM, without having to manually put both the noise and triangle components of a drum into the song patterns.

There are 3 different choices for how you specify drums in your FTM file:
* Auto noise: Insert `auto noise` in your FTM file's comments. Compose a noise channel track normally in Famitracker, and each pitch a noise instrument is played at becomes a new Pently drum automatically. Recommended if you just want to quickly get things to work. The DPCM channel in the song will be ignored if auto noise is enabled.
* Auto dual drums: Insert `auto dual drums` in your FTM file's comments. Use `fixed` arpeggio envelopes on your noise and triangle instruments you want to use for drums, then create the noise track as normal and insert Jxx effects, where the xx selects a corresponding triangle instrument. Look at Nova the Squirrel's repository for an example of this style.
* Assigning drums to specific DPCM channel pitches. (see next section)

Keep in mind that Pently has a hard limit of 25 drums (because drums map to notes, and Pently can only see about two octaves at a time). If you're using auto noise, you must be careful about not using too many instrument+pitch combinations.

Using native Pently drums
-------------------------

Set up the DPCM instrument as you usually would, with samples assigned to different notes. The samples aren't actually used in the conversion, but will let you approximate what the drum section of the song will sound like as you're composing it.

You need to make a file containing drum definitions for pentlyas. [The pentlyas manual](https://github.com/Qix-/pently/blob/master/docs/pentlyas.md) covers how to define drums. Drums that already sound nice can be found in [the sample songs](https://github.com/pinobatch/pently/blob/master/audio/Pino_drumkit.inc).

ft2pently needs to know what drum each DPCM channel note corresponds to. This is done by putting commands for ft2pently in the song's comments section, reached with `Modules -> Comments` from the menu. (Make sure to have a blank line at the end of the comments)

A sample drum configuration is as follows (with explanation):

```
include drums.pently
drum c3 tkick
drum c#3 tsnare
drum d3 clhat
```

`include` reads another file and dumps it right into the output file along with the conversion, for sound effects and drums and such. Here it is including the drum definitions.

`drum` specifies that a given DPCM channel note and octave corresponds to a given drum in Pently. Here, C, C# and D in octave 3 are used.

Converting instruments to drums
-------------------------------

Instead of importing drums, you can define drums using instruments. The DPCM channel must still be used as described in the previous section. As stated above, drums consist of one or two sound effects. For the arpeggio envelope, use the `fixed` type.

```
sfx 01 t tri_kick
sfx 02 n noise_kick
drumsfx tkick tri_kick noise_kick
drum c3 tkick
```

`sfx` defines a new sound effect. It takes an instrument number (hexadecimal), a channel (p, t or n for pulse, triangle, or noise respectively), and a name to give the new sound effect (alphanumeric and underscores only).

`drumsfx` defines a new drum, using one or two sound effects. It takes the drum name, and then the names of the sound effect(s) used. Same naming restrictions.

`drum` works as before.

Auto decay
----------
Pently can split an instrument into "attack" and "decay" sections, with the attack being a Famitracker-ish volume envelope and the decay being a linear slope down towards silence. This saves space, as a long fadeout at the end of an instrument does not need to be in the ROM.

To use this feature, add a line containing "auto decay" to the .ftm's comments.
Use my [decay envelope generator page](https://t.novasquirrel.com/test/decay.html) to create a decay envelope, and then paste the generated envelope onto the end of a volume envelope.
A volume envelope may contain a decay and nothing else, if you don't want to use an attack.

Important note: Auto decay will not activate for a given instrument if it would interfere with the duty and/or arpeggio envelopes. At the point in the volume envelope where the decay envelope starts, the duty and arpeggio envelopes must have already completed. This also means that those envelopes cannot be looped.

Command line arguments
----------------------

* `-strict` - Stop processing and give an error whe an unsupported effect is used.
* `-hexrow` - Use hexadecimal row numbers in errors.
* `-autonoise` - Automatically convert each unique combination of noise instrument and pitch used into a drum.
* `-autodecay` - Automatically detect instances where the end of the volume envelope can be replaced with Pently's decay feature.
* `-dotted` - Use '.'s when writing durations.
* `-qrslur` - Make Qxy and Rxy effects use slurring instead of portamento, for compatibility with older versions of ft2pently.
* `-altqrtable` - Use an alternative table for converting Qxy and Rxy speed values to Pently portmamento values. This table is 0=EP11, 1=EP14, 2=EP15, 3=EP16, 4=EP17, 5=EP18, 6=EP18, 7=EP19, 8=EP19, 9=EP19, A=EP1A, B=EP1A, C=EP1A, D=EP1A, E=EP01, F=EP00.

Commands in comments
--------------------

As mentioned above in the drum section, the module comments can contain commands. These are all of the supported commands:

* `ignore CHANNEL INSTRUMENT` - Channel must be pulse1, pulse2, triangle, noise, drum, or attack. Instrument number must be in hex. Notes on this instrument on this channel. are ignored anywhere they appear in the song, and are not written into the output.
* `include FILENAME` - Loads the file and puts it directly into the output file. Intended for sound effect definitions. ft2pently will check relative to the directory the input file is in, and if it wasn't present there, then it will check for a file relative to the current working directory.
* `auto noise` - Acts like the `-autonoise` comand line argument.
* `auto decay` - Acts like the `-autodecay` command line argument.
* `qxy rxy slur` - Acts like the `-qrslur` command line argument.
* `alt qxy rxy table` - Acts like the `-altqrtable` command line argument.
* `auto dual drums` - Automatically defines drums that have both a noise and triangle component. Use `fixed` arpeggio envelopes on your noise and triangle instruments you want to use for drums, then create the noise track as normal and insert Jxx effects, where the xx selects a corresponding triangle instrument.
* `tri sxx to cut` - Interpret delayed note cuts on the triangle channel as regular note cuts.
* `sfx INSTRUMENT` - Defines a new sound effect using information from an instrument. See "Converting instruments to drums".
* `drumsfx INSTRUMENT` - Put a drum definition in the Pently file. `drumsfx kick kick` will define a drum named `kick` that plays a sound effect `kick`, and `drumsfx tsnare snare trisnare` will define a drum named `tsnare` that plays sound effects `snare` and `trisnare`.
* `drum NOTE DRUM` - When DPCM channel "NOTE" is used, play Pently drum "DRUM". For example, `drum c3 tkick`.

Converting the song
-------------------
In Famitracker, either use `File -> Export text` from the menu, or `famitracker.exe song.ftm -export song.txt` from a terminal to make a text export of the song.

Now, to run ft2pently: `ft2p -i song.txt -o song.pently`

This output will need to be run through `pentlyas` to result in something the Pently engine can use.
