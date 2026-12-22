<div align="right">

[English](README.md) · **Bahasa Indonesia**

</div>

# Udara: beranda pemesanan perjalanan

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)](#tech-stack)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)](#tech-stack)

Udara adalah beranda aplikasi pemesanan perjalanan. Tab berpindah antara pesawat, hotel, kereta, kapal, dan shuttle, dan bilah bawah membuka jelajah, pemesanan, dan kotak masuk.

**Bentuk produk:** aplikasi Flutter satu layar. Ini studi UI.

## Daftar isi

- [Latar belakang](#latar-belakang)
- [Fitur](#fitur)
- [Arsitektur](#arsitektur)
- [Tech stack](#tech-stack)
- [Pengujian](#pengujian)
- [Status](#status)
- [Memulai](#memulai)
- [Penulis](#penulis)

## Latar belakang

Proyek ini melatih beranda perjalanan yang padat dengan tab moda transportasi, kartu pencarian, dan gaya tiket bergaris titik.

## Fitur

**Beranda**
- Tab moda untuk Pesawat, Hotel, Kereta, Kapal, dan Shuttle.
- Kartu pencarian.
- Bilah bawah untuk Jelajah, Pemesanan, dan Kotak Masuk.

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
| Bahasa dan framework | Flutter, Dart (SDK `>=3.1.0 <4.0.0`) |
| Antarmuka | flutter_svg, Google Fonts |

## Pengujian

Belum ada tes proyek. Satu-satunya tes adalah tes counter bawaan `flutter create`, dan tidak sesuai dengan aplikasi ini.

## Status

Proyek slicing UI untuk latihan dan portofolio. Layar memakai data contoh statis: tidak ada back end, login sungguhan, atau pembayaran, dan kodenya belum siap produksi.

## Memulai

### Prasyarat

- Flutter 3.13 atau rilis 3.x yang lebih baru (Dart SDK `>=3.1.0 <4.0.0`)

### Menjalankan

```bash
git clone https://github.com/Rizky28eka/udara.git
cd udara
flutter pub get
flutter run
```

## Penulis

**Rizky Eka Haryadi**  
[GitHub](https://github.com/Rizky28eka) · [LinkedIn](https://www.linkedin.com/in/rizky28eka/) · [Portfolio](https://heyeka.io)
