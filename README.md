<div align="right">

**English** · [Bahasa Indonesia](README.id.md)

</div>

# SoleSphere: sneaker shop app with order tracking

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)
[![Provider](https://img.shields.io/badge/Provider-5C6BC0?style=flat-square)](#tech-stack)

SoleSphere is a sneaker shop with more than twenty pages. Shoppers browse and search shoes, add them to a cart, check out with an address and payment method, follow the order and manage their profile, favourites and addresses.

**Product form:** a mobile app for Android and iOS. It is a UI study with sample shoes kept in memory, not a store.

## Table of contents

- [Screenshots](#screenshots)
- [Background](#background)
- [Features](#features)
- [Architecture](#architecture)
- [Tech stack](#tech-stack)
- [Testing](#testing)
- [Status](#status)
- [Getting started](#getting-started)
- [Author](#author)

## Screenshots

|   |
|---|
| <img src="flutter_01.png" alt="SoleSphere 1" width="200" /> |

## Background

This project rounds out the shopping flow with the account pages that demos usually leave out, such as the address book, payment methods, order history and help, and shares cart state through Provider.

## Features

**Shopping**
- Intro page, home and all shoes with search.
- Cart and checkout.
- Order tracking and order history.

**Account**
- Profile and edit profile, favourites and notifications.
- Address book and payment methods.
- Help and support, and about pages.

## Architecture

```mermaid
flowchart LR
    U["User"] --> S["Flutter screens"]
    S --> W["Shared widgets and theme"]
    S --> D["Sample data in Dart<br/>no back end"]
```

## Tech stack

| Layer | Technology |
| --- | --- |
| Language and framework | Flutter, Dart (SDK `>=2.19.3 <3.0.0`) |
| State management | Provider |

## Testing

No project tests yet. The only test is the counter test that `flutter create` generates, and it does not match this app.

## Status

A UI slicing project for practice and portfolio. Screens run on static sample data: there is no back end, real sign-in or payment, and the code is not production ready.

## Getting started

### Requirements

- Flutter 3.7 (Dart SDK `>=2.19.3 <3.0.0`). Flutter 3.10 and newer ship Dart 3, so raise the SDK constraint in `pubspec.yaml` first to build with a current Flutter.

### Run

```bash
git clone https://github.com/Rizky28eka/solesphere.git
cd solesphere
flutter pub get
flutter run
```

## Author

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
