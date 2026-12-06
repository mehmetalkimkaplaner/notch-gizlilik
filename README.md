# Notch Gizlilik Politikası

Notch uygulamasının herkese açık gizlilik politikası sayfası:
https://mehmetalkimkaplaner.github.io/notch-gizlilik/gizlilik.html

Bu depoda yalnızca politika sayfası durur; uygulamanın kodu ayrı ve gizli bir depoda.

## Güncelleme

`gizlilik.html` elle düzenlenmez. Notch projesinde:

1. `src/lib/privacy.json` dosyasını düzenle.
2. `node scripts/build-privacy.mjs` çalıştır (`docs/gizlilik.html` yeniden oluşur).
3. `docs/gizlilik.html` dosyasını bu depoya `gizlilik.html` olarak kopyala, commit'le ve push et.
