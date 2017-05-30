 
## note - MIDI input
 
`/note <midi pitch> <velocity>` 
+ \<midi pitch\>=0..127
+ \<velocity\>=0..127

Plays a note. It sets the oscillators to the specified pitch. Velocity is currently ignored except for providing a note off signal. It also triggers the filter and loudness contours.

`/note/glide <value>`
+ \<value\>=0..127

Portamento applied to note pitch. 0 to 2 seconds.
 
## oscillator - Oscillator waveform, octave range and offset tuning.
`/oscillator/waveform <waveform><oscix>`
* \<waveform\>=0..5 Where 0=Triangle, 1=Triangle, 2=Reverse Saw, 3=Square (50%), 4=Square (33%), 5=Square (16%)
* \<oscix\> = 0..2

Sets one of three oscillators to one of six waveforms.

`/oscillator/range <range><oscix>`
* \<range\>=0..5 octave Where 0=Low, 1=32ft, 2=16ft, 3=8ft, 4=4ft, 5=2ft
* \<oscix\> = 0..2

Sets the octave range of the input in terms of organ pitch.

`/oscillator/tuning <offset> <oscix>`
* \<offset\>=-127..127
* \<oscix\> = 1..2

Sets the fine tuning offset of oscillator 1 or 2.  0 is no offset. -127 is down one octave, 128 is up one octave.

## mixer Set input gains
`/mixer/gain <gain> <sourceix>`
* \<gain\>=0..127
* \<sourceix\> = 0..4
 
Sets the mixer gain of an oscillator. The first three sources are the oscillators. Then external input, then noise.

## filter Filter parameters and contour. 24dB LP

`/filter/cutoff <freq>`
* \<freq\>=-5..5

Filter is 40Hz to 20kHz. Each division is one octave

`/filter/emphasis`
* \<emphasis\>
* \<emphasis\>= 0..10

Emphasis units are not known.

`/filter/amount <amount>`
* \<amount\>=0..10

Filter mix. 0=no filter, 10=max filter

## loudness - Attack, Decay, Sustain

`/loudness/attack <value>`
* \<value\>=10..10000

ADSD Attack time <value> is in ms.

`/loudness/decay <value>`
* \<value\>=10..10000

ADSD Decay time <value> is in ms

`/loudness/sustain <gain>`
* \<gain\>=0..127

ADSD sustain level
 
## output
`/output - final gain, muting and tuning tone. These commands were not defined. I just used the controls on my speaker system.`
