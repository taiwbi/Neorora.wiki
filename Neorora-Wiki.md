Welcome to the Neorora wiki! This page serves as an introduction and guide to setting up and using the Neorora configuration for AstroNvim.

## Overview

Neorora is a personalized AstroNvim configuration designed to enhance my coding experience in Python, PHP (including WordPress and Laravel), and Rust. This setup incorporates a range of features aimed at making development smoother and more enjoyable.

### Key Features

- **Comprehensive Language Support**: Enjoy LSP, formatting, syntax highlighting, and diagnostic tools for a variety of languages, including PHP, Blade, Python, JavaScript, HTML & CSS, and Rust.
- **Enhanced Command Line Interface**: Experience a visually appealing command line interface with the [noice.nvim](https://github.com/folke/noice.nvim) plugin.
- **AstroNvim Enhancements**: Benefit from all the fantastic features that [AstroNvim](https://astronvim.com/) has to offer.
- **Unique Dashboard Art**: Delight in a colorful anime girl ASCII art dashboard thanks to [Alpha](https://github.com/goolord/alpha-nvim).

## Installation Guide

To get Neorora up and running, follow the steps outlined below. This guide is tailored for Fedora Linux users, but you can adjust the instructions based on your operating system.

### Step 1: Backup Existing Configuration

Before installing Neorora, it's essential to backup your current Neovim configuration:

```sh
mv ~/.config/nvim ~/.config/nvim.bak
mv ~/.local/share/nvim ~/.local/share/nvim.bak
mv ~/.local/state/nvim ~/.local/state/nvim.bak
mv ~/.cache/nvim ~/.cache/nvim.bak
```

### Step 2: Fork or Clone the Repository

You can either fork this repository on GitHub or clone it directly:

```sh
git clone https://github.com/<your_user>/<your_repository> ~/.config/nvim
```

### Step 3: Install Dependencies

For Neovim and Node.js:

```sh
sudo dnf install neovim
sudo dnf install node npm
```

For PHP and Laravel Development:

```sh
sudo dnf install php composer
composer global require "haringsrob/laravel-dev-tools"
```

Ensure that the `composer` bin path is included in your `$PATH`:

```sh
# For BASH. Adjust based on your shell.
if [[ ":$PATH:" != *":$HOME/.composer/vendor/bin:"* ]]; then
    export PATH="$PATH:$HOME/.composer/vendor/bin"
    echo 'export PATH="$PATH:$HOME/.composer/vendor/bin"' >> ~/.bashrc
fi
```

For Rust Development:

```sh
sudo dnf install rustup
rustup-init
rustup component add rustfmt
```

### Step 4: Launch Neovim

To start using Neorora, open Neovim:

```sh
nvim
```

The plugins should be installed automatically after the first launch, wait for it to finish.