## LightTracker Plus LoRa APRS Yazılım Güncelleme Kılavuzu

Eğer elinizde [LightTracker Plus](https://github.com/lightaprs/LightTracker-Plus-1.0/) var ve yazılım güncellemesi ihtiyacı varsa aşağıdaki yöntemlerden birini kullanarak yazılım güncellemesi yapabilirsiniz.

<img src="https://raw.githubusercontent.com/lightaprs/LightTracker-Plus-1.0/main/images/lighttracker_plus_with_antenna.jpg" width="600">

### 1) Cihazı Programlama Moduna (Boot + Reset) Alma

Cihaza yazılım yüklemeden önce USB kablosu ile bilgisayara bağlamanız ve ardından cihazı açıkken (ON) programlama moduna almanız gerekiyor. Programlama moduna almak için de **önce** BOOT düğmesini basılı tutarken ardından RESET düğmesine basmamız ve sonra da her iki düğmeyi bırakmamız gerekiyor.

![image](https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/0ef39ae7-91a8-4fa5-83a8-313c6efb2637)

Bu işlem sonrası ekran donacak yani cihaz üzerindeki mevcut yazılım çalışmayacak, cihaz programlamaya hazır hale gelecektir. Eğer Windows işletim sistemi kullanıyorsanız cihazı programlama moduna düzgünce almayı başardıysanız, sanki bilgisayardan USB kablosu çıkarıp tekrar takmış gibi ses gelecektir.

### 2) ESPTOOL - Web Arayüzünden Yazılım Yükleme (1. Alternatif)

ESP32 tabanlı cihazlara yazılım yüklemenin en kolay yolu aşağıdaki adresi kullanarak Chrome aracılığı ile yükleme yapmaktır. Bu sayede bilgisayarınıza herhangi bir program yüklemek zorunda kalmazsınız.

[https://espressif.github.io/esptool-js/](https://espressif.github.io/esptool-js/)

Yukarıdaki linki bilgisayarınızdaki Chrome ile açtığınızda karşınıza aşağıdaki gibi bir sayfa gelecek.

<img width="542" alt="image" src="https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/498c6030-bf2b-4a41-b0b9-d4eed99d7b33">

Açılan sayfada önce "**Connect**" düğmesine tıklıyoruz ve karşımıza aşağıdaki gibi bir popup ekranı çıkıyor.

![image](https://github.com/lightaprs/LightLoRaAPRS/assets/48382675/ceb069dd-2134-47db-ade7-c280c2f6fba9)

Yukarıdaki popup ekranında da üzerinde "**USB JTAG/serial debug unit**" yazan satırı seçip ardından "Bağlan" düğmesine tıklıyoruz. 
Eğer "**USB JTAG/serial debug unit**" yazan bir satır çıkmaz ise ya cihazınızı ilk adımda anlattığımız şekilde programlama moduna alamamışsınızdır, ya da Windows işletim sistemindeki Aygıt Yöneticisi usb bağlantısına erişim izni vermemiştir.






