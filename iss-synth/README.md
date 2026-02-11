# ISS Orbital Synthesizer

A browser-based audio synthesizer that uses real-time International Space Station (ISS) location data to modulate synthesis parameters, creating a unique sonic experience mapped to the ISS's orbital journey.

## Features

- **Real-time ISS Tracking**: Fetches live ISS position data every 5 seconds from wheretheiss.at API
- **Web Audio Synthesis**: Dual oscillator engine with lowpass filter and delay effects
- **Data-to-Sound Mapping**: ISS orbital parameters directly control synthesis parameters
- **Visual Feedback**: Interactive world map showing ISS position and real-time parameter displays
- **Simple Controls**: Master volume and delay mix controls for sound shaping

## Quick Start

### Prerequisites

You need a modern web browser (Chrome, Edge, Firefox, or Safari) and Python 3 installed on your system.

### Running the Synthesizer

1. **Navigate to the project directory:**
   ```bash
   cd C:\Users\djlan\source\repos\music-stuff\iss-synth
   ```

2. **Start a local HTTP server:**
   ```bash
   python -m http.server 8000
   ```

3. **Open in your browser:**
   - Go to `http://localhost:8000`
   - You should see the ISS Orbital Synthesizer interface

4. **Start the synthesizer:**
   - Click the **START** button to begin audio synthesis
   - Grant audio permissions if prompted by your browser

### Alternative Server Options

**Using Node.js:**
```bash
npx http-server -p 8000
```

**Using VS Code:**
- Install the "Live Server" extension
- Right-click on `index.html`
- Select "Open with Live Server"

**Direct file access** (may have CORS issues):
- Simply double-click `index.html` to open in browser
- If ISS data doesn't load, use one of the server methods above

## How It Works

### ISS Data Mapping

The synthesizer maps ISS orbital parameters to synthesis parameters in real-time:

| ISS Parameter | Range | Controls | Musical Effect |
|---------------|-------|----------|----------------|
| **Latitude** | -90° to +90° | Oscillator Frequency | Higher pitch near poles, lower at equator |
| **Longitude** | -180° to +180° | Delay Time | Creates spatial stereo movement (50-500ms) |
| **Altitude** | ~400-420 km | Filter Cutoff | Brightness variations (400-4000 Hz) |
| **Velocity** | ~27,000-28,000 km/h | LFO Rate | Vibrato speed (0.5-8 Hz) |
| **Visibility** | daylight/eclipsed | Amplitude | Volume swells during eclipse |

### Signal Chain

```
[Sawtooth Osc] ──┐
                 ├──→ [Lowpass Filter] ──→ [Delay + Feedback] ──→ [Master Gain] ──→ Output
[Square Osc] ────┘
      ↑                      ↑                     ↑
      │                      │                     │
   [LFO Vibrato]      [ISS Altitude]        [ISS Longitude]
```

### Data Source

The synthesizer uses the [wheretheiss.at API](https://wheretheiss.at/w/developer) to fetch real-time ISS position:
- **Endpoint**: `https://api.wheretheiss.at/v1/satellites/25544`
- **Update Rate**: Every 5 seconds
- **No API key required**: Free and open access
- **CORS enabled**: Works directly from browser

## Controls

### Main Controls

- **START/STOP Button**: Begin or pause audio synthesis
- **Master Volume**: Adjust overall output level (0-100%)
- **Delay Mix**: Control wet/dry balance of delay effect (0-100%)

### Display Panels

- **World Map**: Visual representation of ISS position on 2D map projection
- **ISS Telemetry**: Real-time display of latitude, longitude, altitude, velocity, and visibility
- **Synthesis Parameters**: Live visualization of mapped audio parameters (frequency, filter, delay)
- **Status**: Current synthesizer state and ISS tracking status

## Browser Compatibility

| Browser | Support | Notes |
|---------|---------|-------|
| **Chrome/Edge** | ✅ Full | Recommended - best Web Audio API support |
| **Firefox** | ✅ Full | Excellent support, may require user gesture for audio |
| **Safari** | ✅ Full | Works well, may need webkit prefixes (handled automatically) |
| **Opera** | ✅ Full | Chromium-based, same as Chrome |

### Browser Autoplay Policies

Modern browsers require user interaction before playing audio. This is why the synthesizer requires you to click the **START** button - this user gesture allows the Web Audio API to begin playback.

## Technical Details

### Architecture

The synthesizer is built as a single-file HTML application with:
- **HTML5 Canvas** for 2D world map visualization
- **Web Audio API** for real-time audio synthesis
- **Fetch API** for ISS data retrieval
- **Vanilla JavaScript** (no frameworks) for simplicity

### Web Audio Components

- **Oscillators**: Sawtooth (220 Hz base) and square wave (110 Hz base)
- **LFO**: Sine wave providing vibrato modulation
- **Filter**: Biquad lowpass with Q=8, variable cutoff
- **Delay**: Up to 1 second delay line with feedback loop
- **Gain Nodes**: Dry/wet mixing and master volume control

### Performance Considerations

- **Smooth Parameter Changes**: All synthesis parameters use `setTargetAtTime()` with 0.1s smoothing to prevent audio artifacts
- **Efficient Rendering**: Canvas uses layered drawing - static grid drawn once, only ISS position redrawn
- **Rate Limiting**: ISS API polled every 5 seconds to respect rate limits and avoid excessive requests

## Troubleshooting

### No sound when clicking START

**Possible causes:**
1. Browser autoplay policy blocked audio
2. Master volume set to 0
3. System volume muted

**Solutions:**
- Try clicking START again (second click often works)
- Check master volume slider is above 0%
- Verify system audio is not muted
- Check browser console for errors (F12)

### ISS data shows "--" or doesn't update

**Possible causes:**
1. No internet connection
2. CORS policy blocking API calls (file:// protocol)
3. wheretheiss.at API temporarily unavailable

**Solutions:**
- Use local HTTP server (not direct file open)
- Check internet connection
- Verify firewall isn't blocking API requests
- Check browser console for network errors

### Canvas appears blank

**Possible causes:**
1. Canvas sizing issue
2. JavaScript error preventing drawing

**Solutions:**
- Refresh the page
- Resize browser window
- Check browser console for errors

## Future Enhancements

Potential features for future versions:
- [ ] Orbit trail showing ISS path history
- [ ] Day/night terminator visualization on map
- [ ] Multiple mapping preset modes
- [ ] Audio recording/export functionality
- [ ] Additional synthesis effects (reverb, distortion)
- [ ] MIDI output for controlling external synthesizers
- [ ] User-configurable parameter mappings
- [ ] Support for tracking other satellites

## Credits

- **ISS Position Data**: [wheretheiss.at API](https://wheretheiss.at/)
- **Web Audio API**: [MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API)
- **Developed by**: djlansom

## License

This project is open source. Feel free to modify and experiment with different mappings and synthesis techniques.

## Learn More

- [Web Audio API Tutorial](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API/Using_Web_Audio_API)
- [ISS Tracking Information](https://www.nasa.gov/mission_pages/station/main/index.html)
- [wheretheiss.at Developer Docs](https://wheretheiss.at/w/developer)
