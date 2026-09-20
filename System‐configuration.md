# Workstation
## Applications
- Dotfiles: [chezmoi](https://github.com/twpayne/chezmoi)
- Notes: [Obsidian](https://obsidian.md/)
- Screenshot: maim
- Display Management: autorandr and xrander
- Power Management: TLP
- Browser:  FireFox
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
    - move fonts to `~/.fonts` or `/usr/local/share/fonts/.` for installation and run `fc-cache -fv` to refresh font cache
- Theme used in gtk
  - <https://github.com/lassekongo83/adw-gtk3>
  - `sudo apt install arc-theme`
    - <https://github.com/horst3180/arc-theme>
  - <https://unix.stackexchange.com/questions/150853/how-to-set-gtk-icon-theme-in-i3>
- Display manager: Light Dm
	- with [Slick-Greeter](https://github.com/linuxmint/slick-greeter)
- video editing : [kdenlive](https://kdenlive.org/en/)
- window manager: i3
	- i3-status-bar : [i3-status-rust](https://github.com/greshake/i3status-rust)
	  - [upower](https://packages.debian.org/bullseye/upower) for battery monitoring
	  - fonts can be added with Unicode also, [see this](https://github.com/greshake/i3status-rust/blob/master/doc/themes.md#available-icon-overrides)
- Input method: [ibus](https://github.com/ibus/ibus)
	- Malayalam input method : [varnam project](https://varnamproject.github.io/#)
	- Emojis: [uni-emoji](https://github.com/salty-horse/ibus-uniemoji)
	  - also need
	    `sudo apt install python-levenshtein`  
	    `sudo apt install fonts-noto-color-emoji`
- Phone connectivity: KDE connect
  - `sudo apt install kdeconnect fam qt5-qmltooling-plugins voikko-fi phonon4qt5-backend-gstreamer hspell`
- Wallpaper Manager: feh
- Menu: [Rofi](https://github.com/davatorium/rofi)
  - `sudo apt install papirus-icon-theme`
  - clipboard can be managed in rofi [green clip](https://github.com/erebe/greenclip), save this in the /usr/bin
  - themes can be found here <https://github.com/lr-tech/rofi-themes-collection>
- Speed test: [librespeed](https://github.com/librespeed/speedtest-cli)
- Clipboard utility: copyq
- File search [fzf](https://github.com/junegunn/fzf)
- Man pages [tldr](https://github.com/tldr-pages/tldr-python-client?ref=python-for-engineers)
- Terminal profiles collection [gogh](https://github.com/Gogh-Co/Gogh)
- Terminal [kitty](https://sw.kovidgoyal.net/kitty/)
  - make kitty available in all update-alternatives `x-terminal-emulator`
    `sudo update-alternatives --install /usr/bin/x-terminal-emulator x-terminal-emulator /home/prinzpiuz/.local/bin/kitty 100`
  - setting theme in kitty
    `kitty +kitten themes`
  - enable image viewing in the terminal
    `kitty +kitten icat image.jpeg`
    `kitten icat image.jpeg`
- Notification-daemon [dunst](https://github.com/dunst-project/dunst)
- Screensaver manager: [Xscreensaver](https://packages.debian.org/bullseye/xscreensaver)
  - current screensaver [Gluqlo: Fliqlo for Linux](https://github.com/alexanderk23/gluqlo)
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
	 - Mullvpn
	 - Tailscale
 - Password Manager
   - [BitWarden]( https://bitwarden.com/)
   - [BitWardenCLI](https://bitwarden.com/help/cli/#quick-start)
	   - `npm install -g @bitwarden/cli`
	   - `go install github.com/omegion/ssh-manager@latest
		   - `bw-ssh-manager get --name personal_ssh --read-only --pretty --provider bw`
- Better Cat
	- bat https://github.com/sharkdp/bat
- Python
	- UV, https://docs.astral.sh/uv/
- System Lock
	- https://github.com/betterlockscreen/betterlockscreen
- System Backup
	- [Restic](https://github.com/restic/restic)
	- [ResticProfile](https://creativeprojects.github.io/resticprofile/)
- System Lock
	- https://github.com/betterlockscreen/betterlockscreen
## How To Set up

- <https://askubuntu.com/questions/148932/how-can-i-get-a-list-of-all-repositories-and-ppas-from-the-command-line-into-an>

- <https://superuser.com/questions/6338/how-do-you-track-which-packages-were-installed-on-ubuntu-linux/6932#6932>

- <https://superuser.com/questions/434939/match-a-line-until-a-but-without-the-when-parsing-a-file-with-a-regex>

- **To set USB microphone as default one**

  - set `set-default-source` in `/etc/pulse/default.pa`
  - Noise Suppressor used is [NoiseTorch](https://github.com/noisetorch/NoiseTorch)

- **sources can be listed with this command**

  - `pacmd list-sources | grep -e device.string -e 'name:'`

- **Lid closing**

  - `cat /etc/systemd/logind.conf`

  <https://faq.i3wm.org/question/5629/how-to-prevent-sleep-on-laptop-lid-close/index.html>

- **external monitor**

  <https://faq.i3wm.org/question/5312/how-to-toggle-onoff-external-and-internal-monitors.1.html>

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
