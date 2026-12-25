# ÖYG 1 Programı · Bilişim Teknolojileri Dersi

**Büyükçekmece BİLSEM · 3. Hafta · 7–13 Aralık 2026**

**Son teslim tarihi: 7 Ocak 2027 Perşembe**

**Ders sunumu:** [Listeler ve döngüler (PDF)](sunum-listeler-ve-donguler.pdf)

## Python’da listeler ve döngüler

Bu haftanın görevleri [Sınıf listesi](soru1_sinif_listesi.py), [Not ortalaması](soru2_not_ortalamasi.py) ve [Tahmin oyunu+](soru3_tahmin_oyunu.py).

## Ödevlerini nasıl teslim edeceksin?

Soruları ve ipuçlarını bu sayfadan oku. **Çözümlerini daha önce benimle paylaştığın kendi GitHub depona kaydet.**

[Önceki ödevlerin](../README.md) çözümlerini de aynı depoda haftalarına göre düzenle. Her sorunun çözümünü ilgili haftanın klasöründe ayrı bir `.py` dosyasına kaydet.

| Hafta | Kendi depondaki klasör | İlk soru için örnek dosya yolu |
| --- | --- | --- |
| 1. hafta | `hafta-01` | `hafta-01/soru1.py` |
| 2. hafta | `hafta-02` | `hafta-02/soru1.py` |
| 3. hafta | `hafta-03` | `hafta-03/soru1.py` |

### Bu haftanın dosyalarını GitHub’da nasıl oluşturacaksın?

1. Kendi ödev deponun ana sayfasında **Add file → Create new file** seçeneğine tıkla.
2. İlk soru için dosya adı alanına `hafta-03/soru1.py` yaz. İlk dosyayı kaydettiğinde GitHub `hafta-03` klasörünü de oluşturur.
3. Çözümünü yaz ve **Commit changes** ile kaydet.
4. Deponun ana sayfasına dönüp diğer iki çözümü de aynı şekilde `hafta-03/soru2.py` ve `hafta-03/soru3.py` dosyalarına kaydet.

Programlarını çalıştırıp sonuçları kontrol et. Benimle paylaştığın depo bağlantısını yeniden göndermene gerek yok. Çalışmalarını haftalara göre düzenlediğinde gelişimini takip edebiliyor ve sana özel geri bildirim verebiliyorum.

## ⭐ 1. [Sınıf listesi](soru1_sinif_listesi.py) · Başlangıç

Beş arkadaşının adını bir listeye yaz. `for` döngüsüyle listedeki herkesi ayrı bir satırda selamla. Örneğin listede Ece varsa ekranda `Merhaba Ece!` yazsın.

**İpucu** 💡 Listeye `arkadaslar` adını verirsen döngüyü `for isim in arkadaslar:` satırıyla başlatabilirsin.

## ⭐⭐ 2. [Not ortalaması](soru2_not_ortalamasi.py) · Orta

Bir döngüyle kullanıcıdan beş not al ve her notu bir listeye ekle. Beş notun **ortalamasını**, **en yüksek notu** ve **en düşük notu** ekrana yazdır.

**İpucu** 💡 Döngüyü beş kez çalıştırmak için `range(5)`, her notu listeye eklemek için `append()` kullanabilirsin.

**Kontrol** · Sırayla 75, 90, 60, 85 ve 100 girdiğinde ortalama 82, en yüksek not 100, en düşük not 60 olmalı.

## ⭐⭐⭐ 3. [Tahmin oyunu+](soru3_tahmin_oyunu.py) · Meydan okuma

Sayı tahmin oyununda oyuncuya **en fazla 5 tahmin hakkı** ver. Oyuncu sayıyı bulduğunda oyunu bitir. Beşinci tahmini de yanlışsa `Kaybettin! Sayı ... idi` mesajını göster. Üç noktanın yerine doğru sayıyı yazdır.

**İpucu** 💡 `while` yerine `for deneme in range(1, 6):` kullanabilirsin.

**Kontrol** · Sayıyı beşinci denemede doğru tahmin ettiğinde kaybetme mesajı çıkmamalı. Beş yanlış tahminden sonra oyun altıncı bir tahmin istememeli.
