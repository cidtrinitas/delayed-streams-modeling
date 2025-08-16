# Standalone STT Example

This directory contains a standalone Rust example for running the Speech-to-Text model. It can be used to transcribe an audio file directly from the command line.

## Usage

```bash
cargo run --features cuda -r -- ../audio/bria.mp3
```

You can get word-level timestamps by adding the `--timestamps` flag, and see the output of the semantic VAD by adding the `--vad` flag.

## Windows Compilation

This example can be compiled and run on Windows. Before attempting to build, please ensure you have set up the necessary prerequisites as described in the [Windows Build Instructions](../../README.md#windows-build-instructions) in the main project `README.md`.
