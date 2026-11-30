This application is currently only compiled for Linux.

## Pre-compiled .deb package

You can download the latest pre-compiled `.deb` package from the [Releases](https://github.com/LuciferC-137/cmp/releases). Make sure to install the package for your Linux Distribution.

**WARNING:** if you use another Linux distribution or the version of your distribution is too old, the pre-compiled package may not work. In this case, you can compile the application from source (see below).

## Starting guide

Once your installation is complete, see the starting guide in [Getting Started](Getting-Started.md) for instructions on how to launch the application and import your music library.

## Compiling from source

If you could not find a pre-compiled package for your distribution, you can compile it from source.

## Option 1: Compile the DEB/RPM package (Recommended)

The following instructions are for Linux users.

1. Ensure you have the following dependencies installed:
```bash
# Check Java version (21+ required)
java --version

# Check jpackage is available (should be included)
which jpackage

# Install VLC (required for audio playback)
sudo apt install vlc  # Debian/Ubuntu
```

2. Clone the repository:

```bash
git clone https://github.com/LuciferC-137/cmp.git
cd cmp
```

Create the `.deb` package:
```bash
./gradlew clean jpackage
```

Install the `.deb` package (use appropriate version number):
```bash
sudo dpkg -i build/jpackage/cmp_1.0.0_amd64.deb
```

If there are missing dependencies, you can fix them with:
```bash
sudo apt-get install -f
```

Alternatively, you can create the `.rpm` package using:
```bash
./gradlew clean jpackage -PinstallerType=rpm
```

Install the `.rpm` package:
```bash
sudo rpm -i build/jpackage/cmp-1.0.0-1.x86_64.rpm
```

## Option 2: Desktop Integration (Faster)

Creates the application image and registers it in your Linux desktop:

```bash
./gradlew installDesktop
```

This creates:
- Application at `build/jpackage/CMP/`
- Desktop entry at `~/.local/share/applications/cmp.desktop`

The application will appear in your application menu.

## Option 3: Application Image (Not system-wide)

Creates a self-contained application folder with embedded JRE:

```bash
./gradlew jpackageImage
```

Output: `build/jpackage/CMP/`

To run the application:
```bash
./build/jpackage/CMP/bin/CMP
```

## Troubleshooting

| Problem | Solution |
|---------|----------|
| `jpackage not found` | Ensure JDK 21+ is installed and `JAVA_HOME` is set |
| `VLC not found` at runtime | Install VLC: `sudo apt install vlc` |
| Icon missing in jpackage | Ensure `packaging/linux/cmp.png` exists |
| Desktop entry not showing | Run `update-desktop-database ~/.local/share/applications` |
| Permission denied on scripts | Run `chmod +x packaging/linux/*.sh gradlew` |
