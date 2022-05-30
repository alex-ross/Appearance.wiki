Copy and paste the following content to a file at `~/.config/appearance/hooks/kitty`.

Installation:

1. Append your kitty.conf file with `include ./theme.conf`
2. Add themes to `~/.config/kitty/kitty-themes/themes/` (good place to find your themes https://github.com/dexpota/kitty-themes)
3. Change DARK_THEME and LIGHT_THEME in the snippet below to the filename of your theme
4. Create a file whith the name `~/.config/kitty/macos-launch-services-cmdline` and add the following content:

```
--listen-on=unix:/tmp/kitty.sock
```

5. Change value of `allow_remote_controll` in kitty.conf to `yes`
6. Change `KITTY_BIN` in the snippet below to the correct bin dir for your installation

```bash
#!/usr/bin/env bash

set -exuo pipefail

KITTY_BIN="/opt/homebrew/bin/kitty"
ADDRESS="unix:/tmp/kitty.sock"
DARK_THEME="Gruvbox Material Dark Medium"
LIGHT_THEME="Gruvbox Material Light Medium"

if ! command -v $KITTY_BIN &> /dev/null
then
  # Just ignore and exit with exit code 0
  echo "Kitty is not installed"
  exit 1
fi

if [ "$1" == "Dark" ]; then
  $KITTY_BIN @ --to=$ADDRESS kitten themes $DARK_THEME
else
  $KITTY_BIN @ --to=$ADDRESS kitten themes $LIGHT_THEME
fi
```