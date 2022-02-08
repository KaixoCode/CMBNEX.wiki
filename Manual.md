CMBNEX Is a 4 [oscillator](#Oscillators) VST3 synth with a unique tuneable 2 dimensional [waveshaper](#Waveshaper) and 3 [combiners](#Combiners) that use several algorithms to combine incoming signals. All parameters have 4 slots for internal modulation from several modulation sources like [envelopes](#Envelopes), [LFOs](#LFOs), and [macros](#Macros).

## Oscillators
<table>
  <tr>
    <th>Oscillator</th>
  </tr>
  <tr>
    <td>
<img align="right" width="70%" src="https://kaixo.me/assets/CMBNEX/CMBNEX%20Oscillators.png">
CMBNEX is equipped with 4 oscillators, each with their own waveshaper, wavefolder, noise generator, drive, and filter. Each of these little modules can be toggled on and off, and they will be applied on the signal from left to right. An oscillator can be toggled off entirely by toggling the big green button. 
    </td>
  </tr>
</table>
<table>
  <tr>
    <th>Wavetable</th>
    <th>Waveshaper</th>
  </tr>
  <tr>
    <td>
<img align="left" src="https://kaixo.me/assets/CMBNEX/CMBNEX%20Wavetable.png">
The oscillator is equipped with a basic anti-aliased sine-triangle-saw-square wavetable. There are several direct parameters that can change the output of the wavetable directly. The 'Phase' offsets the phase of the wavetable, however, it is applied after the 'PW' (Pulse Width) parameter. The 'PW' parameter squeezes the waveform either left (-100%) or right (100%). The 'Bend' parameter bends the waveform left (-100%) or right (100%). The 'WTP' (WaveTable Position) changes the position in the sine-triangle-saw-square wavetable. 'Sync' is the classic hard sync effect up to 800%. 'Offset' adds a vertical offset to the wave, which can be used to manually remove DC offset.
    </td>
    <td>
<img align="left" src="https://kaixo.me/assets/CMBNEX/CMBNEX%20Waveshaper.png">
The 2-dimensional waveshaper applies a certain shaper to the phase (x-axis) and the waveform itself (y-axis). Both axes have the same 8 shapers, the 'SHP-X' and 'SHP-Y' parameters interpolate between these different shapers. Every shaper contains a mix of 3 sine-like shapers with a unique frequency parameter, the 'morph' parameter increases this frequency so the shaper will generate higher frequency harmonics. This parameter basically lets you *tune* the waveshaper. The 'freeze' button enables the frequency freeze function, which adjusts the value of the 'morph' internally so the produced harmonic content stays at the same frequency no matter what note is pressed. Practically *freezing* the harmonic content.
    </td>
  </tr>
</table>
<table>
  <tr>
    <th>Wavefolder</th>
    <th>Noise</th>
  </tr>
  <tr>
    <td>
<img align="left" src="https://kaixo.me/assets/CMBNEX/CMBNEX%20Fold.png">
The wavefolder is a simple algorithm that makes the wave fold in on itself when it starts clipping. The wavefolder has a 'gain' parameter to force this wave folding, and it has a 'bias' parameter which vertically offsets the wave.
    </td>
    <td>
<img align="left" src="https://kaixo.me/assets/CMBNEX/CMBNEX%20Noise.png">
A simple noise generator. Generates white noise that can be shaped with the 'color' parameter, which applies a lowpass (-100%) or highpass (100%) filter.
    </td>
  </tr>
</table>
<table>
  <tr>
    <th>Drive</th>
    <th>Filter</th>
    <th>Routing</th>
  </tr>
  <tr>
    <td>
<img align="left" src="https://kaixo.me/assets/CMBNEX/CMBNEX%20Drive.png">
Simple drive algorithm, uses a tanh curve to saturate the waveform. The 'amount' parameter interpolates the signal between simply clipping the wave (0%) and using the tanh curve (100%).
    </td>
    <td>
<img align="left" src="https://kaixo.me/assets/CMBNEX/CMBNEX%20Filter.png">
Normal filter, selection between Lowpass, Highpass, and Bandpass filter. Frequency range is 30-22000. It uses a simple second order IIR filter (Biquad).
    </td>
    <td>
<img align="left" src="https://kaixo.me/assets/CMBNEX/CMBNEX%20Routing.png">
The output of an oscillator can be sent to a Combiner input ('I', 'II', 'III', 'IV', 'V', or 'VI') or directly to the output ('O').
    </td>
  </tr>
</table>


### Waveshaper


### Fold
TODO

### Noise
TODO

### Drive
TODO

### Filter
TODO

### Routing
TODO

## Combiners
A Combiner has 2 inputs, marked with roman numerals. Those inputs will be combined using several algorithms. Each algorithm has a separate mix slider, so you have fine control over the mix of each of them. The results of each algorithm is then summed up and normalized before it will be fed into the wavefolder, drive, and filter. Since some of the combiner algorithms can create incredibly strange waveforms, the result is always clipped, and there is an option to remove any DC offset.

### Algorithms
TODO

## Modulation
On top of all this there are 5 envelopes, 5 LFOs, and 5 macros. Each parameter has 4 slots to be modulated by any of those. Besides those modulation sources, there's also Key, Velocity, Random, and Mod (mod wheel) sources. The random source will generate a random value every time a note is pressed.

### Envelopes
TODO

### LFOs
TODO

### Macros
TODO

## Polyphony
There is an option to turn off polyphonic mode. When in monophonic mode by default the gain envelope will retrigger, meaning it will jump back to the start of the envelope when a new note is pressed. You can turn this off by toggling the Retrigger button off. When in polyphonic mode, each voice will be generated on a separate CPU core, you can turn this off by toggling the Threads button off in case this causes any issues.

## Presets
When you press the preset name in the top bar you can select a preset file (.cmbnex). You can save a preset by clicking the Save button. The Init button will reset the entire plugin back to the default preset, be careful, this is irreversable!
