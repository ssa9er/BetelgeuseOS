<p align="center">
  <img src="docs/screenshots/desktop.jpg" alt="BetelgeuseOS desktop" width="820">
</p>

<h1 align="center">BetelgeuseOS</h1>

<p align="center">
  A light, good-looking desktop operating system based on Debian 13.<br>
  <b>Current version: 1.0.0 (beta)</b> · 1.1.0 is coming soon · <a href="../../releases/latest">Download</a> · <a href="../../issues/new/choose">Report a bug</a> · <a href="#türkçe">Türkçe</a>
</p>

---

## What is it?

BetelgeuseOS is a desktop operating system made to feel familiar from the first minute. It has its own desktop, its own apps and its own installer, and it stays light enough for older computers.

- **Its own desktop:** floating top and bottom bars, a start menu, search (Super + Space), quick settings, a mini task manager, notifications and a calendar with weather.
- **Your layout:** switch the taskbar between the BetelgeuseOS, Windows 11 and macOS styles, or design your own.
- **Themes:** dark, light or automatic (light at sunrise, dark at sunset for your location), with a choice of accent colours.
- **Built-in apps:** Files, Settings, Store (Flathub), Game Center (Steam, Heroic, Lutris), Weather (from 1.1.0), Clock, Music, Camera, PDF viewer, image viewer, video player, text editor and LibreOffice.
- **Android apps:** optional Android support with Google Play (needs 4 GB of RAM or more).
- **Easy installer:** a few steps, optional disk encryption, and the apps you pick are installed for you.
- **Turkish and English.**

<p align="center">
  <img src="docs/screenshots/start-menu.jpg" alt="Start menu" width="400">
  <img src="docs/screenshots/settings.jpg" alt="Settings" width="400"><br>
  <img src="docs/screenshots/game-center.jpg" alt="Game Center" width="400">
  <img src="docs/screenshots/weather.jpg" alt="Weather" width="400">
</p>

## System requirements

| | Minimum | Recommended |
|---|---|---|
| Processor | 64-bit (x86-64), 2 cores | 4 cores |
| Memory | 2 GB (Lite mode from 1.1.0) | 4 GB or more |
| Disk | 30 GB | 60 GB or more, SSD |
| Firmware | UEFI or legacy BIOS | UEFI |

- **Secure Boot must be turned off.** BetelgeuseOS does not support Secure Boot yet.
- Android apps need at least 4 GB of memory.
- Idle memory use is about 600–700 MB (measured on a 4 GB virtual machine).

## Download and install

1. Download the ISO from the [latest release](../../releases/latest).
2. Check the download: compare the file's SHA256 with the value in the release notes.
3. Write it to a USB stick (8 GB or larger) with [balenaEtcher](https://etcher.balena.io/), [Rufus](https://rufus.ie/) (choose "DD Image" mode if asked) or [Ventoy](https://www.ventoy.net/).
4. Start the computer from the USB stick. The live desktop opens and the installer starts by itself.

The full step-by-step guide, including virtual machines, is in [INSTALL.md](INSTALL.md).

## Found a bug?

Open an [issue](../../issues/new/choose) and pick **Bug report**. Pick the version you use, whether you use a real computer or a virtual machine, and the steps that cause the problem. Screenshots help a lot.

## License

BetelgeuseOS's own components (the desktop shell, apps, installer, artwork and logo) are © BetelgeuseOS and are not open source. You may download, install and use BetelgeuseOS for free; see [LICENSE](LICENSE).

BetelgeuseOS is built on Debian. The Debian packages it contains, including the Linux kernel, keep their own licenses (many are GPL). Their source code is available from the Debian archive at [deb.debian.org](https://deb.debian.org/debian/) and [sources.debian.org](https://sources.debian.org/). BetelgeuseOS is not affiliated with or endorsed by the Debian project.

---

## Türkçe

BetelgeuseOS, Debian 13 tabanlı, hafif ve şık bir masaüstü işletim sistemi. Kendi masaüstü, kendi uygulamaları ve kendi kurulum sihirbazı var; eski bilgisayarlarda da rahat çalışacak kadar hafif.

- **Masaüstü:** Yüzen üst ve alt bar, başlat menüsü, arama (Super + Boşluk), hızlı erişim, mini görev yöneticisi, bildirimler, hava durumlu takvim.
- **Görev çubuğu tarzı:** BetelgeuseOS, Windows 11 ya da macOS düzeni; istersen kendin tasarla.
- **Tema:** Koyu, açık ya da otomatik (konumuna göre gün doğumunda açık, gün batımında koyu) ve vurgu rengi seçimi.
- **Uygulamalar:** Dosyalar, Ayarlar, Mağaza (Flathub), Oyun Merkezi (Steam, Heroic, Lutris), Hava Durumu (1.1.0), Saat, Müzik, Kamera, PDF görüntüleyici, resim görüntüleyici, video oynatıcı, metin düzenleyici ve LibreOffice.
- **Android uygulamaları:** İsteğe bağlı, Google Play ile (en az 4 GB bellek gerekir).
- **Kolay kurulum:** Birkaç adım, isteğe bağlı disk şifreleme; seçtiğin uygulamalar kurulumda iner.

### Sistem gereksinimleri

- **İşlemci:** 64 bit, en az 2 çekirdek
- **Bellek:** En az 2 GB (1.1.0'dan itibaren Hafif mod), önerilen 4 GB
- **Disk:** En az 30 GB
- **Secure Boot kapalı olmalı.** BetelgeuseOS henüz desteklemiyor.

### İndirme ve kurulum

ISO'yu [son sürüm](../../releases/latest) sayfasından indir, balenaEtcher, Rufus ya da Ventoy ile bir USB belleğe yaz ve bilgisayarı USB'den başlat. Ayrıntılı rehber: [INSTALL.md](INSTALL.md).

### Hata bildirimi

[Issues](../../issues/new/choose) sayfasından **Bug report** formunu doldur: sürüm, gerçek bilgisayar mı sanal makine mi, hatayı oluşturan adımlar ve varsa ekran görüntüsü.
