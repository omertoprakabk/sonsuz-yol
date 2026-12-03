# Sonsuz Yol

Tarayıcıda çalışan, rahatlatıcı ve sonsuz bir sürüş oyunu. Her dünya bir sayıdan (tohum) üretilir: tepeler, karlı dağlar, göller, yeşil ve sonbahar ormanları, kıvrılan bir yol ve gün batımından geceye dönen bir gökyüzü.

## Oynamak

`index.html` dosyasını tarayıcıda açman yeterli (internet bağlantısı gerekir, Three.js CDN'den yüklenir). Ya da yerel sunucu:

```bash
python3 -m http.server 8000
```

| Tuş | İşlev |
| --- | --- |
| W / ↑ | Gaz |
| S / ↓ | Fren |
| A D / ← → | Direksiyon |
| Boşluk | Otopilot |
| C | Kamera (takip, kaput, sinematik) |
| T | Günün saati |
| R | Araba rengi |
| N | Yeni dünya |
| M | Ses |
| H | Düğmeleri gizle |
| Esc | Mola |

Mobilde ekrandaki düğmelerle sürülür. Adres çubuğundaki `#d12345` dünyanın numarasıdır; aynı bağlantı aynı dünyayı açar.

## Nasıl çalışıyor

- Perlin gürültüsüyle tepe, sırt (dağ) ve biyom katmanları
- Yol, yumuşak bir yön fonksiyonunun integraliyle ilerler; eğimi sınırlanır, araziye yarma/dolgu ile oturtulur
- Arazi 192 m'lik parçalar halinde araba ilerledikçe üretilir ve silinir
- Ağaçlar instanced mesh, gökyüzü özel shader, ses Web Audio ile sentezlenir

Tek dosya, derleme adımı yok.
