Welcome to the Strum's Mental VCV Modules wiki.

## Module List

Chord - 
  Inspired by Q-Bit chord Eurorack module, takes input pitch and builds a chord
  from it based on various parameters and logic inputs.

Gates - 
  Manual or remotely controllable gates

Logic - 
  Various logic gates

Mults - 
  Simple 2*5 Multiples

Muxes - 
  2 * 2 into 1 muxes and 1 4 into 1 mux

Quantiser - 
  Takes inputs pitchs and quantises to scale selected by buttons for each pitch
  Also functions as a pitch reference

SubMixer - 
  4 Channel stereo mixer with pan based on fundametal VCMixer

A/B Switches - 
  A/B switches

Buttons - 
  Buttons for controlling other modules manually
  7 On/off switches in the top section and 7 momentary buttons in the lower.
  
Mixer - 
  12 Channel Mixer with 2 auxiliary sends and returns and channel mutes.

Clipper - 
  Simple Clipping distortion

Wave Folder - 
  Simple Waver folder
  
Pitch Shifter - 
  Shift pitches by octaves or semitones

Sums - 
  2 * 5 into 1 summing mixers, useful for adding cvs for pitch and modulation   

Clock Divider - 
  Based on autodafe's clock divider but I've simplified the code, made the gui
  smaller and added extra divisions 3,5,7 and 12
  
Cartesian Sequencer - 
  Cartesian sequencer similar to make noise rene.
  
Patch Matrix - 
  10 by 10 Patch matrix
  
Binary decoder - 
  3 bit binary decoder true at one of 8 outputs dependent on logic state of the 3 inputs
  
8 way switch - based on binary decoder, switches a signal to one of 8 outputs based on 3 bit selector inputs

8 to 1 Mux - The reverse of the 8 way switch, 8 inputs 1 out selected with 3 logic inputs

Dual Counters - for euclidean rhythms

Knobs - Outputs constants continous or stepped by integer ro semitone, uni or bipolar

Gate Maker - Counter with delay before opening and after closing, cycle or one shot mode

Master Clock - Clock with BPM Tempo and time signature

Quad LFO - 4 LFO's in a compact panel with synced modes similar to Batumi

## User Manual

### Chord
The chord module takes an input pitch CV and creates a set of CVs from it that form a chord  based on the inversion and voicing parameters, and the logic inputs.

The module has 2 sets of outputs, the top set outputs the chord in root position regardless of the inversion and voicing parameters and the extensions added by the logic inputs and the bottom set change as the inversion, voicing and logic inputs change.

The default chord is a Major 7th, A Dominant 7th chord can be created by applying a logic true to the b7 input, a Minor 7th by making the b3 input true. More complex chords can be made by applying voltage to the other inputs, for example the add 2 input added to a Dom 7th will make a 9th chord, 5 or more note voicings can be made by using both sets of outputs.

Chords can be made 3 note by making the 1 for 7 input true, this substitutes the tonic an octave higher for the 7th in the chords.

A system of muxes and gates can be used to make chords follow a scale diatonically as the input note changes.
Applying random gates to the extension inputs and CVs to the voicing and inversion inputs can produce interesting results.

An arpeggiator can be made by running the outputs into a sequential switch.

The patches in the Demo_Patches folder have examples of how the module can be used

### Gates
### Logic
### Mults
### Muxes
### Quantiser
### SubMixer
### A/B Switches
### Buttons  
### Mixer
### Clipper
### Wave Folder  
### Pitch Shifter
### Sums
### Clock Divider  
### Cartesian Sequencer
### Patch Matrix  
### Binary decoder
### 8 way switch
### 8 to 1 Mux
### Dual Counters
### Knobs
### Gate Maker
### Master Clock
### Quad LFO
