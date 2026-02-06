# WebGL Fluid Simulation - Lively Wallpaper Enhanced Edition

A beautiful, interactive WebGL fluid simulation modified to work with [Lively Wallpaper](https://github.com/rocksdanister/lively), featuring time-based themes, kaleidoscope effects, interactive force fields, and audio reactivity.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

## 🎨 About This Project

This is an enhanced fork of [Pavel Dobryakov's WebGL Fluid Simulation](https://github.com/PavelDoGreat/WebGL-Fluid-Simulation), customized and extended for use as an animated wallpaper with Lively Wallpaper. The original fluid simulation physics and rendering have been preserved while adding new interactive features and visual modes.

## ✨ Enhanced Features

This version includes several major enhancements beyond the original:

### 🌅 **Time-of-Day Themes**
- Automatic color palettes that change based on your system time
- Five distinct themes: Night, Sunrise, Day, Sunset, and Dusk
- Creates a living wallpaper that evolves throughout the day
- Seamless color transitions between time periods

### 🔮 **Kaleidoscope Symmetry Mode**
- 5 symmetry modes: Off, 2-Way, 4-Way, 6-Way, 8-Way
- Creates stunning mandala patterns from fluid motion
- Real-time shader-based transformations (zero performance cost)
- Press **K** to cycle through modes

### 🌀 **Interactive Attractors/Repellers**
- Left-click to place attractors (pull fluid toward point)
- Right-click to place repellers (push fluid away)
- Sculpt and control fluid flow in real-time
- Adjustable force strength and visual markers
- Up to 10 simultaneous force points

### 🎭 **Preset Modes**
Pre-configured combinations optimized for different moods:
- **Classic**: Original simulation behavior
- **Zen**: Meditation-friendly symmetrical patterns
- **Chaos**: High-energy turbulent motion
- **Aurora**: Natural beauty with gentle flow
- **Kaleidoscope Dream**: Maximum visual complexity

### 🎵 **Audio Visualization**
- React to system audio in real-time
- Audio-driven fluid splats and color changes
- Perfect for music listening or party mode

## 📖 Documentation

- **[FEATURES.md](FEATURES.md)** - Complete feature documentation with usage guides
- **[QUICK_REFERENCE.md](QUICK_REFERENCE.md)** - Quick reference card for shortcuts and controls
- **[CHANGELOG.md](CHANGELOG.md)** - Detailed version history and technical changes

## 🚀 Installation & Usage

### For Lively Wallpaper Users:

1. Download or clone this repository
2. Open **Lively Wallpaper** application
3. Click **"+"** or **"Add Wallpaper"**
4. Select **"Browse"** or **"Select File"**
5. Navigate to the project folder and select **`index.html`**
6. Configure settings through Lively's wallpaper properties
7. Enjoy your interactive fluid wallpaper!

### For Web Browser Use:

Simply open `index.html` in any modern web browser that supports WebGL.

### Quick Start Controls:

| Key | Action |
|-----|--------|
| **K** | Cycle kaleidoscope modes |
| **C** | Clear all attractors |
| **P** | Pause/Resume simulation |
| **Space** | Create random burst |
| **Left-click** | Place attractor (when enabled) |
| **Right-click** | Place repeller (when enabled) |

## 🎯 System Requirements

- **Operating System**: Windows, macOS, Linux
- **Browser**: Chrome, Firefox, Edge, Safari (with WebGL support)
- **GPU**: Any GPU with WebGL 1.0+ support
- **For Lively Wallpaper**: Windows 10/11 with [Lively Wallpaper](https://github.com/rocksdanister/lively) installed

## 🔧 Configuration

This version includes extensive configuration options accessible through:
- **Lively Wallpaper**: Right-click wallpaper → "Customize" or use Lively's settings panel
- **Browser**: Settings panel (if enabled via dat.gui)

Key configurable options:
- Preset modes (Classic, Zen, Chaos, Aurora, Kaleidoscope Dream)
- Time-of-Day themes toggle
- Kaleidoscope symmetry mode
- Attractor/repeller system settings
- Audio visualization settings
- Custom color palettes
- Fluid physics parameters (velocity, pressure, vorticity, etc.)
- Visual effects (bloom, sunrays, shading)
- Performance settings (quality, resolution)

See [FEATURES.md](FEATURES.md) for detailed settings explanations.

## 🎨 Credits & Attribution

### Original Work
**WebGL Fluid Simulation** by **Pavel Dobryakov**
- Original Repository: https://github.com/PavelDoGreat/WebGL-Fluid-Simulation
- License: MIT
- The core fluid simulation algorithm, WebGL shaders, and rendering techniques are Pavel's original work

### Enhancements & Modifications
**Enhanced Edition by Kinjalk Parth** (2026)

This Lively Wallpaper edition includes the following enhancements:
- Lively Wallpaper integration and LivelyProperties configuration
- Time-of-Day color theme system
- Kaleidoscope symmetry modes (2-Way, 4-Way, 6-Way, 8-Way)
- Interactive attractors/repellers physics system
- Preset mode system (Classic, Zen, Chaos, Aurora, Kaleidoscope Dream)
- Enhanced documentation and user guides

### Additional References
The original fluid simulation is based on research and implementations from:
- [GPU Gems Chapter 38: Fast Fluid Dynamics Simulation on the GPU](http://developer.download.nvidia.com/books/HTML/gpugems/gpugems_ch38.html)
- [mharrys/fluids-2d](https://github.com/mharrys/fluids-2d)
- [haxiomic/GPU-Fluid-Experiments](https://github.com/haxiomic/GPU-Fluid-Experiments)

### Lively Wallpaper
- Developed by [Rocksdanister](https://github.com/rocksdanister)
- Project: https://github.com/rocksdanister/lively

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

The MIT License allows you to:
- ✅ Use commercially
- ✅ Modify and distribute
- ✅ Use privately
- ✅ Sublicense

**Attribution**: When using or modifying this project, please maintain attribution to both Pavel Dobryakov (original author) and this enhanced edition.

## 🤝 Contributing

Contributions are welcome! Whether it's bug fixes, new features, documentation improvements, or performance optimizations.

If you'd like to contribute:
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request with a clear description

## 🐛 Issues & Support

If you encounter issues:
1. Check the [FEATURES.md](FEATURES.md) documentation
2. Review the [QUICK_REFERENCE.md](QUICK_REFERENCE.md) troubleshooting section
3. Verify your browser/GPU supports WebGL
4. Try the "Classic" preset to isolate the issue
5. Check browser console for error messages
6. Open an issue with details about your system and the problem

## 🌟 Showcase

This enhanced edition is perfect for:
- 🖥️ Animated desktop wallpapers
- 🎨 Digital art installations
- 🧘 Meditation and relaxation backgrounds
- 🎉 Party/event visual displays
- 💻 Developer/creative workspace backgrounds
- 📺 Screensavers and ambient displays

---

**Enjoy your mesmerizing fluid simulation wallpaper!** 🌊✨

**Original Author**: Pavel Dobryakov | **Enhanced Edition**: Kinjalk Parth | MIT Licensed
