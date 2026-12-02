# TOMASBOX

A standalone, RFID-controlled audio player for children,
built using Raspberry Pi 4 and open-source software.

## Motivation

TOMASBOX started as a personal project to give my son
access to songs and stories in our native language,
which is not widely supported by commercial children's
audio players.

The goal was to create a simple, screen-free device
that can be operated independently by a child and
works without an internet connection.

## Features

- RFID-triggered audio playback
- Offline operation using locally stored audio files
- Configurable RFID-to-audio mappings
- Remote device administration via SSH
- Web-based content and device management
- Safe system shutdown

## Technology Stack

| Component | Technology |
|---|---|
| Hardware platform | Raspberry Pi 4 |
| Operating system | Raspberry Pi OS (Linux) |
| Audio application | Phoniebox |
| Input | USB RFID reader |
| Output | External speaker |
| Connectivity | Wi-Fi |
| Remote administration | SSH |
| Physical controls | GPIO (planned) |

## System Architecture

```mermaid
flowchart TD
    A[RFID Card] --> B[USB RFID Reader]

    subgraph Raspberry Pi 4
        C[Raspberry Pi OS]
        D[Phoniebox]
        E[RFID-to-Audio Mapping]
        F[Local Audio Storage]

        C --> D
        D --> E
        E --> F
    end

    B --> D
    F --> G[Speaker]
    H[Remote Administration] -->|SSH / Wi-Fi| C
    I[Web Browser] -->|Web Interface| D
```

## Implementation

The project focuses on integrating and configuring
existing hardware and open-source software into a
functional, standalone device.

### System Configuration

- Installed and configured Raspberry Pi OS.
- Installed and configured Phoniebox.
- Configured Wi-Fi connectivity and SSH access
  for remote administration.

### Hardware Integration

- Connected and configured a USB RFID reader.
- Integrated an external speaker for audio output.
- Configured RFID cards to trigger individual
  audio files and collections.

### Offline Operation

Audio files are stored locally on the Raspberry Pi,
allowing playback without an active internet connection.

Network connectivity is used for device administration
and content management rather than being required
for local audio playback.

## Project Status

### Completed

- [x] Raspberry Pi OS installation
- [x] Phoniebox installation and configuration
- [x] RFID reader integration
- [x] Audio output integration
- [x] RFID-to-audio mapping
- [x] Offline playback
- [x] Wi-Fi and SSH configuration
- [x] Web-based device management
- [x] Functional testing with two RFID cards

### Planned Improvements

- [ ] Connect physical GPIO buttons
- [ ] Play/Pause button with long-press shutdown
- [ ] Volume Up and Volume Down buttons
- [ ] Build a child-friendly enclosure
- [ ] Explore podcast integration
- [ ] Expand the audio library
