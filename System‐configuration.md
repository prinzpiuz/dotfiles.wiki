# Workstation

Debian 13 (trixie), sway on Wayland, PipeWire audio. Tools are installed with `~/hm`; configs come from chezmoi branch `linux/debian13`.

## Applications
- Dotfiles: [chezmoi](https://github.com/twpayne/chezmoi)
- Notes: [Obsidian](https://obsidian.md/)
- Screenshot: grim + slurp (`$mod+Shift+p`, saved to `/tmp/ScreenShots`)
- Display Management: kanshi profiles (`~/.config/kanshi/config`); wdisplays for manual layouts (`$mod+o`)
- Power Management: TLP
- Audio: PipeWire + WirePlumber; `pipewire-pulse` serves apps that only speak PulseAudio
  - output / input switch menus: `$mod+a` / `$mod+z` (`~/bin/audio-*-menu.sh`)
  - Easy Effects: microphone noise reduction (RNNoise) for calls, equalizer for music (`make audio` in hm)
- Browsers
  - Firefox (release, not ESR) from Mozilla's APT repo, pinned above Debian (`make firefox` in hm)
  - Google Chrome from Google's APT repo (`make google-chrome` in hm)
- Shell: Fish ~~zsh~~ Became slow
	- moved to fish
		- wrapper: [oh my fish](https://github.com/oh-my-fish/oh-my-fish)
		- [fisher](https://github.com/jorgebucaran/fisher)
		- plugins
			* jorgebucaran/fisher
			* patrickf1/fzf.fish
			* meaningful-ooo/sponge
			* franciscolourenco/done
			* ilancosman/tide@v6
  ~~Note: To use work-related shell variables create extra rc file called `.extraZshRc` in the same folder and source it in `.zshrc`~~
  - font: [powerline fonts](https://github.com/powerline/fonts)
- font used in vs code is fir code
  - <https://github.com/tonsky/FiraCode/wiki/VS-Code-Instructions>
  - Also currently using [JetBrains Mono](https://packages.debian.org/bookworm/fonts-jetbrains-mono) everywhere
  - [font awesome 6](https://fontawesome.com/download)
    - installed by `make font-awesome-6` in hm (into `~/.local/share/fonts`, then `fc-cache`)
- Theme used in gtk: adw-gtk3-dark, Papirus icons
  - <https://github.com/lassekongo83/adw-gtk3>
  - native Wayland GTK apps read the theme from GSettings, so the sway config runs `gsettings set org.gnome.desktop.interface gtk-theme/icon-theme/color-scheme`; `~/.config/gtk-3.0/settings.ini` only covers XWayland apps
- Display manager: greetd with [nwg-hello](https://github.com/nwg-piotr/nwg-hello) (graphical, Debian wallpaper), tuigreet as fallback (`make greetd-setup` in hm)
  - greetd runs `/usr/local/bin/greetd-greeter`: nwg-hello inside a minimal sway session (`/etc/greetd/nwg-hello-sway.conf`); if sway or nwg-hello fails, it starts tuigreet instead
  - sway gives each screen its native resolution, so the login fills an external monitor (tuigreet alone ran in the text console, which uses one resolution for all screens)
  - style: `/etc/nwg-hello/nwg-hello.css`, background `/etc/nwg-hello/debian_logo4k.png`; sources in `hm/greetd/`
  - layout: login form on the right, no clock or date (`/etc/nwg-hello/nwg-hello-template.glade`, a copy of nwg-hello's built-in template, selected by `template-name` in `/etc/nwg-hello/nwg-hello.json`)
  - greeting "Free As In Freedom": `welcome` in `/etc/nwg-hello/en_US`
  - preview inside sway without logging out: `nwg-hello -t -d`
  - fallback reason: `sudo journalctl -b -u greetd | grep greetd-greeter`
  - manual way back to plain tuigreet: Ctrl+Alt+F2, log in, set `command = "tuigreet --time --remember --cmd sway"` in `/etc/greetd/config.toml`, then `sudo systemctl restart greetd`
- Boot menu: GRUB with `~/wallpapers/debian_logo4k.png` as background (`make grub-background` in hm, see set-up section below)
- window manager: sway
	- status bar (swaybar): [i3-status-rust](https://github.com/greshake/i3status-rust)
	  - [upower](https://packages.debian.org/bullseye/upower) for battery monitoring
	  - fonts can be added with Unicode also, [see this](https://github.com/greshake/i3status-rust/blob/master/doc/themes.md#available-icon-overrides)
	  - blocks and how to change them: see **Status bar (i3status-rs)** in the set-up section below
- Input method: [ibus](https://github.com/ibus/ibus)
	- Malayalam input method : [varnam project](https://varnamproject.github.io/#)
	- Emojis: [uni-emoji](https://github.com/salty-horse/ibus-uniemoji)
	  - also need
	    `sudo apt install python-levenshtein`  
	    `sudo apt install fonts-noto-color-emoji`
- Wallpaper: swaybg (`output * bg` in the sway config)
- Menu: fuzzel, with Papirus icons
  - `sudo apt install papirus-icon-theme`
- Clipboard history: [cliphist](https://github.com/sentriz/cliphist) with fuzzel as the picker (see set-up section below)
- File manager: [yazi](https://github.com/sxyazi/yazi) (`make yazi` in hm)
- Image viewer: [swayimg](https://github.com/artemsen/swayimg)
- File search [fzf](https://github.com/junegunn/fzf)
- Man pages [tldr](https://github.com/tldr-pages/tldr-python-client?ref=python-for-engineers)
- Terminal profiles collection [gogh](https://github.com/Gogh-Co/Gogh)
- Terminal [kitty](https://sw.kovidgoyal.net/kitty/)
  - make kitty available in all update-alternatives `x-terminal-emulator` (`make kitty` in hm does this)
    `sudo update-alternatives --install /usr/bin/x-terminal-emulator x-terminal-emulator /home/prinzpiuz/.local/kitty.app/bin/kitty 100`
  - setting theme in kitty
    `kitty +kitten themes`
  - enable image viewing in the terminal
    `kitty +kitten icat image.jpeg`
    `kitten icat image.jpeg`
- Notification-daemon [dunst](https://github.com/dunst-project/dunst)
- Polkit agent (password prompt for admin actions): [soteria](https://github.com/imvaskel/soteria), GTK4 (`make soteria` in hm)
  - Debian keeps the helper at `/usr/lib/polkit-1/polkit-agent-helper-1`, set as `helper_path` in `~/.config/soteria/config.toml`
- Keyring (Secret Service for VS Code, Chrome, git, gh): gnome-keyring
  - unlocked at login: `libpam-gnome-keyring` provides `pam_gnome_keyring.so`, which Debian's `/etc/pam.d/greetd` already calls
  - keyring password must stay equal to the login password (change it with `passwd` so PAM updates both)
- Idle, screensaver and lock: swayidle + [FlipClock](https://github.com/AlynxZhou/flipclock) + swaylock with the Debian wallpaper (FlipClock after 5 min idle, lock after 10, screen off after 15, no idle suspend; manual lock `$mod+9`); see set-up section below
- Disk Health, Checking [S.M.R.T](https://wiki.archlinux.org/title/S.M.A.R.T.)
- Finance Management
  - [Ledger-CLI](https://ledger-cli.org/)
  - [H-Ledger](https://hledger.org/)
  - Dashboard: [paisa](https://paisa.fyi/)
- Version Control
	- git
	- [git extras](https://github.com/tj/git-extras)
- Extra package managers
	- [Homebrew on Linux](https://docs.brew.sh/Homebrew-on-Linux)
- File changes monitoring:
	- inotify
	- [inotify-tools](https://github.com/inotify-tools/inotify-tools)
- Bluetooth:
	- [bluez](https://www.bluez.org/)
	- [bluetui](https://github.com/pythops/bluetui) (terminal manager)
	- headset battery level from BlueZ, shown by the i3status-rs `bluetooth` block; see set-up section below
	 - [Headset Inputs](https://wiki.archlinux.org/title/MPRIS#Bluetooth)
 - VPN:
	 - WireGuard through NetworkManager, for any provider's `.conf` (`wireguard-tools` in hm)
		 - import: `nmcli connection import type wireguard file <name>.conf`
		 - on/off: `nmcli connection up <name>` / `nmcli connection down <name>`, or nmtui
		 - status: `sudo wg show`
		 - no kill switch: traffic goes out unprotected if the tunnel drops
	 - Tailscale
		 - status in the bar: i3status-rs `vpn` block with the `tailscale` driver; see **Status bar (i3status-rs)** below
 - Password Manager
   - [BitWarden]( https://bitwarden.com/)
   - [BitWardenCLI](https://bitwarden.com/help/cli/#quick-start)
	   - standalone `bw` binary in `~/.local/bin` (`make bitwarden-cli` in hm; version and SHA-256 pinned)
	   - `go install github.com/omegion/ssh-manager@latest
		   - `bw-ssh-manager get --name personal_ssh --read-only --pretty --provider bw`
- Better Cat
	- bat https://github.com/sharkdp/bat
- Python
	- UV, https://docs.astral.sh/uv/
- System Backup
	- [Restic](https://github.com/restic/restic)
	- [ResticProfile](https://creativeprojects.github.io/resticprofile/)
## How To Set up

- <https://askubuntu.com/questions/148932/how-can-i-get-a-list-of-all-repositories-and-ppas-from-the-command-line-into-an>

- <https://superuser.com/questions/6338/how-do-you-track-which-packages-were-installed-on-ubuntu-linux/6932#6932>

- <https://superuser.com/questions/434939/match-a-line-until-a-but-without-the-when-parsing-a-file-with-a-regex>

- **chezmoi config (auto commit and push)**
	- the config template in the source folder must be named `.chezmoi.toml.tmpl`, with the leading dot. `chezmoi init` reads only that name and writes `~/.config/chezmoi/chezmoi.toml`. Without the dot chezmoi treats it as an ordinary dotfile and `chezmoi apply` writes it to `~/chezmoi.toml`, which nothing reads.
	- the template sets nvim for `edit`, `diff` and `merge`, `git.autoCommit = true` and `git.autoPush = true`, and relative paths in `chezmoi status`
	- on a new machine, and after changing the template: `chezmoi init` (with the source folder already present it only writes the config)
	- check: `chezmoi doctor | grep config-file` shows `~/.config/chezmoi/chezmoi.toml` found
	- `edit_and_apply <file>` (fish `functions/my_functions.fish`): `chezmoi edit` then `chezmoi apply`; with the config above the edit is committed and pushed. Auto commit covers only changes made through chezmoi commands (`edit`, `add`, `re-add`), not edits in the source folder with git.

- **After a fresh install: `make post-install`** (hm, `post-install.sh`)
	- order on a new machine: `make all` (or at least `make wm system-tools`), `chezmoi apply`, then `make post-install`; log out and back in afterwards, and reboot if the logind file was written
	- every step checks the current state first, so the script can be run again; it needs sudo
	- steps:

		| Step | What it sets | Why |
		|---|---|---|
		| locale | `LANG=en_IN.UTF-8` in `/etc/default/locale` (`update-locale`) | `en_IN` alone is ISO-8859-1; Wayland apps then cannot load the keyboard compose table (dead keys) |
		| groups | adds the user to `systemd-journal` and `docker` (skips missing groups) | `journalctl` without sudo; `docker` without sudo and for the i3status-rs docker block. The docker group is root-equivalent. |
		| lid | `/etc/systemd/logind.conf.d/lid.conf` (see Lid closing below) | no suspend when the lid closes |
		| security updates | `/etc/apt/apt.conf.d/20auto-upgrades` (daily list refresh and unattended-upgrade) and `52unattended-upgrades-security-only` | Debian's default also installs stable point-release updates (`label=Debian`); the 52 file clears the origin list with apt's `#clear` and allows only Debian-Security. No automatic reboot. |
		| personal folders | `~/projects/hobby`, `~/projects/Kodnkin`, `~/projects/work`, `~/Documents`, `~/Media`, `~/Notes` (no sudo; existing folders stay as they are) | same layout as the old machine; zsh makes `cd` aliases for the repos in `hobby` and `Kodnkin`, and git uses the work identity under `projects/work/Nuventure` |
		| hm targets | `tlp-setup`, `bat-setup`, `grub-background`, `greetd-setup` | the settings that already had their own targets |

	- security updates: package `unattended-upgrades` (hm `system-tools`); check the origins with `apt-config dump | grep -A3 Origins-Pattern`, test with `sudo unattended-upgrade --dry-run --debug`, logs in `/var/log/unattended-upgrades/`
	- if the login screen falls back to tuigreet: `sudo usermod -aG video _greetd` (not done by the script)

- **To set USB microphone as default one**

  - `wpctl set-default <id>`, or pick it in the `$mod+z` menu; WirePlumber remembers the choice
  - noise suppression: Easy Effects (see Audio above)

- **sources can be listed with this command**

  - `wpctl status` (details: `wpctl inspect <id>`)

- **Lid closing** (laptop used with the lid closed on an external monitor)

  - logind must not suspend on lid close. Without this, the laptop suspends once swayidle turns the monitor off (after 15 min idle): logind then sees no active external display, so the lid-closed state counts as undocked.
  - drop-in `/etc/systemd/logind.conf.d/lid.conf` (`/etc/systemd/logind.conf` stays as shipped):

    ```ini
    [Login]
    HandleLidSwitch=ignore
    HandleLidSwitchExternalPower=ignore
    HandleLidSwitchDocked=ignore
    ```

  - apply with a reboot; check with `systemd-analyze cat-config systemd/logind.conf | grep HandleLid`
  - the sway config disables the built-in keyboard while the lid is closed and enables it again when opened:

    ```
    set $laptop_kbd "1:1:AT_Translated_Set_2_keyboard"
    bindswitch --reload --locked lid:on input $laptop_kbd events disabled
    bindswitch --reload --locked lid:off input $laptop_kbd events enabled
    ```

  - find the keyboard identifier with `swaymsg -t get_inputs` (run inside sway)

- **external monitor**

  kanshi switches profiles automatically; edit `~/.config/kanshi/config`, re-detect with `$mod+Shift+d`

- **startup scripts**

  start up scripts are managed by `rc.local` executable in `/etc/rc.local`
  - create rc.local file
    `nano /etc/rc.local`
    sample script:

    ```shell
    #!/bin/sh -e
    
    # input auto start script here
    echo date -R >> /var/log/sys-start.log

    # to run as normal user
    su $USER -c `<path to script>`

    exit 0
    
    ```

  - make it executable
    `chmod +x /etc/rc.local`

  - enable script at startup
    `systemctl enable rc-local`

  - start rc.local service
    `systemctl start rc-local.service`
    
	

- **This wiki automatically pushed to wiki of [dotfiles](https://github.com/prinzpiuz/dotfiles)**
	- script used is [wiki_auto_push.sh](https://github.com/prinzpiuz/System-Scripts/blob/main/wiki_auto_push.sh)
	- And running on `rc.local`

- **GRUB menu background**
	- `make grub-background` in hm (also part of `make system-tools`); needs `~/wallpapers/` from chezmoi first
	- what it does:
		- copies `~/wallpapers/debian_logo4k.png` to `/boot/grub/debian_logo4k.png`, so GRUB does not read from the home folder
		- writes `/etc/default/grub.d/background.cfg` with `GRUB_BACKGROUND="/boot/grub/debian_logo4k.png"`; `/etc/default/grub` stays as shipped
		- runs `sudo update-grub`, then prints the `background_image` line from `/boot/grub/grub.cfg`
	- check: `update-grub` prints `Found background image: /boot/grub/debian_logo4k.png`; reboot to see it
	- GRUB stretches the 1920x1080 image to the screen; if the menu looks blurry, add `GRUB_GFXMODE=1366x768` to the same `.cfg` and run `sudo update-grub`
	- undo: `sudo rm /etc/default/grub.d/background.cfg && sudo update-grub`

- **Touchpad** (sway config, `input type:touchpad`, so no device name is needed on a new laptop)

    ```
    input type:touchpad {
        tap enabled
        tap_button_map lrm
        drag enabled
        dwt enabled
    }
    ```

	- tap with 1 finger = left click, 2 = right click, 3 = middle click (paste)
	- double-tap = double click (selects a word); triple-tap selects a line in most apps
	- tap, touch again and move = drag (selects text, moves windows)
	- `dwt`: the touchpad ignores touches while typing
	- check: `swaymsg -t get_inputs` shows `tap: enabled` for the touchpad
	- other options (not set): `natural_scroll`, `click_method clickfinger`, `drag_lock`, `pointer_accel`; see `man 5 sway-input`

- **Reload sway** (`Alt+Shift+r` or `Alt+Shift+c`)
	- runs `~/.config/sway/reload.sh`: checks the config with `sway -C`, then reloads and shows a "Config reloaded" notification
	- on config errors it does not reload (the running config stays) and shows the first errors in a critical notification
	- sway has no in-place restart like i3's `restart`; `reload` covers it

- **Notifications (dunst)**, config `~/.config/dunst/dunstrc` (reference: `man 5 dunst`)
	- look: near-black cards (`#111111`, slightly transparent), 1 px dark border, 10 px rounded corners, 6 px gaps; accent `#0088cc` (the sway focused-workspace colour) for progress bars; red border `#e05561` for critical
	- position: top-right of the monitor with keyboard focus (`follow = keyboard`), above full-screen windows (`layer = overlay`), at most 5 at once
	- text: `DejaVu Sans 10`, bold title then the message (`format = "<b>%s</b>\n%b"`)
	- timeouts: low 5 s, normal 8 s, critical stays until closed
	- icons: `icon_theme = "Papirus-Dark, Papirus"` with `enable_recursive_icon_lookup = true`; icons are looked up at `min_icon_size` (32). Papirus-Dark inherits breeze-dark, so Papirus must be listed too.
	- actions and links menu: `dmenu = fuzzel --dmenu`
	- removed when moving from i3: `geometry` (replaced by `width`, `height`, `offset`, `origin`), `transparency` (X11 only), the kora `icon_path` (theme not installed), dmenu
	- key bindings (sway config, on Super):

		| Keys | Action |
		|---|---|
		| Super+n | close the newest notification |
		| Super+Shift+n | close all |
		| Super+` | show the last closed one again |
		| Super+. | actions and links menu |
		| Super+m | do-not-disturb on/off |

	- test: `notify-send "Title" "Message"`, `notify-send -u critical ...`, `notify-send -h int:value:60 "Volume 60%"`; restart after editing: `systemctl --user restart dunst`

- **Launcher (fuzzel)**, config `~/.config/fuzzel/fuzzel.ini` (reference: `man 5 fuzzel.ini`); `Alt+d` opens it
	- same look as dunst: near-black panel, 1 px dark border, 10 px corners; blue `#0088cc` prompt `❯` and matched letters; selected row `#222222`
	- `DejaVu Sans 11`, Papirus icons, 8 rows, centred, `match-mode = fzf`, apps marked as terminal programs open in `kitty -e`
	- the same file styles the dmenu menus (dunst actions, `~/bin/audio-*-menu.sh`)
	- check: `fuzzel --check-config`

- **Clipboard history (cliphist + fuzzel)**
	- install: `make cliphist` in hm (part of the `wm` group); needs `wl-clipboard`
	- sway starts `wl-paste --watch cliphist store`, which saves every clipboard change, text and images, to `~/.cache/cliphist` (750 entries, items over 5 MB are skipped). The history is not tracked in chezmoi.
	- `Insert`: pick an entry in fuzzel, it is copied back to the clipboard; paste as usual. Apps no longer receive plain Insert; `Shift+Insert` (paste) still works.
	- `Super+Shift+v`: pick an entry to delete from the history
	- picker script: `~/.config/sway/clipboard.sh` (`pick` or `delete`). fuzzel shows only the preview (`--with-nth=2`) and returns the full `id<TAB>preview` line that `cliphist decode` needs. Esc leaves the clipboard unchanged.
	- images show with a thumbnail next to `[[ binary data 34 KiB png 1920x1080 ]]`; they are copied back unchanged. Thumbnails are made once per entry with `gdk-pixbuf-thumbnailer` (hm: `libgdk-pixbuf2.0-bin`), passed to fuzzel as entry icons (`\0icon\x1f<path>`), and kept in `~/.cache/cliphist/thumbs`; thumbnails of deleted entries are removed on the next open
	- wipe the whole history: `cliphist wipe`
	- passwords: copied passwords are saved too. wl-clipboard never marks clipboard data as sensitive (see `man wl-paste`, `CLIPBOARD_STATE`), so cliphist cannot skip them. Delete them with `Super+Shift+v`, or run `cliphist wipe`.
	- editors: Neovim uses `wl-copy`/`wl-paste` by itself (no `vim.g.clipboard` in the config, `clipboard=unnamedplus`); check with `:checkhealth provider`. VS Code and Zed use the system clipboard, so their copies are recorded too.
	- removing CopyQ: `sudo apt purge copyq`, then delete `~/.config/copyq` (its old history is in there)

- **Screensaver and lock screen**
	- idle stages (swayidle, sway config):

		| Idle time | Action |
		|---|---|
		| 15 min | FlipClock full screen. The first key press or mouse movement closes it and shows the lock screen (swaylock). |
		| 30 min | screens off (`output * power off`) and swaylock locks; any input turns the screens on |
		| never | suspend: no idle suspend, so restic backups keep running; `before-sleep` locks only on a manual suspend |

	- lock screen: `swaylock -f -i ~/wallpapers/debian_logo4k.png -s fill -c 000000`; `-i` applies the image to every output and `-s fill` scales it to cover each one, external monitors included. Manual lock: `$mod+9`, or `l` in the system menu.
	- screensaver now: `$mod+Shift+9` runs `~/.config/sway/screensaver.sh`: FlipClock at once; the first key press or mouse movement after it shows the lock screen and closes the clock. A second, short-lived swayidle (`timeout 1 true resume ...`) notices that input; the 1 s stops the key press itself from locking. The desktop is unlocked behind the clock until then (notifications still show), so use `$mod+9` when leaving the laptop in a shared place. Does nothing if FlipClock is already running.
	- FlipClock (gluqlo is X11 only): `make flipclock` in hm (part of `wm`) builds tag `v2.10.0` with meson (`libsdl2-dev`, `libsdl2-ttf-dev`, `meson`, `ninja-build`) and installs it to `/usr/local`
		- runs under Wayland with `SDL_VIDEODRIVER=wayland`
		- on Linux it does not quit on input by itself (that is only in its Windows screensaver mode), so swayidle's `resume` runs `pkill -x flipclock; swaylock ...`
		- why the lock comes after the clock and not under it: a locked session shows only the lock screen, so no window, the clock included, can show on top of swaylock. Until the first input or the 30 min lock, the session is unlocked behind the clock; notifications (dunst, overlay layer) still show on top of it.
		- patched build: on Linux FlipClock always calls `SDL_DisableScreenSaver()`, which on Wayland is an idle inhibitor. sway then reports activity as soon as the clock starts: swayidle runs `resume` at once, real input later does nothing (only `Esc` or `q` closed the clock), and the later timeouts never come. The hm target removes that one call with `sed` before the build (and fails if the line has changed); sway starts it with `SDL_VIDEO_ALLOW_SCREENSAVER=1` so SDL does not add its own inhibitor. swayidle 1.8 has no option to ignore inhibitors.
		- runs in the background (`flipclock &` in the swayidle line): swayidle is started with `-w`, which makes it wait for each command to finish, and while it waits it does not react to input. With the clock in the foreground, input did nothing; `Esc` closed the clock, and only then did swayidle run the late `resume` and show the lock screen.
		- check: while the clock runs, `swaymsg -t get_tree` shows `"idle_inhibitors": {"user": "none", "application": "none"}` for `app_id` `flipclock`
		- look: `~/.config/flipclock.conf` (chezmoi): black background, `#161616` cards, light grey digits, 12-hour (`ampm = true`). Other options (`ampm`, `show_second`, `font`, `text_scale`, `card_scale`): see `dists/flipclock.conf` in its source
		- preview: `SDL_VIDEODRIVER=wayland flipclock`
		- with several monitors, Wayland does not let FlipClock choose the output for its windows; check how it behaves with the external monitor
	- after changing the swayidle line, log in again (sway starts swayidle only at login), or restart it: `pkill -x swayidle`, then `swaymsg exec "swayidle -w ..."` with the line from the sway config

- **UI font: Inter** (everywhere except code)
	- package `fonts-inter-variable` (hm `fonts`); its family name is `Inter Variable`. `~/.config/fontconfig/fonts.conf` maps `Inter` to it, so every config says `Inter`.
	- fontconfig `sans-serif` and `system-ui` prefer Inter: Chrome, Firefox and the VS Code menus use it. `monospace` is not changed.
	- set in: gsettings `font-name 'Inter 10'` and `gtk-3.0/settings.ini` (GTK), qt5ct general font `Inter,10`, dunst `Inter 10`, fuzzel `Inter:size=11`, sway window titles `pango:Inter 10`
	- not changed: the sway bar (monospace, so numbers do not change width), kitty and Neovim (FiraCode Nerd Font 10), VS Code editor and terminal (FiraCode Nerd Font 13)
	- check: `fc-match sans-serif` prints `InterVariable.ttf: "Inter Variable"`. Chrome and Qt apps pick it up after a new login.

- **Dark theme for dialogs and GTK apps** (file choosers, upload dialogs, GTK3 and GTK4 apps)
	- theme: adw-gtk3-dark, installed by `make adw-gtk3` in hm (part of `wm`): release `v6.5`, checked against its SHA-256, unpacked to `~/.local/share/themes`
	- file dialogs: Chrome, Firefox, VS Code and other Electron apps ask the desktop portal for a file chooser; `xdg-desktop-portal-gtk` draws it with GTK3, so it uses this theme
	- colours: `~/.config/gtk-3.0/gtk.css` (GTK3, adw-gtk3) and `~/.config/gtk-4.0/gtk.css` (GTK4, libadwaita) set the same named colours as dunst and fuzzel: `window_bg_color` `#111111`, `view_bg_color` `#0d0d0d`, header bar and sidebar `#161616`, popovers and cards `#1a1a1a`, text `#e6e6e6`, accent `#0088cc`, destructive and error `#e05561`. Remove a line to get the theme's own colour back.
	- settings (sway `exec_always gsettings set ...`, read by native Wayland GTK apps): `gtk-theme 'adw-gtk3-dark'`, `color-scheme 'prefer-dark'`, `icon-theme 'Papirus'`, `font-name 'Inter 10'`; file chooser `sort-directories-first true` (GTK3 `org.gtk.Settings.FileChooser`, GTK4 `org.gtk.gtk4.Settings.FileChooser`)
	- `~/.config/gtk-3.0/settings.ini` (XWayland GTK apps): same theme and font; the old `gtk-xft-dpi=147456` (144 dpi, from the 4K monitor under i3) is removed, because sway scales per output
	- sway floats file and other dialogs in the centre at 900x600: the portal chooser (`app_id="xdg-desktop-portal-gtk"`, opens without a parent window, so sway would tile it), windows titled Save As / Save Image / Save File / Open File / Select File, and X11 dialogs (`window_type`, `window_role`)
	- after changing the CSS: `systemctl --user restart xdg-desktop-portal-gtk` for file dialogs; reopen other apps
	- test a file dialog: `gdbus call --session --dest org.freedesktop.portal.Desktop --object-path /org/freedesktop/portal/desktop --method org.freedesktop.portal.FileChooser.OpenFile "" "Test" "{}"`
	- other options: more named colours (`gtk.css` of the theme lists them: `headerbar_*`, `sidebar_*`, `card_*`, `popover_*`, `dialog_*`, `destructive_*`, `success_*`, `warning_*`, `error_*`); icon theme (Papirus-Dark, Adwaita); cursor theme and size (`cursor-theme`, `cursor-size` in gsettings, plus `seat * xcursor_theme` in sway); file chooser `show-hidden`, `location-mode`, `show-size-column`, `clock-format`; bookmarks in `~/.config/gtk-3.0/bookmarks`
	- Qt5 apps (VLC): qt5ct (hm `wm` group), enabled by `export QT_QPA_PLATFORMTHEME=qt5ct` in `~/.profile` (chezmoi). greetd sources `~/.profile` before it starts sway (`source_profile`, default true), so every app sway starts gets it; log in again after changing it.
		- `~/.config/qt5ct/qt5ct.conf`: style Fusion, `custom_palette=true` with `colors/minimal-dark.conf`, icons Papirus-Dark, fonts DejaVu Sans / DejaVu Sans Mono 10, `standard_dialogs=gtk3` (Qt file dialogs use the dark GTK chooser)
		- `colors/minimal-dark.conf`: the same palette as GTK (window `#111111`, lists `#0d0d0d`, text `#e6e6e6`, highlight `#0088cc`); 21 colours in Qt palette-role order (WindowText, Button, Light, Midlight, Dark, Mid, Text, BrightText, ButtonText, Base, Window, Shadow, Highlight, HighlightedText, Link, LinkVisited, AlternateBase, NoRole, ToolTipBase, ToolTipText, PlaceholderText), each `#AARRGGBB`
		- the `qt5ct` program edits the same files (GUI); run `chezmoi re-add` afterwards
		- why not `QT_QPA_PLATFORMTHEME=gtk3`: with Qt5 it only takes the font and file dialog from GTK, not the colours (tested with VLC)
		- Qt6 apps: none installed now; they would need `qt6ct` with the same colour file and `QT_QPA_PLATFORMTHEME=qt6ct`

- **Scratchpad windows: IPython calculator and yazi** (floating over the current window)
	- one script for both: `~/.config/sway/scratchpad.sh <app_id> <title> <command>`. If a window with that `app_id` exists, it runs `scratchpad show` (shows it, or hides it if it is already shown); if not, it starts `kitty --class <app_id> <command>`. A sway `for_window` rule for the `app_id` floats it, sizes it in percent of the output (`ppt`), centres it and moves it to the scratchpad.
	- windows are matched by `app_id`, not by title, because the shell, IPython and yazi change the title
	- each window is its own kitty process (no `--single-instance`), with background `#161616` and 10 px padding so it stands out over a black terminal
	- nothing starts at login; the first key press starts the program (about 1 s)

		| Keys | Window | Size | Close |
		|---|---|---|---|
		| Alt+p | IPython (`app_id` `scratchpad-ipython`) | 55% x 45% | `exit` or Ctrl+D |
		| Alt+f | yazi (`app_id` `scratchpad-yazi`) | 75% x 70% | `q` |
		| Alt+Shift+f | full screen toggle (moved from Alt+f) | | |

	- after a close, the next key press starts a fresh program; while it is only hidden, IPython variables and the yazi folder stay
	- IPython: `make ipython` in hm (`uv tool`, part of the `python` group). Profile in `~/.ipython/profile_default` (chezmoi):
		- `ipython_config.py`: no banner, no exit question, `linux` colours (for a dark background)
		- `startup/00-calc.py`: standard library only; `from math import *` (`sqrt`, `pi`, `log`, `factorial`, ...), `cmath`, `statistics` (`mean`, `median`, `stdev`), `Fraction`, `Decimal`, `random`, `datetime as dt`
		- own functions: add another file to `startup/`, for example `10-mine.py`; IPython runs them in name order
		- extra packages (not installed): `uv tool install ipython --with numpy --with sympy`
	- yazi: `make yazi` in hm (`rust-tools`). Files that yazi opens in a terminal program (nvim) open inside the floating window; images, PDFs and other GUI apps open as normal windows.
	- cost: about 130-150 MB of memory per window while it runs (kitty plus the program, measured as PSS), no CPU while idle or hidden. Close it to free the memory.

- **Bluetooth headset and battery level**
	- manager: `bluetui` (hm, `desktop-apps`); pair, trust and connect there. A trusted device reconnects when it is switched on.
	- the i3status-rs `bluetooth` block shows the battery level that BlueZ reports (`$percentage`); right-click the block to connect or disconnect
	- how the level gets there: the headset (Sennheiser ACCENTUM Plus) sends its battery level over HFP (the hands-free profile). PipeWire (WirePlumber's `spa.bluez5` module) reads it and registers it with BlueZ as a battery provider. BlueZ then adds `org.bluez.Battery1` to the device. No BlueZ experimental flag is needed (BlueZ 5.82, PipeWire 1.4.2).
	- the headset also lists a GATT Battery Service, but that only works over a Bluetooth LE link. On the normal (classic) link, reading it fails with `Not connected`.
	- check: `bluetoothctl info <MAC>` shows a `Battery Percentage` line, and `upower -e` lists `headset_dev_<MAC>`
	- if the level is missing while the headset is connected: reconnect the headset. Once, the level did not appear for a whole session; the cause is not known.
	- debug: turn on PipeWire Bluetooth debug logs, reconnect, then look for the battery lines:

		```sh
		systemctl --user set-environment WIREPLUMBER_DEBUG='spa.bluez5*:4'
		systemctl --user restart wireplumber
		journalctl --user -u wireplumber -b --since "-5min" | grep -iE "battery|IPHONEACCEV|XEVENT|XAPL"
		systemctl --user unset-environment WIREPLUMBER_DEBUG
		systemctl --user restart wireplumber
		```

		Expected when it works: `process_hfp_hf_indicator: battery level: 80%`, `Registered Battery Provider`, `Created virtual battery for <MAC>`.
	- the headset MAC is in chezmoi `.chezmoidata.toml` (`headphones_mac`); the i3status-rs config and the fish `bt` abbr are templates that read it

- **Status bar (i3status-rs)**
	- config: chezmoi `private_dot_config/i3status-rust/config.toml.tmpl` (template: it reads `headphones_mac`). sway starts it from the `bar` section of the sway config.
	- after a change: `chezmoi apply ~/.config/i3status-rust/config.toml`, then `pkill -USR2 -x i3status-rs` to reload the bar without restarting sway
	- test a config before applying: `chezmoi cat ~/.config/i3status-rust/config.toml > /tmp/bar.toml`, then `timeout 8 i3status-rs /tmp/bar.toml` prints the bar as JSON, one line per update
	- blocks, left to right:

		| Block | Shows | Notes |
		|---|---|---|
		| `packages` | apt updates | hidden when up to date; checks every 30 min |
		| `docker` | running/total containers | needs the `docker` group |
		| `music` | MPRIS player, title, play/next | `mpris-proxy` also lists the headset as a player |
		| `disk_space` | free space | right-click to refresh |
		| `memory` | used % | click for swap |
		| `cpu` | load bar and % | click for frequency |
		| `temperature` | max CPU temp | chip `*-isa-*` (coretemp) |
		| `bluetooth` | headset icon and battery % | see **Bluetooth headset and battery level** |
		| `sound` (output) | icon per sink, volume | icons are mapped by sink `node.name` |
		| `sound` (source) | microphone | |
		| `net` Ethernet | download speed | device regex `^(en[ops]\|eth)` |
		| `net` Wi-Fi | SSID / signal | device regex `^wl` |
		| `vpn` (Tailscale) | closed lock `TS` (good colour) when connected, open lock `TS` (warning colour) when not | |
		| `time` | date and time | |
		| `battery` | laptop battery % | UPower `DisplayDevice` |

	- sound icons: list sinks with `wpctl status`, get the name with `wpctl inspect <id>` (`node.name`). PipeWire names Bluetooth sinks `bluez_output.<MAC>.<n>`.
	- laptop battery %: the ThinkPad charge threshold makes UPower report `pending-charge`. i3status-rs maps that to `NotCharging`, whose default format hides the %. The config sets `not_charging_format` to show it.
	- Tailscale block: it runs `tailscale status --json` every 10 s. Left-click runs `tailscale up` / `tailscale down`, which needs `sudo tailscale set --operator=$USER` (not set now, so the click fails and changes nothing).
	- Tailscale icons: the built-in disconnected icon is `net_wired`, which this config overrides to the Ethernet icon. So the config writes its own glyphs: `\uf023` (lock) and `\uf3c1` (open lock), from Font Awesome 6 Solid.
	- removed (2026-12): USB Ethernet `net` block (no adapter, showed `×`), `uptime`, and a VPN traffic `net` block (not needed).

- **Migrating data from the old machine (rsync over SSH)**
	- rsync is in hm `system-tools`. It is better than scp here: an interrupted copy continues when the same command runs again, `--dry-run` shows what would be copied, `--exclude` skips caches, and `-a` keeps permissions, timestamps and symlinks.
	- prerequisites: both machines on the same network (an Ethernet cable is much faster than 2.4 GHz Wi-Fi); the old machine runs an SSH server (`sudo apt install openssh-server`, check with `systemctl status ssh`); its address from `ip -4 addr`
	- run everything on the new machine. Set the old machine once per shell (fish):

		```fish
		set OLD user@192.168.1.10   # user and IP address of the old machine
		```

	- folders (the source path ends with `/`: copy the contents into the target folder, not the folder itself into it):

		```fish
		set RS rsync -aHAX --info=progress2 --partial \
		    --exclude node_modules --exclude .venv --exclude __pycache__ --exclude .cache

		$RS --dry-run $OLD:projects/hobby/    ~/projects/hobby/
		$RS $OLD:projects/hobby/    ~/projects/hobby/
		$RS $OLD:projects/Kodnkin/  ~/projects/Kodnkin/
		$RS $OLD:Documents/         ~/Documents/
		$RS $OLD:Pictures/          ~/Pictures/   # use the real folder name of the images folder
		```

	- `-a` permissions, timestamps, symlinks; `-H` hard links; `-A` ACLs; `-X` extended attributes; `--partial` keeps a half-copied file so the next run continues it
	- run the dry run first for each folder; if a copy stops, run the same line again
	- no `--delete`: it would remove files on the new machine that are not on the old one
	- check: run the same line with `--dry-run` again; it lists no files when both sides are the same
	- Python virtual environments (`.venv`) are not copied: they contain absolute paths and the old Python version. Make them again in each project (`uv sync` or `python3 -m venv .venv`).

- **Obsidian vault**
	- everything that belongs to a vault is inside its folder: the notes, and `.obsidian/` with the settings, hotkeys, appearance, themes, CSS snippets and community plugins (`.obsidian/plugins/<id>/`: code `main.js` and settings `data.json`). Copying the vault folder with rsync moves all of it.
	- outside the vault: `~/.config/obsidian/obsidian.json` (list of known vaults) and window state. Not needed; open the copied folder once with "Open folder as vault".
	- the Vim Motions plugin reads its Neovim config from `~/.config/obsidian/` (chezmoi `private_obsidian/obsidian-nvim-init.lua`). The file header says `nvim-init.lua`, the chezmoi file name is `obsidian-nvim-init.lua`: check the path in the plugin settings after the move.
	- steps:
		1. on the old machine: run a last Remotely Save sync, then quit Obsidian, so nothing changes during the copy
		2. vault on the old machine: `~/prinzpiuz-notes/prinzpiuz-notes/` (the folder that contains `.obsidian`; check with `ls -a`). Its contents go straight into `~/Notes`, without the two `prinzpiuz-notes` levels.
		3. on the new machine: install Obsidian (`make obsidian` prints the download; `sudo dpkg -i <file>.deb`)
		4. copy the vault, `.obsidian` and `.git` included; `-a` keeps the modification times, which Remotely Save compares:

			```fish
			rsync -aHAX --info=progress2 --partial --dry-run $OLD:prinzpiuz-notes/prinzpiuz-notes/ ~/Notes/
			rsync -aHAX --info=progress2 --partial $OLD:prinzpiuz-notes/prinzpiuz-notes/ ~/Notes/
			```

		5. open Obsidian, "Open folder as vault", select `~/Notes`, allow community plugins when asked
		6. check: Settings, Community plugins lists the same plugins, enabled; the theme and hotkeys are the same
		7. Remotely Save: its record of the last sync is stored in the Obsidian app data, not in the vault, so the first sync on the new machine compares all files again. Check its sync preview or log before the first full sync. Its settings, including the remote login, are in `.obsidian/plugins/remotely-save/data.json`: keep that file out of git and public places.
	- paisa and ledger: `PAISA_CONFIG` and `LEDGER` in fish `conf.d/env.fish` point to `~/Notes/Notes/Finance/paisa/` (the old `dot_zshrc` still has the old path)

- **Backups (restic + resticprofile to druv)**
	- what: restic backups of this laptop to the homelab server druv, repository `sftp:druv:/mnt/system_backup/E470` (restic format version 2, compressed, encrypted). resticprofile runs restic as root from systemd timers. Config: chezmoi `~/.config/resticprofile/`.
	- profiles (one repository; snapshots carry the tag `system` or `notes`, so files in both are stored once):

		| Profile | Backs up | When | Retention / check |
		|---|---|---|---|
		| `system` | `/` and `/boot/efi` | daily 03:00 | keep within 2d, 7 daily, 4 weekly, 12 monthly, 2 yearly (forget after each backup, only this host's `system` snapshots); prune Sun 04:00; structure check Sun 05:00 |
		| `notes` | `~/Notes` | every 6 h (00, 06, 12, 18) | keep within 2d, 30 daily, 8 weekly, 12 monthly |
		| `data-check` | reads a random 5% of the stored data | 1st of each month 06:00 | |
		| Backrest on druv | full data read on druv's own disk | 15th of each month 02:00 | check only, no prune or forget |

	- `/boot/efi` is a separate vfat file system, so `one-file-system` skips it unless it is a source of its own. `/boot` and `/etc/fstab` are backed up (needed for a full restore).
	- excludes (`exclude_files_list.txt`): system folders, caches, `node_modules`, `.venv`, `__pycache__`, `target`, `.dart_tool`, `.gradle`, `.mypy_cache`, `.ruff_cache`, `.pytest_cache`, `.ipynb_checkpoints`, Frappe `public/dist` and `logs`, and the Flutter `build` folders of the current projects. Any folder with `pyvenv.cfg` (a Python virtualenv) is skipped by `exclude-if-present`. `build` and `vendor` are not excluded by name, because some projects use them for source (`earth/apps/vendor`, frappe `core/workspace/build`, git branches `build/...`). A new Flutter project needs its own `build` line.
	- missed runs: every timer has `Persistent=true`, so a run missed while the laptop was off starts at the next boot, after `network-online.target`. The lid switch is ignored and swayidle never suspends, so the 03:00 run happens with the lid closed.
	- failure: `notify-fail.sh` (resticprofile `run-after-fail`) shows a critical dunst notification and writes a journal line. Output of scheduled runs: `journalctl -u 'resticprofile-*'`
	- **LAN or Tailscale route**: restic connects with `ssh -F ~/.config/resticprofile/ssh_config druv -s sftp`. Its `ProxyCommand` `druv-connect.sh` tries druv's LAN address for 2 s and uses it when port 22 answers; otherwise it uses druv's Tailscale address. The route taken is printed (`druv-connect: LAN ...`).
		- addresses are in `~/.config/resticprofile/druv.env`. chezmoi creates it only when it is missing and never overwrites it. After moving house (new router, new LAN address of druv) edit only this file:

			```
			DRUV_LAN_IP=192.168.2.154      # empty = always Tailscale
			DRUV_TAILSCALE_IP=100.83.118.50
			DRUV_SSH_PORT=22
			```

		- the script reads only these three keys; it does not run the file (root runs the script and the file is user-writable)
		- `HostKeyAlias druv`: both routes must show druv's host key. On a foreign network, a device that uses the same LAN address fails the host key check and gets nothing.
		- away from home without Tailscale the run fails (notification); the next run tries again. After a boot away from home, a catch-up run can start before Tailscale is connected and fail the same way.
	- setup on a new install (hm, needs sudo; run in a terminal):
		1. `make -C ~/hm backup` (restic, resticprofile to `/usr/local/bin`, socat, libnotify-bin) and `chezmoi apply`
		2. `make -C ~/hm restic-druv-ssh`: root key `/root/.ssh/restic_druv`; on druv it is allowed only to run `sftp-server` (`restrict,command=...` in `authorized_keys`); copies druv's host key from your `known_hosts` to root's; test lists `/mnt/system_backup`
		3. `make -C ~/hm restic-druv-init`: root-only password file `/etc/resticprofile/druv-E470.password` (random) and the repository. Skipped when it already exists. Save the password in Bitwarden (`sudo cat` the file): without it the backups cannot be read.
		4. `rp_notes_run`, `rp_dry_run`, `rp_run` (first system backup: 25 GB read, 16.4 GB stored, 25 min over the LAN)
		5. `rp_schedule`, check with `systemctl list-timers 'resticprofile*'`
	- the SFTP-only key can still read and delete all files of the `druv` user over SFTP (a chroot needs an `sshd_config` change on druv; pruning from the laptop needs delete). The offsite B2 copy is the protection against a compromised laptop deleting the backups.
	- fish aliases (`conf.d/abbr.fish`): `restic_repo_ls` (snapshots), `restic_stats`, `restic_repo_unlock`, `rp_dry_run`, `rp_run`, `rp_notes_run`, `rp_schedule`, `rp_remove_schedule`, `rp_schedule_status`
	- restore only the notes (also on a new machine; it needs the password from Bitwarden and SSH access to druv). restic downloads only the data of those files, plus the small index and snapshot list:

		```
		restic -r sftp:druv@druv:/mnt/system_backup/E470 snapshots --tag notes
		restic -r sftp:druv@druv:/mnt/system_backup/E470 restore latest --tag notes --target ~/restore
		```

	- Backrest on druv (Docker `garethgeorge/backrest:v1.14.1`, UI port 9898, `/mnt/system_backup` mounted at `/repos`): repository `E470` at `/repos/E470`, only for the monthly full data check on druv's own disk. Prune is disabled there: the laptop does forget and prune, and two places with different rules would delete each other's snapshots.

## Issues faced

- sound issue in ThinkPad E14 gen 2
  - <https://askubuntu.com/questions/1243369/sound-card-not-detected-ubuntu-20-04-sof-audio-pci>

## Removed and obsolete packages

Decisions taken while moving from Debian 11 + i3 + PulseAudio to Debian 13 + sway + PipeWire. "None" means nothing replaces it.

| Software | Removed reason | Alternative used |
|---|---|---|
| i3 | X11 only; the desktop moved to Wayland | sway |
| i3status | i3's own bar | i3status-rust in swaybar |
| i3-nagbar | X11 only | swaynag (comes with sway) |
| LightDM, lightdm-gtk-greeter, slick-greeter | X11 display manager | greetd + tuigreet |
| feh | X11 wallpaper setter | swaybg (`output * bg` in the sway config) |
| picom | not needed: sway composites windows itself | none |
| xrandr scripts (`display.sh`, `laptop.sh`, `redetect.sh`), autorandr, arandr | X11 only | kanshi profiles, wdisplays |
| xscreensaver + gluqlo, betterlockscreen / i3lock, xautolock, xss-lock | X11 only | swayidle + FlipClock (screensaver) + swaylock (lock, Debian wallpaper) |
| maim | X11 only | grim + slurp |
| rofi + greenclip | X11 only | fuzzel, cliphist |
| autokey | X11 only, does not work on Wayland | none |
| libxcb-\*-dev, libxkbcommon-x11-dev, libpam0g-dev, libev-dev | only built i3lock-color and gluqlo | none (libsdl2-dev and libsdl2-ttf-dev are back, for FlipClock) |
| PulseAudio, pulseaudio-module-bluetooth, pavucontrol | replaced by PipeWire | pipewire-audio, WirePlumber, `~/bin/audio-*-menu.sh` (`$mod+a` / `$mod+z`) |
| NoiseTorch | built for PulseAudio; last release June 2022 | Easy Effects (RNNoise noise reduction) |
| Bluetooth_Headset_Battery_Level (pybluez) | pybluez is unmaintained and needed a workaround to install | BlueZ battery level in the i3status-rs `bluetooth` block |
| CopyQ | Qt app that ran through XWayland (limited native Wayland support); did not match the dunst/fuzzel look | cliphist + fuzzel (`Insert`) |
| kdenlive | not used any more | None |
| KDE Connect | not needed | none |
| fam, qt5-qmltooling-plugins, phonon4qt5-backend-gstreamer, voikko-fi, hspell | old KDE Connect extras; fam is not in Debian 13 and broke `make desktop-apps` | none |
| fonts-font-awesome | Debian ships Font Awesome 4.7; the bar icons need version 6 | font-awesome-6 (`make font-awesome-6`) |
| arc-theme | only package that pulled in GTK2 | adw-gtk3-dark |
| dconf-cli | not needed | `gsettings` from libglib2.0-bin |
| lxpolkit | replaced by a modern, minimal agent | soteria (GTK4) |
| network-manager-gnome (nm-applet) | not used; no tray applet | nmcli, nmtui |
| thunar, thunar-archive-plugin, tumbler | replaced by a terminal file manager | yazi |
| eog | GNOME image viewer | swayimg |
| python3-pip | uv handles Python tools | uv |
| pyenv | uv manages Python versions | uv |
| Python 2.7, Python 3.7–3.14 built into `/usr/local`, `/opt/Python-3.7.13` | gone from Debian or replaced | uv |
| openjdk-11, openjdk-17 | not in Debian 13 | decide during the Flutter setup (Debian 13 has openjdk-21) |
| Firefox ESR | wanted the release version | Firefox from Mozilla's APT repo |
| Mullvad VPN app | not needed | WireGuard through NetworkManager (wireguard-tools) |
| openvpn3 | not needed | WireGuard through NetworkManager |
| Bitwarden desktop | not needed | Bitwarden CLI |
| Bitwarden CLI from npm (`@bitwarden/cli`) | needed Node.js and a global npm install | standalone `bw` binary (`make bitwarden-cli`, version and SHA-256 pinned) |
| Stripe CLI | not needed | none |
| MySQL client | not needed | none |
| solaar | not needed | none |
| neofetch | not in Debian 13 | fastfetch |
| thermald | little benefit on the E470: the firmware already manages heat | none |
| power-profiles-daemon | conflicts with TLP; removed when TLP is installed | TLP (`make tlp-setup`, charge thresholds 75/80) |
| ClamAV (clamav, clamav-daemon, clamav-freshclam) | no on-access or scheduled scans; clamd used about 1 GB RAM; little value on a single-user desktop | none |
| librespeed-cli | no longer needed | none |
| Spotify (hm target) | no longer needed in hm | none |
| `startup_run.sh` (`~/bin`) | only created `/tmp/ScreenShots` | `mkdir -p` in the sway screenshot binding |
| docker-compose v1 (`/usr/local/bin`) | replaced upstream | Docker Compose plugin |
| exfat-utils | not in Debian 13 | exfatprogs |
| software-properties-common, apt-transport-https | not needed: apt has HTTPS support built in | apt |
| appimagelauncher | not in Debian; AppImages run without it | none |
