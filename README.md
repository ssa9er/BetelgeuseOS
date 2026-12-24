<p align="center">
  <img src="docs/images/hero.webp" alt="BetelgeuseOS desktop with the Store and Weather apps open" width="100%">
</p>

<h1 align="center">BetelgeuseOS 1.1.0</h1>

<p align="center">
  A light desktop operating system based on Debian 13, with its own desktop, its own apps and its own installer.
</p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/badge/Download-1.1.0-ff7a3c?style=for-the-badge&labelColor=14151b" alt="Download 1.1.0"></a>
  <a href="https://ssa9er.github.io/BetelgeuseOS/"><img src="https://img.shields.io/badge/Website-try_it-ff7a3c?style=for-the-badge&labelColor=14151b" alt="Website"></a>
  <a href="INSTALL.md"><img src="https://img.shields.io/badge/Installation-guide-3a3d4a?style=for-the-badge&labelColor=14151b" alt="Installation guide"></a>
  <a href="../../issues/new/choose"><img src="https://img.shields.io/badge/Report-a_bug-3a3d4a?style=for-the-badge&labelColor=14151b" alt="Report a bug"></a>
  <a href="#türkçe"><img src="https://img.shields.io/badge/Dil-Türkçe-3a3d4a?style=for-the-badge&labelColor=14151b" alt="Türkçe"></a>
</p>

> [!CAUTION]
> **Do not install 1.1.0 on a disk that has files you need.** Its installer has serious bugs and can erase the whole disk, even if you do not choose "Erase disk and install". Trying it from a USB stick or in a virtual machine is fine: nothing is written to your disk unless you start the installation. Please wait for the 1.1.1 beta, planned for January 11–31, 2027.

BetelgeuseOS is built on four ideas:

| Light | Open to everything | Fast | Yours |
|---|---|---|---|
| Uses about 600–700 MB of memory when idle and runs on 2 GB computers. | Linux, Windows and Android apps, plus your games, from one desktop. | Lite mode turns on by itself on low-memory computers. | Pick a layout, a theme and a colour, or design your own taskbar. |

<sub>Memory use measured on a virtual machine with 4 GB of memory. Not every Windows or Android app works.</sub>

## Your desktop, your layout

<img src="docs/images/layouts.webp" alt="The Windows 11, BetelgeuseOS and macOS taskbar styles side by side" width="100%">

Switch between three styles in one click. When you maximise a window, the bars move out of the way.

## Dark, light or automatic

<img src="docs/images/themes.webp" alt="The same desktop in the dark and light themes" width="100%">

Automatic turns light at sunrise and dark at sunset where you live.

## A lock screen you arrange yourself

<img src="docs/images/lock-screen.webp" alt="Lock screen with clock, calendar, alarm, world clock, note and weather widgets" width="100%">

Drag the clock and the widgets anywhere, change their size and look, and add your own profile picture.

## Apps included

<table>
  <tr>
    <td width="50%"><img src="docs/images/store.webp" alt="Store"><br><b>Store</b><br>Thousands of apps from Flathub.</td>
    <td width="50%"><img src="docs/images/game-center.webp" alt="Game Center"><br><b>Game Center</b><br>Steam, Heroic, Lutris and an FPS counter in one click.</td>
  </tr>
  <tr>
    <td><img src="docs/images/weather.webp" alt="Weather"><br><b>Weather</b><br>Hourly and 7-day forecast under a moving sky.</td>
    <td><img src="docs/images/music.webp" alt="Music"><br><b>Music</b><br>Your songs, albums and artists.</td>
  </tr>
  <tr>
    <td><img src="docs/images/start-menu.webp" alt="Start menu"><br><b>Start menu</b><br>Pin apps, group them and search by name or keyword.</td>
    <td><img src="docs/images/settings.webp" alt="Settings"><br><b>Settings</b><br>Everything from Wi-Fi to the taskbar style.</td>
  </tr>
</table>

You also get Files, Text Editor, Clock, Camera, a PDF viewer, an image viewer, a video player, Firefox and LibreOffice. Android support with Google Play is optional. The system is available in English and Turkish.

