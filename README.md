🔗 Markov Zinciri Simülasyonu

📌 Proje Açıklaması
Bu projede Markov Zincirleri kullanılarak bir sistemin zaman içerisindeki durum değişimleri incelenmiştir. 

Başlangıçta verilen bir durum vektörü ve geçiş matrisi kullanılarak, sistemin her adımda nasıl değiştiği hesaplanmış ve uzun vadede hangi duruma yakınsadığı gözlemlenmiştir.

🎯 Amaç
- Markov Zincirlerinin temel mantığını anlamak
- Geçiş matrisi ile durum değişimlerini hesaplamak
- Sistemin zamanla nasıl davrandığını incelemek
- Uzun vadeli denge durumunu (steady state) gözlemlemek

🧠 Kullanılan Yöntem

Başlangıç Durumu
Sistemin başlangıçtaki durumu bir vektör ile ifade edilir.

Geçiş Matrisi
Durumlar arasındaki geçiş olasılıklarını gösterir.

- Her satır bir olasılık dağılımıdır
- Satırların toplamı 1’e eşittir

🔄 Hesaplama

Her adımda yeni durum şu şekilde hesaplanır:

vₙ₊₁ = P × vₙ

Bu işlem tekrarlandıkça sistemin davranışı gözlemlenir.

📈 Sonuç

- Başlangıçta durumlar değişkenlik gösterir
- Zamanla sistem belirli bir dağılıma yakınsar
- Bu dağılım "steady state" olarak adlandırılır
- Farklı başlangıç değerleri denense bile sonuç aynı noktaya yaklaşır

📊 Görselleştirme

Durumların zaman içerisindeki değişimi grafik ile gösterilmiştir.

📦 Kullanılan Teknolojiler
- Python
- NumPy
- Matplotlib
- Jupyter Notebook

🚀 Nasıl Çalıştırılır

```bash
pip install numpy matplotlib notebook
jupyter notebook
