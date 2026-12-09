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
- Display manager: greetd with tuigreet (`make greetd-setup` in hm)
- video editing : [kdenlive](https://kdenlive.org/en/)
- window manager: sway
	- status bar (swaybar): [i3-status-rust](https://github.com/greshake/i3status-rust)
	  - [upower](https://packages.debian.org/bullseye/upower) for battery monitoring
	  - fonts can be added with Unicode also, [see this](https://github.com/greshake/i3status-rust/blob/master/doc/themes.md#available-icon-overrides)
- Input method: [ibus](https://github.com/ibus/ibus)
	- Malayalam input method : [varnam project](https://varnamproject.github.io/#)
	- Emojis: [uni-emoji](https://github.com/salty-horse/ibus-uniemoji)
	  - also need
	    `sudo apt install python-levenshtein`  
	    `sudo apt install fonts-noto-color-emoji`
- Wallpaper: swaybg (`output * bg` in the sway config)
- Menu: fuzzel, with Papirus icons
  - `sudo apt install papirus-icon-theme`
- Speed test: [librespeed](https://github.com/librespeed/speedtest-cli)
- Clipboard utility: copyq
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
- Idle and lock: swayidle + swaylock (lock after 5 min idle, screen off after 10, lock before sleep; manual lock `$mod+9`)
- Antivirus [clamAV](https://www.clamav.net/)
  - [Documentation](https://docs.clamav.net/)
  - [Archwiki](https://wiki.archlinux.org/title/ClamAV)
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
- Bluetooth Battery:
	- [Bluetooth_Headset_Battery_Level](https://github.com/TheWeirdDev/Bluetooth_Headset_Battery_Level)
	- Dependant packages:
		- [bluez](https://www.bluez.org/)
		- pybluez
		see set-up section below also
	 - [Headset Inputs](https://wiki.archlinux.org/title/MPRIS#Bluetooth)
 - VPN:
	 - WireGuard through NetworkManager, for any provider's `.conf` (`wireguard-tools` in hm)
		 - import: `nmcli connection import type wireguard file <name>.conf`
		 - on/off: `nmcli connection up <name>` / `nmcli connection down <name>`, or nmtui
		 - status: `sudo wg show`
		 - no kill switch: traffic goes out unprotected if the tunnel drops
	 - Tailscale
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

- **To set USB microphone as default one**

  - `wpctl set-default <id>`, or pick it in the `$mod+z` menu; WirePlumber remembers the choice
  - Noise Suppressor used is [NoiseTorch](https://github.com/noisetorch/NoiseTorch)

- **sources can be listed with this command**

  - `wpctl status` (details: `wpctl inspect <id>`)

- **Lid closing**

  - `cat /etc/systemd/logind.conf`

  <https://faq.i3wm.org/question/5629/how-to-prevent-sleep-on-laptop-lid-close/index.html>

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

- **Bluetooth Headset Battery Level**
	- package using is [Bluetooth_Headset_Battery_Level](https://github.com/TheWeirdDev/Bluetooth_Headset_Battery_Level)
	- there was an installation error before for pybluez
		- which can be resolved by [this](https://github.com/pybluez/pybluez/issues/431#issuecomment-2167508291)
## Issues faced

- sound issue in ThinkPad E14 gen 2
  - <https://askubuntu.com/questions/1243369/sound-card-not-detected-ubuntu-20-04-sof-audio-pci>
