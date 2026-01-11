# Project Context

## Purpose
Panda is a CAN/CAN FD interface running on STM32H725 microcontrollers. It provides the hardware interface between openpilot and vehicle CAN buses, enforcing safety constraints on all vehicle communications.

## Tech Stack
- C (firmware) - STM32H7, ARM Cortex-M7
- Python 3.11-3.12 (host library)
- SCons (build system)
- pytest (testing)

## Project Conventions

### Code Style
- C: MISRA C:2012 compliance, strict compiler flags (-Wall -Wextra -Wstrict-prototypes -Werror)
- Python: ruff linter (line length 160), mypy type checking
- Cast unused return values: `(void)func(); // misra-c2012-17.7`

### Architecture Patterns
- Three firmware variants from shared codebase: panda_h7, panda_jungle_h7, body_h7
- Board-specific code in `board/boards/` headers
- Safety hooks imported from opendbc (`opendbc/safety/safety.h`)
- Python library abstracts USB/SPI transport

### Testing Strategy
- Unit tests via pytest (tests/usbprotocol/)
- MISRA compliance via cppcheck (tests/misra/)
- Hardware-in-the-loop tests (tests/hitl/) - requires physical hardware
- Mutation testing on MISRA coverage

### Git Workflow
- Gitflow: develop branch for integration, feature/* branches for work
- PRs to develop, then develop to master for releases

## Domain Context
- CAN bus: Controller Area Network, standard automotive communication protocol
- CAN FD: CAN with Flexible Data-rate, supports larger payloads (up to 64 bytes)
- Safety modes: Firmware enforces which CAN messages can be sent based on vehicle state
- Harness: Physical connection between panda and vehicle OBD-II port

## Important Constraints
- Safety-critical code: firmware bugs can affect vehicle control
- MISRA C:2012 compliance required for board/ code
- Signed firmware: release builds require RSA signing
- opendbc dependency: safety logic lives in external repo

## External Dependencies
- [opendbc](https://github.com/commaai/opendbc) - Safety models and CAN definitions
- [openpilot](https://github.com/commaai/openpilot) - Main consumer of panda
