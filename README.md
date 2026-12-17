# Bitcoin Tracker Applet

A lightweight, privacy-focused applet for the Cinnamon desktop (Linux Mint) that allows you to monitor the Bitcoin price in real-time directly from your panel.

![Bitcoin Tracker Preview](screenshots/preview.png)

## Features
- Real-time price tracking via **CoinGecko API**.
- 24-hour price change percentage display.
- Color-coded indicators (green for up, red for down).
- Multi-currency support (configurable via settings).
- Built using native Cinnamon libraries (Soup), requiring no external dependencies like curl or jq.

## Privacy & Security
This applet is designed with a **privacy-first** approach:
- **No Tracking**: It does not collect or transmit any user data.
- **No API Keys**: Works out of the box without requiring personal accounts or private keys.
- **Native Execution**: Uses standard system libraries to ensure a minimal footprint and maximum security.

## Installation
1. Download the repository files.
2. Copy the folder `btc-tracker@ya3c` to:
   `~/.local/share/cinnamon/applets/`
3. Enable the applet from the "Applets" settings in Cinnamon.

## About the Author
Developed by **ya3c**. Focused on creating simple, transparent, and open-source tools for the Linux community.

## Support the Project
If you find this applet useful and would like to support its development, you can send a donation to the following Bitcoin address:

**BTC Address**:

```text
bc1qegh76fj6e7jew4vuvt2ga0ugmu3yzqmtxjuxnk
```

Every satoshi is greatly appreciated! Thank you for supporting open-source software.

## License
This project is licensed under the **GNU GPLv3**, ensuring it remains free and open-source software forever.

## Installation

To install the applet, copy and paste the following command into your terminal:

```bash
cd ~/.local/share/cinnamon/applets/ && rm -rf btc-tracker@ya3c && git clone https://github.com/Yac79/btc-tracker-applet.git btc-tracker@ya3c
```

## How to Activate

After running the installation command, you must restart the Cinnamon desktop environment to make the applet appear in the settings:

1. Press Alt + F2.
2. Type r and press Enter.
3. Open **Applets** from your system settings and add **Bitcoin Tracker** to your panel.
4. Enjoy!

## Configuration settings

Here is how the configuration panel looks, where you can customize the applet's behavior:

![Settings Overview](screenshots/image01.png)

![Currency and Refresh Settings](screenshots/image02.png)

