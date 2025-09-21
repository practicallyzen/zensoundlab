# Zen Sound Lab

An iOS application for generating therapeutic audio frequencies, binaural beats, and various noise colors for meditation, focus, sleep, and relaxation.

## Overview

Zen Sound Lab is a professional-grade audio therapy application that allows users to create custom soundscapes by layering multiple audio generators. Whether you're looking to improve focus, enhance meditation, or achieve better sleep, Zen Sound Lab provides the tools to create your perfect audio environment.

## Features

### 🎵 Audio Generators
- **Binaural Beats** - Generate precise frequency beats for brainwave entrainment (Delta, Theta, Alpha, Beta, Gamma waves)
- **Noise Colors** - White, Pink, Brown, Blue, Violet, Grey, and Black noise generators
- **Pure Tones** - Single frequency sine waves for testing and calibration
- **Shepard Tones** - Create infinitely rising or falling audio illusions

### 🎛️ Professional Mixing Controls
- **Multi-layer Support** - Mix multiple generators simultaneously
- **Individual Controls** - Gain, pan, mute, and solo for each layer
- **Master Volume** - Global volume control for all layers
- **Real-time Adjustments** - Smooth parameter changes without audio artifacts

### 🎧 Audio Safety & Routing
- **Headphone Detection** - Automatically detects and requires headphones for binaural beats
- **Bluetooth Support** - Full support for AirPods and other Bluetooth audio devices
- **Route Management** - Intelligent audio route monitoring and switching
- **Background Audio** - Continue playback when app is in background

### 💾 Preset System
- **Built-in Presets** - Professionally crafted presets for common use cases:
  - Focus (Beta waves + Pink noise)
  - Deep Sleep (Delta waves + Brown noise)
  - Relaxation (Alpha/Theta waves)
  - Study Session (Low Beta + Grey noise)
- **Custom Presets** - Save your own generator combinations
- **Tag Organization** - Organize presets with tags for easy discovery

### 🎚️ Precise Frequency Control
- **Dual Input Methods** - Both sliders and numeric keypad input
- **Binaural Beat Parameters**:
  - Base Frequency: 10-1000 Hz
  - Beat Frequency: 1-100 Hz
- **Pure Tone Parameters**:
  - Frequency: 10-1000 Hz
- **Live Validation** - Real-time frequency validation and brainwave classification

## Technical Specifications

### Audio Engine
- Sample Rate: 48 kHz
- Buffer Size: 512 samples
- Latency: <10ms
- Stereo Output: Required for binaural beats
- Real-time DSP synthesis using AVAudioEngine

### Platform Requirements
- iOS 17.0 or later
- iPhone and iPad compatible
- Optimized for all screen sizes

### Frameworks Used
- SwiftUI for modern UI
- AVFoundation for audio processing
- Accelerate for DSP operations
- MediaPlayer for remote control support
- Combine for reactive state management

## Installation

### Requirements
- Xcode 15.0 or later
- iOS 17.0+ deployment target
- Swift 5.9+

### Build Instructions
1. Clone the repository
```bash
git clone https://github.com/practicallyzen/zensoundlab.git
```

2. Open in Xcode
```bash
cd zensoundlab
open zensoundlab.xcodeproj
```

3. Select your development team in project settings
4. Build and run on your device or simulator

**Note**: Audio features work best on physical devices. The iOS Simulator has limited audio capabilities.

## Usage

### Getting Started
1. Launch the app and navigate to the "Now Playing" tab
2. Tap "Add Layer" to add your first audio generator
3. Select a generator type (Binaural Beat, Pink Noise, etc.)
4. Adjust parameters using sliders or tap the text fields for precise numeric input
5. Press Play to start audio generation

### Creating Custom Presets
1. Configure your layers as desired
2. Tap the menu button (⋯) in the Now Playing view
3. Select "Save to Presets"
4. Name your preset and add relevant tags
5. Your preset will appear in the Presets tab

### Mixing Tips
- Use the Solo (S) button to isolate individual layers
- Use the Mute (M) button to temporarily disable layers
- Adjust pan controls to create spatial separation
- Start with lower gain values and adjust upward as needed

## Safety Notes

⚠️ **Important Audio Safety Information**:
- Binaural beats require headphones for proper effect and safety
- Start with low volume levels and adjust gradually
- Take regular breaks during extended listening sessions
- Not recommended for use while driving or operating machinery
- Consult with a healthcare provider if you have epilepsy or seizure disorders

## Architecture

The app follows a clean architecture pattern with:
- **Models**: Core data structures (`AudioLayer`, `Preset`)
- **Services**: Audio engine, preset management, session management
- **Views**: SwiftUI views with reactive state management
- **DSP**: Real-time audio generators implementing the `AudioGenerator` protocol

## Contributing

We welcome contributions! Please feel free to submit issues and pull requests.

## Privacy & Terms

- [Privacy Policy](https://github.com/practicallyzen/zensoundlab)
- [Terms of Use](https://github.com/practicallyzen/zensoundlab)

## Credits

Developed by **PracticallyZen, LLC**

## License

Copyright © 2024 PracticallyZen, LLC. All rights reserved.

## Support

For support, feature requests, or bug reports, please open an issue on GitHub.

---

*Zen Sound Lab - Your personal audio therapy companion for focus, relaxation, and better sleep.*