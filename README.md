# SON 1 KİŞİ — 3D Prototip 0.1

Bu sürüm, PlayCanvas Engine kullanan gerçek zamanlı 3D bir tarayıcı prototipidir.

## Çalıştırma
- `index.html` dosyasını tek başına `file://` ile açmak yerine bir web sunucusunda yayınlayın.
- GitHub deposunun kök dizinine `index.html` olarak yükleyin.
- Vercel'de bu depoyu içe aktarın. Framework Preset: Other; Build Command boş; Output Directory `.`.

## Kontroller
- Sol alttaki sanal joystick: hareket.
- KOŞ: basılı tutarak hızlan.
- Sağ tarafta sürükle: kamerayı çevir.
- AL: yakındaki malzemeyi topla.
- IŞIK: el fenerini aç/kapat.
- Masaüstünde WASD/ok tuşları da çalışır.

## Not
PlayCanvas Engine ESM dosyası jsDelivr üzerinden yüklenir; ilk açılışta internet gerekir.
Bu bir erken prototiptir; henüz düşman yapay zekâsı, bina içleri, kayıt sistemi veya tam fizik sistemi içermez.
