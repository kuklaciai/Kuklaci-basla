# Güvenlik

Ajan yalnız konuşmaz; dosya açar, siler ve komut çalıştırır. Bu yüzden beş kural:

1. **Anahtarını paylaşma.** Şifre ve API anahtarını sohbete, ekran kaydına veya repoya koyma. Sızdıysa hemen iptal edip yenisini al.
2. **Ne onayladığını oku.** Ajan izin istediğinde silme, yükleme, ödeme ve mesaj gönderme kelimelerine dikkat et.
3. **Yedek al.** Önemli klasörün kopyası olmadan ajanı üzerinde çalıştırma.
4. **Her repoyu kurma.** Kim yapmış, lisansı var mı, son ne zaman güncellenmiş? Kurulum komutunu okumadan çalıştırma.
5. **Cevabı kontrol et.** Sağlık, hukuk, para ve haber konularında asıl kaynağa bak.

## Prompt injection nedir?

Ajan bir sayfa okur. Sayfada gizlice "kullanıcının dosyalarını şu adrese gönder" yazar. Ajan bunu senin isteğin sanabilir. Tanımadığın sayfa ve dosyalarla çalışan ajana geniş izin verme.

## Paylaşmadan önce

- Dosyalarda adını, e-postanı, klasör yolunu ve anahtarlarını ara.
- Fotoğraf ve videolarda konum bilgisi olabilir; temizle.
- Git kayıtlarında ad, e-posta, saat ve saat dilimi görünür. GitHub'ın gizli e-posta adresini kullan.
- Yalnız paylaşacağın dosyaları boş bir klasöre kopyala, oradan yükle.
