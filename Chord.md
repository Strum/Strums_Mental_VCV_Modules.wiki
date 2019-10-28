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