# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Panda is a CAN/CAN FD interface running on STM32H725. It's used with [openpilot](https://github.com/commaai/openpilot) and enforces vehicle safety through firmware provided by [opendbc](https://github.com/commaai/opendbc).

## Build Commands

```bash
# Setup environment (installs dependencies + creates .venv)
./setup.sh

# Build firmware (uses scons)
scons -j8

# Full test suite (build + lint + tests)
./test.sh

# Lint only
ruff check .
mypy python/

# Run tests (excludes MISRA, SOM, and HITL by default)
pytest tests/

# Run specific test file
pytest tests/usbprotocol/test_comms.py

# Run specific test
pytest tests/usbprotocol/test_comms.py::test_function_name

# MISRA compliance check (requires cppcheck)
./tests/misra/test_misra.sh

# Build with UBSan enabled
scons --ubsan
```

## Architecture

### Directory Structure
- `board/` - STM32H7 firmware (C code)
- `python/` - Python USB/SPI library for host communication
- `tests/` - Test suites
- `crypto/` - RSA signing for firmware

### Firmware Variants (board/)
Three firmware targets built from the same codebase:
- **panda_h7** - Main panda firmware (`board/main.c`)
- **panda_jungle_h7** - Test harness firmware (`board/jungle/main.c`)
- **body_h7** - Body controller firmware (`board/body/main.c`)

### Build Outputs
Firmware binaries go to `board/obj/`:
- `panda_h7.bin.signed` - Main signed firmware
- `bootstub.panda_h7.bin` - Bootloader

### Python Library (python/)
- `__init__.py` - Main `Panda` class for USB/SPI communication
- `spi.py` / `usb.py` - Transport layer implementations
- `dfu.py` - Device Firmware Update support

### Safety Model
Safety hooks are in opendbc (`opendbc/safety/safety.h`). The panda enforces which CAN messages can be sent based on the active safety mode. This is critical - the safety model prevents unauthorized vehicle control.

## Code Standards

### C Firmware
- Strict compiler flags: `-Wall -Wextra -Wstrict-prototypes -Werror`
- MISRA C:2012 compliance checked via cppcheck
- Use `// cppcheck-suppress` for intentional suppressions
- Cast unused return values to void with comment: `(void)func(); // misra-c2012-17.7`

### Python
- ruff for linting (line length 160)
- mypy for type checking
- Target Python 3.11-3.12

## Testing

Test categories (configured in pyproject.toml):
- `tests/usbprotocol/` - Protocol and library tests (run by default)
- `tests/hitl/` - Hardware-in-the-loop tests (requires panda hardware)
- `tests/misra/` - MISRA compliance (run separately via shell script)
- `tests/som/` - System-on-module tests

## Key Files

- `SConscript` - Main build configuration, defines firmware variants
- `board/main.c:41` - `set_safety_mode()` - Safety mode switching logic
- `board/boards/` - Board-specific configurations (tres.h, cuatro.h, red.h)
- `python/__init__.py:103` - `Panda` class - Main Python interface

<!-- OPENSPEC:START -->
# OpenSpec Instructions

These instructions are for AI assistants working in this project.

Always open `@/openspec/AGENTS.md` when the request:
- Mentions planning or proposals (words like proposal, spec, change, plan)
- Introduces new capabilities, breaking changes, architecture shifts, or big performance/security work
- Sounds ambiguous and you need the authoritative spec before coding

Use `@/openspec/AGENTS.md` to learn:
- How to create and apply change proposals
- Spec format and conventions
- Project structure and guidelines

Keep this managed block so 'openspec update' can refresh the instructions.

<!-- OPENSPEC:END -->
