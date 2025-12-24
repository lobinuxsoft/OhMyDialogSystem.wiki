# GDExtension Build Requirements

This document describes the requirements for building the OhMyDialogSystem GDExtension with llama.cpp integration.

## Prerequisites

### All Platforms

- **Python 3.10+** with pip
- **SCons 4.x+**: `pip install scons`
- **CMake 3.20+**
- **Ninja** (recommended for faster builds)
- **Git** (for submodules)

### Linux

| Package | Fedora/Bazzite | Ubuntu/Debian |
|---------|----------------|---------------|
| C++ Compiler | `gcc-c++` | `build-essential` |
| Development headers | `libstdc++-devel` | `libstdc++-dev` |

#### Bazzite/Fedora Silverblue (rpm-ostree)

```bash
# Download matching gcc version from Koji if version conflicts occur
curl -LO "https://kojipkgs.fedoraproject.org/packages/gcc/15.2.1/4.fc43/x86_64/gcc-c++-15.2.1-4.fc43.x86_64.rpm"
curl -LO "https://kojipkgs.fedoraproject.org/packages/gcc/15.2.1/4.fc43/x86_64/libstdc++-devel-15.2.1-4.fc43.x86_64.rpm"

rpm-ostree install ./gcc-c++-*.rpm ./libstdc++-devel-*.rpm ninja-build cmake
systemctl reboot
```

### Windows

- **Visual Studio 2022** with C++ workload, or
- **MinGW-w64** (GCC 12+)
- **CMake** (from cmake.org or Visual Studio)

### macOS

- **Xcode Command Line Tools**: `xcode-select --install`
- **CMake**: `brew install cmake ninja`

## Building

### 1. Clone with submodules

```bash
git clone --recursive https://github.com/lobinuxsoft/OhMyDialogSystem.git
cd OhMyDialogSystem
```

If already cloned:
```bash
git submodule update --init --recursive
```

### 2. Build llama.cpp (first time only)

```bash
# Linux/macOS
./gdextension/scripts/build_llama.sh --cpu

# Windows
gdextension\scripts\build_llama.bat --cpu
```

### 3. Build GDExtension

```bash
cd gdextension

# Linux
scons platform=linux target=template_debug

# Windows
scons platform=windows target=template_debug

# macOS
scons platform=macos target=template_debug
```

## Build Options

### llama.cpp Options

| Option | Values | Default | Description |
|--------|--------|---------|-------------|
| `llama_backend` | cpu, cuda, vulkan, metal, sycl | cpu | Compute backend |
| `llama_native` | yes, no | yes | Native CPU optimizations |
| `llama_avx2` | yes, no | yes | AVX2 instructions (x86_64) |
| `llama_rebuild` | yes, no | no | Force llama.cpp rebuild |

Example:
```bash
scons platform=linux target=template_release llama_backend=cpu llama_native=yes
```

### Standard godot-cpp Options

| Option | Values | Description |
|--------|--------|-------------|
| `platform` | linux, windows, macos, ios, android | Target platform |
| `target` | editor, template_debug, template_release | Build target |
| `arch` | x86_64, arm64 | Target architecture |

## GPU Acceleration (Optional)

### Vulkan (Issue #53)

Requires additional packages:

```bash
# Linux (Fedora)
rpm-ostree install vulkan-devel shaderc

# Then rebuild with:
./gdextension/scripts/build_llama.sh --vulkan --clean
scons platform=linux llama_backend=vulkan
```

### CUDA

Requires NVIDIA CUDA Toolkit 11.7+.

```bash
./gdextension/scripts/build_llama.sh --cuda
scons platform=linux llama_backend=cuda
```

## Troubleshooting

### "cannot find -lstdc++"

The build requires static libstdc++ by default. If not available, the SConstruct automatically falls back to dynamic linking. This is safe for development but for distribution, consider:

```bash
# Fedora
rpm-ostree install libstdc++-static
```

### "llama.cpp not found"

Ensure submodules are initialized:
```bash
git submodule update --init --recursive
```

### CMake errors during llama.cpp build

The build scripts use these flags to avoid optional dependencies:
- `-DLLAMA_CURL=OFF` - Disables model downloading (not needed)
- `-DLLAMA_BUILD_TOOLS=OFF` - Skips CLI tools (not needed)

## Output

Built libraries are placed in:
```
addons/ohmydialog/gdextension/
├── libohmydialog.linux.template_debug.x86_64.so
├── libohmydialog.windows.template_debug.x86_64.dll
└── libohmydialog.macos.template_debug.framework/
```
