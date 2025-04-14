DevilBox CLI aims to protect our fingers from typing too much similar commands days by days.

# Usage

```bash
cd ~/Workspace
./dvl.sh init
```

# Multi-store Examples

Create parent entry for the application

![Screen Shot 2024-06-11 at 12 12 01](https://github.com/devilbox-community/devilbox/assets/3891429/9ac9b21f-4f08-4ac3-a2de-1e6498d177f0)

Initialize store view, different websites (symlink to the parent one)

![Screen Shot 2024-06-11 at 12 13 15](https://github.com/devilbox-community/devilbox/assets/3891429/3d920fc3-e951-4b1b-86b7-15ff676d159d)

Final structure of projects would look like

![Screen Shot 2024-06-11 at 12 13 58](https://github.com/devilbox-community/devilbox/assets/3891429/43222906-5baa-4b0b-bc3d-94e7963c43cf)

# Sync .env and docker-compose.override file

Too lazy with the manual diff sync of `env-example` with your current `.env` file? Wanna free your hand and eyes a bit? Here is your cure

```bash
cd ~/Workspace
./dvl.sh sync-env
```

[![asciicast](https://asciinema.org/a/710897.svg)](https://asciinema.org/a/710897)