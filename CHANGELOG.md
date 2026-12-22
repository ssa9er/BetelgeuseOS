# Changelog

[Türkçe](#türkçe)

## 1.1.0

### Added
- Game pack: installs Steam, Heroic, Lutris and an FPS counter in one go, from the "Do you play games?" question on first start or from Game Center › Platforms.
- Switch the FPS counter on or off in Game Center settings.
- Device rules so the Steam Controller and similar gamepads are recognised.
- "New" in the right-click menu on the desktop and in Files: folder, text, Word, Excel, PowerPoint, image, Python, web page and ZIP. Files also has a "+" button in its toolbar.
- Lock screen personalisation: drag the clock and widgets anywhere; add calendar, month, alarm, world clock, note and battery widgets; right-click to change size and look; place the profile picture on top or on the left.
- "Personalise" on the lock screen signs you in and takes you straight to that setting.
- Your own profile picture on the lock screen.
- Small previews of an app's open windows when you hover over it in the taskbar.
- New right-click menu for taskbar apps: recent items, tasks, pinning, closing windows.
- Weather app: city search, saved locations, hourly and 7-day forecast, an animated sky that follows the weather (drifting clouds, rain, snow, lightning, night stars), °C/°F option. The chosen city is also used by the desktop, calendar and lock screen weather.
- Confirm or change the automatically detected location on first start.
- Clicking the weather box in the calendar opens Weather.
- Caps Lock and Num Lock indicator on the lock screen.
- Virtual machine tools (VMware, QEMU/KVM): automatic screen resizing and shared clipboard.
- Clock synchronisation over the internet.

### Fixed
- The startup sound now plays only when the computer starts, not after signing out and in.
- "Forgot password" now switches from PIN to password entry and explains what to do.
- The "Password" / "PIN" hint disappearing while the field was focused on the lock screen.
- The Settings icon now matches the other icons.
- The network graph staying at 0: small traffic now shows in Kb/s, with separate lines for download and upload.
- When a window is maximised, the bottom bar attaches to the screen edge and the top bar hides until you move the pointer to the top. In the macOS style the dock at the bottom does the same.
- Black bits showing at window corners.
- The arrow button overlapping the gauges in the system usage panel.
- Open apps showing the wrong icon in the taskbar.
- The Start menu opening away from the Start button in the Windows and macOS styles.
- The clock being a few hours off in virtual machines.
- Automatic theme now switches to light at sunrise and dark at sunset for your location; "Automatic" stays selected in Settings.
- Desktop Trash: drag and drop onto it, emptying it, and its icon returning to empty.
- Emptying the Trash in Files leaving some files behind.
- The "No battery" indicator is now hidden on desktop computers and virtual machines.
- The top bar and dock now hide for fullscreen video and games.
- Lag while changing the cursor colour or size.
- A failed Android setup always blamed the internet connection; it now shows the real reason and details.

### Changed
- Start menu search now also matches app keywords (for example "notepad").
- The system usage panel now lists all running apps, not only background ones.
- Smaller ISO: extra fonts for rare languages and a server network card driver removed.
- Lite mode: turns on by itself on computers with less than 3 GB of memory; turns off the background sharing service and animated effects. Can also be switched in Settings › Appearance › Effects.
- Compressed memory (zram) now matches the memory size; fewer stalls on low-memory computers.
- Protection against the system freezing when memory runs out (earlyoom).
- Firefox tuned to use less memory.
- Smaller ISO: unneeded documentation removed.

---

# Türkçe

## 1.1.0 sürümü

### Eklenenler
- Oyun paketi: Steam, Heroic, Lutris ve FPS göstergesini tek seferde kurar. İlk açılışta "Oyun oynayacak mısın?" sorusundan ya da Oyun Merkezi › Platformlar’dan.
- Oyun Merkezi ayarlarında FPS göstergesini açıp kapatma.
- Steam Controller ve benzeri oyun kollarının tanınması için kurallar.
- Masaüstünde ve Dosyalar’da sağ tık menüsüne "Yeni": klasör, metin, Word, Excel, PowerPoint, resim, Python, web sayfası ve ZIP. Dosyalar’da araç çubuğuna da "+" düğmesi.
- Kilit ekranını kişiselleştirme: saati ve bileşenleri istediğin yere sürükle; takvim, ay takvimi, alarm, dünya saati, not ve pil bileşenleri ekle; boyut ve görünümlerini sağ tıkla değiştir; profil resmini üste ya da sola al.
- Kilit ekranından "Kişiselleştir" ile giriş yapıp doğrudan bu ayara gitme.
- Kilit ekranında kendi profil resmin.
- Görev çubuğunda bir uygulamanın üzerinde durunca açık pencerelerinin küçük önizlemesi.
- Görev çubuğundaki uygulamalara sağ tıklayınca yeni menü: son açılanlar, görevler, sabitleme, pencereyi kapatma.
- Hava Durumu uygulaması: şehir arama, kayıtlı konumlar, saatlik ve 7 günlük tahmin, hava durumuna göre hareketli gökyüzü (kayan bulutlar, yağmur, kar, şimşek, gece yıldızları), °C/°F seçimi. Seçilen şehir masaüstü, takvim ve kilit ekranındaki hava durumunda da kullanılır.
- İlk açılışta otomatik bulunan konumu onaylama veya değiştirme.
- Takvimdeki hava kutusuna tıklayınca Hava Durumu açılır.
- Kilit ekranında Caps Lock ve Num Lock göstergesi.
- Sanal makine araçları (VMware, QEMU/KVM): ekran boyutunun otomatik ayarlanması ve ortak pano.
- İnternetten saat eşitleme.

### Düzeltilenler
- Açılış sesi artık oturum kapatıp açınca değil, yalnızca bilgisayar açılınca çalıyor.
- "Şifremi unuttum" artık PIN yerine şifre girişine geçiyor ve ne yapacağını anlatıyor.
- Kilit ekranında imleç kutudayken "Şifre" / "PIN" yazısının kaybolması.
- Ayarlar simgesi diğer simgelerle uyumlu hâle getirildi.
- Ağ grafiğinde çizginin 0'da durması: küçük trafik artık Kb/sn olarak görünüyor, indirme ve yükleme ayrı çizgilerle çiziliyor.
- Bir pencere ekranı kaplayınca alt bar kenara yapışıyor, üst bar saklanıyor ve fareyi en üste götürünce geliyor. macOS tarzında aynısı alttaki dock için geçerli.
- Pencere köşelerinde görünen siyah parçalar.
- Sistem kullanımı panelindeki ok düğmesinin göstergelerin üzerine binmesi.
- Açık uygulamaların görev çubuğunda yanlış simgeyle görünmesi.
- Başlat menüsünün Windows ve macOS tarzında Başlat düğmesinden uzakta açılması.
- Sanal makinelerde saatin birkaç saat ileri ya da geri görünmesi.
- Otomatik tema: artık konumuna göre gün doğumunda açık, gün batımında koyu temaya geçiyor; Ayarlar'da "Otomatik" seçili kalıyor.
- Masaüstündeki çöp kutusu: dosyaları üzerine sürükleyip bırakma, boşaltma ve simgenin boşa dönmesi.
- Dosyalar uygulamasında çöp kutusunu boşaltmanın bazı dosyaları bırakması.
- Masaüstü bilgisayarlarda ve sanal makinelerde "Pil bulunmuyor" göstergesi artık gizleniyor.
- Tam ekran video ve oyunlarda üst bar ve dock artık gizleniyor.
- İmleç rengi ve boyutu değiştirilirken yaşanan takılma.
- Android kurulumu başarısız olduğunda hep "internet bağlantısı" yazması; artık asıl neden ve ayrıntılar gösteriliyor.

### Değişenler
- Metin Düzenleyici'nin adı artık "Not Defteri". Başlat araması uygulamaları anahtar kelimelerinden de buluyor.
- Sistem kullanımı paneli artık yalnızca arka plandakileri değil, çalışan bütün uygulamaları gösteriyor.
- Nadir diller için ek yazı tipleri ve sunucu ağ kartı sürücüsü çıkarılarak ISO küçültüldü.
- Hafif mod: 3 GB'tan az bellekli bilgisayarlarda kendiliğinden açılır; arka plan paylaşım hizmetini ve hareketli efektleri kapatır. Ayarlar › Görünüm › Efektler'den elle de açılıp kapatılabilir.
- Sıkıştırılmış bellek (zram) artık bellek boyutu kadar; az bellekli bilgisayarlarda daha az takılma.
- Bellek tükenince sistemin donmasını önleyen koruma (earlyoom).
- Firefox daha az bellek kullanacak şekilde ayarlandı.
- Gereksiz belgeler temizlenerek ISO küçültüldü.
