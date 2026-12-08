 **Docker Nedir ve Neden Kullanılır**?
Nedir? Uygulamaları ve bu uygulamaların çalışması için gereken tüm kütüphaneleri, bağımlılıkları ve ayarları izole edilmiş standart paketler (konteynerler) halinde çalıştırmaya yarayan bir platformdur.

Neden Kullanılır? "Benim bilgisayarımda çalışıyordu ama sende hata veriyor" sorununu tamamen ortadan kaldırır. Örneğin ROS 2 Foxy gibi kurulumu işletim sistemi sürümüne (Ubuntu 20.04) sıkı sıkıya bağlı sistemleri, bilgisayarının ana sistemini bozmadan veya sanal makine gibi ağır kaynak tüketmeden her bilgisayarda aynı şekilde çalıştırmanı sağlar.

Docker, bu sorunu çözmek için programını ve onun çalışması için gereken her şeyi (ayarları, kütüphaneleri, işletim sistemi parçalarını) tek bir kapalı kutunun içine koyar. Bu kutuyu hangi bilgisayara götürürsen götür, içi hiç değişmediği için program her yerde birebir aynı şekilde çalışır.

**Image ve Container arasındaki fark nedir**?

Bunu Oyun CD'si ve Oynanan Oyun gibi düşünebiliriz:
Docker Image (İmaj): Programın henüz çalıştırılmamış, paketlenmiş halidir. Tıpkı bir oyun CD'si veya yemek tarifi gibidir. İçinde her şey hazırdır ama tek başına hareket etmez, üzerinde değişiklik yapamayız. Sadece bir kalıptır.

