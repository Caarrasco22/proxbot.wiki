# Installation

This page explains how to install and run ProxBot in a basic homelab environment.

## Requirements

- Node.js
- npm
- A Discord bot token
- Access to a Linux machine, VM or LXC container
- A configured `config.json` file

## Clone the repository

```bash
git clone https://github.com/Caarrasco22/proxbot.git
cd proxbot
```

## Install dependencies

```bash
npm install
```

## Configure the bot

Copy the example configuration file:

```bash
cp config.example.json config.json
```

Edit `config.json` with your own values.

Do not commit `config.json` to GitHub.

## Run the bot

```bash
node index.js
```

If the project uses another entry file, replace `index.js` with the correct file name.

## Notes

ProxBot is currently in early v1 development, so the installation process may change.