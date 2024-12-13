# **ECE 287 Final Project Report**

## Audio Synthesizer: DE1-SoC FPGA Board
### Written and developed by: Juan Moya and Jack Cigany

**Full Working Demonstration Link**
https://youtu.be/OYw-nLKGqbA


**Problem Description**

In this project, the objective is to use the DE1-SoC FPGA board along with Quartus and Verilog HDL to implement a synthesizer that can play 5C octave notes, 3C octave notes, and two-note chords via the LINE OUT port. The user can use SW [0] to select whether audio is passed through from the MIC IN port, or if the synthesizer system outputs a signal. If no input is connected to the MIC IN port, the user may use the switch as a mute instead. The design allows the user to use SW[1] to select between two waveforms to generate the tones, either a square wave or a sine wave. The project uses an example set of code for the basis of our tone generators, where the user may use switches SW[9:7] to select the frequency of the first tone, and switches SW[6:4] to select the frequency of the second tone. The user may use SW[3] to select which of those two tones is outputted. Should the user want to hear the chord of the first and second tones combined, they may press and hold KEY[3]. To reset the system, the user may press KEY[0].

An additional feature to this synthesizer project is an automated playing of M83’s Midnight City. Utilizing the synthesizer’s logic, a finite state machine plays the main theme to this song. The user may use SW[2] to choose between the standard synthesizer and the song player. When in the song player configuration, the user may press KEY[1] to start the song.

**Notes for DE1-SoC Board**