Docker Container (Konteyner): O kalıbın çalıştırılmış, canlı halidir. Yani CD'yi bilgisayara takıp oyunu başlatmandır. Artık içinde kod yazabilir, dosya oluşturabilir ve programı aktif olarak kullanabilirsin. Tek bir Image'dan (CD'den) birden fazla Container (açık oyun penceresi) çalıştırabilirsin.

**SENSÖRLER**:

**3D LiDAR**: Çevreye saniyede yüz binlerce görünmez lazer ışını gönderip bu ışınların çarpıp geri dönme süresini ölçen sensördür. Bu sayede aracın etrafındaki yol, engel, yaya ve diğer araçların 3 boyutlu nokta bulutu (point cloud) haritasını çıkarır. Karanlıkta bile çok hassas mesafe ölçümü yapar ama renkleri veya trafik levhasındaki yazıları okuyamaz.

**ZED2 KAMERA**:Normal kameralar dünyayı düz bir fotoğraf (2D) gibi görürken, ZED 2 tıpkı kendi iki gözümüzle baktığımızda bir bardağın bizden ne kadar uzakta olduğunu ve yuvarlaklığını anlamamız gibi çalışır.iki merceğe sahip olan bir stereo (derinlik algılayan) kameradır.nesnelerin araca olan uzaklığını (derinliğini) de hesaplar. Trafik levhalarını, şeritleri ve nesnelerin türünü (insan, araba vb.) tanımak için kullanılır.

**GPS** (Küresel Konumlandırma Sistemi): Uydulardan gelen sinyalleri kullanarak aracın dünya üzerindeki mutlak konumunu (enlem ve boylamını) belirler. Navigasyon ve genel rota takibi için kullanılır; ancak tek başına birkaç metre yanılma payı olabilir ve tünellerde veya yüksek binaların arasında sinyali kesilebilir. Böyle durumlarda yine kamera,lidar ve imu devreye girer.Lidarla cevredeki nesnelerin 3 boyutlıu haritasını çkarır, kamera aracın seritte kalmasını sağlar, imu da aracın tünele girneden önceki konumuna göre hızına ve ivmesıne gore ne kadar yol alıp döndüğünü hesaplar

**IMU** (Ataletsel Ölçüm Birimi): İçerisinde ivmeölçer ve jiroskop bulunan, aracın iç kulaktaki denge organı gibi çalışan sensördür. Aracın ne kadar hızlandığını (ivmesini), hangi yöne ve ne kadar eğildiğini (dönüş açılarını) çok hızlı bir şekilde ölçer. GPS sinyalinin koptuğu veya geciktiği anlarda aracın o an nereye doğru hareket ettiğini takip etmeye yardımcı olur.

**ROS**
Otonom bir araçta ROS, aracın sinir sistemi ve ortak iletişim dili gibidir
Bir işletim sistemi (Windows veya Ubuntu gibi) değildir; Ubuntu'nun üzerinde çalışır ve aracın farklı parçalarının (kamera, LiDAR, motorlar, yapay zeka kodu) birbirleriyle standart ve hızlı bir şekilde haberleşmesini sağlar.**(örnek bir senaryo!)**

Otonom Araç Geliştiricileri Neden ROS Kullanır?

• Tekerleği yeniden icat etmemek için: Her otonom araç ekibi sıfırdan kamera sürücüsü, haritalama veya engel aşma kodu yazmak zorunda kalmaz; ROS'un hazır ve ücretsiz kütüphanelerini kullanır.

• Parçaları kolayca değiştirebilmek için: Aracın üzerindeki bir sensör bozulduğunda veya daha iyi bir modelle değiştirildiğinde tüm yazılımı baştan yazmak gerekmez; sadece o parçanın düğümünü güncellemek yeterlidir.

• Gerçek yola çıkmadan test edebilmek için: Geliştirilen otonom sürüş kodları, önce Gazebo veya CARLA gibi simülasyon ortamlarında sanal bir araca yüklenip trafikte test edilir, sorunsuz çalıştığından emin olunca gerçek araca aktarılır.


**RViz** (ROS Visualization): Robotun veya otonom aracın "kendi gözünden dünyayı nasıl gördüğünü" izlediğimiz **3 boyutlu görselleştirme** aracıdır. LiDAR'dan gelen noktaları, kameranın gördüğü nesneleri veya aracın çizdiği rotayı ekranda canlı olarak görmemizi ve sensörlerin doğru çalışıp çalışmadığını kontrol etmemizi sağlar.

**Gazebo:** Gerçek bir aracı sokağa çıkarmadan veya sensörlere para harcamadan önce kodlarımızı **sanal bir dünyada test etmemizi** sağlayan 3 boyutlu fizik simülasyonudur. Yerçekimi, sürtünme, çarpışma ve sensör gürültüsü gibi gerçek dünya koşullarını taklit eder; sanal bir araca sanal bir LiDAR takıp kodumuzu burada deneyebiliriz.

**Node (Düğüm)**: ROS sisteminde **tek bir belirli görevi yerine getiren** bağımsız küçük programlardır. Örneğin; sadece kameradan görüntü okuyan bir node, sadece engelleri tespit eden başka bir node ve sadece tekerleklere hız komutu gönderen ayrı bir node bulunur. Bir arızada tüm sistem çökmez, sadece ilgili node etkilenir.

**Topic (Konu / Kanal):** Node'ların birbirleriyle veri alışverişi yaptığı **haberleşme kanallarıdır**. Bir node veriyi belirli bir isimle (örneğin /arac_hizi) bu kanala yayınlar (Publisher), bu veriye ihtiyacı olan diğer node'lar da o kanala abone olup veriyi dinler (Subscriber). Tıpkı bir radyo yayını (Publisher) ve o frekansı açıp dinleyen radyolar (Subscriber) gibi çalışır.

**ROSBAG**
Nedir? ROS sisteminde çalışırken topic'ler üzerinden akan sensör verilerini ve mesajları (kamera görüntüleri, LiDAR nokta bulutları, GPS/IMU verileri vb.) zaman damgalarıyla birlikte bir dosyaya kaydetmeye ve daha sonra bu kaydı tekrar oynatmaya yarayan araçtır.

Ne İçin Kullanılır? Bunu otonom aracın **"kara kutusu"** veya bir **"ekran kaydı"** gibi düşünebiliriz. Gerçek bir aracı sürekli piste veya trafiğe çıkarmak maliyetli ve zordur. Bunun yerine araç sahadayken sensör verileri bir kez rosbag ile kaydedilir; daha sonra masa başında sanki araç o an gerçekten yoldaymış gibi bu kayıt tekrar oynatılarak (replay) algoritmalar test edilir ve hatalar ayıklanır.
• Sahada kaydedilen bir senaryo (örneğin ani yaya çıkması), ofis ortamında defalarca oynatılarak algılama ve karar verme algoritmaları iyileştirilir.
•  sensörlerin verilerini milisaniyelik zaman damgalarıyla saklayarak verilerin birbirleriyle uyumlu işlenmesini sağlar.
•  Yapay zeka ve derin öğrenme modellerini (nesne tanıma, şerit takibi vb.) eğitmek için ham sensör verilerinin toplanıp etiketlenmesinde kullanılır.
• Otonom sürüş sırasında yaşanan beklenmedik bir manevranın veya hatanın kaynağını geriye dönük incelemeye olanak tanır.

**BİR ROSBAG KAYDI NASIL ALINIR**
**Kayıt Alma (Record):**

Belirli bir topic'i kaydetmek için: ros2 bag record /topic_adi (Örneğin: ros2 bag record /arac_hizi)

O an sistemde aktif olan tüm topic'leri kaydetmek için: ros2 bag record -a (-a "all" yani hepsi anlamına gelir).

Kaydı durdurmak için terminalde Ctrl + C tuşlarına basılır; bulunduğu klasöre kayıt dosyalarını içeren bir klasör oluşturur.

**Kayıt Hakkında Bilgi Alma (Info):**

Kaydın ne kadar sürdüğünü, boyutunu ve içinde hangi topic'lerin olduğunu görmek için: ros2 bag info <kayit_klasoru_adi>

**Kaydı Oynatma (Play):**

Alınan kaydı sisteme sanki canlı sensör verisi geliyormuş gibi tekrar yayınlamak için: ros2 bag play <kayit_klasoru_adi>

Kayıt oynatılırken başka bir terminalde ros2 topic echo veya RViz açarak geçmişte kaydedilen verileri canlıymış gibi izleyebilirsin.

_Kırmızı ışıkta sert fren senaryosu:_
• Sorun: Otonom araç kırmızı ışıkta çok geç ve sert fren yaparak duruyor.

• Kayıt: Sahada sadece ön kamera görüntüsü (/kamera/goruntu) ve hız komutu (/arac/hiz_komutu) ros2 bag record ile kaydedilir.

• Analiz: Kayıt ofiste tekrar oynatılır (ros2 bag play). Kameranın kırmızı ışığı zamanında gördüğü, ancak fren komutunun ışığa çok yaklaşıldığında üretildiği tespit edilir.

• Çözüm: Frenleme mesafesi ayarı güncellenir ve araç tekrar trafiğe çıkarılmadan aynı kayıt üzerinden test edilerek sorunun çözüldüğü doğrulanır.




