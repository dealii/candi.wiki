## Overview
This guide provides a helper script that automates the installation of the deal.II finite element library and its dependencies on Apple Silicon (M1/M2/M3/M4) Macs using the `candi` tool. The script handles dependency checks, configuration, and compilation automatically.

## Prerequisites
Before running the installation script, ensure you have:

Homebrew installed (for managing dependencies)

``` bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Xcode Command Line Tools

``` bash
xcode-select --install
```

## The full installation script
For reference, here is the complete script. The key configuration happens in the `Write candi config` block, which we will detail below.

``` bash
#!/usr/bin/env bash
set -euo pipefail
IFS=$'\n\t'

#########################################################################
# Cleanup handler
#########################################################################
cleanup() {
    local exit_code=$?
    if [ -n "${TMP_CANDI_DIR:-}" ] && [ -d "$TMP_CANDI_DIR" ]; then
        echo "  Cleaning up temporary candi directory:"
        echo "  $TMP_CANDI_DIR"
        rm -rf "$TMP_CANDI_DIR"
    fi

    if [ $exit_code -ne 0 ]; then
        echo "  Installation failed with exit code: $exit_code"
    fi

    echo "  Cleanup completed."
    echo "============================================="
    exit $exit_code
}

trap cleanup EXIT INT TERM

#########################################################################
# Helper functions
#########################################################################
check_install_macos() {
    for PKG in "$@"; do
        if [ "$PKG" = "hdf5" ]; then
            if brew list "$PKG" &>/dev/null; then
                echo "  $PKG found installed via Homebrew."
                echo "  Warning: This conflicts with the deal.II installation!"
                echo "  Please uninstall it by running: 'brew uninstall $PKG'"
                exit 1
            fi
        elif brew list "$PKG" &>/dev/null; then
            echo "  Found '$PKG' installed via Homebrew ..."
        elif command -v "$PKG" &>/dev/null; then
            echo "  Found '$PKG' installed locally ..."
        else
            echo "  $PKG not found ... you can install it using: 'brew install $PKG'"
            exit 1
        fi
    done
}

check_library_macos() {
    for LIB in "$@"; do
        if brew list "$LIB" &>/dev/null; then
            echo "  Found $LIB library installed via Homebrew ..."
        elif find /usr/local/lib /opt /usr/lib -name "$LIB*" -type f | grep -q .; then
            echo "  Found $LIB library locally ..."
        else
            echo "  $LIB library not found ... you can install it using: 'brew install $LIB'"
            exit 1
        fi
    done
}

#########################################################################
# Environment setup
#########################################################################
echo "============================================="
echo "  Setting environment variables ..."

PROJECT_ROOT="$(cd "$(dirname "${BASH_SOURCE[0]}")/../.." && pwd)"
NPROC=${NPROC:-$(sysctl -n hw.ncpu)}
DEALII_VERSION=v9.6.2
TRILINOS_VERSION=16
DEALII_DIR=$PROJECT_ROOT/dealii

echo "  PROJCT_ROOT:      $PROJECT_ROOT"
echo "  NPROC:            $NPROC"
echo "  DEALII_VERSION:   $DEALII_VERSION"
echo "  TRILINOS_VERSION: $TRILINOS_VERSION"
echo "  DEALII_DIR:       $DEALII_DIR"

#########################################################################
# Skip if already built
#########################################################################
if [ -d "$DEALII_DIR/deal.II-$DEALII_VERSION" ]; then
    echo "  ==========================================="
    echo "  deal.II-$DEALII_VERSION found at:"
    echo "    $DEALII_DIR/deal.II-$DEALII_VERSION"
    exit 0
fi

#########################################################################
# Check dependencies
#########################################################################
echo "  ==========================================="
echo "  Checking deal.II dependencies on macOS:"
check_install_macos zlib bzip2 git cmake boost numdiff hdf5
check_library_macos openblas scalapack

#########################################################################
# Clone candi
#########################################################################
echo "  ==========================================="
TMP_CANDI_DIR=$(mktemp -d)
echo "  Cloning candi into tmp dir: $TMP_CANDI_DIR"
git clone https://github.com/dealii/candi.git "$TMP_CANDI_DIR" > /dev/null 2>&1
cd "$TMP_CANDI_DIR"

#########################################################################
# Write candi config
#########################################################################
echo "  ==========================================="
echo "  Writing candi/local.cfg ..."
cat > local.cfg << EOL
CLEAN_BUILD=ON
NATIVE_OPTIMIZATIONS=ON
BUILD_EXAMPLES=OFF
USE_DEAL_II_CMAKE_MPI_COMPILER=ON
PACKAGES="\
    load:dealii-prepare \
    once:astyle \
    once:hdf5 \
    once:netcdf \
    once:sundials \
    once:p4est \
    once:trilinos \
    dealii"
DEAL_II_VERSION=$DEALII_VERSION
TRILINOS_MAJOR_VERSION=$TRILINOS_VERSION
EOL

#########################################################################
# Install dependencies
#########################################################################
echo "  ==========================================="
echo "  Installing deal.II and its dependencies ..."
./candi.sh --prefix="$DEALII_DIR" -j "$NPROC" -y

echo "  ==========================================="
echo "  deal.II $DEALII_VERSION build successful!"
echo "  Installed to: $DEALII_DIR/deal.II-$DEALII_VERSION"

```

## How the script works
The script performs three main actions: preparation, configuration, and installation.

**Note**: that the script will install `deal.II` in the same directory that the script is executed in. If you want to install `deal.II` in a specific location, change `DEALII_DIR=$PROJECT_ROOT/dealii` to `DEALII_DIR=/your/preferred/path/to/dealii` under the `Environment setup` block.

### 1. Preparation & pre-flight checks

Before installation, the script:

  - Sets up crucial environment variables like the number of processor cores to use (`NPROC`) and the target versions for `deal.II` and `Trilinos`.

  - Checks if `deal.II` is already installed and exits if it is.

  - Verifies that all required system dependencies (like `git`, `cmake`, `boost`) are available.

  - Sets up a cleanup routine to remove temporary files when the script finishes.

### 2. The core: candi configuration

This is the most important part of the script. It creates a `local.cfg` file that tells `candi` exactly how to build `deal.II` and its dependencies. This configuration has been tested on Apple Silicon Macs (M1–M4) and should provide a reproducible `deal.II` build that is optimized for the macOS arm64 architecture.

``` bash
CLEAN_BUILD=ON
NATIVE_OPTIMIZATIONS=ON
BUILD_EXAMPLES=OFF
USE_DEAL_II_CMAKE_MPI_COMPILER=ON
PACKAGES="\
    load:dealii-prepare \
    once:astyle \
    once:hdf5 \
    once:netcdf \
    once:sundials \
    once:p4est \
    once:trilinos \
    dealii"
DEAL_II_VERSION=$DEALII_VERSION # (v9.6.2)
TRILINOS_MAJOR_VERSION=$TRILINOS_VERSION # (16)
```

  - `CLEAN_BUILD=ON`: Ensures that any previous, partial builds are discarded.

  - `NATIVE_OPTIMIZATIONS=ON`: Directs the compiler to generate code optimized for your specific CPU, which can significantly improve performance.

  - `BUILD_EXAMPLES=OFF`: Saves compilation time by not building the many example programs included with `deal.II`.

  - `USE_DEAL_II_CMAKE_MPI_COMPILER=ON`: Ensures `candi` uses the MPI compilers configured by `deal.II`'s build system for consistency.

  - `PACKAGES`: This multi-line variable defines the software stack to be built. `candi` will install these libraries before finally building `deal.II` itself.

  - `DEAL_II_VERSION` & `TRILINOS_MAJOR_VERSION`: These variables lock the build to specific, tested versions of `deal.II` and `Trilinos` for predictable, reproducible results.

### 3. Installation

Once the configuration is written, the script executes the final command:

``` bash
./candi.sh --prefix="$DEALII_DIR" -j "$NPROC" -y
```

This command tells `candi` to:

Install everything into the directory specified by `--prefix`.

Use `-j "$NPROC"` parallel processes to speed up the build.

Run non-interactively (`-y`) by automatically answering "yes" to any prompts.

Upon successful completion, the script prints a success message indicating where `deal.II` was installed.

## Running the script

Write the full install script to `install-dealii-macos.sh` and make it executable

``` bash
chmod +x install-dealii-macos.sh
```

Remember that the script will install `deal.II` and its dependencies in the same directory that you run the script in unless you change `DEALII_DIR=$PROJECT_ROOT/dealii` in the `Environment setup` block!

Run the script

``` bash
./install-dealii-macos.sh
```