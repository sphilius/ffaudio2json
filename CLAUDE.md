# CLAUDE.md - Developer Guide for FFAudio2JSON

## Project Overview

**FFAudio2JSON** is a high-performance Rust library and CLI tool that converts audio files to JSON waveform representations using FFmpeg. It supports any audio format that FFmpeg can decode and generates configurable JSON output suitable for audio visualization and analysis.

**Repository:** https://github.com/WilliamVenner/ffaudio2json
**Version:** 0.1.2
**Language:** Rust (2021 Edition)
**License:** MIT OR Apache-2.0

## Architecture

### Workspace Structure

```
ffaudio2json/
├── src/                    # Library crate
│   ├── lib.rs             # Main library entry point
│   ├── generator.rs       # Core waveform generation logic
│   ├── audio.rs           # Audio sample type definitions
│   ├── buffer.rs          # Sample buffering logic
│   ├── channels.rs        # Channel types and writers
│   ├── config.rs          # Configuration builder
│   ├── error.rs           # Error types
│   └── util.rs            # Utility functions
├── ffaudio2json-cli/      # CLI binary crate
│   └── src/
│       ├── main.rs        # CLI entry point
│       └── options.rs     # CLI argument parsing
├── tests/                 # Integration tests
│   ├── data/             # Test audio files
│   ├── test_empty_audio.rs
│   ├── test_mono.rs
│   ├── test_stereo.rs
│   ├── test_surround_sound.rs
│   └── test_short_file.rs
├── build/                 # Build configuration for cross-compilation
└── .github/workflows/     # CI/CD pipelines
```

### Core Components

#### 1. **Audio Decoding Pipeline** (src/generator.rs)
- Uses FFmpeg to decode audio streams
- Supports multiple sample formats: F32, I16, I32, F64, U8
- Handles both planar and packed audio layouts
- Processes audio in chunks for memory efficiency

#### 2. **Channel Processing** (src/channels.rs)
Generates six types of channel data:
- **Left/Right**: Direct channel output
- **Mid**: Average of all channels (stereo image center)
- **Side**: Difference between left and right (stereo width)
- **Min/Max**: Minimum and maximum values across channels

#### 3. **Sample Buffering** (src/buffer.rs)
- Implements resampling to achieve target sample count
- Buffers samples to reduce I/O operations
- Handles both scalar (native sample type) and composite (f64) buffers

#### 4. **Configuration** (src/config.rs)
Builder pattern for configuring:
- Number of output samples (default: 800)
- dB scaling (min/max thresholds)
- Float precision (default: 6 decimal places)
- Output channels
- Input/output file paths

## Key Technical Details

### FFmpeg Integration

The project uses patched versions of FFmpeg bindings:
- `ffmpeg-next`: Custom fork for MinGW build-from-source support
- `ffmpeg-sys-next`: Custom branch with MinGW build fixes

These patches enable the `build-ffmpeg` feature to work on Windows with the MinGW toolchain.

### Build Features

```toml
[features]
default = []
build-ffmpeg = ["ffmpeg-next/build"]    # Build FFmpeg from source (static)
static-ffmpeg = ["ffmpeg-next/static"]  # Link to static FFmpeg libs
```

**Important:** The `build-ffmpeg` feature is not supported on Windows MSVC (enforced by compile-time error).

### Release Optimizations

```toml
[profile.release]
lto = true              # Link-time optimization
codegen-units = 1       # Single codegen unit for better optimization
strip = true            # Strip debug symbols
```

## Building

### Prerequisites

**All Platforms:**
- Rust 1.70+ (uses 2021 edition)
- Git

**Linux (Ubuntu/Debian):**
```bash
sudo apt update
sudo apt install -y clang libavcodec-dev libavformat-dev libavutil-dev pkg-config
```

**macOS:**
```bash
brew install ffmpeg
```

**Windows:**
Requires FFmpeg DLLs or MinGW for static builds (see README.md)

### Build Commands

```bash
# Standard build (dynamic linking)
cargo build --release

# Static build (includes FFmpeg)
cargo build --release --features static-ffmpeg

# Build from source (compiles FFmpeg)
cargo build --release --features build-ffmpeg

# Just the library
cargo build --release --package ffaudio2json
```

## Testing

### Test Structure

Tests use a macro-based helper system (`tests/common.rs`):
- `enable_logging!()`: Initialize logging for test output
- `path!(filename)`: Construct test data paths
- `open_json!(filename)`: Parse JSON output
- `assert_json_spaces!(filename, count)`: Validate JSON formatting

### Running Tests

```bash
# All tests
cargo test --all

# Specific test
cargo test test_empty_audio

# With logging output
RUST_LOG=debug cargo test -- --nocapture
```

### Test Coverage

- ✓ Empty audio files
- ✓ Mono audio (WAV, FLAC, MP3)
- ✓ Stereo audio (WAV, FLAC, MP3)
- ✓ Surround sound (5.1/7.1)
- ✓ Sample count trimming/extending
- ✓ JSON formatting validation

## CI/CD Pipeline

### Continuous Integration (.github/workflows/ci.yml)

Runs on every push to `master` and all pull requests:
1. **Format Check**: `cargo fmt --check`
2. **Linting**: `cargo clippy --all -D warnings`
3. **Tests**: `cargo test --all`
4. **Documentation**: `cargo doc --all --no-deps`

Tested on: Ubuntu, macOS, Windows (latest)

### Continuous Deployment (.github/workflows/cd.yml)

Triggers on tag pushes, builds 10 binary variants:

