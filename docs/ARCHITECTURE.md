# BİLGİN mimarisi

## Amaç
İngilizce kitapları Türkçeye çevirmek, kaynak metinle karşılaştırmalı redaksiyon yapmak ve tamamlanmış kitabı DOCX olarak üretmek.

## Akış
1. İstemci PDF/DOCX/TXT dosyasını Colab API'ye gönderir.
2. Sunucu orijinali Google Drive'da saklar.
3. Metin paragraflara ayrılır; uzun paragraflar sınırlandırılmış parçalara bölünür.
4. Her parça önce çeviri, ardından kaynakla karşılaştırmalı redaksiyon aşamasından geçer.
5. Tamamlanan parçalar Drive'a checkpoint olarak yazılır.
6. Son DOCX Times New Roman 12 punto oluşturulur.

## Güvenlik
- Sağlayıcı anahtarları yalnızca Colab Secrets'tan okunur.
- İstemciye sadece Colab oturumuna ait rastgele token verilir.
- API anahtarları, erişim token'ları ve kişisel kitap dosyaları GitHub'a gönderilmez.
- Cloudflare Quick Tunnel adresi geçicidir.

## Kurtarma
- Kaynak SHA-256 özeti, parça boyutu ve parça sayısı checkpoint'te tutulur.
- Uyumsuz kaynak/ayar ile eski kayıt üzerine yazılmaz.
- Checkpoint geçici dosyaya yazılır ve atomik değişimle kaydedilir.
- Duraklatma, devam eden çeviri-redaksiyon çiftinin tamamlanıp kaydedilmesinden sonra uygulanır.

## Bilinen sınırlamalar
- OCR yoktur; taranmış PDF işlenemez.
- DOCX stilleri, dipnotlar, tablolar ve görseller tam korunmaz.
- Tek işçi vardır; aynı anda tek kitap işlenir.
- Colab ücretsiz oturumu sürekli üretim servisi değildir.
- Model adları ve sağlayıcı kotaları canlı API hesabında doğrulanmalıdır.

## Sonraki aşamalar
1. Model/API uyumluluk testi ve yeniden deneme politikası.
2. İş kimliği bazlı sonuç eşleştirme.
3. OCR ve PDF metin sırası kontrolü.
4. DOCX biçimlendirme koruması.
5. Android-API uçtan uca testleri.
6. Kalıcı kuyruk ve yerel model seçeneği.
