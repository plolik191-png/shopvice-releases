# SHOP_VICE — releases

A self-hosted Telegram shop bot: product catalog, pre-orders and pickup points, payments in USDT (TRC-20, ERC-20), ETH and Bitcoin,
referrals, an admin panel inside the bot itself, three languages (English, Russian, Spanish) and an encrypted vault for the database and keys.

This repository contains protected builds only. There is no source code here.

## Download
Take the latest version from [Releases](../../releases).

| File | What it is |
|---|---|
| `shopvice-<version>-server.tar.gz` | server package: compiled code, Docker Compose files, one-command installer |
| `GUIDE_deploy_customer_linux_*.html` | how to install on a Linux server |
| `GUIDE_customer_start_*.html` | first start |
| `GUIDE_owner_*.html` | administrator handbook |

## Server requirements
Ubuntu 26.04 x86_64, at least 1 GB of RAM, open ports 80 and 443, internet access during installation.

## Install
```bash
mkdir shopvice && tar -xzf shopvice-1.0.0-server.tar.gz -C shopvice && cd shopvice
sudo bash install.sh
```
The installer asks for everything it needs. Running it again is safe.

## License
Sales stay closed without a license key. A key is bound to one server; the bot shows the server code.
- License bot: [@KeyGen17771_bot](https://t.me/KeyGen17771_bot)
- Contact: [@german_185t](https://t.me/german_185t)

## Status
Version 1.0.0. Ordering and pickup were tested with test transaction hashes; a real money transfer has not been verified yet.
Try the whole flow with a small amount before you start selling.
