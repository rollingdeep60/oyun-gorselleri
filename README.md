# Kızıl Dalga — oyun görselleri ve sesleri

Oyunun bütün dış dosyaları bu depoda. Oyun dosyaları buradan **commit'e sabit adresle** çeker
(`cdn.jsdelivr.net/gh/rollingdeep60/oyun-gorselleri@<commit>/...`, yedek: `raw.githubusercontent.com/.../<commit>/...`).
Bu yüzden bir dosyayı değiştirmek ya da silmek yayındaki oyunu bozmaz; oyun yeni commit'e geçirilene kadar eskisini görür.

| Klasör | İçerik | Oyunda nerede |
|---|---|---|
| `ada/` | Ada görselleri (WebP kalite 90, saydamlık kayıpsız — çarpışma aynı; 48 dosya) | Deniz haritası adaları, ada binaları ve kuleleri |
| `harita/` | `sinir-batik-v1.webp` | Harita kenarındaki batık gemi mezarlığı |
| `gemi/s24`, `gemi/s40` | Oyuncu gemisi sayfaları (16 tasarım × 8 açı × 4 hasar; WebP kalite 90, saydamlık kayıpsız) + `dizin.json` | Rota ve Özel gemiler. `s24` telefon, `s40` büyük ekran |
| `muzik/` | Tema müzikleri (mp3) | Ayarlar ▸ Ses ▸ müzik listesi |
| `ses/npc/tr/` | NPC konuşmaları (137 mp3) | Şehirde NPC replikleri |
| `sehir/v2/` | İzometrik şehir: 218 parça (renk AVIF + derinlik kayıpsız WebP) | Şehir arka planı |
| `ic/v1/<tür>/` | 8 dükkân içi: renk AVIF + derinlik kayıpsız WebP | Dükkân içleri (şehir gibi pişirilmiş) |
| `karakter/portre/` | 38 karakter portresi | Karakter seçimi ve profil |
| `karakter/model/` | Hazır karakter modelleri (`<sürüm>_<anahtar>.bin`): karakterler, eşyalar ve zırh katmanları (38 görünüş + Kızıl Kaptan × 6 kademe) | Şehir, dükkân ve Karakterim; yoksa cihazda kurulur |

## Yeni dosya eklerken
1. Dosyayı ilgili klasöre koy (yeni tür ise yeni klasör aç ve bu tabloya ekle).
2. Commit'le, commit kimliğini oyunun kaynak adres listesine yaz (`city/data/sources.json` ya da `build58.py`).
3. Eski commit'teki dosyalar silinse bile eski oyun sürümleri çalışmaya devam eder.

## Karakter modelleri hakkında
Dosya adının başındaki sürüm (`pgrwba`) oyundaki SDF karakter kodunun özetidir. Karakter, eşya ya da zırh **çizim kodu** değişirse
sürüm değişir ve bütün modellerin yeniden üretilip yüklenmesi gerekir. Animasyon, kılıf, kamera gibi değişiklikler sürümü etkilemez.
