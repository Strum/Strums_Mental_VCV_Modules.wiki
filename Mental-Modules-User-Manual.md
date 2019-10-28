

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