## New in 1.1.0

- **Lock screen personalisation** with movable widgets.
- **"New" in the right-click menu** for text, Word, Excel, PowerPoint and other files.
- **Window previews** when you hover over an app in the taskbar.
- **Game pack** that installs Steam, Heroic, Lutris and an FPS counter together.
- **Weather app** with city search and saved locations.
- **Lite mode** and a smaller memory footprint for older computers.

The full list, with all fixes, is in the [changelog](CHANGELOG.md).

## System requirements

| | Minimum | Recommended |
|---|---|---|
| Processor | 64-bit (x86-64), 2 cores | 4 cores |
| Memory | 2 GB (Lite mode) | 4 GB or more |
| Disk | 30 GB | 60 GB or more, SSD |
| Firmware | UEFI or legacy BIOS | UEFI |

> [!IMPORTANT]
> **Turn off Secure Boot before you install.** BetelgeuseOS does not support it yet. Android apps need at least 4 GB of memory.
>
> **Using Windows? Save your [BitLocker recovery key](https://account.microsoft.com/devices/recoverykey) before you change Secure Boot.** Windows may ask for it on the next start. If it does and you do not have the key, turn Secure Boot back on.

## Download and try it

> [!CAUTION]
> **Do not install 1.1.0 on a disk that has files you need.** Its installer has serious bugs and can erase the whole disk, even if you do not choose "Erase disk and install". Trying it from a USB stick or in a virtual machine is fine: nothing is written to your disk unless you start the installation. Please wait for the 1.1.1 beta, planned for January 11–31, 2027.

1. Download the ISO from the [latest release](../../releases/latest).
2. Compare its SHA256 with the value shown next to the file.
3. Write it to a USB stick (8 GB or larger) with [balenaEtcher](https://etcher.balena.io/) or [Rufus](https://rufus.ie/) (choose "DD Image" mode if asked). Do not use Ventoy for now: some users reported that BetelgeuseOS does not start from it.
4. Start the computer from the USB stick. The live desktop opens and the installer starts by itself. **Close the installer** and look around.

> [!WARNING]
> "Erase disk and install" deletes everything on the chosen disk. Back up your files first.

The [installation guide](INSTALL.md) explains every step and covers virtual machines.

## How it's made

BetelgeuseOS is a one-person project. Most of the code was written with the help of AI. The ideas, design decisions and testing are done by a person. The code has not been independently audited, so please don't keep sensitive data on it yet. The base system is Debian 13, with Debian's own security updates.

## Found a bug?

Open an [issue](../../issues/new/choose) and pick **Bug report**. Tell us your version, whether you use a real computer or a virtual machine, and the steps that cause the problem. Screenshots help a lot.

## License

BetelgeuseOS's own components (the desktop shell, apps, installer, artwork and logo) are © BetelgeuseOS and are not open source. You may download, install and use BetelgeuseOS for free; see [LICENSE](LICENSE).

BetelgeuseOS is built on Debian. The Debian packages it contains, including the Linux kernel, keep their own licenses (many are GPL). Their source code is available from the Debian archive at [deb.debian.org](https://deb.debian.org/debian/) and [sources.debian.org](https://sources.debian.org/). BetelgeuseOS is not affiliated with or endorsed by the Debian project. Product names shown here belong to their owners.

---

## Türkçe

**BetelgeuseOS 1.1.0**, Debian 13 tabanlı, hafif bir masaüstü işletim sistemi. Kendi masaüstü, kendi uygulamaları ve kendi kurulum sihirbazı var.

> [!CAUTION]
> **1.1.0'ı içinde sana lazım dosyalar olan bir diske kurma.** Kurulumunda ciddi hatalar var, "Diski temizle ve kur"u seçmesen bile bütün diski silebilir. USB'den ya da sanal makinede denemek sorun değil: kurulumu başlatmadığın sürece diskine hiçbir şey yazılmaz. Kurmak için 11-31 Ocak 2027 arasında planlanan 1.1.1 betayı bekle.

| Hafif | Her şeye erişim | Performans | Tercih özgürlüğü |
|---|---|---|---|
| Boştayken yaklaşık 600–700 MB bellek kullanır, 2 GB bellekli bilgisayarda çalışır. | Linux, Windows ve Android uygulamaları ile oyunların tek masaüstünde. | Az bellekli bilgisayarlarda Hafif mod kendiliğinden açılır. | Düzenini, temanı ve rengini seç ya da görev çubuğunu kendin tasarla. |

<sub>Bellek kullanımı 4 GB bellekli bir sanal makinede ölçüldü. Her Windows ya da Android uygulaması çalışmayabilir.</sub>

### 1.1.0 ile gelenler

- **Kilit ekranını kişiselleştirme:** Saati ve bileşenleri istediğin yere sürükle.
- **Sağ tık menüsünde "Yeni":** Metin, Word, Excel, PowerPoint ve diğer dosyalar.
- **Pencere önizlemeleri:** Görev çubuğunda uygulamanın üzerinde durman yeter.
- **Oyun paketi:** Steam, Heroic, Lutris ve FPS göstergesi tek seferde kurulur.
- **Hava Durumu uygulaması:** Şehir arama ve kayıtlı konumlar.
- **Hafif mod:** Eski bilgisayarlar için daha az bellek kullanımı.

Bütün yenilikler ve düzeltmeler [değişiklik listesinde](CHANGELOG.md#türkçe).

### Sistem gereksinimleri

| | En az | Önerilen |
|---|---|---|
| İşlemci | 64 bit (x86-64), 2 çekirdek | 4 çekirdek |
| Bellek | 2 GB (Hafif mod) | 4 GB ve üzeri |
| Disk | 30 GB | 60 GB ve üzeri, SSD |

> [!IMPORTANT]
> **Kurmadan önce Secure Boot'u kapat.** BetelgeuseOS henüz desteklemiyor. Android uygulamaları için en az 4 GB bellek gerekir.
>
> **Windows kullanıyorsan Secure Boot'a dokunmadan önce [BitLocker kurtarma anahtarını](https://account.microsoft.com/devices/recoverykey) kaydet.** Windows bir sonraki açılışta isteyebilir. İsterse ve anahtarın yoksa Secure Boot'u geri aç.

### İndir ve dene

> [!CAUTION]
> **1.1.0'ı içinde sana lazım dosyalar olan bir diske kurma.** Kurulumunda ciddi hatalar var, "Diski temizle ve kur"u seçmesen bile bütün diski silebilir. USB'den ya da sanal makinede denemek sorun değil: kurulumu başlatmadığın sürece diskine hiçbir şey yazılmaz. Kurmak için 11-31 Ocak 2027 arasında planlanan 1.1.1 betayı bekle.

1. ISO'yu [son sürüm](../../releases/latest) sayfasından indir ve SHA256 değerini dosyanın yanında yazanla karşılaştır.
2. balenaEtcher ya da Rufus ile en az 8 GB'lık bir USB belleğe yaz. Şimdilik Ventoy kullanma: BetelgeuseOS'un Ventoy ile açılmadığını bildirenler oldu.
3. Bilgisayarı USB'den başlat. Kurulum sihirbazı kendiliğinden açılır, **onu kapat** ve sistemi gez.

> [!WARNING]
> "Diski temizle ve kur" seçilen diskteki her şeyi siler. Önce dosyalarını yedekle.

Ayrıntılı anlatım: [kurulum rehberi](INSTALL.md#türkçe).

### Nasıl yapılıyor?

BetelgeuseOS tek kişilik bir proje. Kodun çoğu yapay zekâ yardımıyla yazıldı. Fikirler, tasarım kararları ve testler bir insana ait. Kod bağımsız bir denetimden geçmedi, bu yüzden şimdilik hassas verilerini burada tutma. Temelinde Debian 13 var, güvenlik güncellemeleri Debian'dan gelir.

### Hata bildirimi

[Issues](../../issues/new/choose) sayfasından **Bug report** formunu doldur: sürümün, gerçek bilgisayar mı sanal makine mi kullandığın, hatayı oluşturan adımlar ve varsa ekran görüntüsü.
