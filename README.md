# Fedora LAN Tor SOCKS5 Gateway & Session Notifier

Centralized Tor SOCKS5 proxy (`:9050`) with stream isolation, LAN-only `firewalld` lockdown, RAM caps, debounced GNOME desktop session notifications, and remote `torctl` CLI management (`newip`, `clean-ip`, `country`).

## Layout
- `tor/torrc` — Stream-isolated SOCKS5 + Cookie-authenticated ControlPort config
- `server/torctl` — Server-side Tor manager (`start|stop|restart|status|newip|clean-ip|country`)
- `server/tor-lan-watcher` — Debounced LAN client connection monitor
- `systemd/` — Systemd unit and `MemoryMax=256M` drop-in
- `client/` — Remote `torctl` wrapper and GNOME `notify-send` receiver

## License & Attribution

Developed and maintained by **Ricky Lance Poore** (TekPro@duck.com) as an open-source personal project shared freely with the community.

- **Free to Use & Redistribute:** You are welcome to use, modify, and redistribute this software for personal or commercial purposes under the terms of the accompanying `LICENSE` file.
- **Commercial Credit Courtesy:** If you incorporate this project into a commercial product or paid service, please include visible attribution crediting **Ricky Lance Poore** in your documentation, about page, or release notes.
