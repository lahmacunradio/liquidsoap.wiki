**AzuraCast**
* Liquidsoap version in use: https://github.com/AzuraCast/AzuraCast/issues/1513#issuecomment-491102552

**Ubuntu**
* Change hostname display: `hostnamectl set-hostname [display_name]`
* Update packages (if you see `XX packages can be updated.` after SSH logon)
  1. `apt-get update`
  2. `apt-get upgrade` (if problems try with `--fix-missing` flag in first step and maybe after new log off/on)
