# Installing BetelgeuseOS

[Türkçe rehber aşağıda](#türkçe)

> [!CAUTION]
> **Do not install 1.1.0 on a disk that has files you need.** Its installer has serious bugs and can erase the whole disk, even if you do not choose "Erase disk and install". Trying it from a USB stick or in a virtual machine is fine: nothing is written to your disk unless you start the installation. Please wait for the 1.1.1 beta, planned for January 11–31, 2027.

## Before you start

- **Back up your files.** "Erase disk and install" deletes everything on the chosen disk.
- You need a USB stick of 8 GB or more (its contents will be erased) and an internet connection if you want the installer to download extra apps.
- Check the [system requirements](README.md#system-requirements).

## 1. Download

Download the ISO (for example `BetelgeuseOS-1.1.0.iso`) from the [Releases page](../../releases).

To check that the download is not damaged, compare its SHA256 with the value shown next to the file on the release page:

- **Windows (PowerShell):** `Get-FileHash .\BetelgeuseOS-1.1.0.iso -Algorithm SHA256`
- **Linux / macOS:** `sha256sum BetelgeuseOS-1.1.0.iso`

## 2. Write it to a USB stick

Use one of these free tools:

- **balenaEtcher** (Windows, macOS, Linux): choose the ISO, choose the USB stick, press Flash.
- **Rufus** (Windows): choose the ISO and press Start. If Rufus asks, pick **"Write in DD Image mode"**.

Do not use Ventoy for now: some users reported that BetelgeuseOS does not start from it.

## 3. Turn off Secure Boot

BetelgeuseOS does not support Secure Boot yet.

> [!WARNING]
> **Using Windows? Save your [BitLocker recovery key](https://account.microsoft.com/devices/recoverykey) before you change Secure Boot.** Windows may ask for it on the next start. If it does and you do not have the key, turn Secure Boot back on.

1. Restart the computer and open the firmware setup. The key is usually **F2**, **Del**, **F10** or **Esc**; it is shown briefly when the computer starts.
2. Find **Secure Boot** (often under *Security* or *Boot*) and set it to **Disabled**.
3. Save and exit (usually **F10**).

Older computers with a legacy BIOS have no Secure Boot; you can skip this step.

## 4. Start from the USB stick

Restart with the stick plugged in and open the boot menu. The key is usually **F12**, **F11**, **F8** or **Esc**. Choose the USB stick.

The boot animation appears, then the live desktop. The installer opens by itself after a few seconds. If you close it, you can open it again from the **Install BetelgeuseOS** icon on the desktop.

## 5. Run the installer (1.1.0: only on an empty disk or in a virtual machine)

1. **Language:** Türkçe or English. The installed system uses the language you pick here.
2. **Keyboard:** choose your layout and try it in the box below.
3. **Internet:** connect to Wi-Fi if you want apps downloaded during installation. You can skip this.
4. **Disk:**
   - **Erase disk and install:** uses the whole disk. You can also turn on disk encryption here.
   - **Install alongside Windows** and **Partition manually** open the advanced installer.
5. **Your account:** your name, user name, password and computer name. This password is the one you will use on the lock screen.
6. **Apps:** pick extra apps such as Steam, Discord, Spotify or VLC. If there is no internet, they are installed on the first start.
7. **Summary:** check everything and start. Installation takes about 10–30 minutes, depending on the disk.
8. When it finishes, remove the USB stick and restart.

On first start the Welcome app helps you finish setup. You can also set a PIN for the lock screen there.

## Virtual machines

BetelgeuseOS works in VMware Workstation, VirtualBox, QEMU and Hyper-V.

- **Type:** Linux › Debian 12 / 13 (64-bit), or "Other Linux 6.x kernel".
- **Memory:** 4096 MB (2048 MB works with Lite mode). **Processors:** 2–4. **Disk:** 30 GB or more.
- **Firmware:** UEFI, with **Secure Boot off**.
- **VirtualBox:** tick "Skip Unattended Installation" in the new VM wizard.
- **Hyper-V:** in the VM's Settings › Security, untick "Enable Secure Boot".
- **VMware:** if it says "Not enough physical memory", lower the VM's memory.

After installation, remove the ISO from the VM's virtual CD drive before restarting.

## Something went wrong?

Please [open a bug report](../../issues/new/choose) and tell us what you saw.

---

## Türkçe

> [!CAUTION]
> **1.1.0'ı içinde sana lazım dosyalar olan bir diske kurma.** Kurulumunda ciddi hatalar var, "Diski temizle ve kur"u seçmesen bile bütün diski silebilir. USB'den ya da sanal makinede denemek sorun değil: kurulumu başlatmadığın sürece diskine hiçbir şey yazılmaz. Kurmak için 11-31 Ocak 2027 arasında planlanan 1.1.1 betayı bekle.

### Başlamadan önce
- **Dosyalarını yedekle.** "Diski temizle ve kur" seçilen diskteki her şeyi siler.
- En az 8 GB'lık bir USB bellek gerekir (içindekiler silinir).

### 1. İndir
ISO dosyasını (örneğin `BetelgeuseOS-1.1.0.iso`) [sürümler](../../releases) sayfasından indir. İstersen sürüm sayfasında dosyanın yanında yazan SHA256 değeriyle karşılaştır (Windows'ta PowerShell: `Get-FileHash .\BetelgeuseOS-1.1.0.iso -Algorithm SHA256`).

### 2. USB'ye yaz
balenaEtcher ya da Rufus kullan. Rufus sorarsa **"DD Image modunda yaz"** seçeneğini seç. Şimdilik Ventoy kullanma: BetelgeuseOS'un Ventoy ile açılmadığını bildirenler oldu.

### 3. Secure Boot'u kapat
> [!WARNING]
> **Windows kullanıyorsan Secure Boot'a dokunmadan önce [BitLocker kurtarma anahtarını](https://account.microsoft.com/devices/recoverykey) kaydet.** Windows bir sonraki açılışta isteyebilir. İsterse ve anahtarın yoksa Secure Boot'u geri aç.

Bilgisayar açılırken **F2**, **Del**, **F10** ya da **Esc** ile ayarlara gir. **Secure Boot**'u **Disabled** yap, kaydedip çık (genelde **F10**). Eski BIOS'lu bilgisayarlarda bu adım yoktur.

### 4. USB'den başlat
USB takılıyken bilgisayarı yeniden başlat, açılış menüsünü aç (genelde **F12**, **F11**, **F8** ya da **Esc**) ve USB belleği seç. Canlı masaüstü açılır, kurulum sihirbazı birkaç saniye sonra kendiliğinden gelir. Kapatırsan masaüstündeki **BetelgeuseOS'u kur** simgesinden yeniden açabilirsin.

### 5. Kurulum (1.1.0: yalnızca boş diskte ya da sanal makinede)
Dil, klavye, internet, disk, hesap bilgileri (buradaki şifre kilit ekranında kullanılır), uygulamalar ve özet. Kurulum diske göre 10–30 dakika sürer. Bitince USB'yi çıkarıp yeniden başlat; Hoş geldin uygulaması kurulumu tamamlamana yardım eder, istersen orada PIN de ayarlayabilirsin.

### Sanal makine
Debian 64 bit seç, 4096 MB bellek (Hafif modla 2048 MB da olur), 2–4 işlemci, en az 30 GB disk, UEFI açık ve **Secure Boot kapalı**. VirtualBox'ta "Katılımsız kurulumu atla"yı işaretle. Kurulumdan sonra yeniden başlatmadan ISO'yu sanal CD sürücüsünden çıkar.
