<div align="right">

[English](README.md) · **Bahasa Indonesia**

</div>

# SoleSphere: aplikasi toko sneaker dengan pelacakan pesanan

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)
[![Provider](https://img.shields.io/badge/Provider-5C6BC0?style=flat-square)](#tech-stack)

SoleSphere adalah toko sneaker dengan lebih dari dua puluh halaman. Pembeli menjelajah dan mencari sepatu, menambahkannya ke keranjang, checkout dengan alamat dan metode pembayaran, melacak pesanan, serta mengelola profil, favorit, dan alamat.

**Bentuk produk:** aplikasi seluler Android dan iOS. Ini studi UI dengan sepatu contoh di memori, bukan toko sungguhan.

## Daftar isi

- [Tangkapan layar](#tangkapan-layar)
- [Latar belakang](#latar-belakang)
- [Fitur](#fitur)
- [Arsitektur](#arsitektur)
- [Tech stack](#tech-stack)
- [Pengujian](#pengujian)
- [Status](#status)
- [Memulai](#memulai)
- [Penulis](#penulis)

## Tangkapan layar

|   |
|---|
| <img src="flutter_01.png" alt="SoleSphere 1" width="200" /> |

## Latar belakang

Proyek ini melengkapi alur belanja dengan halaman akun yang biasanya dilewati demo, seperti buku alamat, metode pembayaran, riwayat pesanan, dan bantuan, serta membagikan state keranjang lewat Provider.

## Fitur

**Belanja**
- Halaman intro, beranda, dan semua sepatu dengan pencarian.
- Keranjang dan checkout.
- Pelacakan dan riwayat pesanan.

**Akun**
- Profil dan ubah profil, favorit, dan notifikasi.
- Buku alamat dan metode pembayaran.
- Halaman bantuan dan tentang.

## Arsitektur

```mermaid
flowchart LR
    U["Pengguna"] --> S["Layar Flutter"]
    S --> W["Widget dan tema bersama"]
    S --> D["Data contoh di Dart<br/>tanpa back end"]
```

## Tech stack

| Lapisan | Teknologi |
| --- | --- |
| Bahasa dan framework | Flutter, Dart (SDK `>=2.19.3 <3.0.0`) |
| Manajemen state | Provider |

## Pengujian

Belum ada tes proyek. Satu-satunya tes adalah tes counter bawaan `flutter create`, dan tidak sesuai dengan aplikasi ini.

## Status

Proyek slicing UI untuk latihan dan portofolio. Layar memakai data contoh statis: tidak ada back end, login sungguhan, atau pembayaran, dan kodenya belum siap produksi.

## Memulai

### Prasyarat

- Flutter 3.7 (Dart SDK `>=2.19.3 <3.0.0`). Flutter 3.10 ke atas memakai Dart 3, jadi naikkan batas SDK di `pubspec.yaml` dulu bila memakai Flutter terbaru.

### Menjalankan

```bash
git clone https://github.com/Rizky28eka/solesphere.git
cd solesphere
flutter pub get
flutter run
```

## Penulis

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
