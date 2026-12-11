# Yavuzhan Önder — Portfolyo

3D çalışmalarımı içeren kişisel portfolyom. Blender çalışmalarını büyük görseller, çalışmaya göre değişen renkler ve animasyonlu geçişlerle sunar.

- Türkçe ve İngilizce arayüz
- 12 adet 3D çalışma
- Her çalışmada “Süreç ve bilgiler” ekranı: kısa anlatım, araçlar ve teknik bilgiler
- Kaynağı bulunan 11 çalışmada Wireframe, Clay, Materyal ve Son render aşamaları
- Ana sayfa bağlantısıyla girişte şehir filminden 4 saniyelik, sessiz ve geçilebilen intro
- Silah, tüfek ve kılıçta UV açılımı ve doku haritaları, maskotta UV açılımı
- Ana sayfada öne çıkan sekiz iş, tamamı için yatay koleksiyon
- Her çalışmanın kendi bağlantısı: `#/trex`, `#/guitar`; koleksiyon için `#/all`
- Bağlantı paylaşımları için önizleme görseli
- Kaynağı bulunan 11 çalışmada Cycles ana render ve Clay seçimi
- Render ve Clay arka planlarıyla bütünleşen, ekran boyutuna uyarlanan sunum
- Uygun çalışmalarda isteğe bağlı 3D görüntüleme
- İmlecin bulunduğu bölgeye scroll ile yakınlaştırma
- Masaüstü ve mobil uyumlu tasarım
- 3D koleksiyon için yansımalı yatay galeri
- Scroll ve sürükleme hızına göre 180–550 ms arasında değişen kart geçişleri
- Ekran yüksekliğine göre kesilmeden sönen yansımalar ve daha uzak galeri görünümü
- Espresso ve sıcak neon tonlarıyla sinematik görünüm
- Yumuşak görsel geçişleri, kısa metinler ve tamamen sessiz etkileşim
- Azaltılmış hareket tercihine uyum ve 3D sürükleme sonrası yumuşak kamera dönüşü

Neon sokak yalnızca görsel olarak yer alır; kaynağı bulunmadığı için 3D görüntüleme yoktur. Katana ve kın modeli orijinal doku haritalarıyla hazırlanmıştır. Rifle çalışması dokulu Cycles render, Clay ve isteğe bağlı 3D model içerir; GLB orijinal renk, metalik, pürüzlülük ve normal haritalarını taşır.

## Yerel önizleme

Bu klasörde `python -m http.server 8765` komutunu çalıştırıp tarayıcıda `http://localhost:8765/` adresini açın. Kurulum veya derleme gerekmez. 3D modeller yalnızca “3D görüntüle” düğmesine basıldığında yüklenir.

## Dosyalar

`index.html` ana sayfadır. `assets/` web görselleri, betikler, stiller ve hafif GLB modellerini içerir. `assets/images/process/` süreç görsellerini, `images/` ise özgün piksel boyutundaki WebP çıktılarını içerir; bunlar yalnızca tam görsel bağlantısıyla açılır. Önceki PNG ve JPG dosyaları Git geçmişindedir. Blender kaynakları bu depoya dahil değildir.

Arayüz animasyonları tarayıcının Web Animations API özelliğini kullanır. 3D görüntüleyici model-viewer kütüphanesinin lisansı `assets/vendor/` klasöründedir.
