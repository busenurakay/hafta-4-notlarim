1. Docker Nedir ve Neden Kullanılır?
Nedir? Uygulamaları ve bu uygulamaların çalışması için gereken tüm kütüphaneleri, bağımlılıkları ve ayarları izole edilmiş standart paketler (konteynerler) halinde çalıştırmaya yarayan bir platformdur.

Neden Kullanılır? "Benim bilgisayarımda çalışıyordu ama sende hata veriyor" sorununu tamamen ortadan kaldırır. Örneğin ROS 2 Foxy gibi kurulumu işletim sistemi sürümüne (Ubuntu 20.04) sıkı sıkıya bağlı sistemleri, bilgisayarının ana sistemini bozmadan veya sanal makine gibi ağır kaynak tüketmeden her bilgisayarda aynı şekilde çalıştırmanı sağlar.

Docker, bu sorunu çözmek için programını ve onun çalışması için gereken her şeyi (ayarları, kütüphaneleri, işletim sistemi parçalarını) tek bir kapalı kutunun içine koyar. Bu kutuyu hangi bilgisayara götürürsen götür, içi hiç değişmediği için program her yerde birebir aynı şekilde çalışır.

Image ve Container arasındaki fark nedir?

Bunu Oyun CD'si ve Oynanan Oyun gibi düşünebiliriz:
Docker Image (İmaj): Programın henüz çalıştırılmamış, paketlenmiş halidir. Tıpkı bir oyun CD'si veya yemek tarifi gibidir. İçinde her şey hazırdır ama tek başına hareket etmez, üzerinde değişiklik yapamayız. Sadece bir kalıptır.

Docker Container (Konteyner): O kalıbın çalıştırılmış, canlı halidir. Yani CD'yi bilgisayara takıp oyunu başlatmandır. Artık içinde kod yazabilir, dosya oluşturabilir ve programı aktif olarak kullanabilirsin. Tek bir Image'dan (CD'den) birden fazla Container (açık oyun penceresi) çalıştırabilirsin.

SENSÖRLER:
