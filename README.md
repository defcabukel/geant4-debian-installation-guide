# Geant4 Debian Installation Guide

A beginner-friendly step by step guide for installing Geant4 on Debian 13 with Qt visualization support.

## System

- OS: Debian GNU/Linux 13 Trixie
- Geant4 version: 11.4.0
- Compiler: GCC/G++
- Build system: CMake
- Optional: ROOT via Conda

## 1. Install dependencies

```bash
sudo apt update
sudo apt install build-essential cmake git wget qt6-base-dev libxerces-c-dev
```

## 2. Download Geant4

```bash
cd ~
wget https://github.com/Geant4/geant4/archive/refs/tags/v11.4.0.tar.gz
tar -xzf v11.4.0.tar.gz
```

## 3. Create a build directory

```bash
mkdir ~/geant4-build
cd ~/geant4-build
```

## 4. Configure Geant4 with CMake

```bash
cmake \
-DCMAKE_INSTALL_PREFIX=$HOME/geant4-install \
-DGEANT4_INSTALL_DATA=ON \
-DGEANT4_USE_QT=ON \
-DCMAKE_PREFIX_PATH=/usr/lib/x86_64-linux-gnu/cmake \
$HOME/geant4-11.4.0
```

## 5. Compile and install

This step may take a while depending on your CPU and internet connection, especially because Geant4 data files are also downloaded.

```bash
make -j$(nproc)
make install
```

## 6. Source Geant4

```bash
source ~/geant4-install/bin/geant4.sh
```

To make this permanent, add the line above to your `.bashrc` file:

```bash
echo 'source ~/geant4-install/bin/geant4.sh' >> ~/.bashrc
source ~/.bashrc
```

## Troubleshooting

### Qt not found

Install Qt6 development packages:

```bash
sudo apt install qt6-base-dev
```

### CMake cannot find Geant4

Make sure you have sourced Geant4:

```bash
source ~/geant4-install/bin/geant4.sh
```

### Build is slow

Use all available CPU cores:

```bash
make -j$(nproc)
```

## Notes

This guide was tested on Debian 13 Trixie.
