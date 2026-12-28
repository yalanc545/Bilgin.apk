# BİLGİN
İngilizce kitapları Türkçeye çeviren, kaynakla karşılaştırmalı edebî redaksiyon yapan ve DOCX çıktısı üreten kişisel sistem.

## Bileşenler
- `index.html`: Android/tarayıcı istemcisi.
- `BILGIN_Colab_Motoru.ipynb`: Google Colab üzerinde çalışan FastAPI motoru.
- `docs/ARCHITECTURE.md`: mimari ve bilinen sınırlar.

## Kurulum
1. Notebook'u Google Colab'a yükleyin.
2. Colab Secrets'a `GROQ_API_KEY` ve/veya `GEMINI_API_KEY` ekleyin.
3. Önce kurulum, sonra sunucu hücresini çalıştırın.
4. Geçici tünel adresini ve oturum erişim anahtarını `index.html` arayüzüne girin.
5. PDF, DOCX veya TXT kitabı seçip başlatın.

## Güvenlik
Önceki HTML prototipinde sağlayıcı anahtarları açıkça gömülüydü. Depo herkese açık olduğundan eski anahtarlar iptal edilip yenilenmelidir. Yeni anahtarlar yalnızca Colab Secrets'ta tutulmalıdır. Bu depoya API anahtarı, oturum token'ı veya kitap içeriği eklenmemelidir.

## Kapsam ve sınırlar
OCR henüz yoktur. DOCX çıktısı temel metin/paragraf biçimini üretir; dipnot, tablo, görsel ve bütün kaynak stillerini korumaz. Colab ücretsiz oturumu kalıcı sunucu değildir. Tek seferde bir kitap işlenir.
