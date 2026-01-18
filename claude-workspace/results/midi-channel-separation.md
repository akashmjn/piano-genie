# MIDI Channel Separation - Implementation Summary

**Date:** 2026-01-17  
**Status:** ✅ Complete

## Overview
Added ability to route raw MIDI input and model-generated output to separate MIDI channels, allowing DAWs to distinguish and record them on different tracks.

## Changes Made

### `helpers.js`
- Added constants: `MIDI_CHANNEL_RAW` (0) and `MIDI_CHANNEL_MODEL` (1)
- Added `separateChannels` flag to Player class
- Added `setSeparateChannels(enabled)` method
- Modified `sendMidiNoteOn/Off()` to use channel 2 when separation enabled
- Modified `getMIDIMessage()` to pass through raw input on channel 1

### `index.html`
- Added "MIDI Channel Routing" section in settings dialog
- Two radio buttons: "Same channel" (default) / "Separate channels"

### `script.js`
- Wired up event listeners for the new radio buttons

## Behavior
| Mode | Raw Input | Model Output |
|------|-----------|--------------|
| Same channel (default) | Ch 1 (`0x90/0x80`) | Ch 1 (`0x90/0x80`) |
| Separate channels | Ch 1 (`0x90/0x80`) | Ch 2 (`0x91/0x81`) |

## Testing
Enable MIDI input + output, toggle "Separate channels", and verify in DAW that raw input and AI-generated notes arrive on different channels.
