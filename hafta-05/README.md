# ÖYG 1 Programı · Bilişim Teknolojileri Dersi

**Büyükçekmece BİLSEM · 5. Hafta · 25–31 Aralık 2026**

**Son teslim tarihi: 7 Ocak 2027 Perşembe**

**Ders sunumu:** [Metinler ve palindrom (PDF)](sunum-metinler-ve-palindrom.pdf)

## Python’da metinler ve palindrom

Bu haftanın görevleri [İsim kartı](soru1_isim_karti.py), [Palindrom dedektifi](soru2_palindrom_dedektifi.py) ve [Palindrom cümle](soru3_palindrom_cumle.py).

## Ödevlerini nasıl teslim edeceksin?

Soruları ve ipuçlarını bu sayfadan oku. **Çözümlerini daha önce benimle paylaştığın kendi GitHub depona kaydet.**

[Önceki ödevlerin](../README.md) çözümlerini de aynı depoda haftalarına göre düzenle. Her sorunun çözümünü ilgili haftanın klasöründe ayrı bir `.py` dosyasına kaydet.

| Hafta | Kendi depondaki klasör | İlk soru için örnek dosya yolu |
| --- | --- | --- |
| 1. hafta | `hafta-01` | `hafta-01/soru1.py` |
| 2. hafta | `hafta-02` | `hafta-02/soru1.py` |
| 3. hafta | `hafta-03` | `hafta-03/soru1.py` |
| 4. hafta | `hafta-04` | `hafta-04/soru1.py` |
| 5. hafta | `hafta-05` | `hafta-05/soru1.py` |

### Bu haftanın dosyalarını GitHub’da nasıl oluşturacaksın?

1. Kendi ödev deponun ana sayfasında **Add file → Create new file** seçeneğine tıkla.
2. İlk soru için dosya adı alanına `hafta-05/soru1.py` yaz. İlk dosyayı kaydettiğinde GitHub `hafta-05` klasörünü de oluşturur.
3. Çözümünü yaz ve **Commit changes** ile kaydet.
4. Deponun ana sayfasına dönüp diğer iki çözümü de aynı şekilde `hafta-05/soru2.py` ve `hafta-05/soru3.py` dosyalarına kaydet.

Programlarını çalıştırıp sonuçları kontrol et. Benimle paylaştığın depo bağlantısını yeniden göndermene gerek yok. Çalışmalarını haftalara göre düzenlediğinde gelişimini takip edebiliyor ve sana özel geri bildirim verebiliyorum.

## ⭐ 1. [İsim kartı](soru1_isim_karti.py) · Başlangıç

Kullanıcıdan adını al. Adın **kaç harfli olduğunu**, **ilk harfini**, **son harfini** ve **tersten yazılışını** ayrı satırlarda ekrana yazdır.

**İpucu** 💡 Harf sayısını `len(ad)`, ilk harfi `ad[0]`, son harfi `ad[-1]` ile bulabilirsin. Ters çevirmek için derste kullandığımız `[::-1]` dilimini hatırla.

**Kontrol** · `Defne` yazdığında harf sayısı 5, ilk harf D, son harf e, tersi `enfeD` olmalı.

## ⭐⭐ 2. [Palindrom dedektifi](soru2_palindrom_dedektifi.py) · Orta

Derste yazdığımız palindrom bulucuyu geliştir. Program kullanıcıdan **5 kelime** istesin ve her kelimenin palindrom olup olmadığını söylesin. En sonda toplam **kaç palindrom bulduğunu** yazdırsın.

**İpucu** 💡 Döngüyü beş kez çalıştırmak için `range(5)` kullanabilirsin. Döngüden önce `sayac = 0` yaz, her palindromda `sayac` değerini 1 artır. `[::-1]` içindeki iki noktalardan birini unutursan hata mesajı çıkmaz ama sonuç yanlış olur, dikkat et.

**Kontrol** · Sırayla kabak, kitap, ütü, kalem ve kazak yazdığında program 3 palindrom bulmalı. Büyük ve küçük harf farklı sayıldığı için kelimeleri küçük harfle yaz.

## ⭐⭐⭐ 3. [Palindrom cümle](soru3_palindrom_cumle.py) · Meydan okuma

Bazı cümleler de tersten aynı okunur, yalnızca boşlukların yeri değişir. Kullanıcıdan bir cümle al, **boşlukları yok sayarak** cümlenin palindrom olup olmadığını söyleyen programı yaz.

**İpucu** 💡 Metindeki boşlukları silmek için `cumle.replace(" ", "")` kullanabilirsin. Sonucu yeni bir değişkene kaydet ve karşılaştırmayı onunla yap.

**Kontrol** · `para hazır ama rıza harap` palindrom çıkmalı, `bugün hava çok güzel` çıkmamalı. İlk cümle palindrom çıkmıyorsa boşlukları silip silmediğine bak. Cümleleri küçük harfle ve noktalama işareti kullanmadan yaz.
