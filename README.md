# wiim-cast

A small bash script that sends your Linux desktop's audio to WiiM and Sonos
speakers over AirPlay, using PipeWire.

- Moves streams that are already playing, and makes the speaker the default sink
- Casts to a WiiM, a Sonos, or both at once through a combined sink
- Optionally groups a second WiiM with the first (multiroom)
- Sets the volume before any audio flows, so casting doesn't start at 100%
- Puts your previous output back when you turn it off

## Requirements

- PipeWire with `pipewire-pulse`
- PipeWire's RAOP (AirPlay) modules and a running Avahi daemon
- `bash`, `pactl`, `curl`, `awk`, `grep`

On Arch or Manjaro:

```sh
sudo pacman -S pipewire-pulse pipewire-zeroconf avahi libpulse curl
sudo systemctl enable --now avahi-daemon
```

## Setup

### 1. Turn on AirPlay discovery

Create `~/.config/pipewire/pipewire.conf.d/raop-discover.conf`:

```
context.modules = [
    {
        name = libpipewire-module-raop-discover
        args = { }
    }
]
```

Then restart PipeWire and check that your speakers appear:

```sh
systemctl --user restart pipewire pipewire-pulse
pactl list short sinks | grep raop_sink
```

Sink names look like `raop_sink.Kitchen.local.192.0.2.10.7000`.

### 2. Install the script

```sh
git clone https://github.com/kj5t/wiim-cast.git
cd wiim-cast
install -Dm755 wiim-cast ~/.local/bin/wiim-cast
install -Dm644 wiim-cast.conf.example ~/.config/wiim-cast.conf
```

The last command overwrites an existing config. Make sure `~/.local/bin` is in
your `PATH`.

### 3. Edit `~/.config/wiim-cast.conf`

Set `SINK_MATCH` to the start of your WiiM's sink name, without the IP address
(for example `raop_sink.Kitchen.`). The script reads the current IP from the
sink name, so it keeps working if the address changes.

## Usage

```sh
wiim-cast on              # cast using DEFAULT_MODE
wiim-cast on wiim         # WiiM, plus the second WiiM if configured
wiim-cast on sonos        # Sonos only
wiim-cast on all          # everything
wiim-cast off             # restore the previous output
wiim-cast off --ungroup   # also break up the WiiM group
wiim-cast status          # show sinks, reachability and grouping
```

You can switch modes without running `off` first.

## Configuration

| Setting | Default | Meaning |
| --- | --- | --- |
| `SINK_MATCH` | empty | Start of the WiiM sink name. Required for `wiim` and `all`. |
| `SINK_VOLUME` | `40` | WiiM volume in percent, set when casting starts |
| `SONOS_MATCH` | `raop_sink.Sonos-` | Start of the Sonos sink name |
| `SONOS_VOLUME` | `20` | Sonos volume in percent, set when casting starts |
| `DEFAULT_MODE` | `wiim` | Mode for a plain `wiim-cast on` |
| `SLAVE_IP` | empty | IP of a second WiiM to group with the first |
| `SLAVE_VOLUME` | empty | Volume (0-100) for the second WiiM; empty leaves it alone |
| `USE_SLAVE` | `1` | Set to `0` to skip grouping |
| `MASTER_IP` | empty | Fallback if the WiiM's IP can't be read from its sink name |
| `SKIP_STREAMS` | empty | Extended regex; streams with a matching application or media name aren't moved |
| `COMBINED` | `wiim_cast_all` | Name of the combined sink used by `all` |

The config file is sourced as bash, so only put settings you trust in it.

## How it works

AirPlay playback goes through PipeWire's RAOP sinks. `all` loads
`module-combine-sink` with latency compensation across the WiiM and Sonos sinks.
Grouping uses the WiiM's local HTTP API (`https://<ip>/httpapi.asp`). Certificate
checks are turned off for those calls.

The sink you were using before casting is saved in
`$XDG_RUNTIME_DIR/wiim-cast.prev-sink`.

## Troubleshooting

- **"Sink matching ... not found"**: check `pactl list short sinks`. If no
  `raop_sink` entries appear, run `avahi-browse -art` to see whether the speaker
  is advertising, and make sure your firewall allows mDNS (UDP 5353).
- **"Master ... unreachable"**: the WiiM's HTTP API didn't answer within 5 seconds.
- **Second WiiM doesn't join**: check that `SLAVE_IP` is still its address.

## License

Copyright (C) 2026 Steve Anness

Licensed under the GNU General Public License, version 3 or (at your option) any
later version. See [LICENSE](LICENSE). There is no warranty.
