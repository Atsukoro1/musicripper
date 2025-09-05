# 🎵 MusicRipper

Scripts for ripping music from **SoundCloud** and **YouTube Music** using [yt-dlp](https://github.com/yt-dlp/yt-dlp), then transferring them directly to a **Navidrome** server (or any server directory).

## Features
- Download tracks or full playlists from SoundCloud / YouTube Music
- Extract best-quality MP3 audio with metadata and thumbnails
- Auto-transfer to a remote server via `scp`
- Configurable server and yt-dlp settings via `config.sh`

## Requirements
- `yt-dlp`
- `sshpass` (optional, for password-based SSH)
- `scp` (comes with OpenSSH)

On Fedora:
```bash
sudo dnf install yt-dlp openssh-clients sshpass
