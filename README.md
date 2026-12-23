# Pokémon Black Türkçe Yama

Nintendo DS oyunu **Pokémon Black Version** (ABD/Avrupa) için ticari olmayan, Türkçe hayran çevirisi.

**Sürüm:** v0.3.3 beta, 23.12.2026

Bu depo **yalnızca yama dosyalarını** içerir. Oyunun kendisi (ROM) yoktur ve paylaşılmaz. Yamayı kendi oyun kopyanıza uygulamanız gerekir.

**Beta:** metnin tamamı çevrildi ve denetlendi, ama oyun içinde yalnız başlangıç bölümü (Striaton Şehri'ne kadar) oynandı. Sonrasında taşan ya da kesilen satır görürseniz bildirin; bkz. [Test](#test).

| | |
|---|---|
| ![Pokémon Black: Ateş tipi Pokémon Tepig](img/ekran-1.webp) | ![Pokémon Black: Plasma Takımı: Bayanlar baylar, bugün size Pokémonların özgürlüğünden söz edeceğim.](img/ekran-2.webp) |
| ![Pokémon Black: Merhaba, Pokémon Merkezi'ne hoş geldiniz.](img/ekran-3.webp) | ![Pokémon Black: Bol şans! Yolculuğun ömrünün macerası olsun!](img/ekran-4.webp) |

## Uyumlu sürüm

| | |
|---|---|
| Oyun | Pokemon - Black Version (USA, Europe) (NDSi Enhanced) |
| Oyun kodu | IRBO |
| Dosya boyutu | 268.435.456 bayt (256 MB) |
| SHA-1 | `26ad0b9967aa279c4a266ee69f52b9b2332399a5` |

Yama **yalnızca bu sürümde** çalışır. Japon, Fransız, Alman, İtalyan, İspanyol ve Kore baskıları, Pokémon White ve önceden değiştirilmiş kopyalar farklı dosyalardır, yama bunlara uygulanamaz.

## İki seçenek

| Yama | İçerik | Yamalı ROM SHA-1 |
|---|---|---|
| `Pokemon Black TR v0.3.3.xdelta` | Tam Türkçe, hareket adları da Türkçe (Toslama, Kuyruk Sallama...) | `4833cbd35bc89a56ab4cd40aca172ff89d997cb2` |
| `Pokemon Black TR v0.3.3 (hareket EN).xdelta` | Her şey Türkçe, yalnız hareket adları İngilizce (Tackle, Tail Whip...); internetteki rehberleri kullanmak isteyenler için | `c3acb11b3f08a8d4e5c686cecd6049183777a2b8` |

İkisinden birini seçin; ikisi aynı oyuna birlikte uygulanmaz.

## İndirme

[Releases](../../releases) sayfasından en son sürümü indirin ya da doğrudan [`patch/`](patch) klasöründeki `.xdelta` dosyasını alın.

## Nasıl uygulanır

### Tarayıcıdan (önerilen, program kurmadan)
1. https://tetsu859.com/pokemon-black/ adresini açın.
2. **Ayrıntılar** düğmesine basın (klavyede L).
3. **Tarayıcıda yamala** bölümünde önce sürümü seçin (tam Türkçe ya da hareket adları EN).
4. **ROM'unu seç** ile kendi `Pokemon - Black Version (USA, Europe) (NDSi Enhanced).nds` dosyanızı seçin.
5. Site ROM'u tanır: doğru sürümse yamalar; yanlış sürümse, başka bir oyunsa ya da zaten Türkçe sürümse bunu söyler ve yamalamaz.
6. **Yamalı ROM'u indir** düğmesine basın. Site çıkan dosyanın SHA-1 değerini de denetler.

ROM'unuz cihazınızdan çıkmaz: yama tarayıcının içinde uygulanır, hiçbir sunucuya gönderilmez. Chromium tabanlı tarayıcıda denendi; Safari ve Firefox'ta denenmedi. Oyun 256 MB olduğu için telefonda bellek yetmeyebilir; o zaman aşağıdaki araçlardan birini kullanın. Tarayıcıda yalnız temiz ROM'a tam yama uygulanır.

### Başka araçlarla
- **Windows:** [Delta Patcher](https://github.com/marco-calautti/DeltaPatcher) ile *Original file* olarak ROM'u, *XDelta patch* olarak yama dosyasını seçip **Apply patch**'e basın. Önce ROM'unuzun yedeğini alın.
- **Android:** UniPatcher uygulamasıyla ROM'u ve yama dosyasını seçip uygulayın.
- **Linux / macOS:** şu komutla:

```
xdelta3 -d -s "Pokemon - Black Version (USA, Europe) (NDSi Enhanced).nds" "Pokemon Black TR v0.3.3.xdelta" "Pokemon Black (TR).nds"
```

### v0.3.2'den güncelleme
v0.3.2'yi kurduysanız küçük güncelleme yamasını o ROM'a uygulayabilirsiniz:

| Yama | Uygulandığı ROM (v0.3.2 SHA-1) |
|---|---|
| `Pokemon Black TR v0.3.2 - v0.3.3 (güncelleme).xdelta` | tam Türkçe v0.3.2 (`f833cc10ed60bcd39200d81b6d82f391625a2dd5`) |
| `Pokemon Black TR v0.3.2 - v0.3.3 (güncelleme, hareket EN).xdelta` | hareket EN v0.3.2 (`d47dbe85657757ffe7a4023038650eec401c9c08`) |

Daha eski bir sürümünüz varsa ya da emin değilseniz temiz ROM'a tam yamayı uygulayın.

## Neler çevrildi

- Bütün konuşmalar, menüler, savaş yazıları, eşya, hareket ve yetenek adları ve açıklamaları, Pokédex açıklamaları, yer adları (27.431 metin girişinin hepsi)
- Pokédex'te kilo ve boy metrik (kg, m); tarihler gün.ay.yıl
- Yazılı grafikler: savaş düğmeleri (SAVAŞ!, ÇANTA, KAÇ, DEĞİŞ), tip ve durum rozetleri, özet sayfası başlıkları, başlık ekranında START'A BAS, C-Gear şeridi (ÇEVRİM İÇİ, KABLOSUZ), seviye simgesi (Sv.), mevsim ekranı, Pokédex düğmeleri, ad klavyesinin düğmeleri, Eğitmen Kartı başlığı
- Yazı tiplerine Ğ ğ İ ı eklendi; ad girme klavyesinde Ç Ğ İ Ö Ş Ü ç ğ ı ö ş ü tuşları var

Bilerek İngilizce bırakılanlar: Pokémon tür adları (Tepig, Snivy...), eğitmen kişi adları, "PKMN Trainer" sınıf etiketi, Xtransceiver.

## Nerede çalışır

| Ortam | Durum |
|---|---|
| melonDS | denendi, DS modu |
| DeSmuME | denenmedi |
| Flaş kart | denenmedi |
| DSi | denendi, çalışıyor (v0.3.2 ile): gerçek DSi, TWiLight Menu++ ile SD karttan |
| 3DS | denenmedi |

Tablo sitedeki Ayrıntılar penceresiyle aynıdır. "denenmedi" çalışmaz demek değil, bizim denemediğimiz demektir; denediyseniz [Issues](../../issues) bölümünden bildirin. TWiLight Menu++'nın oyunu DS modunda mı DSi modunda mı açtığı bilinmiyor.

Yama, ROM başlığındaki DSi özet tablolarıyla (imza) artık uyuşmuyor. Bunu denetleyen bir ortamda açılıp açılmadığı denenmedi.

## Bilinen eksikler

- C-Gear'ın alt ekranındaki IR, ONLINE ve WIRELESS etiketleri İngilizce (grafik); C-Gear menüleri oyunda görülmedi.
- Jenerik sonundaki THE END İngilizce.
- Eğitmen Kartı'ndaki rozet alınma tarihleri ay/gün/yıl sırasında.
- Bina tabelaları ve haritadaki 3B yazılar taranmadı, İngilizce kalmış olabilir.
- Wi-Fi, kablosuz bağlantı ve Entralink ekranları oyunda denenmedi. Türkçe harfli bir adın karşı oyuncuda nasıl göründüğü bilinmiyor.

## Test

melonDS'te (DS modu) yeni oyunla: açılış, ad girme, başlangıç Pokémonu, Bianca ve Cheren savaşları, 1. Yol, Accumula Kasabası, 2. Yol ve Striaton Şehri'ne kadar; menü, çanta, Pokémon özeti, Pokédex, PC, kayıt ekranları. Gerçek bir DSi'da TWiLight Menu++ ile SD karttan da açıldı ve çalıştı (v0.3.2 ile). v0.3.3'te yeni çizilen ekranlardan Kış, Pokédex, ad klavyesi ve Eğitmen Kartı ve İlkbahar görüldü; Yaz ve Sonbahar görülmedi. Düzeltilen metinle ayrıca açılıştan Bianca savaşının sonuna kadar ve Striaton Şehri'nden 3. Yol'daki ilk eğitmen savaşına kadar bakıldı.

Oyun içinde henüz görülmeyenler: Striaton Şehri'nden sonrası (Striaton Salonu ve sonraki bütün şehirler, ilk rozetten sonraki hikâye) ve C-Gear menüleri. Metin oradaki her konuşma için çevrildi ve denetlendi, ama ekranda taşma ya da kesilme olup olmadığı bilinmiyor. Bu bölümlerden gelen bildirimler özellikle değerli.

## Kayıt dosyası

Oyun kaydı (`.sav`) yeni ROM'da çalışır. Emülatör kaydı ROM'un adına bağlı tuttuğu için yeni ROM'a eskisiyle aynı adı verin ya da `.sav` dosyasını yeni ROM'un adıyla kopyalayın. Önce kaydınızın yedeğini alın.

Emülatörün durum kayıtlarını (save state; melonDS'te `.ml1`-`.ml8`) yeni sürüme taşımayın: eski durum kaydı yeni ROM'da donar ya da konuşmalar ilerlemez. Oyunun kendi kaydını kullanın.

**Güncelleme:** Yeni sürümün tam yaması yine **temiz (orijinal) ROM'a** uygulanır, eski Türkçe ROM'a değil. Adında "güncelleme" olan küçük yamalar yalnız bir önceki Türkçe sürüme uygulanır. Yamalayıcı hata verdiyse çıkan dosyayı silin, kullanmayın: hata verse bile yarım, bozuk bir dosya bırakabilir. Doğru sonucun SHA-1 değeri [İki seçenek](#iki-seçenek) bölümünde ve `OKUBENI.txt` dosyasında yazar. Güncellemeden önce oyunun içinden kaydedin.

## Hata bildirimi

Yazım hatası, taşan ya da kesilen satır, İngilizce kalan bir yer ya da donma görürseniz [Issues](../../issues) bölümüne ekran görüntüsüyle ve oyunun neresinde (şehir, yol, sahne) olduğunu belirterek yazın.

Bildirim formu yama sürümünü, nerede oynadığınızı (emülatör ya da konsol), oyunun neresinde olduğunu ve ne gördüğünüzü sorar.

## Sürüm notları

- **v0.3.3 beta** (23.12.2026): mevsim ekranı, Pokédex, ad klavyesi ve Eğitmen Kartı yazıları Türkçe; yaklaşık 540 satırda metin düzeltmesi
- **v0.3.2 beta** (18.12.2026): ilk açık sürüm

Ayrıntılar [SURUM_NOTLARI.md](SURUM_NOTLARI.md) dosyasında.

## Yasal not

Bu ticari olmayan bir hayran çevirisidir. Pokémon, Nintendo, Game Freak ve The Pokémon Company'ye aittir. Bu depo oyun verisi içermez. Yama ve yamalı ROM satılamaz.

## Öbür çeviriler

Bütün yamalar, ekran görüntüleri ve tarayıcıda yamalama: **[https://tetsu859.com/](https://tetsu859.com/)**

| Oyun | Sürüm | Depo |
|---|---|---|
| Trace Memory | v1.0 | [trace-memory-tr](https://github.com/tetsu859/trace-memory-tr) |
| Professor Layton and the Curious Village | v1.1 | [professor-layton-tr](https://github.com/tetsu859/professor-layton-tr) |
| Tomodachi Collection | v1.1 | [tomodachi-collection-tr](https://github.com/tetsu859/tomodachi-collection-tr) |
| Hotel Dusk: Room 215 | v1.0 | [hotel-dusk-tr](https://github.com/tetsu859/hotel-dusk-tr) |
| Chrono Trigger | v0.9 (test sürümü) | [chrono-trigger-tr](https://github.com/tetsu859/chrono-trigger-tr) |
| Pokémon Black | v0.3.3 (beta) | [pokemon-black-tr](https://github.com/tetsu859/pokemon-black-tr) |
