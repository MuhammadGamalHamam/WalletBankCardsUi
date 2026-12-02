# WalletBankCardsUi

> Wallet and bank cards UI screens built with Flutter: animated card flip, balance, and transactions with demo data.

![Flutter](https://img.shields.io/badge/Flutter-Dart%202-02569B)
![UI](https://img.shields.io/badge/Type-UI%20only-02569B)
![Cards](https://img.shields.io/badge/Cards-3%20demo-000000)

## What is it?

A Flutter UI demo of a wallet app: a home screen with your bank cards stacked in a vertical carousel, and a detail screen for the selected card with a flippable card (front/back), an animated balance, and a sliding list of transactions. UI only - no real bank, no payments, no network: all cards and transactions are hardcoded demo data.

## Features

- Home screen - greeting, animated balance, and a card carousel with page indicator
- Card detail screen - tap a card to flip it (front/back) and see its transactions
- Sliding transaction sheet with 8 demo transactions
- Animated balance that counts up/down when you switch cards

## Tech stack

| Layer | Technology |
|---|---|
| Framework | Flutter (Dart 2, SDK `>=2.7.0 <3.0.0`) |
| State | `provider` 4.3.1 (page state only) |
| Animation | `simple_animations` 2.2.1, `mccounting_text` 0.1.0 |
| UI extras | `sliding_sheet` 0.3.5, `smooth_page_indicator` 0.1.5 |

## Getting started

**Prerequisites:** Flutter (Dart 2 era).

```bash
git clone https://github.com/MuhammadGamalHamam/WalletBankCardsUi.git
cd WalletBankCardsUi
flutter pub get
flutter run
```

## Project structure

```
lib/
  main.dart        # Entry point (home: HomePage)
  constants.dart   # Shared constants
  size_config.dart # Responsive sizing
  components/      # Flippable card widget, card front/back
  models/          # Demo data: 3 cards, 8 transactions
  pages/home/      # Home screen: header, balance, card carousel
  pages/detail/    # Detail screen: flippable card, transactions
assets/            # Avatar, card chip, Visa/Mastercard artwork
```

---

**Author:** Muhammad Gamal Hamam - Senior .NET Full-Stack Developer
