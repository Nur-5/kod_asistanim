# kod_asistanim

Proje Yazarı: Fatıma Nur ALTUN 

# Projenin Adı: Kod-Asistan v0.1

## Projenin Amacı: Kullanıcılara günlük işlerinde (hesaplama, selamlama vb.) yardımcı 
olacak bir dijital asistan tasarlamak

## Projenin Hedefleri: Bu asistanın ilerleyen zamanlarda hangi özellikleri kazanacağını 
(örneğin v1.0 Akıllı Menü, v2.0 Veri Saklama).


## Kritik Eşik (Sözde Kod)
BAŞLA
  Kullanıcıdan işlem_seçimi al (1: Selamlama, 2: Toplama, 3: Çıkış)
  EĞER işlem_seçimi == 1 İSE
    "Merhaba! Bugün sana nasıl yardımcı olabilirim?" yazdır
  DEĞİLSE EĞER işlem_seçimi == 2 İSE
    sayi1 ve sayi2 değerlerini al
    toplam = sayi1 + sayi2
    EĞER toplam >= 100 İSE
      "Kritik eşik (100) aşıldı! Toplam: " + toplam yazdır
    DEĞİLSE
      "Toplam: " + toplam yazdır
    EĞER_SONU
  DEĞİLSE EĞER işlem_seçimi == 3 İSE
    "Asistan kapatılıyor, görüşmek üzere!" yazdır
  DEĞİLSE
    "Geçersiz seçim! Lütfen 1 ile 3 arasında bir değer girin." yazdır
  EĞER_SONU
BİTİR


