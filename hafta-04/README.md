# ÖYG 1 Programı · Bilişim Teknolojileri Dersi

**Büyükçekmece BİLSEM · 4. Hafta · 18–24 Aralık 2026**

**Son teslim tarihi: 7 Ocak 2027 Perşembe**

**Ders sunumu:** [Sözlükler (PDF)](sunum-sozlukler.pdf)

## Python’da sözlükler

Bu haftanın görevleri [Sözlük oluşturma](soru1_sozluk_olusturma.py) ve [Sözlüğe veri ekleme](soru2_sozluge_veri_ekleme.py).

## Ödevlerini nasıl teslim edeceksin?

Soruları ve ipuçlarını bu sayfadan oku. **Çözümlerini daha önce benimle paylaştığın kendi GitHub depona kaydet.**

[Önceki ödevlerin](../README.md) çözümlerini de aynı depoda haftalarına göre düzenle. Her sorunun çözümünü ilgili haftanın klasöründe ayrı bir `.py` dosyasına kaydet.

| Hafta | Kendi depondaki klasör | İlk soru için örnek dosya yolu |
| --- | --- | --- |
| 1. hafta | `hafta-01` | `hafta-01/soru1.py` |
| 2. hafta | `hafta-02` | `hafta-02/soru1.py` |
| 3. hafta | `hafta-03` | `hafta-03/soru1.py` |
| 4. hafta | `hafta-04` | `hafta-04/soru1.py` |

### Bu haftanın dosyalarını GitHub’da nasıl oluşturacaksın?

1. Kendi ödev deponun ana sayfasında **Add file → Create new file** seçeneğine tıkla.
2. İlk soru için dosya adı alanına `hafta-04/soru1.py` yaz. İlk dosyayı kaydettiğinde GitHub `hafta-04` klasörünü de oluşturur.
3. Çözümünü yaz ve **Commit changes** ile kaydet.
4. Deponun ana sayfasına dönüp ikinci çözümü de aynı şekilde `hafta-04/soru2.py` dosyasına kaydet.

Programlarını çalıştırıp sonuçları kontrol et. Benimle paylaştığın depo bağlantısını yeniden göndermene gerek yok. Çalışmalarını haftalara göre düzenlediğinde gelişimini takip edebiliyor ve sana özel geri bildirim verebiliyorum.

## ⭐ 1. [Sözlük oluşturma](soru1_sozluk_olusturma.py) · Başlangıç

Seçtiğin bir veri setine ait sözlük oluştur. Sözlüğün çıktılarını yazdırmak için gerekli olan anahtarlara ait değerleri ekranda listele. Örneğin sözlüğünde `"Fransa": "Paris"` varsa `Fransa` anahtarının değeri olan `Paris` ekranda görünsün.

**İpucu** 💡 Sözlüğe `sozluk` adını verirsen bir anahtarın değerine `sozluk["Fransa"]` ile ulaşabilirsin. Değerlerin hepsini listelemek için `for anahtar in sozluk:` döngüsünü kullanabilirsin.

## ⭐⭐ 2. [Sözlüğe veri ekleme](soru2_sozluge_veri_ekleme.py) · Orta

İlk sorudaki sözlüğünü `soru2.py` dosyasına da yaz. Program çalışırken sözlüğe **dışarıdan 3 veri seti** eklenmesini sağla.

**İpucu** 💡 Döngüyü üç kez çalıştırmak için `range(3)`, anahtarı ve değeri kullanıcıdan almak için `input()` kullanabilirsin. Yeni veriyi `sozluk[anahtar] = deger` satırıyla ekleyebilirsin.

**Kontrol** · Sözlüğünde başlangıçta 4 anahtar varsa üç yeni anahtar ekledikten sonra sözlüğü yazdırdığında 7 anahtar görünmeli. Var olan bir anahtarı yeniden girersen sayı artmaz, yalnızca o anahtarın değeri değişir.
