# LightTracker Plus LightLoRaAPRS Software Update Guide

If you have the [LightTracker Plus](https://github.com/lightaprs/LightTracker-Plus-1.0/) and need a software update, you can perform the update using one of the following methods.

**NOTE:** If the methods below seem difficult and you have a computer with Wi-Fi capability at home, you can update more easily using [the method described in this link](https://github.com/lightaprs/LightLoRaAPRS/wiki/Web-(OTA)-Firmware-Update).

<img src="https://raw.githubusercontent.com/lightaprs/LightTracker-Plus-1.0/main/images/lighttracker_plus_with_antenna.jpg" width="600">

## 1) Downloading the Firmware (Software) File
You can download the latest software by clicking on the zip file of the latest version as shown below from https://github.com/lightaprs/LightLoRaAPRS/releases. While this page was prepared, the most current version was **v1.0.4**, but if there is a newer version available at the time you read this, you can download it.

![image](https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/d91debcc-f684-48af-9786-559e327574e9)

After downloading the zip file in the format **lightracker_plus_aprs_firmware_vX_X_X.zip** to your computer, you can proceed to the next step by extracting it.

## 2) Putting the Device into Programming Mode (Boot + Reset)
Before loading software onto the device, you need to connect it to your computer via a USB cable and then put the device into programming mode while it is powered on. To enter programming mode, **first** hold down the "BOOT" button, then press the "RESET" button, and finally release both buttons.

![image](https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/0ef39ae7-91a8-4fa5-83a8-313c6efb2637)

After this process, the screen will freeze, meaning the existing software on the device will not run, and the device will become ready for programming. If you are using a Windows operating system and have successfully entered programming mode for the device, you will hear a sound similar to unplugging and re-plugging the USB cable from the computer.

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

