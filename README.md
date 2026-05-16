# Crypto Trading Chat Access Bot

> A Telegram verification bot that grants access to private crypto trading and VIP chats after confirming an exchange referral sign-up.

[![Telegram](https://img.shields.io/badge/Telegram-VALETradebot-2CA5E0?logo=telegram&logoColor=white)](https://t.me/VALETradebot)

## What it is

**VALE Trade Bot** is a **Telegram access-control / verification bot** for private crypto trading communities. It lets a community admit members who have registered on a supported crypto exchange through a referral link, and offers a two-tier access flow: a base trading chat and a VIP chat.

It is built for **crypto traders** who want to join a curated trading community, and for **community owners** who want a simple, automated gatekeeper.

## Key features

- **Two-tier access** — a base trading chat and an upgraded VIP chat.
- **Exchange referral verification** — verifies sign-ups across 6 major crypto exchanges (Bybit, MEXC, KuCoin, BingX, OKX, Bitget).
- **Automatic verification option** — for supported exchanges, registration can be checked automatically; otherwise a manual or time-based approval flow is used.
- **VIP upgrade path** — VIP access has its own conditions (e.g. exchange KYC verification and a minimum balance).
- **Admin tools** — statistics, pending requests, approve/decline actions and data export for CRM.
- **Configurable modes** — manual, automatic, or instant-API verification.

## How it works

### Base trading chat

1. The user opens the bot and presses `/start`.
2. The user selects one of the supported exchanges.
3. The bot provides a referral link and instructions for finding the exchange UID.
4. The user registers on the exchange and submits their UID.
5. The bot verifies the sign-up (automatically where supported, or via admin review / time-based approval).
6. On approval, the user receives the invite link to the trading chat.

### VIP chat

1. The user requests VIP access.
2. The bot displays the VIP conditions.
3. After the user confirms, the request is reviewed and, on approval, the VIP invite link is issued.

## Documentation

- [Getting started](docs/getting-started.md)
- [Features](docs/features.md)
- [FAQ](docs/faq.md)

## Who it is for

- Crypto traders who want to join a curated trading community
- Community owners who need automated, referral-based access control

## По-русски

**VALE Trade Bot — Telegram-бот доступа к закрытым торговым чатам.** Бот пускает в чат пользователей, которые зарегистрировались на поддерживаемой крипто-бирже по реферальной ссылке. Поддерживаются 6 бирж (Bybit, MEXC, KuCoin, BingX, OKX, Bitget). Есть два уровня доступа — базовый торговый чат и VIP, режимы проверки (ручной, автоматический, мгновенный по API) и админ-инструменты со статистикой и экспортом.

Открыть бота: [@VALETradebot](https://t.me/VALETradebot)

## Links

- Telegram bot: https://t.me/VALETradebot

## Related projects

A network of related Telegram bots, Mini Apps and web tools:

- [Telegram Stars CPA Tasks Bot](https://github.com/DeFiTON/telegram-stars-cpa-tasks-bot)
- [TON Liquid Staking Platform](https://github.com/DeFiTON/ton-liquid-staking-platform)
- [Telegram SMM Services Bot + URL Shortener](https://github.com/DeFiTON/telegram-smm-services-bot-urlgo)
- [Telegram Social Media Auto-Posting Bot](https://github.com/DeFiTON/telegram-social-media-autoposting-bot)
- [Telegram ID Checker Bot](https://github.com/DeFiTON/telegram-id-checker-bot)
- [Telegram Video Downloader Bot — SaveFastVideoFree](https://github.com/DeFiTON/telegram-video-downloader-bot-savefast)
- [Telegram Video Downloader Bot — SaveAsVideoFree](https://github.com/DeFiTON/telegram-video-downloader-bot-saveas)
- [Telegram Video Downloader Bot — SaveVideoPro](https://github.com/DeFiTON/telegram-video-downloader-bot-savepro)
- [Telegram Mini App Tap Game — smmtake.ru](https://github.com/DeFiTON/telegram-miniapp-tap-game-smmtake)
- [Telegram Mini App Tap Game — stenbit.ru](https://github.com/DeFiTON/telegram-miniapp-tap-game-stenbit)
- [Telegram Mini App Tap Game — likfool.ru](https://github.com/DeFiTON/telegram-miniapp-tap-game-likfool)
- [Telegram Mini App Tap Game — Terminus](https://github.com/DeFiTON/telegram-miniapp-tap-game-terminus)
- [Charity Foundation Website](https://github.com/DeFiTON/charity-foundation-website)
