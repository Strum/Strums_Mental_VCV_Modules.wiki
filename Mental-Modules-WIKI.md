Welcome to the Strum's Mental VCV Modules wiki.

The modules are mostly utilities and I have tried to make them as small as possible to take up less space in the rack.
I've tried to maintain a consistent look across the modules and will eventually reskin them to make them look better.

Generally inputs are on the left and outputs on the right.

I/O sockets are colour coded.

Audio inputs purple

![Audio Input Socket](https://github.com/Strum/Mental-Modules-Wiki-Graphic-Resources/blob/master/images/InPort.svg)

Audio outputs red

![Audio Output Socket](https://github.com/Strum/Mental-Modules-Wiki-Graphic-Resources/blob/master/images/OutPort.svg)

CV inputs dark green

![CV Input Socket](https://github.com/Strum/Mental-Modules-Wiki-Graphic-Resources/blob/master/images/CVInPort.svg)

CV outputs light green

![CV Output Socket](https://github.com/Strum/Mental-Modules-Wiki-Graphic-Resources/blob/master/images/CVOutPort.svg)

Gate/Trigger inputs orange

![Gate/Trigger Input Socket](https://github.com/Strum/Mental-Modules-Wiki-Graphic-resources/blob/master/images/GateInPort.svg)

Gate/Trigger outputs yellow

![Gate/Trigger Output Socket](https://github.com/Strum/Mental-Modules-Wiki-Graphic-Resources/blob/master/images/GateOutPort.svg)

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

![Chord](https://github.com/Strum/Mental-Modules-Wiki-Graphic-Resources/blob/master/images/Chord.png)

The chord module takes an input pitch CV and creates a set of CVs from it that form a chord  based on the inversion and voicing parameters, and the logic inputs.

The module has 2 sets of outputs, the top set outputs the chord in root position regardless of the inversion and voicing parameters and the extensions added by the logic inputs and the bottom set change as the inversion, voicing and logic inputs change.

The default chord is a Major 7th, A Dominant 7th chord can be created by applying a logic true to the b7 input, a Minor 7th by making the b3 input true. More complex chords can be made by applying voltage to the other inputs, for example the add 2 input added to a Dom 7th will make a 9th chord, 5 or more note voicings can be made by using both sets of outputs.

Chords can be made 3 note by making the 1 for 7 input true, this substitutes the tonic an octave higher for the 7th in the chords.

The inversion controls (knob and CV) select between root position, 1st, 2nd and 3rd inversions and the voicing controls select between closed, drop 2, drop 3, drop 2 and 4, and spread voicings of the selected inversion.

A system of muxes and gates can be used to make chords follow a scale diatonically as the input note changes.
Applying random gates to the extension inputs and CVs to the voicing and inversion inputs can produce interesting results.

An arpeggiator can be made by running the outputs into a sequential switch.

The patches in the Demo_Patches folder have examples of how the module can be used.

### Gates

The Gates module has 4 gates that can be controlled with the button or by gate signal at the cv input, engaging the button or applying logic true to the cv input closes the gate and disconnects the input signal from the output.
### Logic
![Logic Gates](https://github.com/Strum/Mental-Modules-Wiki-Graphic-Resources/blob/master/images/Logic.png)

The Logic module consists of 2 2 input gates with and and or outputs at the top, 2 logic inverters in the middle and a 5 input or gate at the bottom.

### Mults

2 5 output multiples in a 2 rack unit panel, inputs at the top of each group, outputs below.

### Muxes

2 2 input multiplexers and a 4 input cv controlled multiplexer. Apply logic true to the select input to send input 2 to the output, otherwise input 1 is routed to the output. The 4 way mux takes a cv in and selects from the inputs based on the level of the cv.

### Quantiser
![Quantiser](https://github.com/Strum/Mental-Modules-Wiki-Graphic-Resources/blob/master/images/Quantiser.png)
### SubMixer
![SubMixer](https://github.com/Strum/Mental-Modules-Wiki-Graphic-Resources/blob/master/images/Sub_mixer.png)
### A/B Switches
![A/B Switches](https://github.com/Strum/Mental-Modules-Wiki-Graphic-Resources/blob/master/images/AB_switches.png)
### Buttons  
### Mixer

![Master Mixer](https://github.com/Strum/Mental-Modules-Wiki-Graphic-Resources/blob/master/images/Master_Mixer.png)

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

![Master Clock](https://github.com/Strum/Mental-Modules-Wiki-Graphic-Resources/blob/master/images/Master_Clock.png)

### Quad LFO

![Quad LFO](https://github.com/Strum/Mental-Modules-Wiki-Graphic-Resources/blob/master/images/Quad_LFO.png)

The quad LFO module has 4 LFOs with CV control and a much wider range than the fundamental LFO.

The module features 5 different modes of operation selected with the mode button.

Mode 1 ( leftmost led lit ) - 4 independent LFOs - Frequency set by slider and Cv input.

Mode 2 ( second from left led lit ) - Quadrature mode, Oscillators locked to same frequency as the left most oscillator but the oscillators are set 90, 180, and 270 degrees out of phase with it respectively.

Mode 3 ( middle led lit ) - Free Phase mode, similar to mode 2 but the slider of the 3 slave oscillators adjusts it's phase.

Mode 4 ( second from right led lit ) - Clock Divider mode - The sliders of the 3 right most oscillators sets their frequency at integer divisions of the master clock from 1 to 12.

Mode 5 ( right most led lit ) - Clock multiplier mode - The sliders of the 3 right most oscillators sets their frequency at integer multiples of the master clock from 1 to 12.
