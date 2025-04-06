# DANGER
Some settings can cause horrible ear blasting feedback so they're locked behind "Enable Dangerous Settings" on the extras page.
These settings really shouldn't be used but are avalible for the sake of giving users full control.
Do not enable dangerous settings without a limiter or a very low system volume unless you want hearing loss.

# Tanks
Plateau 2 comes with two reverb instances called tanks, both tanks have their own settings and you select which one you are controlling by using the tank selector at the top.
Tanks have a left and right chamber which feed into each other.

# Settings

## Main Page

### Dry
Controls how much of the original unreverberated signal gets outputted.

### Global Freeze
Freezes both tanks at once, has a ring and arrow pointing towards the local freeze.

### Global Clear
Clears both tanks at once, has a ring and arrow pointing towards the local clear.

### Enable
Enables the proccessing of the tank.

### Wet
The output level of the tank.

### Input Low Damp
The cuttoff for the highpass filter on the tank input, sending bypasses this.

### Input High Damp
The cuttoff for the lowpass filter on the tank input, sending bypasses this.

### Size
The length of the internal delays making the reverb sound bigger.

### Diffusion
The strength of the all-pass filters in the tank which smear out the sound making the reverb more natural.

### Decay
How long the reverb tail carries on for.

### Reverb Low Damp
The cuttoff for the highpass filter inside the tank, decreases the decay of low frequencies.

### Reverb High Damp
The cuttoff for the lowpass filter inside the tank, decreases the decay of high frequencies.

### Modulation
The modulation varies the size and creates a vibrato effect that increases and decreases the pitch.
Speed: The speed of the modulation.
Depth: The strength of the modulation.
Shape: The shape of the modulation waveform, 0 for saw down, 0.5 for triangle and 1 for saw up.
Variance: The difference in modulation speed between the left and right chambers of the tank, adds stereo width.

### Freeze
Makes the reverb of a tank go on forever.

### Clear
Resets a tank.

### Tuned Mode
Rescales size, allowing you to set the size to very small values which creates tuned resonance that sounds like a tube.

### Diffuse Input
Enables all-pass filters that add diffusion before the sound enters the tank.


***


## Extras Page

### Pre Delay
Adds an additional delay to the input before it reaches the tank, send bypasses this.

### Nested Diffusion
Replaces the all-pass filters in the tank with nested versions which have stronger diffusion.

### Diffusion Decay
The decay parameter of the nested all-pass filters, does nothing if nested diffusion is disabled.

### Tank Variance
The difference in the delays between the left chamber and the right chamber, adds stereo width.

### Soft Clip
Soft clips the output of the tank.

### Modulation Variance
The difference in modulation speed between the left and right chambers of the tank, adds stereo width.

***

## Routing Page

### Input
The level of the input to the tank, send bypasses this.

### Stereo Source
The stereo channel that the input comes from, like pan but for the input.

### Stereo Width
The stereo width of the tank output, 0% for mono, 100% for normal.

### Pan
The stereo pan of the tank output.

### Send tank _ to _
Sends the output of one tank into the input of the other.

### Tank _ to _ Level
The level at which the output of one tanks is sent to the other if sending is enabled.

### Tank _ to _ Delay
Adds a delay to the send.

### Tank _ to _ Low Damp
The cuttoff for the highpass filter for the send.

### Tank _ to _ High Damp
The cuttoff for the lowpass filter for the send.