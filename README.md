# focusmini

Focusmini is a compact Pomodoro CLI that alternates between work and break intervals while playing a short beep pattern on each transition.

- compact codebase
- minimal dependencies (uses `rodio` for audio cues)
- zero unsafe code, test coverage: <https://szilvasipeter.github.io/focusmini/html/index.html>

## Install

Install the prebuilt binary with `cargo-binstall` command:

```
cargo binstall focusmini
```

Or build from the source:

```
cargo install focusmini
```

## Usage

Run the `focusmini` with the default values or change them with options:

```
Usage: focusmini [OPTIONS]

Options:
  -w, --work <work_minutes>     Work interval length in minutes [default: 60]
  -b, --break <break_minutes>   Break interval length in minutes [default: 10]
```
