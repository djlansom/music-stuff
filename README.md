# Music Stuff

A collection of experimental music synthesis projects that use open data sources as modulation inputs.

## Projects

### [ISS Orbital Synthesizer](./iss-synth/)

A web-based audio synthesizer that uses real-time International Space Station position data to modulate synthesis parameters.

**Features:**
- Real-time ISS tracking and visualization
- Dual oscillator Web Audio synthesis
- Dynamic parameter mapping from orbital data
- Interactive world map display
- Simple browser-based interface

**Quick Start:**
```bash
cd iss-synth
python -m http.server 8000
# Open http://localhost:8000 in your browser
```

See the [ISS Synth README](./iss-synth/README.md) for detailed documentation.

## Concept

These projects explore the intersection of data sonification and generative music by mapping real-world data streams to synthesis parameters. By using open data sources like satellite telemetry, weather patterns, seismic activity, or astronomical events, we can create unique sonic experiences that reflect the dynamic nature of our world.

## Future Projects

Potential data sources for future synthesizers:
- Weather patterns (temperature, wind, pressure)
- Earthquake activity (USGS real-time feeds)
- Solar activity (sunspots, solar flares)
- Cryptocurrency market data
- Ocean tide levels
- Air quality measurements
- Astronomical events (meteor showers, planetary positions)

## Philosophy

The goal is to create instruments that respond to the natural rhythms and changes in our environment, making the invisible visible (or audible). Each data source offers unique temporal patterns and parameter ranges that can be mapped to musical and sonic qualities.

## Contributing

Feel free to fork this repository and experiment with your own data-to-sound mappings. Interesting data sources and creative parameter mappings are always welcome!

## License

Open source - experiment freely!

## Author

djlansom - Exploring the sonic possibilities of data