This specific board is “Active Low”, meaning an input is equal to 1’b1 in its basic state (i.e. any of the switches SW[9:0] set to their low position or any of the key buttons KEY[3:0] in their unpressed state. Otherwise, the input is equal to 1’b0.
Switches may work intermittently; If tones do not change upon altering of switches, the intended action should be performed again.

**Background Information**

`Audio`

Sound is defined as a wave that travels through a medium such as air. The tone or note that can be perceived depends on the frequency of the wave that describes that specific sound. Humans can only hear a portion of a full range of frequencies. This is limited to a range going from 20 Hz up to 20kHz. For example, figure 1 shows the waveform of C4 note which has a frequency of 261.6Hz, and amplitude of 1, and is using a sine waveform with a range from 0 to 0.01 seconds. On the other hand, the amplitude of the wave describes the loudness or volume of the sound being played. Also, an important aspect of audio that will be included in this project is the Stereo audio. Stereo refers to a 2-channel audio that transmits sound to the left and right ears.

![](https://github.com/ciganyja/DE1-SoC-FPGA-Audio-Synthesizer/blob/main/Screenshot%202024-12-13%20120745.png)
Figure 1. C4 Note Sine Waveform 

`Audio on the FPGA`

Understanding the mechanics behind sound, a mathematical representation of a sound wave can be generated to implement audio in hardware. Moreover, to use the LINE OUT port on the FPGA, an I2C communication protocol is needed to process the signals using a digital to analog converter, and then to send them out. The Verilog HDL code that implements this uses registers (latches) to store data temporarily in the CODEC. With this, the CODEC will expect 48000 samples every second that will then be sent to the LINE OUT. This also means that the waves generated in the FPGA come in the form of discrete data and not continuous. For this, the Wolfson CODEC chip built in the DE1-Board can be used. This part of the audio generation was provided in the tone generator code, which instantiates the CODEC chip and generates 8 different tones using the switches in the FPGA board.
 
`Signals and chords` 

Given that notes or tones are waves described by a frequency, a chord is simply the combination of two waves or signals. When two waves meet at a given point the amplitudes describing the signals add, creating a new waveform. This phenomena is what causes two notes to sound like a cord. For example, figure 2 shows the combination of the sine waves describing the frequencies for C4 and D4 notes to form a chord.

![](https://github.com/ciganyja/DE1-SoC-FPGA-Audio-Synthesizer/blob/main/Screenshot%202024-12-13%20120802.png)

Figure 2. Chord Generation

`Mixing Signals` 

In hardware mixing signals hold the same amplitude addition principle, however the clipping phenomena must be considered when implementing this in the DE1-XX Board. The FPGA board will saturate the sound if the amplitude exceeds 32767, thus the size of the summation can be limited to this number if any summation exceeds it. 

**Design Description** 

`Top Level Module Usage`

The top level module handles all of the I2C communication protocol and CODEC chip implementation by instantiating various Audio Control modules that perform all necessary functions described above for audio generation. There is also an instantiation of the midnight_city_m83 module which takes in the parameters regarding how the module outputs a song playback of Midnight City by M83. If SW[2] is not enabled (its upward position), the system acts as a standard audio synthesizer.

`Frequency selection` 

With the frequency generation module provided, a new module was duplicated from the same architecture to change different count values to extend the amount of frequencies that can be selected. These two modules were instantiated in a higher level module that contained a selection signal, which in a higher level was assigned to switch 3 in the FPGA. This signal performed selection between sending either the tones generated by the frequencies in frequency generation module 1 and frequency generation module 2. For this, the two frequency generation models were instantiated using two sets of switches (from 9 to 7 and from 6 to 4) to select a total of 16 different frequencies. These frequencies will just be sent to the Line out if either the frequency generation module 1 or the frequency generation module 2 is enabled by the switch 3. This muxing was done using combinational logic in the higher level module called toneGENSelector.

**Frequency Selection Demo**
https://youtube.com/shorts/TRiFFPmgCxE?feature=share

`Tone Selection` 

Using a similar principle to the frequency selection combinational logic, a higher level module than the tone generation modules was created to instantiate both the Square wave tone generator and the Sine wave tone generator. In this module a different enable signal is added to select between the two types of waves. This module is instantiated in the higher level module toneSynthSelector assigning switch 1 to select between the two waves. 

**Sine Wave/ Square Wave Selector Demo**
https://youtube.com/shorts/zNJLZtyOLWs?feature=share

`Data Generation for Audio Waves`

For each type of audio wave outputted by our system (via the LINE OUT port), the data regarding the properties of every phase of the wave is generated by a toneSynth module following a foundational logic. This base-style module takes in two (2) inputs (clock and Counts), and returns two (2) outputs ((signed) Out and readValid). 
clock: The clock input, which is initiated with the 50MHz FPGA clock (CLOCK_50), ensures all modules work in sync with each other. This clock also acts as a guidance system for the next input- Counts. 
Counts: A 19-bit register, Counts holds the value for either the number of clock ticks per one full cycle of a square wave, or the number of clock ticks per one phase of a sine wave. A local variable, Q, is initialized to the value of Counts.  In all variations of the base toneSynth module, Counts is set by the base toneGenerator module. For every clock tick, Q decrements by 1’b1. Once Q equals zero (0), it is reset back to the value of Counts. 
Out: As a signed variable, “Out” can represent both positive and negative values. For each specific type of audio wave, its respective toneSynth module handles differently what data value is outputted. This is described below in the “Wave Generation” sections.
readValid: The “readValid” signal allows the system to recognize the “readiness” of the “Out” signal. This allows for the Audio CODECs on the FPGA to work with this system in a synchronous manner. In all variations of the toneSynth module, readValid is handled the same. Firstly, a 12-bit local variable “enableCount” is declared and initialized to 12’d1042. This value arises from the fact that the audio CODECs on the FPGA sample data at a rate of 48KHz (50MHz / 48KHz = 1042). With every tick of the main FPGA clock, this value is decremented. Upon reaching 12’d0, enableCount is reset to 12’d1042, and the readValid signal is momentarily set to 1’b1.

_Sine wave generation (toneSynthSine)_

In this module, the sine wave values for every phase are represented in a look up table (LUT) of 256 values. A local variable sineIndex is an 8-bit register representing what phase of the sine wave the system is currently at.

In this module, Q holds the number of clock ticks per one phase of the sine wave. Once Q reaches 19’d0, sineIndex is incremented by 1’b1. In the case that sineIndex = 8’d255 (the end of the sine wave), sineIndex is reset back to 8’d0. 

The output “Out” is assigned the value of the sine wave phase that the module is currently at (from the sineLUT).


_Square Wave Generation (toneSynthSquare)_

In this module, Q holds the number of clock ticks per one entire cycle of the square wave. With Q initialized to a value, the output “Out” is assigned the “high” value of the square wave (32’d10000000). Once Q is decremented by CLOCK_50 to half of its original value, the complimenting square wave value (the negative of the original) is assigned to “Out”.

`Chord Generation / Signal Addition`

In order to combine two individual tones to generate a chord, these tones must be added together. In this system, this task is done within the toneGENSelector module. The variable “combinedTone” is declared as a 32-bit signed register; It is also declared as a wire. “combinedTone” is initialized as the sum of both tones TONE1Out and TONE2Out (the output tones from the toneGenerator instantiations in the module toneGENSelector. 

The input “mixer” is declared to be used as a selector for what kind of output the FPGA sends, either an individual tone or a chord. In a nested-conditional structure, the output “tone” (sent to the audio CODEC) is assigned the value of “combinedTone” if the mixer input is equal to 1’b0. Otherwise, the system checks the input “mode” to determine whether TONE1Out or TONE2Out is outputted individually. In the top-level module where toneGENSelector is instantiated as “topselector” the input “mixer” is assigned to KEY[3].

**Mixer/Chord Generation Demo**
https://youtube.com/shorts/iUb5XVPnFxE?feature=share

`Song Sample Player - Finite State Machine`

An extra feature of the project is the implementation of an automatic play mode of Midnight City by M83 using base notes and the main melody of the song. To do this a finite state machine was used. Using 32 states to describe both the note of the bass and the melody note were used. To implement timing, the song was analysed and the timing of each melody note was recorded, which came up to 0.3 seconds for F sharp and D, 0.2 seconds for B and 0.4 seconds for C. With these time values, the number of ticks was calculated using the 50MHz clock. With these values, a tick count register was created to update the ticks in every state, and the use that to serve as the condition to move to the next state. With that the selection values 3 bits long for the notes were added to the states to describe the bass and the melody notes. After testing the first working model, we found out that the time selected was too small to notice the change between melody notes, thus we used a delay factor of 3. With that we were able to hear the sequence of notes. This was done by instantiating the toneGenselector top module in the midnight city module. Also, an extra enable input was added to select between manual note playing and cord generation and the automatic song reproduction. This enable signal was hooked up to switch 2 to manually start the finite state machine option. Also, a reset button and a song start signal swerve were added, which were hooked up to KEY0 AND KEY1 respectively to restart the song and to start it given the FSM mode selection. 

**Song Player Demo**
https://youtube.com/shorts/nQjuPQtH2_U?feature=share


**Results** 

At the time of completion for this project (12/5/2024), this audio synthesizer system produces the following outputs:
With switches SW[9:7]
3’b000 = 131 Hz
3’b001 = 147 Hz
3’b010 = 165 Hz
3’b011 = 185 Hz
3’b100 = 196 Hz
3’b101 = 220 Hz
3’b110 = 247 Hz
default = 131 Hz

With switches SW [6:4]
3’b000 = 523 Hz
3’b001 = 587 Hz
3’b010 = 659 Hz
3’b011 = 740 Hz
3’b100 = 784 Hz
3’b101 = 880 Hz
3’b110 = 988 Hz
default = 523 Hz

These frequencies can be changed by simply altering the hard-coded values of counts in the toneGenerator modules.

As for the song player (main theme of Midnight City), the song plays fairly accurately to its real-world version. All of the correct notes play in a manner that we could identify what song it was. During testing, we had some peers listen to the song playback without knowing what song we were trying to imitate. All three out of three peers were able to identify that it was Midnight City. 

Looking back, we have proposed that we could try to further adjust the timing of the notes so that the playback sounds even truer to its real version. As both designers of this project don’t have an immense amount of musical knowledge, we attribute our difficulties in matching the song playback to its original to this fact.

**Conclusion** 

The goal of this project was to use the Intel Quartus Prime IDE and the Hardware Description Language of Verilog to design and implement an audio synthesizer on the DE1-SoC FPGA board. This report breaks down the project into smaller sections detailing the operations of many smaller modules and their respective instantiations. These modules work together to take in inputs from the user via the FPGA switches SW[9:0] and the FPGA key buttons KEY[3:0] to generate either a set of square waves or sine waves differing in frequencies. The user may also choose to mix these waves and generate a chord. If the user would rather listen to the main theme of M83’s Midnight City, they are able to do so by flipping a switch and pressing a start key to begin the song playback. By using a set of Audio CODECs, along with modules handling tone and frequency generation, the system is able to process an output signal it creates and effectively output its analog sound through a wired device plugged into the 3.5mm LINE OUT port. 

**References / Citations**

For most of the top-level module, the Audio CODECs are written to handle how our output “tone” is processed and later output through the LINE OUT port. This module was provided to us by Dr. Peter Jamieson. At the end of the top-level module, the toneGENSelector instantiation is part of the code that is new to the project from us, the designers of the audio synthesizer.

In the provided Audio CODEC module from Dr. Jamieson, a basic toneSynth module for generating a square wave was present, which we later used as inspiration for our toneSynth modules. A basic toneGenerator module was also used as inspiration for our toneGenerator module variations and instantiations.

Audio characteristics and audio perception

https://www.techtarget.com/whatis/definition/audio

Frequencies of the C Major-Scale

https://mixbutton.com/mixing-articles/music-note-to-frequency-chart/

Midnight City - M83 Sheet Music

https://musescore.com/marksprings/scores/6911799


