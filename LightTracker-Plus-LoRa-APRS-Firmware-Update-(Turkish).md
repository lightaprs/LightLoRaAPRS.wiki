# LightTracker Plus LightLoRaAPRS Yazılım Güncelleme Kılavuzu

Eğer elinizde [LightTracker Plus](https://github.com/lightaprs/LightTracker-Plus-1.0/) var ve yazılım güncellemesi ihtiyacı varsa aşağıdaki yöntemlerden birini kullanarak yazılım güncellemesi yapabilirsiniz.

**NOT:** Eğer aşağıdaki yöntem zor gelirse ve evinizde Wi-Fi özelliği olan bir bilgisayarınız varsa [bu linkte anlatılan](https://github.com/lightaprs/LightLoRaAPRS/wiki/Web-(OTA)-Firmware-Update) yöntemle daha kolay bir şekilde güncelleme yapabilirsiniz.

<img src="https://raw.githubusercontent.com/lightaprs/LightTracker-Plus-1.0/main/images/lighttracker_plus_with_antenna.jpg" width="600">

## 1) Firmware (Yazılım) Dosyasını İndirme

Güncel yazılımı [https://github.com/lightaprs/LightLoRaAPRS/releases](https://github.com/lightaprs/LightLoRaAPRS/releases) adresinden aşağıdaki gibi en son versiyonun zip dosyasına tıklayarak indirebilirsiniz. Bu sayfa hazırlanırken en güncel version **v1.0.4** idi, fakat siz bu yazıyı okurken daha güncel bir versiyon varsa onu indirebilirsiniz.

![image](https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/d91debcc-f684-48af-9786-559e327574e9)

**lightracker_plus_aprs_firmware_vX_X_X.zip** formatındaki zip dosyasını bilgisayarınıza indirdikten sonra açıp bir sonraki adıma geçebilirsiniz. 

## 2) Cihazı Programlama Moduna (Boot + Reset) Alma

Cihaza yazılım yüklemeden önce USB kablosu ile bilgisayara bağlamanız ve ardından cihazı açıkken (ON) programlama moduna almanız gerekiyor. Programlama moduna almak için de **önce** BOOT düğmesini basılı tutarken ardından RESET düğmesine basmamız ve sonra da her iki düğmeyi bırakmamız gerekiyor.

![image](https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/0ef39ae7-91a8-4fa5-83a8-313c6efb2637)

Bu işlem sonrası ekran donacak yani cihaz üzerindeki mevcut yazılım çalışmayacak, cihaz programlamaya hazır hale gelecektir. Eğer Windows işletim sistemi kullanıyorsanız cihazı programlama moduna düzgünce almayı başardıysanız, sanki bilgisayardan USB kablosu çıkarıp tekrar takmış gibi ses gelecektir.

## 3) ESPTOOL - Web Arayüzünden Yazılım Yükleme (1. Alternatif)

ESP32 tabanlı cihazlara yazılım yüklemenin en kolay yolu aşağıdaki adresi kullanarak Chrome aracılığı ile yükleme yapmaktır. Bu sayede bilgisayarınıza herhangi bir program yüklemek zorunda kalmazsınız.

[https://espressif.github.io/esptool-js/](https://espressif.github.io/esptool-js/)

Yukarıdaki linki bilgisayarınızdaki Chrome ile açtığınızda karşınıza aşağıdaki gibi bir sayfa gelecek.

<img width="542" alt="image" src="https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/498c6030-bf2b-4a41-b0b9-d4eed99d7b33">

Açılan sayfada önce "**Connect**" düğmesine tıklıyoruz ve karşımıza aşağıdaki gibi bir popup ekranı çıkıyor.

![image](https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/ceb069dd-2134-47db-ade7-c280c2f6fba9)

Yukarıdaki popup ekranında da üzerinde "**USB JTAG/serial debug unit**" yazan satırı seçip ardından "Bağlan" düğmesine tıklıyoruz. 

**ÖNEMLİ NOT:** Eğer "**USB JTAG/serial debug unit**" yazan bir satır çıkmaz ise, ya cihazınızı ilk adımda anlattığımız şekilde programlama moduna alamamışsınızdır, ya da Windows işletim sistemindeki Aygıt Yöneticisi usb bağlantısına erişim izni vermemiştir.

<img width="686" alt="image" src="https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/bb5f0caa-0d53-40c6-96d3-170218ef744b">

"**Bağlan**" dedikten sonra ana sayfadaki siyah konsol ekranında yukarıda kırmızı çerçeve içine alınmış mesajlar çıktı ise cihazını yazılım (firmware) yüklemeye hazır demektir.

<img width="607" alt="image" src="https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/a2fd7e1a-6d7b-481e-b281-225cca5aa8c9">

**ÖNEMLİ NOT:** zip dosyasını açınca içinde iki farklı firmware dosyası farkedeceksiniz. "**firmware_low_power_for_tracker_and_digipeater.bin**" olan daha düşük işlemci hızı ile derlenmiş ve dolayısıyla daha az güç tüketen bir firmware. Lakin sadece Tracker ve Digipeater modlarında kullanılabiliyor. iGate modunda Wi-Fi bağlantısı gerektiği için düşük işlemci hızlarında sorun oluyor. Özellikle eğer Tracker modunu kullanıyor ve pil tüketimi önemliyse bu dosyayı yükleyebilirsiniz.

Yazılım dosyasını (firmware) seçmeden önce ilk olarak Flash Address değerini **0x10000** olarak değiştiriyoruz. 
(**ÖNEMLİ:** Sayfa yüklendiğinde hazır olarak 0x1000 değeri geliyor, o değeri 0x10000 yapmanız gerekiyor. Yani sonuna bir sıfır daha eklenecek.)

**Flash Address:** 0x10000

**File         :** firmware_vX_X_X.bin

İkinci olarak da "**Choose File**" seçeneğini kullanarak indirdiğimiz firmware_vX_X_X.bin dosyasını seçiyoruz.

**ÖNEMLİ NOT:** Firmware güncellemesi cihazdaki konfigürasyon ayarlarını (çağrı kodunuz, wi-fi şifreleri, vs.) silmez veya sıfırlamaz. Onların sıfırlanması için başka bir dosyanın (spiffs.bin) başka bir flash adresine yüklenmesi gerekiyor. Bu konudaki bilgiyi yazının sonunda bulabilirsiniz. 

<img width="562" alt="image" src="https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/8665836a-1643-4a5f-b9f0-5e9ae820fd6c">

Flash Adresini **0x10000** olarak güncelledikten ve firmware dosyasını seçtikten sonra da aşağıdaki ekran görüntüsündeki gibi "**Program**" düğmesine tıklıyoruz.

<img width="662" alt="image" src="https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/043d36e0-0382-4243-86a7-daadbab35317">

Ardından cihaza yazılım yükleme işlemi başlıyor. Yaklaşık 7-8 saniye süren işlem sonrasında konsol ekranının en altında aşağıdaki gibi bir log görüyor olmanız lazım.

<img width="628" alt="image" src="https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/01f97ff6-7cce-413c-8086-42165e1d3004">

Artık cihazınızın kapatıp/açıp yeni yazılımın devreye girip girmediğini kontrol edebilirsiniz. Cihaz ilk açılırken ekranda kısa bir süre "Version" bilgisini göstermektedir. Eğer yüklediğiniz versiyon ile ekranda çıkan aynı ise güncelleme işlemi sorunsuz olmuş demektir.

### Konfigürasyon Dosyalarını Yükleme/Sıfırlama

Eğer cihazınızdaki tüm ayarları sıfırlamak istiyorsanız, ya da cihaza daha önce hiç konfigürasyon dosyası yüklenmediyse (ya da cihazın flash'ı silindi) ise aşağıdaki gibi "**spiffs.bin**" dosyasının da güncellenmesi gerekiyor flash adresi olarak da "0x670000" seçilerek.

<img width="600" alt="image" src="https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/bad3059f-14c2-4f6d-98dd-0ee13d07e622">

**Flash Address:** 0x670000

**File         :** spiffs.bin

Unutmayın bu işlemi yaparsanız mevcut ayarlarınız sıfırlanacaktır. Tekrar tanımlamak zorunda kalırsınız.

## 4) ESP32 FLASH DOWNLOAD TOOL - Program ile Yazılım Yükleme (2. Alternatif)

Eğer yukarıdaki yöntemle yani Chrome ile güncelleme yapamadıysanız o zaman aşağıdaki linkten Windows bilgisayarınıza yükleyeceğiniz program ile de program yüklemesi yapabilirsiniz.

[https://www.espressif.com/en/support/download/other-tools](https://www.espressif.com/en/support/download/other-tools)

Yukarıdaki linkteki sayfayı açtığınızda aşağıdaki ekran görüntüsündeki linke tıklayarak indirme işletimini başlatabilirsiniz.

<img width="682" alt="image" src="https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/5b8a657f-f814-45e3-b2b0-35d182977e09">

Programı indirdikten sonra ilk açtığınızda aşağıdaki seçimleri yapıyorsunuz.

![image](https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/3d1f8b84-095e-44b9-8fbf-b0326fe13be8)

Ardından açılan ekranda yine indirdiğimiz firmware dosyasını seçip Flash Adresini de "**0x10000**" olarak güncelliyoruz. USB'nin bağlı olduğu COM portunu seçtikten sonra da güncelleme işlemini başlatıyoruz.

![image](https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/943cf22e-988a-441e-831a-1144867f367d)

