# uppers

`up`, jacked into the mainframe.

![uppers mid-run](screenshot.jpg)

`up` is a plain one-word updater for Linux Mint / Ubuntu. It runs apt update, upgrade (including new kernels), autoremove and clean, then updates and prunes Flatpaks (system and user). If a newer kernel is waiting, it sets the standard restart-required flag. **`uppers`** runs that same `up`, completely unchanged, and puts on a show while it works:

- a boot sequence that looks like kernel messages, then the normal sudo prompt
- full-screen digital rain, and the terminal window goes full screen for it (X11, via `wmctrl`)
- a console that lights up each step as `up` really runs it (read from the process tree)
- live counters, a progress bar, and the real output "decrypting" as it streams in
- a session report, then up's own ending line decrypting from noise
- if the updates need a restart, it lists why and offers `reboot now? [y/N]` with an abortable countdown

## Install

```bash
sudo install -m 755 up /usr/local/bin/up
install -m 755 uppers ~/.local/bin/uppers
```

Needs Python 3 and a UTF-8, 256-color terminal. `wmctrl` is optional (for the auto full screen). The restart check in `up` expects the standard `-generic` kernel; on other kernels (lowlatency, cloud, etc.) it can ask for a restart you don't need.

## Use

```bash
uppers                  # the real update, with the light show
uppers --demo           # the whole show with a fake update; changes nothing
uppers --no-fullscreen  # keep the window its current size
uppers --plain          # just run up
```

When it's not on a terminal, or run as root, `uppers` quietly runs plain `up`. The full output of the last run is saved to `~/.cache/uppers/last.log`.

## License

[MIT](LICENSE). Use it, change it, share it.