**Linux:**
- `ffaudio2json_linux_x86-64_shared`
- `ffaudio2json_linux_x86-64_static`
- `ffaudio2json_linux_arm64_shared`
- `ffaudio2json_linux_arm64_static`

**macOS:**
- `ffaudio2json_macos_x86-64_shared` (Intel)
- `ffaudio2json_macos_x86-64_static` (Intel)
- `ffaudio2json_macos_arm64_shared` (M1/M2)
- `ffaudio2json_macos_arm64_static` (M1/M2)

**Windows:**
- `ffaudio2json_win_x86-64_shared.exe`
- `ffaudio2json_win_x86-64_static.exe`

**Note:** Uses `cargo cross` for Linux builds to ensure glibc compatibility.

## Recent Bug Fixes

### v0.1.2 - Empty Audio File Integer Underflow (commit b10ff1b)

**Issue:** Processing empty audio files caused integer underflow when calculating buffer size.

**Fix:** Added proper handling for files with zero packets:
```rust
if ictx.packets().next().is_none() {
    // No packets. Empty file.
    return Ok(Some(0));
}
```

This ensures empty audio files generate valid JSON with empty arrays instead of crashing.

## Common Development Tasks

### Adding a New Channel Type

1. Add variant to `Channel` enum in `src/channels.rs`
2. Add field to `Channels` struct
3. Update channel processing logic in `src/generator.rs`
4. Add tests for the new channel type
5. Update CLI help text and documentation

### Supporting a New Sample Format

1. Add format to `decode!` macro in `src/generator.rs`
2. Implement `PlanarSample` or `PackedSample` trait if needed
3. Add test with audio file in new format
4. Verify in CI pipeline

### Debugging Audio Processing

Enable verbose logging:
```bash
RUST_LOG=ffaudio2json=debug cargo run -- input.wav
```

Key log points:
- Audio duration and sample count
- Codec information (channels, format, sample rate)
- Processing performance metrics

## Performance Characteristics

**Typical Performance:**
- ~50-200 MiB/s processing throughput
- Scales with audio complexity and output sample count
- Memory usage proportional to buffer size and channel count

**Optimization Points:**
- Buffer capacity calculated based on resampling rate
- Streaming writes to output file (except for array spacing)
- Efficient sample type conversions

## Known Limitations

1. **Channel Count**: Maximum 8 channels (standard surround sound)
2. **Memory**: Entire JSON structure buffered during generation
3. **Format Support**: Limited to formats FFmpeg can decode
4. **Error Messages**: Could be more descriptive for unsupported formats

## Future Enhancements

### Priority: High
- [ ] Streaming JSON output to reduce memory usage
- [ ] Progress bar for long conversions
- [ ] Better error messages with format suggestions

### Priority: Medium
- [ ] Batch processing mode
- [ ] Time-based sampling option
- [ ] Support reading from stdin
- [ ] Optional JSON compression

### Priority: Low
- [ ] Benchmark suite in CI
- [ ] Fuzz testing
- [ ] More exotic format testing (Opus, AAC variants)
- [ ] Parallel multi-file processing

## Dependencies

**Runtime:**
- `ffmpeg-next` (7.0): FFmpeg bindings
- `thiserror` (1): Error handling
- `log` (0.4): Logging facade
- `strum` + `strum_macros` (0.26): Enum utilities
- `derive_builder` (0.20): Builder pattern

**CLI:**
- `clap` (4): Command-line parsing
- `stderrlog` (0.6): Logging implementation

**Build:**
- `build-data` (0.2): Build-time platform detection

## Contributing Guidelines

1. **Code Style**: Use `cargo fmt` (enforced in CI)
2. **Linting**: Fix all `cargo clippy` warnings
3. **Tests**: Add tests for new features
4. **Documentation**: Update docs for API changes
5. **Commits**: Use descriptive commit messages
6. **CI**: Ensure all checks pass before merging

## Useful Commands

```bash
# Format code
cargo fmt

# Lint with auto-fix
cargo clippy --fix --allow-dirty

# Build documentation
cargo doc --open

# Check docs for warnings
RUSTDOCFLAGS="-Dwarnings" cargo doc --no-deps

# Run specific example
cargo run --example <name>

# Profile release build
cargo build --release && perf record ./target/release/ffaudio2json input.wav
```

## Troubleshooting

### FFmpeg Linking Errors

**Linux:** Install development libraries
```bash
sudo apt install libavcodec-dev libavformat-dev libavutil-dev
```

**macOS:** Install via Homebrew
```bash
brew install ffmpeg
```

**Windows:** Set `FFMPEG_DIR` environment variable or use static build

### Cross-Compilation Issues

Use `cargo cross` for reliable cross-compilation:
```bash
cargo install cross
cross build --target aarch64-unknown-linux-gnu
```

### Test Failures

Ensure FFmpeg is properly installed and accessible. Some tests require specific audio codecs.

## Resources

- **Documentation:** https://docs.rs/ffaudio2json/
- **Crate:** https://crates.io/crates/ffaudio2json
- **FFmpeg Rust Bindings:** https://github.com/zmwangx/rust-ffmpeg
- **Original wav2json:** https://github.com/beschulz/wav2json

## Changelog

**v0.1.2** (Latest)
- Fixed integer underflow when processing empty audio files
- Updated build system to use cargo cross for Linux builds
- Improved CI/CD pipeline

**v0.1.1**
- Fixed feature flag naming issues
- Sample buffer calculation improvements
- Enhanced testing coverage

**v0.1.0**
- Initial release
- Support for major audio formats
- Multi-platform builds
- Comprehensive test suite
