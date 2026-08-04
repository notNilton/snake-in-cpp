# snake-in-cpp

Simple classic Snake arcade game implementation written in C++.

## Architecture

```
main.cpp              Complete game logic, input handling, and rendering loop
Makefile              Standard C++ build script
Makefile_snake        Alternative build configuration
```

### Components

- `main.cpp`: Terminal/console rendering, collision detection, score system, and game loop.

## Development

### Prerequisites

- C++ compiler (`g++` or `clang++`)
- Make

### Building and Running

Compile the binary:

```bash
make
```

Run game:

```bash
./snake
```

Clean build artifacts:

```bash
make clean
```


## Documentation

- [📋 Roadmap & TODOs](docs/TODO.md) - Planned features and project roadmap
- [📐 Architecture](docs/ARCHITECTURE.md) - System architecture and components
- [📄 License](LICENSE) - MIT License
