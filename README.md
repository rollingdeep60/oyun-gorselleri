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
| `esya/v1/` | Eşya büyük görselleri (512×512 WebP, saydam): `<yuva>_<kademe>.webp` — yuva sapka, zirh, kilic, tabanca, kemer, cizme; kademe 0, 3, 6, 7, 8, 9 (setler) | Demirci (yükseltme sunağında havada duran eşya) |
| `esya/ikonlar.webp` | Eşya ikonları görsel dizisi (1536×1536 WebP, saydam; 6 yuva × 6 set kademesi) | Karakterim, Envanter ve Demirci eşya kutuları |
| `demirci/` | 2D Demirci sunağının örs ve çekiç görselleri (`ors.webp`, `cekic.webp` — Usta Demirkol'un çekici) | WebGL2 olmayan cihazlarda Demirci sunağı |
| `karakter/model/` | Hazır karakter modelleri (`<sürüm>_<anahtar>.bin`): karakterler, eşyalar ve zırh katmanları (39 görünüş — Usta Demirkol dahil — + Kızıl Kaptan × 6 kademe) | Şehir, dükkân ve Karakterim; yoksa cihazda kurulur |

## Yeni dosya eklerken
1. Dosyayı ilgili klasöre koy (yeni tür ise yeni klasör aç ve bu tabloya ekle).
2. Commit'le, commit kimliğini oyunun kaynak adres listesine yaz (`city/data/sources.json` ya da `build58.py`).
3. Eski commit'teki dosyalar silinse bile eski oyun sürümleri çalışmaya devam eder.

## Karakter modelleri hakkında
Dosya adının başındaki sürüm (`pgrwba`) oyunda sabit yazılı model sürümüdür (`SDFQ.ver`). Karakter, eşya, zırh ya da kılıç **çizim kodu**
(sdfChar, sdfGear, sdfProp, sdfSword, SDF modülü) değiştiğinde sürüm elle değiştirilir ve modeller yeniden üretilip yüklenir.
Animasyon, kılıf, kamera, gölgelendirici gibi değişiklikler modelleri etkilemez.
Ekipman setleri (her kademe tek set: +0 Güverte, +3 Akıncı, +6 Kaptan, +7 Kara Çelik, +8 Lanetli Kemik, +9 Kraken Lordu) iki sürüm sayısıyla adlanır;
`SDFQ.ver` değişmez, karakter modelleri aynı kalır:
- Zırh katmanları 234 dosyadır (39 görünüş — Usta Demirkol dahil — + Kızıl Kaptan × 6 kademe). Tarifte `zv` (oyunda `ZIRH_V`) zırh tasarımının sürümüdür; şu an `zv:3`.
- Şapka, kemer, çizme (sol/sağ), tabanca ve kılıç (`g_sapka_`, `g_kemer_`, `g_cizmeL_`, `g_cizmeR_`, `g_tabanca_`, `sw_` × 6 kademe) 36 dosyadır.
  Tarifte `sv` (oyunda `SET_V`) bu eşyaların tasarım sürümüdür; şu an `sv:1`.
Demirci sunağının örsü ve Usta Demirkol'un imza çekici (`g_ors_0`, `g_dmk_0`, tarifte `sv`) 2 dosyadır; set eşyalarıyla aynı kurala uyar.
Zırh ya da eşya çizim kodu değişince yalnız ilgili sayı artırılır ve o modeller yeniden üretilip yüklenir; eski modeller silinir.
