# nvrpos

**[English](#english) · [Türkçe](#türkçe)**

---

## English

### Record your POS screen on your NVR, like any IP camera

nvrpos turns a Windows computer into an **ONVIF / RTSP IP camera** whose picture is the computer's own screen. Your NVR or video management software finds it and adds it like any other camera. From then on it records the screen next to your other cameras: on the same timeline, with the same playback, under the same retention rules.

No capture card, HDMI splitter or extra hardware is needed. One small program runs as a Windows service.

### What it is used for

- **Retail and markets:** see on the recording what the cashier rang up, next to the camera over the till. Settles disputes about receipts, discounts, voids and refunds.
- **Restaurants and cafés:** record the POS or kitchen order screen with the counter camera.
- **Fuel stations and kiosks:** keep the payment screen in the same archive as the forecourt cameras.
- **Pharmacies, clinics, front desks:** keep a record of screen activity for audit and training.
- **Production and control rooms:** record HMI/SCADA or monitoring screens next to the process cameras.
- **Any shared PC:** know what happened on screen, and when, without a separate recording tool.

### Features

- **ONVIF Profile S:** NVRs find it on the network (WS-Discovery) or you add it by IP address.
- **H.264 over RTSP:** a main stream (up to 1920×1080, 15 fps by default) and a light sub stream for live view. RTSP over TCP or UDP.
- **JPEG snapshot** for NVR thumbnails and events.
- **Camera name and date/time** written on the picture (can be turned off).
- **Runs as a Windows service:** it starts with Windows and records the sign-in screen and whichever user is signed in. It follows user switching.
- **Password protected:** the stream, ONVIF and uninstalling all need the user name and password set at install.
- **Automatic, signed updates:** installed PCs update themselves from this page. A file whose signature does not match is never installed.
- **English and Turkish:** chosen from the Windows display language, with a switch in the setup window.
- **Small and light:** a single executable. The H.264 encoder (Cisco OpenH264) is downloaded from Cisco during setup.

### Requirements

- Windows 7 SP1 / POSReady 7 or later, including Windows 10 and 11. 32-bit, 64-bit and ARM64 builds are available.
- An NVR or VMS that can add ONVIF Profile S cameras or generic RTSP streams.
- Internet during setup, to download OpenH264 from Cisco. Without internet, put the `openh264-…dll` file next to the setup file.

### Before installing

- **Antivirus:** turn it off until setup ends, or add `C:\Program Files\nvrpos` as an exception; turn it back on afterwards. *Why:* nvrpos captures the screen, sends it over the network and installs a service, and it is not code-signed yet, so some antivirus programs take it for malware by mistake and delete its files during setup.
- **"Windows protected your PC"** (SmartScreen): click **More info** > **Run anyway**.
- **"Smart App Control blocked this app"** (Windows 11): Windows Security > App & browser control > Smart App Control settings > **Off**. Once off, it can be turned on again only by reinstalling Windows.
- **Downloaded file blocked:** right-click > Properties > tick **Unblock** > OK.

### Install

1. Download from the [latest release](https://github.com/bulutsemih/nvrpos-releases/releases/latest):
   - `nvrpos-kurulum.exe` for 64-bit Windows (most PCs),
   - `nvrpos-kurulum-32bit.exe` for 32-bit Windows (older POS terminals),
   - `nvrpos-arm64.exe` for Windows on ARM.
2. Double-click it and confirm the Windows administrator prompt.
3. Choose a user name and password (8–16 characters). Keep the default ports unless they are taken.
4. Press **Install**. The summary shows the address to add on the NVR.

### Settings and tray icon

An nvrpos icon by the clock shows whether the screen is being sent and the license state. **Settings** (from the icon or the Start menu, *nvrpos settings*) asks for the Windows administrator and the nvrpos password, then changes the camera name, frame rate, bitrates, ports, the name/time text, the mouse pointer, the user name and password, and the license. The icon can be hidden there.

### Add it to the NVR

- **ONVIF (recommended):** search for cameras on the NVR, or add one manually. Use the PC's IP address, port `8000` and the user name and password from setup.
- **RTSP (generic):**
  - main stream: `rtsp://<PC-IP>:554/screenlive`
  - sub stream: `rtsp://<PC-IP>:554/screensub`

Setup opens the firewall for these ports. Use a fixed IP for the PC (or a DHCP reservation) so the NVR always finds it.

### Trial and license

- Without a license nvrpos runs as a **14-day trial** with every feature. During the trial a band along the bottom of the picture shows the days left, the price and how to reach us. When the trial ends the video stops.
- To license a PC, press **Request license** in the setup window. Your details and the PC's machine code are sent to us. When the license is issued, the program fetches the key by itself and it also arrives by e-mail.
- A license belongs to one computer (its machine code). Reinstalling nvrpos on the same Windows keeps the license.

### Uninstall

Start menu → **Uninstall nvrpos**, or Settings → Apps. Both ask for the user name and password set at install.

### Contact

Semih BULUT · +90 541 810 00 51 · semihbulut@hotmail.com · [www.tokatotomasyon.com](https://www.tokatotomasyon.com)

This repository holds only the signed release files of nvrpos, not its source code.

---

## Türkçe

### Kasa ekranınızı NVR'da bir IP kamera gibi kaydedin

nvrpos, bir Windows bilgisayarı görüntüsü kendi ekranı olan bir **ONVIF / RTSP IP kameraya** dönüştürür. NVR'ınız ya da video yönetim yazılımınız onu bulur ve diğer kameralar gibi ekler. Bundan sonra ekran diğer kameralarınızın yanında kaydedilir: aynı zaman çizelgesinde, aynı izleme ekranında, aynı saklama kurallarıyla.

Görüntü yakalama kartı, HDMI çoklayıcı ya da ek donanım gerekmez. Windows hizmeti olarak çalışan tek bir küçük program yeterlidir.

### Ne işe yarar

- **Market ve mağazalar:** kasiyerin kasaya ne girdiğini, kasanın üstündeki kameranın yanında kayıtta görün. Fiş, indirim, iptal ve iade anlaşmazlıklarını çözer.
- **Restoran ve kafeler:** POS'u ya da mutfak sipariş ekranını tezgâh kamerasıyla birlikte kaydedin.
- **Akaryakıt istasyonları ve büfeler:** ödeme ekranını pist kameralarıyla aynı arşivde tutun.
- **Eczane, klinik ve resepsiyonlar:** denetim ve eğitim için ekranda yapılanların kaydını tutun.
- **Üretim ve kontrol odaları:** HMI/SCADA ya da izleme ekranlarını süreç kameralarının yanında kaydedin.
- **Ortak kullanılan her bilgisayar:** ayrı bir kayıt programı olmadan ekranda ne olduğunu ve ne zaman olduğunu bilin.

### Özellikler

- **ONVIF Profile S:** NVR'lar onu ağda bulur (WS-Discovery) ya da IP adresiyle elle eklersiniz.
- **RTSP üzerinden H.264:** ana akış (en fazla 1920×1080, varsayılan 15 fps) ve canlı izleme için hafif bir alt akış. RTSP TCP ya da UDP ile çalışır.
- NVR küçük resimleri ve olaylar için **JPEG anlık görüntü**.
- Görüntü üzerinde **kamera adı ve tarih/saat** yazısı (kapatılabilir).
- **Windows hizmeti olarak çalışır:** Windows ile birlikte açılır. Giriş ekranını ve oturum açan kullanıcıyı kaydeder, kullanıcı değişince onu takip eder.
- **Şifre korumalı:** görüntü, ONVIF ve programı kaldırmak, kurulumda belirlenen kullanıcı adı ve şifreyi ister.
- **Otomatik ve imzalı güncelleme:** kurulu bilgisayarlar kendilerini bu sayfadan günceller. İmzası tutmayan dosya asla kurulmaz.
- **Türkçe ve İngilizce:** Windows'un diline göre seçilir, kurulum penceresinden değiştirilebilir.
- **Küçük ve hafif:** tek bir exe dosyası. H.264 kodlayıcı (Cisco OpenH264) kurulum sırasında Cisco'dan indirilir.

### Gereksinimler

- Windows 7 SP1 / POSReady 7 ve sonrası, Windows 10 ve 11 dahil. 32 bit, 64 bit ve ARM64 sürümleri var.
- ONVIF Profile S kamera ya da genel RTSP akışı ekleyebilen bir NVR veya VMS.
- Kurulum sırasında OpenH264'ü Cisco'dan indirmek için internet. İnternet yoksa `openh264-…dll` dosyasını kurulum dosyasının yanına koyun.

### Kurmadan önce

- **Antivirüs:** kurulum bitene kadar kapatın ya da `C:\Program Files\nvrpos` klasörünü istisnalara ekleyin; kurulumdan sonra yeniden açın. *Neden:* nvrpos ekranı yakalayıp ağdan gönderir ve hizmet kurar; henüz kod imzası da yok. Bu yüzden bazı antivirüsler onu yanlışlıkla zararlı sanıp kurulum sırasında dosyalarını siler.
- **"Windows bilgisayarınızı korudu"** (SmartScreen): **Ek bilgi** > **Yine de çalıştır**.
- **"Akıllı Uygulama Denetimi bu uygulamayı engelledi"** (Windows 11): Windows Güvenliği > Uygulama ve tarayıcı denetimi > Akıllı Uygulama Denetimi ayarları > **Kapalı**. Kapatıldıktan sonra yalnızca Windows yeniden kurulursa açılabilir.
- **İndirilen dosya engelliyse:** sağ tık > Özellikler > **Engellemeyi kaldır** kutusunu işaretleyin > Tamam.

### Kurulum

1. [Son sürümden](https://github.com/bulutsemih/nvrpos-releases/releases/latest) indirin:
   - 64 bit Windows için `nvrpos-kurulum.exe` (çoğu bilgisayar),
   - 32 bit Windows için `nvrpos-kurulum-32bit.exe` (eski POS cihazları),
   - ARM işlemcili Windows için `nvrpos-arm64.exe`.
2. Çift tıklayın ve Windows'un yönetici onayını verin.
3. Bir kullanıcı adı ve şifre (8–16 karakter) belirleyin. Portlar doluysa değiştirin, değilse olduğu gibi bırakın.
4. **Kur**'a basın. Özet ekranında NVR'a eklenecek adres görünür.

### Ayarlar ve tepsi simgesi

Saatin yanındaki nvrpos simgesi ekranın gönderilip gönderilmediğini ve lisans durumunu gösterir. **Ayarlar** (simgeden ya da Başlat menüsünden *nvrpos ayarları*) Windows yönetici onayı ve nvrpos şifresi ister; kamera adı, kare hızı, bit hızları, portlar, ad/saat yazısı, fare imleci, kullanıcı adı, şifre ve lisans buradan değiştirilir. Simge de buradan gizlenebilir.

### NVR'a ekleme

- **ONVIF (önerilen):** NVR'da kamera arayın ya da elle ekleyin. Bilgisayarın IP adresini, `8000` portunu ve kurulumdaki kullanıcı adı ile şifreyi girin.
- **RTSP (genel):**
  - ana akış: `rtsp://<PC-IP>:554/screenlive`
  - alt akış: `rtsp://<PC-IP>:554/screensub`

Kurulum bu portlar için güvenlik duvarını açar. NVR'ın bilgisayarı her zaman bulabilmesi için bilgisayara sabit bir IP (ya da DHCP rezervasyonu) verin.

### Deneme ve lisans

- Lisans olmadan nvrpos bütün özellikleriyle **14 gün deneme** olarak çalışır. Deneme süresince görüntünün altındaki şeritte kalan gün, fiyat ve iletişim bilgisi yazar. Deneme süresi bitince görüntü durur.
- Lisans için kurulum penceresinde **Lisans iste** düğmesine basın. Bilgileriniz ve bilgisayarın makine kodu bize ulaşır. Lisans verildiğinde program anahtarı kendisi alır, anahtar ayrıca e-postayla da gelir.
- Lisans tek bir bilgisayara (makine koduna) aittir. Aynı Windows'a nvrpos'u yeniden kurmak lisansı korur.

### Kaldırma

Başlat menüsü → **nvrpos'u kaldır** ya da Ayarlar → Uygulamalar. İkisi de kurulumda belirlenen kullanıcı adı ve şifreyi ister.

### İletişim

Semih BULUT · +90 541 810 00 51 · semihbulut@hotmail.com · [www.tokatotomasyon.com](https://www.tokatotomasyon.com)

Bu depoda nvrpos'un yalnızca imzalı sürüm dosyaları bulunur, kaynak kodu yoktur.
