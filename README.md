# c6-std

A Rust standard library implementation for ESP32-C6 microcontrollers using the ESP-IDF framework.

## Overview

This project provides a Rust-based standard library implementation specifically designed for ESP32-C6 microcontrollers. It leverages the ESP-IDF framework and the `esp-idf-svc` crate to provide a seamless Rust development experience for embedded systems.

## Features

- **ESP32-C6 Support**: Optimized for ESP32-C6 microcontrollers
- **ESP-IDF Integration**: Uses the official ESP-IDF framework v0.51
- **Logging Support**: Integrated logging facilities via `esp-idf-svc::log`
- **Embassy Support**: Includes Embassy time driver and sync primitives
- **Critical Section**: Safe critical section handling
- **Nightly Toolchain**: Built on Rust nightly for cutting-edge features

## Prerequisites

- Rust nightly toolchain
- ESP-IDF development environment
- `ldproxy` for linking
- ESP32-C6 hardware or compatible emulator

## Installation

1. **Install Rust nightly toolchain**:
   ```bash
   rustup toolchain install nightly
   rustup default nightly
   rustup component add rust-src
   ```

2. **Install ldproxy**:
   ```bash
   cargo install ldproxy
   ```

3. **Setup ESP-IDF**:
   Follow the official [ESP-IDF installation guide](https://docs.espressif.com/projects/esp-idf/en/latest/esp32c6/get-started/index.html)

## Usage

### Building

```bash
# Development build
cargo build

# Release build (optimized for size)
cargo build --release
```

### Running

```bash
# Flash to device
cargo run

# Release build
cargo run --release
```

### Testing

```bash
# Run checks
cargo check

# Format code
cargo fmt

# Lint code
cargo clippy --all-targets --all-features --workspace -- -D warnings
```

## Configuration

The project uses `sdkconfig.defaults` for ESP-IDF configuration:

- Increased main task stack size (8000 bytes)
- FreeRTOS kernel tick frequency optimizations
- Workarounds for known ESP-IDF issues

## Project Structure

```
c6-std/
├── src/
│   └── main.rs          # Main application entry point
├── .github/
│   └── workflows/
│       └── rust_ci.yml  # CI/CD pipeline
├── build.rs             # Build script for ESP-IDF integration
├── Cargo.toml           # Project dependencies and metadata
├── rust-toolchain.toml  # Rust toolchain configuration
└── sdkconfig.defaults   # ESP-IDF default configuration
```

## Development

### Code Style

This project follows standard Rust conventions and uses:
- `cargo fmt` for code formatting
- `cargo clippy` for linting with strict warnings

### CI/CD

The project includes a GitHub Actions workflow that:
- Runs on push to main branch and pull requests
- Performs build, format, and clippy checks
- Uses Rust nightly toolchain
- Caches dependencies for faster builds

## Features

- **default**: Standard feature set
- **experimental**: Enables experimental ESP-IDF features

## Dependencies

- `log`: v0.4 - Logging facade
- `esp-idf-svc`: v0.51 - ESP-IDF services with critical-section, embassy-time-driver, and embassy-sync features
- `embuild`: v0.33 - Build-time ESP-IDF integration

## License

This project is licensed under the same terms as Rust itself.

## Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Ensure all checks pass (`cargo fmt`, `cargo clippy`, `cargo build`)
5. Submit a pull request

## Resources

- [ESP-IDF Documentation](https://docs.espressif.com/projects/esp-idf/en/latest/)
- [esp-rs Documentation](https://esp-rs.github.io/)
- [Rust Embedded Book](https://docs.rust-embedded.org/book/)
