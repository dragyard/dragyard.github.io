# Yayına alma

Bu klasör Dragyard'ın gizlilik politikası, destek ve düello davet sayfalarıdır (oyunun 22
dilinin her biri için ikişer sayfa, bir de davet sayfası). **Sayfalar burada elle
düzenlenmez:** oyun reposundaki `site/` klasöründen `node scripts/site.mjs` ile yazılır; bu
klasöre yalnızca bitmiş dosyalar gelir. GitHub Pages'te `dragyard` organizasyonundan
yayınlanır (`main` dalı, kök klasör); `main`'e gönderilen her şey 1–2 dakikada yayına girer.

**Bu repo herkese açıktır.** Sayfalardaki iletişim adresi geliştiricinin destek adresidir
(oyun reposunda `site/config.mjs` → `CONTACT`). Sayfalara, commit'lere ve bu dosyaya başka
kişisel bilgi ya da başka uygulamaların adı yazılmaz.

## Adresler

| Dil | Gizlilik politikası | Yardım ve destek |
| --- | --- | --- |
| English | https://dragyard.github.io/ | https://dragyard.github.io/support/ |
| Türkçe | https://dragyard.github.io/gizlilik-politikasi/ | https://dragyard.github.io/destek/ |
| diğer 20 dil | `https://dragyard.github.io/<dil>/` | `https://dragyard.github.io/<dil>/support/` |

`<dil>`: `de`, `es`, `fr`, `it`, `pt`, `nl`, `sv`, `pl`, `id`, `vi`, `ru`, `uk`, `el`, `ar`,
`fa`, `hi`, `ja`, `ko`, `zh-hans`, `zh-hant`. Her sayfanın başındaki 🌐 menüsü aynı sayfanın
öbür dillerine götürür.

Düello davetleri: `https://dragyard.github.io/d/482913` gibi. Oyun yüklüyse bağlantı oyunu
açar; değilse GitHub Pages `404.html`'i gösterir, o da kodu ve App Store düğmesini gösteren
davet sayfasıdır.

## Her push'tan önce

1. Oyun reposunda `node scripts/site.mjs`, ardından `node scripts/site.mjs --check`:
   "0 differ" demeli. `python3 scripts/site-check.py` PASS demeli (her dil İngilizceyle
   aynı bloklardan oluşuyor).
2. Birkaç sayfayı yerelde tarayıcıda aç.
3. `git push`; 1–2 dakika sonra adresleri kontrol et (en az İngilizce, Türkçe, Arapça ve
   `https://dragyard.github.io/d/482913`). Oyunda Ayarlar → Gizlilik ve Yardım bağlantıları
   da açılmalı.

## App Store Connect'e yazılacaklar

Her mağaza yerelleştirmesi kendi dilinin iki adresini alır. Oyun reposunda
`node scripts/site.mjs --urls` hepsini mağaza diline göre listeler.

## Değiştirirken

Kaynaklar oyun reposundadır: `site/content/<dil>/` (metinler), `site/config.mjs` (adresler,
iletişim adresi, politikanın tarihi), `site/build.mjs` (sayfa çerçevesi, davet sayfası),
`site/site.css`. Değişiklikten sonra orada `node scripts/site.mjs`; buradaki dosyalara elle
dokunma (bir sonraki çalıştırmada üzerine yazılır).

- Politika değişirse `site/config.mjs` içindeki `UPDATED` tarihini yayına aldığın günün
  tarihi yap: her dildeki **Son güncelleme** satırı o dilin biçimiyle yeniden yazılır.
- Bütün diller aynı şeyi söylemeli: bir cümle değişirse 22 dilin hepsinde değişir.
- İngilizce dışındaki sayfalar çeviridir; başlarında "fark olursa İngilizce sürüm geçerlidir"
  notu vardır.
- Düello verisi silme isteği e-postayla gelir (konu her dilde "Delete my duel data"); politika
  30 gün içinde silineceğini söylüyor.
- Oyunun sakladıkları değişirse (satın almalar açılınca, yeni bir veri…) önce politikadaki
  bölümü her dilde güncelle.
- Sitede web fontu, analitik ya da çerez olmasın. Tek betik davet sayfasındaki kod okuyucudur;
  dil menüsü betiksizdir (HTML `details`).
- `.well-known/apple-app-site-association` uygulamanın Team ID'si ve paket kimliğiyle yazılır
  (`site/config.mjs` → `APP_ID`); uzantısız kalmalı.
