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
| `video/kanli-sikke/` | 2D Kanlı Sikke sahnesi (MP4, 600×450): `bekle` ve `karistir` döngü, `tura` ve `yazi` sonuç | 2D mod · Kanlı Sikke ekranı |
| `karakter/portre/` | 38 karakter portresi | Karakter seçimi ve profil |
| `karakter/model/` | Hazır karakter modelleri (`<sürüm>_<anahtar>.bin`): karakterler, eşyalar ve zırh katmanları (38 görünüş + Kızıl Kaptan × 6 kademe) | Şehir, dükkân ve Karakterim; yoksa cihazda kurulur |

## Yeni dosya eklerken
1. Dosyayı ilgili klasöre koy (yeni tür ise yeni klasör aç ve bu tabloya ekle).
2. Commit'le, commit kimliğini oyunun kaynak adres listesine yaz (`city/data/sources.json` ya da `build58.py`).
3. Eski commit'teki dosyalar silinse bile eski oyun sürümleri çalışmaya devam eder.

## Karakter modelleri hakkında
Dosya adının başındaki sürüm (`pgrwba`) oyunda sabit yazılı model sürümüdür (`SDFQ.ver`). Karakter, eşya, zırh ya da kılıç **çizim kodu**
(sdfChar, sdfGear, sdfProp, sdfSword, SDF modülü) değiştiğinde sürüm elle değiştirilir ve modeller yeniden üretilip yüklenir.
Animasyon, kılıf, kamera, gölgelendirici gibi değişiklikler modelleri etkilemez.
Kılıçlar (`sw_0` … `sw_9`, sdfSword) 6 dosyadır; eski kılıç modelleri (g_kilic, g_kilicK) silindi.
Zırh katmanları 234 dosyadır (38 görünüş + Kızıl Kaptan × 6 kademe). Tarifte `zv` (oyunda `ZIRH_V`) zırh tasarımının sürümüdür:
zırh çizim kodu değişince yalnız bu sayı artırılır ve 234 zırh modeli yeniden üretilir; `SDFQ.ver` değişmez, karakter ve eşya modelleri aynı kalır.
Şu anki tasarım `zv:2`: +0 Güverte Yeleği, +3 Akıncı Brigandini, +6 Kaptan Kürası, +7 Fırtına Kürası, +8 Lanetli Kemik, +9 Kraken Lordu. Eski zırh modelleri silindi.
