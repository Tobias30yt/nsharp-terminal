# N# Terminal Utilities

Small, allocation-free ANSI/VT control sequences for N# applications. The
library writes raw bytes into caller-owned buffers; it does not allocate,
perform I/O, or assume a runtime. The application decides whether its terminal
supports ANSI/VT sequences and how to write the returned bytes.

## Build

With a native NSDK installation:

```powershell
nsdk build
```

This creates `build/terminal.ill` from `src/terminal.n` through the native
library builder. No Python packer is used.

## Use

Select `terminal.ill` in your application's `project.link`, then import the
functions you need:

```text
terminal.ill
#autoimport main.n [import Terminal.red]
#autoimport main.n [import Terminal.reset]
#autoimport main.n [import Terminal.clear_screen]
```

`Terminal.print[data, length]` and `Terminal.println[data, length]` write the
given number of bytes to stdout. The caller owns the byte buffer; text does not
need a NUL terminator. Both return `true` when the full write succeeds.
`println` appends CRLF.

`Terminal.print` and `Terminal.println` use the current Windows process stdout
handle through `kernel32.dll`, so they are intended for Windows console
applications. ANSI/VT sequence support depends on the terminal and host
configuration.

The ANSI/VT sequence functions take an output pointer and capacity, write their
sequence if the buffer is large enough, and return the number of bytes written.
They return `-1` when the buffer is too small. The bytes are not NUL terminated.

Available sequences: `red`, `green`, `yellow`, `blue`, `magenta`, `cyan`,
`white`, `bold`, `dim`, `reset`, `clear_screen`, `clear_line`, and `cursor_home`.
ANSI/VT support depends on the terminal and host configuration.

## Package

The checked-in `terminal.ill` is the release asset. `library.json` is the
authoritative `nsharp-ill-v1` package manifest; `library.exports` defines the
public ABI. The package has no dependencies.
