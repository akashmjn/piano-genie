# MIDI Channel Separation Feature Plan

## Overview

Add a toggle-able feature that separates raw user MIDI input from model-processed output by sending them on different MIDI channels. This allows a DAW to distinguish between what the user actually played vs. what the Piano Genie model generated.

## Problem

Currently, Piano Genie:
- Receives MIDI input from a controller
- Processes it through the ML model to generate musically coherent notes
- Outputs processed notes on MIDI channel 1 (0x90/0x80)

The DAW cannot distinguish between raw input and model output since everything goes to the same channel.

## Solution

Use different MIDI channels:
| Source | MIDI Channel | Status Bytes |
|--------|--------------|--------------|
| Raw user input (pass-through) | 1 | 0x90/0x80 |
| Model-processed output | 2 | 0x91/0x81 |

## Implementation Plan

### 1. Add Constants (`helpers.js`)

Add at the top of the file:

```javascript
const MIDI_CHANNEL_RAW = 0;      // Channel 1 (0-indexed)
const MIDI_CHANNEL_MODEL = 1;    // Channel 2 (0-indexed)
```

### 2. Modify Player Class (`helpers.js`)

#### 2.1 Add flag in constructor

```javascript
constructor() {
    // ... existing code ...
    this.separateChannels = false;  // Toggle for channel separation
}
```

#### 2.2 Add setter method

```javascript
setSeparateChannels(enabled) {
    this.separateChannels = enabled;
}
```

#### 2.3 Modify `getMIDIMessage()` to pass through raw notes

Current code ignores raw input. New code should:
1. Extract channel-agnostic command from status byte
2. Pass through raw note to output on MIDI_CHANNEL_RAW
3. Continue with existing button mapping logic

```javascript
getMIDIMessage(msg) {
    if (!this.usingMidiIn) return;

    const command = msg.data[0] & 0xF0;  // Strip channel from status
    const pitch = msg.data[1];
    const velocity = msg.data.length > 2 ? msg.data[2] : 0;

    // Pass through raw input on channel 1
    if (this.separateChannels && this.usingMidiOut) {
        const rawStatus = command | MIDI_CHANNEL_RAW;
        this.midiOut[this.selectOutElement.selectedIndex].send([rawStatus, pitch, velocity]);
    }

    if (!(pitch in MIDI_IN_MAPPING)) return;
    const button = MIDI_IN_MAPPING[pitch];

    switch (command) {
        case 0x90:
            if (velocity > 0) {
                window.buttonDown(button, false);
            } else {
                window.buttonUp(button);  // Note on with velocity 0 = note off
            }
            break;
        case 0x80:
            window.buttonUp(button);
            break;
    }
}
```

#### 2.4 Modify `sendMidiNoteOn()` to use model channel

```javascript
sendMidiNoteOn(pitch, button) {
    if (button === -1) button = 0;
    const channel = this.separateChannels ? MIDI_CHANNEL_MODEL : 0;
    const msg = [0x90 | channel, pitch, this.midiOutVelocity];
    this.midiOut[this.selectOutElement.selectedIndex].send(msg);
}
```

#### 2.5 Modify `sendMidiNoteOff()` to use model channel

```javascript
sendMidiNoteOff(pitch, button) {
    if (button === -1) button = 0;
    const channel = this.separateChannels ? MIDI_CHANNEL_MODEL : 0;
    const msg = [0x80 | channel, pitch, 0x7f];
    this.midiOut[this.selectOutElement.selectedIndex].send(msg);
}
```

### 3. Add UI Toggle (`index.html`)

Add in the settings dialog, after the MIDI Output Velocity section:

```html
<p>
    <label class="radio">
        <input type="checkbox" id="separateChannels" />
        <span class="control-indicator"></span>
        Separate raw input (Ch 1) from model output (Ch 2)
    </label>
    <br/>
    <small>Allows DAW to distinguish user input from AI-generated notes</small>
</p>
```

### 4. Wire Up Toggle (`script.js`)

Add in `initEverything()` function:

```javascript
document.getElementById("separateChannels").addEventListener("change", (event) => {
    player.setSeparateChannels(event.target.checked);
    console.log("🎹 Channel separation:", event.target.checked ? "ON" : "OFF");
});
```

## Testing Plan

1. **Unit test**: Verify status bytes are correct
   - Raw input: `0x90` / `0x80` (channel 1)
   - Model output: `0x91` / `0x81` (channel 2)

2. **Integration test with DAW**:
   - Connect MIDI controller → Piano Genie → DAW
   - Enable channel separation
   - Create two tracks in DAW filtering by channel
   - Play notes and verify:
     - Track 1 (Ch 1) receives raw input notes
     - Track 2 (Ch 2) receives model-processed notes

3. **Edge cases**:
   - Toggle off: both should go to channel 1
   - Sustain pedal behavior
   - Velocity 0 note-on messages (treated as note-off)

## Files to Modify

| File | Changes |
|------|---------|
| `helpers.js` | Add constants, modify Player class |
| `index.html` | Add checkbox in settings dialog |
| `script.js` | Wire up event listener |

## Future Enhancements

- [ ] Configurable channel numbers via dropdown
- [ ] Option to mute raw pass-through (only send model output)
- [ ] Visual indicator showing channel separation is active
- [ ] Persist setting in localStorage
