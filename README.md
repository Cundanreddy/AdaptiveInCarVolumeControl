# Adaptive In-car Volume Normalisation

This Rust application provides volume normalization for audio files, specifically designed for in-car audio processing. It can read WAV files and apply gain adjustments while maintaining audio quality.

## Prerequisites

- [Rust](https://www.rust-lang.org/tools/install) (latest stable version)
- Cargo (comes with Rust installation)
- Input WAV audio file

## Building the Application

1. Clone the repository
2. Navigate to the project directory:
   ```bash
   cd AdaptiveIncarVolumeNormalisation
   ```
3. Build the application:
   ```bash
   cargo build
   ```
4. For release build (optimized):
   ```bash
   cargo build --release
   ```

## Running the Application

1. Ensure you have a WAV file named `test_audio.wav` in the same directory as the executable
2. Run the application in one of two modes:

   a) Fixed gain mode (default):
   ```bash
   cargo run
   # or for optimized release build:
   cargo run --release
   ```

   b) Auto-adaptive mode with simulated speed/noise:
   ```bash
   cargo run -- --auto
   # or for optimized release build:
   cargo run --release -- --auto
   ```

   The auto mode simulates changing vehicle speed and cabin noise, adjusting gain dynamically.

## Operating Modes

### Fixed Gain Mode
- Simple volume boost with fixed 1.5x gain (50% increase)
- Ideal for testing or constant volume adjustment
- Default mode when run without flags

### Auto-Adaptive Mode (--auto)
- Simulates vehicle speed and cabin noise changes
- Dynamically adjusts gain based on:
  - Simulated vehicle speed (km/h)
  - Cabin noise level (dB)
  - Desired listening level
- Shows real-time feedback: speed, noise level, and applied gain
- Uses smoothing to prevent abrupt volume changes
- Processes audio in ~0.1s chunks for responsive adaptation

## Input File Requirements

- Format: WAV file
- Supported sample formats:
  - Integer (various bit depths)
  - Float (32-bit)
- File name: `test_audio.wav` (or modify the source code for different file name)
- Location: Same directory as the executable

## Output

- The program plays the audio through your default audio output device
- Real-time gain adjustment is applied during playback
- Audio playback maintains the original format specifications (sample rate, bits per sample, channels)
- Current gain setting: 1.5 (50% volume increase)
- Program waits until playback is complete before exiting

## Configuration

### Fixed Gain Mode
The default gain value is set to 1.5 (representing a 50% volume increase). To modify this:
1. Open `src/main.rs`
2. Locate the `gain` variable in the `if !auto_mode` block
3. Modify the value:
   - Values > 1.0: increase volume
   - Values < 1.0: decrease volume
   - Example: 0.5 for 50% volume reduction

### Auto-Adaptive Mode
The adaptive gain behavior can be tuned by modifying:
1. `SAMPLE_RATE` and `CHUNK_SAMPLES` - Audio processing parameters
2. `L_DESIRED_DB` - Target listening level
3. `USER_OFFSET_DB` - User preference offset
4. Smoothing parameters in `Smoother::new(0.0, 0.1, 1.0)`:
   - Attack time: 0.1s (how quickly volume increases)
   - Release time: 1.0s (how quickly volume decreases)

## Error Handling

The application includes error handling for:
- File not found
- Invalid WAV format
- Sample processing errors
- File writing errors

## Dependencies

- `rodio` - For audio playback and real-time gain adjustment
- `std::env` - For command-line argument parsing
- Local modules:
  - `adaptive_gain` - Contains adaptive gain control logic and noise simulation