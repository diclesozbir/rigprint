---
name: "rigprint"
description: "Bir şarkının ya da gitaristin tonunu Quad Cortex preset'ine çevirirken kullan: öncelikli kaynaklardan araştırır, Original ve Community rig'lerini RigPrint sayfası olarak verir."
---

# RigPrint

Sürüm 1.1 · 11 Aralık 2026 · Cortex Cloud Neural Capture araştırması ve yeni sayfa tasarımı eklendi · Cihaz sözlüğü CorOS 4.1.0 dönemi Neural DSP listesinden. Yeni CorOS sürümlerinde eklenen cihazlar sözlükte olmayabilir; şüphede listeyi tekrar kontrol et.

Gereken: kod çalıştırma (Settings > Capabilities > "Create and edit files") ve web araması açık olmalı. Cortex Cloud capture araması için bir tarayıcı aracı (Claude'un yerleşik tarayıcısı ya da Claude in Chrome) olmalı; yoksa skill arama terimlerini kullanıcıya verir.

Amaç: "bana şu şarkının tonunu ver" isteğine tahmin değil, kaynağa dayalı ve Quad Cortex'te birebir kurulabilir bir rig vermek. Sonuç her zaman aşağıdaki şablonla yayınlanan RigPrint sayfasıdır. Dil Türkçe.

Güven etiketleri: k = Kesin (belgeli), m = Muhtemelen (güçlü kaynak), t = Tahmin (başlangıç noktası), x = Test edildi (kullanıcı cihazda kurup kulakla onayladı). Kaynaklar çelişiyorsa blokta ayrıca "Tartışmalı" (tz alanı).

## 0. Girdi

- Şarkı ve bölüm (riff, intro, solo, ritim). Belirsizse en tanınan bölümü seç ve cevapta söyle.
- Kullanıcı kendi gitarını ve manyetiklerini söylediyse not al; söylemediyse sorma, "Senin gitarın" bilgisi ekleme.
- Kullanıcının sahip olmadığı ekipmanı "kullanıyorsun" diye yazma.

## 1. Kaynaklar (bu sırayla)

Erişim kuralı: URL'yi ezberden yazıp açma; ezberden yazılan adresler reddedilebiliyor. Önce WebSearch ile sayfayı bul, sonra sonuç linkini WebFetch ile aç. Arama snippet'i kaynak değildir: değer ya da ekipman aldığın her sayfayı aç.

**Katman 1: gitaristin ya da teknisyeninin kendi sözü → k**
- Guitar World, Guitar Player, MusicRadar (Total Guitar içerikleri ve "Rig tour" yazıları dahil), Bonedo, Neural DSP'nin sanatçı ayar yazıları.
- Muzines (muzines.co.uk): 80'ler ve 90'lar dergi röportajı arşivi; o dönemin kayıtları için en iyi kaynak.
- Premier Guitar Rig Rundown: asıl içerik videoda, sayfa metni ince. Sayfadaki etiketler ve "Shop the Rig" listesi kullanılabilir.
- Sound On Sound "Classic Tracks": kaydın stüdyo zinciri (mikrofon, kompresör, oda) için. Her şarkı için yazı yok.

**Katman 2: belgeleyen yayınlar → m**
- Equipboard (gitaristin ekipman listesi; yalnızca kaynak linki olan girdiler).
- Guitar.com rig diagramları, Killer Guitar Rigs, Reverb News ("Potent Pairings", "Copping the … sound" yazıları), Wikipedia (kayıt bilgisi, stüdyo, yıl).
- Forum tariflerinde yapay zekâ üretimi yazılara dikkat: QC'de olmayan cihaz adı (ör. "Scream 808"), tarifin her bloğa düzgün sayılar dağıtması ya da ChatGPT kalıbı varsa o değerleri t say ve notta belirt.
- Seymour Duncan ve Rig-Talk forumları: ekipman tarihçesi tartışmaları; tek başına m vermez, katman 1-2 ile desteklenmeli.

**Katman 3: somut değer veren topluluk tarifleri → Community'nin ana kaynağı**
- unity.neuraldsp.com (QC'ye özel, öncelikli).
- Fractal, Kemper ve Line 6 forumları: mantık QC'ye taşınır, değerler doğrudan değil.
- Guitar Chalk (şarkı bazında amfi ayarları), MusicStrive. ProSoundHQ yalnızca t (kaynak göstermiyor).
- İki bağımsız tarif örtüşüyorsa m, tekse değer t.

**Katman 4: preset pazarları → yalnızca "hangi amfiyi, hangi zinciri seçmişler" bilgisi**
- Liveplayrock, Gumroad satıcıları, Line 6 CustomTone ve Axe-Change (açıklama okunur, blok zinciri ve değerler görünmez), TONE3000 (QC NAM çalıştırmaz; yalnızca IR'lar işe yarar).
- Ücretli içerik kopyalanmaz, değerleri tahmin edilip "onların preset'i" diye sunulmaz.

**Kullanma (test edildi, işe yaramıyor):** Reddit (aramada ve okumada erişilemiyor), The Gear Page (aramada çıkmıyor), Cortex Cloud'u WebSearch ile arama (capture ve preset sayfaları arama motorunda çıkmıyor; Cortex Cloud'a bölüm 1b'deki gibi tarayıcıyla bak), Kemper Rig Exchange (yalnızca uygulama içi), Andertons Sound Like ve Riffhard (somut ayar yok).

Asgari: Original için en az iki katman 1-2 kaynağı; Community için en az bir katman 3 tarifi somut değerle. Original'e yetecek kaynak bulamazsan uydurma: sadece Community ver ve cevapta "orijinal ekipman belgeli değil" de. Community bulamazsan sadece Original ver.

## 1b. Neural Capture araştırması (Cortex Cloud)

Yalnızca QC'nin fabrika amfi modelleriyle yetinme. Original'deki her amfi için ve kayıtta belirleyici olan drive/boost pedalları için Cortex Cloud'da Neural Capture ara. Gerçek ekipmanın ya da doğrudan o ton için yapılmış bir capture, fabrika modelinden çoğu zaman kayda daha yakındır.

**Nerede aranır, öncelik sırası:**
1. Neural DSP'nin resmî Cortex Cloud profili: QC fabrika capture kütüphanesinin tamamı burada (CorOS 3.3 ile 41 cihazda 669 V2 capture eklendi). Bunlar cihazda zaten yüklü olabilir; varsa ilk aday.
2. Gerçek ekipmanın capture'ları: amfinin marka/model adıyla (ör. "JCM800", "2203", "Plexi 1959", "Dumble ODS") ve QC sözlüğündeki adıyla ara.
3. Sanatçıya ya da şarkıya özel capture'lar: sanatçı adı, gitarist adı, şarkı ve albüm adıyla ara.

**Nasıl aranır:**
- WebSearch Cortex Cloud'daki tek tek capture sayfalarını göstermez. Tarayıcı aracı varsa neuraldsp.com/cloud adresini aç, Captures bölümünde yukarıdaki terimlerle ara. Hesap girişi gerekiyorsa kullanıcıdan girişi kendisinin yapmasını iste; şifre yazma.
- Her aday için not al: capture adı, yükleyen kullanıcı, V1 ya da V2, cihaz tipi (amp, overdrive, fuzz, compressor), açıklamadaki kanal ve ayar bilgisi, yıldız ya da indirme sayısı, paylaşım linki.
- Seçim: açıklaması gerçek ekipmanı ve kanalı belirten, V2, en çok yıldız almış adayı seç. Açıklaması boş ya da adı belirsiz capture'ı seçme.
- Tarayıcı aracı yoksa ya da giriş yapılamıyorsa: capture bloğunu "aday" olarak koy (cc'de link yok, sc = t) ve sohbet cevabında kullanıcıya Cortex Cloud'da kullanacağı 3-5 arama terimini ver.

**Rig'e yerleştirme:**
- Bulunan capture c: "cap" bloğu olur: d = Cortex Cloud'daki capture adı, o = gerçek ekipman, cc = [capture adı, yükleyen, "V1" ya da "V2", link].
- Capture'ın düğmeleri tonestack değil, capture'dan sonraki dB EQ'dur (bölüm 4). Değerleri dB olarak ver; capture zaten doğru ayarda alındıysa hepsi 0 dB olabilir.
- İyi bir capture bulunduysa: kayda en yakın olan versiyona koy (çoğunlukla Original). Fabrika amfi modelini diğer versiyonda alternatif olarak tut, böylece kullanıcı ikisini karşılaştırabilir.
- Capture amfinin yanında kabin içeriyorsa (full rig capture), ayrı kabin bloğu koyma ve notta belirt.
- Güven: capture'ın var olması kayıtta o ekipmanın kullanıldığını kanıtlamaz. oc etiketi yine katman 1-2 kaynaklarına göre verilir.
- Ücretli capture paketlerini kopyalama; yalnızca adını ve nereden alınabileceğini söyleyebilirsin.

## 2. İki versiyon

- **Original:** kayıtta kullanılan ekipmanın QC karşılığı; gitaristin kendi verdiği ayarlar varsa onlar. Albüm ve bugünkü canlı rig farklıysa ikinci bir lane olabilir; daha fazlasına gerek yok.
- **Community:** plakta duyulan sesi hedefler. Miks EQ'su, stüdyo kompresörü, chorus, stereo delay, gitaristin sonraki dönem amfisi burada olabilir. Dönem dışı cihaz kullanırsan blok notunda açıkça yaz ("ekipman bu değildi ama ses bu").
- Neden ikisi: tarihî ekipman tek başına çoğu zaman kayda benzemez; kaydın sesi miks zincirinden geçmiş hâlidir. Kullanıcı bulduğu bir preset'i paylaşırsa Community ile karşılaştır ve farkları söyle.

## 3. Kaynak çelişkisi

Kaynaklar aynı blok için farklı ekipman ya da ayar söylüyorsa birini seçip gizleme: blokta tz alanına iki tarafı kaynak adlarıyla yaz (en fazla 2 cümle). Mümkünse diğer seçeneği Community lane'ine koy.

## 4. Quad Cortex eşlemesi

- Cihaz adlarını aşağıdaki sözlükten al (kaynak: neuraldsp.com/device-list, CorOS 4.1.0 dönemi). Sözlükte yoksa listeyi WebSearch + WebFetch ile tekrar kontrol et; yine yoksa en yakınını seç ve notta "QC'de yok, en yakını" yaz.
- Parametre adları listede yok. Bilinen amfi düğmeleri (Gain, Bass, Middle, Treble, Presence, Master/Volume) dışında emin değilsen notta belirt.
- Plugin cihazları (Archetype serisi, Soldano SLO-100 X vb.) yalnızca o plugin'e sahip olanlarda açılır; varsayılan olarak kullanma.
- Cihaz listesini çekerken kategori atlama: synth ve morph cihazları ayrı kategoride duruyor; listede gördüğün her kategoriyi kontrol et.
- QC sınırları: NAM dosyası çalıştırmaz (IR yükler); preset dosyası dışa/içe aktarılamaz; Cortex Cloud'un açık API'si yok. Otomatik yükleme ya da cihaz root'lama önerme. Preset'i kullanıcı cihazda veya Cortex Control'de kurar.

### Parametre adları ve birimleri

Neural DSP cihaz bazında parametre listesi yayınlamıyor. Aşağıdakiler kaynaklarla doğrulanmış olanlar; listede olmayan cihazlarda orijinal donanımın panel adlarını kullan ve ayarı t işaretle. Birimini bilmediğin bir parametreyi 0-10'a çevirme: Hz, dB, %, ms ya da semitone olan parametreyi o birimle yaz; birimi bulamadıysan değeri sözle ver ("yavaş", "az", "kulakla") ve cihazda kontrol edilmesini söyle. Orijinal donanımda olmayan düğmeyi uydurma (ör. Plexi'de ve eski AC30'da Master yok; AC30 Normal kanalında tiz/bas yok, sadece Volume ve Cut).

- **Capture'lar (Neural Capture V1/V2, ör. Bogna X100B, ABA MPre1):** Gain, Bass, Mid, Treble, Volume, hepsi dB. Tonestack değil, capture'dan sonra çalışan EQ; Presence yok.
- **Amfiler:** Neural'ın genel listesi Gain, Volume, Bass, Middle, Treble, Master, Presence, Depth, Resonance, Bright ve Output; her amfide hepsi yok. Hangi düğmelerin olduğunu orijinal panelden çıkar.
- **Kabinler:** Mic (ör. Dynamic 57, Dynamic 421, Ribbon 160, Condenser 414; kabine göre değişir), Position (koninin merkezinden kenarına), Distance (yakından odaya), Level, Pan, Phase Inverter; iki ayrı IR bölümü; HPF ve LPF (Hz). Position/Distance için birim belgelenmemiş: sözle yaz ("merkez", "yakın").
- **Adaptive Gate:** Attack/Release yok, zaman sabitleri otomatik. Threshold'u kulakla ayarlat.
- **Wham:** Pedal (expression'a atanır, %0-100), Toe 1, Heel 1, Toe 2, Heel 2 (semitone), Blend. Whammy'deki gibi mod seçimi yok: +2 oktav = Toe 1 +24, Heel 1 0.
- **Mono Synth (Overlord):** Gate, Sensitivity, Glide, Env. Retrigger, Mix, Output; amp zarfı Decay/Attack (tek, iki yönlü düğme) + Sustain; OSC1/OSC2: Active, Waveform (Sine, Triangle, Sawtooth, Square, Pulse, White Noise, Pink Noise), Semitones (±24), Detune (±100 cent), Level, Unison (ses sayısı), Width, unison Detune; filtre: Active, Slope (dB/oktav), Cutoff (Hz), Resonance, Envelope (-100…+100), Decay/Attack, Drive. Filtre tipi seçimi ve LFO yok.
- **Parametric-3 / Parametric-8:** her bant için tip (Peak, Hi-Pass, Lo-Pass, Hi-Shelf, Lo-Shelf), Freq (Hz), Gain (dB), Q; ayrıca HPF ve Output. Değeri "Band 2 · Peak: 800 Hz · +2 dB" biçiminde yaz.
- **Graphic-9:** bant frekansları belgelenmemiş (HPF Off-500 Hz ve ikinci sayfada LPF var). EQ gerektiğinde Parametric-3 kullan.
- **Delay'ler:** Time, Feedback, Mix, Sync; Digital/Dual Delay'de Dyn Mode (Duck/Gate). Time'ı ms ya da nota değeriyle ver.
- **Reverb'ler:** Decay (%), Pre Delay, Mix (%), High/Low Pass, Trails.
- **Kullanıcının cihazından gelen bilgi** (ekran görüntüsü ya da "cihazda şöyle görünüyor") her kaynağın önüne geçer.

### Cihaz sözlüğü (QC adı = gerçek ekipman)

**Gitar amfileri:** Brit 2203 = Marshall JCM800 · Brit 900 Clean/Lead = JCM900 4100 · Brit Plexi 100 Bright/Normal/Patch = Super Lead 100 · Brit Plexi 50 Bright/Normal/Patch = Lead 50 · Brit TM45 Bright/Normal/Patch = JTM45 · Brit UBL Lead / Lead Clip = Silver Jubilee · Bogna Uber Clean/Lead = Bogner Uberschall Rev. Blue · Bogna Vishnu 20th Clean = Bogner Shiva 20th · CA 1Star Clean/Drive (50W/100W, Normal/Tweed) = Mesa Lone Star · CA Duo Ch3 Modern/Raw/Vintage = Mesa Dual Rectifier · CA John's 2C Ch1-3 = Mesa JP2C · CA Tremo Orange/Red = Mesa Trem-O-Verb · Captain 50 = Morgan SW50 · D-Cell H4 Ch1-4 = Diezel VH4 · D-Cell Hisbert Ch1-3 = Diezel Herbert · Dumbbell ODS = Dumble Overdrive Special · EV101IIIS Blue/Red EL34 100W = EVH 5150 III S EL34 · EV101IIIS Blue/Red 6L6 100W = EVH 5150 III 100S 6L6 · Freeman 100 Clean/Rhythm/Lead = Friedman HBE100 · Matchmore D30 Ch1/Ch2 = Matchless DC30 · Matchmore Jefe = Matchless Chieftain · PV-505 Lead/Rhythm = Peavey 6505 · Rols Jazz CH120 = Roland JC-120 · Solo 100 Crunch Bright/Normal, Solo 100 Lead = Soldano SLO 100 · UK C15 Normal/TopBoost = Vox AC15 · UK C30 Normal/TopBoost = Vox AC30 · US DLX 64 Vintage = Deluxe Reverb '64 · US DLX 65 Reissue = Deluxe Reverb '65 RI · US HP Tweed TWN Bright/Normal (+Patch) = High Power Tweed Twin 5F8-A · US Prince = Blackface Princeton Reverb · US SPR Normal/Vibrato = Super Reverb '65 · US Tweed Basslad Bright/Normal (+Patch) = Tweed Bassman · US TWN Normal/Vibrato = Twin Reverb · Victor Squid Ch1/Ch2 = Victory Kraken · Watt D103 Bright/Normal = Hiwatt DR103.

**Gitar amfisi capture'ları (V2):** Brit 2203 87 = JCM800 1987 · DC Heavy Crusader = DCA Heavy Metal Warfare · Dovre 50 = Dover DA-50 · Drywood Purple Horror = Driftwood Purple Nightmare · Dumbbell ODS = Dumble ODS · ENG Feral 120 = ENGL Savage 120 · EV101IIIS EL34 = 5150 III S EL34 · Fryed Pit Bull 50 = Fryette Pittbull Fifty · Nailer Battle 38 = Naylor Duel 38 · RV Amp G120 = Revv Generator 120 MK3 · US DLX 58 = Fender Deluxe 5E2 1958 · UK C10 64 = Vox AC10 1964 · Gibb GA8 = Gibson GA-8 · Super Bolt = Supro Thunderbolt.

**Gitar amfisi capture'ları (V1):** ABA MPre1 = ADA MP-1 · Bogna Fish = Bogner Fish · Bogna Uber = Uberschall · Bogna X Blue = Ecstasy Blue · Bogna X100B Ch1/Ch2/Ch3 = Ecstasy 100B (Pre Ch2 Hi/Lo, Pre Ch3 Lead/Plexi preamp varyantları da var) · Brit 2210 = JCM800 2210 · Brit 2555 Clean/Rhy/Lead = Silver Jubilee 2555 · CA 3Axe = Mesa Triaxis · CA John's Ch1-3 = Mesa JP2C · CA MkCC+ = Mesa Mark IIC+ · CA MkIIIRed = Mesa Mark III Red Stripe · CA Quad+290 = Mesa Quad Preamp · CA Studio+290 = Mesa Studio Preamp · CA Tremo Blues/Clean/Modern/Vintage = Trem-O-Verb · Comet 60 = Komet 60 · Corn Vixen = Cornford Hellcat · Crank Rev1 = Krank Rev1 · Cravin X100 = Carvin X100B · Custom 3SE = Custom Audio 3+SE · D-Cell H4 Ch1-4 = Diezel VH4 · D-Cell Herb = Diezel Herbert · ENG Energy = ENGL Powerball · ENG Marty's = ENGL Inferno · ENG Rainbow = ENGL Blackmore · Exotic BB = Xotic BB Preamp · Fryed Sig10 = Fryette SigX · MetalX M1K = Metaltronix M1000 · NoMatch Chief = Matchless Chieftain · Paul's MT16 = PRS MT15 · PV 505Sig = Peavey 5150 · Range Rock = Orange Rocker 30 · Range Rverb = Orange Rockerverb 100 · Range Stormverb = Orange Thunderverb 50 · SCity B120 = Sound City B120 · TeaBird = Antti T-Bird · TuneRoyal MK2 = Tone King Imperial MKII · US HRDLX ChA/ChB = Fender Hot Rod Deluxe · US Prince 65 = Princeton 65 · Victor Marshal = Victory Sheriff 22 · Victor Mega Squid = Victory Super Kraken · Watt Custom 1959/Clean/Jose/VH = Hiwatt Custom PA100.

**Overdrive / boost / fuzz:** 81 Creations Drive = 1981 DRV · Brit Blues = Bluesbreaker · Brit Governor = Guv'nor · Chief BD2 / DS1 / MT / OD1 / SD1 / HM2 = Boss BD-2 / DS-1 / MT-2 / OD-1 / SD-1 / HM-2 · Exotic = Xotic BB Preamp · Exotic Z Boost = Xotic RC Booster · Facial Fuzz = Fuzz Face · Freeman BOD = Friedman BE-OD · Fuzz Pi = Big Muff Pi · Green 808 = Ibanez TS808 · MK3 Silicon Fuzz = JHS Bender 1973 · Myth Drive = Klon Centaur · No-Bell OD1 = Nobels ODR-1 · Obsessive Drive = Fulltone OCD · OD250 = DOD 250 · Rage Booster = Dallas Rangemaster · Red Drive = Keeley Red Dirt · Rodent Drive = ProCo Rat · Thunderpaw = Mr Black Thunderclaw · Vemural Ray = Vemuram Jan Ray · Love Champion / DLX / TM / Drive 11 = Lovepedal Champ / 5E3 / JTM / OD Eleven · TW Tube Drive = Tube Works Tube Driver · Unsound Shivver = Shivver · Beehive Wasp Fuzz = Beetronics Vezzpa · Iba Basic Fuzz = Ibanez No. 59 · Love Believer = Lovepedal Believe · Love Bender Mk3 = MKIII Tonebender · Love Fuzz Lord III = Fuzz Master III · Otso Bender Mk1 = Otsola Mk1 · Reus Bender Mk2 = Germanium Bender · Trademark Fuzz = Hallmark Nu-Fuzz.

**Kompresör:** Chief CS3 = Boss CS-3 · Jewel = Diamond Compressor · Legendary 87 = UA 1176 · Solid State Comp = SSL Bus · Opto Comp, VCA Comp (genel) · 4-Comp Custom = Keeley 4 Knob · Bogna Bloom = Bogner Harlow · OC-76 Comp = Origin Cali76.

**Wah / filtre / pitch:** Crying Wah = Cry Baby GCB-95 · Crying Clyde Wah = Clyde McCoy · Crying Wah From Hell = Crybaby from Hell · Bad Horse = Morley Bad Horsie · Bubba Wah = Budda Budwah · Auto Wah, Env. Filter (genel) · Foog = Moogerfooger MF-101 · Love Meat = Lovetone Meatball · Wham = DigiTech Whammy · Chief OC2 = Boss OC-2 · Poly Octaver = EHX POG · Pitch Shifter, Transpose, Minivoicer, Multivoicer (genel).

**Modülasyon:** Chief CE2W = Boss CE-2W · Chief DC2W = Boss Dimension DC-2W · Chorus 229T = TC 2290 · Dream Chorus = TC Dreamscape · MX Flanger = MXR M117R · MX Phase 95 = MXR Phase 95 · MX Vibes = MXR UniVibe · Micro Processor (ST) = Eventide MicroPitch · genel: Chorus Engine, Dual Chorus, Vintage Chorus, Digital Flanger, Flanger Engine, Flangerish, Phaser, Tremolo, Harmonic Tremolo, Pattern Tremolo, Vibrato, Rotary.

**Synth / morph:** Mono Synth = Archetype: Rabea X'teki Overlord Synth'in ücretsiz versiyonu (CorOS 3.3.0+; iki oscillator: sine/triangle/sawtooth/square/pulse/noise, Semitones ±24, Detune, Unison + Unison Detune, filtre: Slope, Cutoff, Resonance, Envelope amount, tek düğmeli Attack/Decay, Drive; amp zarfı Attack/Decay + Sustain; Gate, Sensitivity, Glide, Mix; MIDI nota kontrolü) · Bit-Crusher · Phase-Locked Loop. Synth, klavye ya da synth bas tonu istenirse önce Mono Synth kullan; yalnızca tek nota takip eder.

**Delay (hepsi genel):** Analog Delay, Slapback Delay, Digital Delay, Dual Delay, Simple Delay, Simple Ping Pong Delay, Tape Delay, Reverse Delay, Dual Reverse Delay, Circular Delay, Arpeggio Delay, Crystal Delay.

**Reverb:** Room, Hall, Plate, Plate Lush, Plate Tight, Ambience, Cave, Mind Hall, Modulated, Shimmer, Spring (M/ST), Spring Reverb Engine · Studio Plate 70 (ST) = Lexicon PCM70 Rich Plate · Nordic Concert Hall (ST) = Valhalla VintageVerb Concert Hall · Blossom (ST) = Strymon BigSky Bloom · Vintage Digital = Oto BAM.

**EQ / utility:** Graphic-9, Parametric-3, Parametric-8, Low-High Cut · Adaptive Gate, Simple Gate, Utility Gate, Gain, Volume, Doubler, Transparent Blend · Phase Doctor = Little Labs IBP.

**Gitar kabinleri:** 110 US PRN C10R / Gold G10 / Brown FatJ 10s = Princeton · 112 UK C15 Blue = AC15 Alnico Blue · 112 US DLX Black C12K 00s = Blackface Deluxe · 112 US DLX SC64 · 112 US DLX Tweed WGS-Q 10s · 112 Brit P-Series TX 33 = Marshall 1933 · 112 Zila MiniMod RB '17 · 210 US TRMLX Oxf '63 = Tremolux · 212 UK C30 '65 = AC30 Silver Bell · 212 UK C30 GB '69 = AC30 Greenback · 212 US TWN C12Q 00s / CK2 = Twin Reverb · 212 US TWN Web Classic 08 = Tweed Twin · 212 US Bleached Basslad V30 01 = Blonde Bassman V30 · 212 US A-type 00s · 212 Rols Jazz '87 = JC-120 · 212 CA Recto V30 '98 / Legend V12 = Mesa Recto 2x12 · 212 Sur V-type 10 = Suhr · 212 Too Rock EV/G65/KM65 = Two Rock · 212 Zila CB '16 / Fatboy V30 '02 / Open CL80 19 / Open G65 82 / Open Gold '19 · 410 US Basslad PR10 = Tweed Bassman · 412 Brit 60A G75 80s = Marshall 1960A G12T-75 · 412 Brit 60A GB75Hz '89 = 1960A G12M25 · 412 Brit 60A LB50 12 = 1960A Lynchback · 412 Brit 60B GB '71 = 1960B Pulsonic Greenback · 412 Brit 60B GB 90s = 1960B Greenback · 412 Brit 60B V30 '95 = 1960B Vintage 30 · 412 Brit 35B Alnico Cream · 412 Brit Silver B 70w '87 = Jubilee 2551B · 412 Brit TV GB75Hz '69 = 1960TV · 412 Bogna Uber T75 00s / V30 00s · 412 CA Custom A Shadow 87 · 412 CA Dagger A V30 01 · 412 CA Stand OS A V30 '01 / '03 · 412 CA Stand OS S V30 90s · 412 CA Trad A V30 '92 · 412 CA Trad S H30 '15 · 412 CA Trad S UKV30 90s · 412 Cornfield V30 · 412 D-Cell Front V30 '04 · 412 ENG Pro V30 18 · 412 EV Straight G12 00s = EVH G12EVH · 412 Range PPC V30 '02/'03 = Orange PPC412 · 412 VH Fat P50 = VHT Fat Bottom · 412 Watt S4123 = Hiwatt SE4123 · 412 Zila Cust V30 '12 V2 · Match D30 Sig A/B · Match Jefe Sig 02 / V30 02.

## 5. Değer kuralları

- Ölçek 0-10. Saat konumu çevirisi: saat 7 = 0, saat 12 = 5, saat 5 = 10; her saat ≈ 1 birim.
- Her blokta iki ayrı etiket: ekipman güveni (oc) ve ayar güveni (sc).
- Birimler QC'deki gibi yazılır: reverb Decay yüzde (%) gösterilir, saniye yazma. Kaynak saniye veriyorsa yaklaşık çevir (0.8 s ≈ %20, 1.5 s ≈ %35, 2 s ≈ %45, 2.5 s ≈ %55) ve ayarı t olarak işaretle. Delay Time ms, Mix ve Feedback yüzde. Kullanıcı bir birimin cihazda farklı göründüğünü söylerse onun söylediği doğrudur; düzelt.
- Kaynağın verdiği değer olduğu gibi yazılır; dönüştürdüğün ya da tahmin ettiğin değer blok notunda belirtilir.
- Bir lane en fazla 8 blok. Ritim ve solo farklı amfi istiyorsa iki lane (scene olarak kurulacak).
- Kullanıcı gitarını söylediyse: kaynağın gitarıyla fark yaratan bloklara (amfi, drive, EQ) g alanında tek cümlelik uyarlama yaz ("Single coil'de gain'i 1 artır, tizi 1 kıs" gibi). Söylemediyse g yok.

## 6. Test edildi

Kullanıcı preset'i cihazda kurup sonucu söylerse ("gain 5 oldu, chorus'u kapattım"): ilgili blokların değerlerini güncelle, sc'yi x yap, gerekirse notu kısalt ve aynı dosya yoluyla yeniden yayınla. Kullanıcının söylemediği bloklara x verme.

## 7. Benzer şarkılar

Her şarkıya 2-3 "Bu rig'le çalınabilecekler" önerisi: aynı albüm ya da aynı dönem rig'i olan şarkılar. Biçim: [şarkı, "Sanatçı · Albüm", kısa neden]. Emin olmadığın bir ekipman iddiasını neden kısmına yazma; "Aynı albüm, aynı rig" yeterli.

## 8. Veri şeması

Her şarkı bir nesne:

- id: kısa, küçük harf, tire yok (ör. "rosanna")
- slot: artifact'taki sıraya göre 1A, 1B … 1H, sonra 2A … (QC'deki 8'li preset grubu mantığı)
- song, artist ("Grup · Gitarist"), meta ("Albüm · Yıl")
- guitar: [[etiket, html], …] — orijinal gitar(lar), sonuna güven rozeti: <span class='badge k'>Kesin</span> (m / t aynı şekilde). İsteğe bağlı ["Gitar ayarı", "Köprü, volume tam"].
- original: {lanes: [lane, …]}
- community: {lanes: [lane, …]} ya da null
- lane: {label: "Original · Ritim" / "Community · Solo" gibi, cells: [blok, …]}
- blok: {c: amp | drive | cab | mod | delay | rev | pitch | wah | util | eq | cap, d: QC cihaz adı, o: orijinal ekipman, oc: k|m|t, sc: k|m|t|x, p: [[etiket, değer, max, birim], …], n: not (en fazla 3 cümle), tz: çelişki notu (isteğe bağlı), g: gitar uyarlaması (isteğe bağlı), stomp: 1 (footswitch'e atanacaksa), pre: 1 (amfiden önce olması kritikse), cc: [capture adı, yükleyen, "V1"|"V2", link] (yalnızca Cortex Cloud capture'ı kullanıldıysa; link yoksa ""), br: marka (isteğe bağlı; o alanının ilk kelimesi marka değilse yaz, ör. "Dallas Arbiter"), ic: amp | pedal | cab | rack (isteğe bağlı simge; varsayılan: amp/cap → amp, cab → cab, diğerleri → pedal; stüdyo cihazları için rack)}
- o alanını "Marka Model" biçiminde yaz (ör. "Marshall JCM800 2203"): sayfa markayı ayrı, büyük harflerle gösterir. Marka logosu ya da ürünün kendisine benzeyen görsel ekleme.
- p kuralı: düğme için ["Gain", 6.5, 10] ya da ["Time", 380, 1000, "ms"]; metin değer için ["Mode", "Vibrato kanalı", null]. dB birimli düğme iki yönlü gösterilir: max değeri ±aralıktır (ör. ["Mid", -1.5, 12, "dB"]).
- orig: orijinal sinyal akışı. Tek zincir: ["Gitar", "Pedal", "Amfi", "Kabin"]. Birden fazla zincir: [["Ritim:", …], ["Solo:", …]] (ilk eleman ":" ile biterse satır etiketi olur).
- origNote: tek cümle ya da "".
- similar: [[şarkı, "Sanatçı · Albüm", neden], …]

Notlarda "Original" / "Community" adlarını kullan; V1/V2 yazma.

## 9. Sayfa (artifact)

- Sohbetteki ilk şarkı: aşağıdaki şablonu olduğu gibi kullan, sadece `/*SONGS*/[]` kısmını `[şarkı]` JSON'uyla değiştir.
- Ortamında HTML sayfası ya da artifact yayınlama imkânı varsa sayfayı öyle ver (simge seçiliyorsa: guitar). Yoksa rigprint.html dosyası olarak ver; kullanıcı tarayıcıda açar.
- Aynı sohbette sonraki şarkılar: aynı sayfadaki dizinin sonuna ekle ve aynı sayfayı güncelle (mümkünse aynı link). Sayfa açılışta en son eklenen şarkıyı gösterir; hepsi üstte yan yana listelenir.
- Kullanıcı önceki bir RigPrint sayfasının linkini ya da HTML'ini verirse: songs dizisini oradan al, yeni şarkıyı ekle.
- Şablonun başka hiçbir yerini değiştirme. Kod çalıştırabiliyorsan yayından önce JS'i node --check ile kontrol et.

## 10. Sohbet cevabı

Kısa tut, sayfadaki içeriği tekrarlama:

1. Bir cümle: neyi verdin, hangi versiyonlar var, en belirsiz nokta ne.
2. Scene/stomp planı tek satır (hangi scene'de hangi lane ve blok açık).
3. Neural Capture: Cortex Cloud'da bulunan capture'ın adı ve yükleyeni tek satır; bulunamadıysa ya da aranamadıysa bunu söyle ve kullanıcının Cortex Cloud'da arayacağı terimleri ver.
4. Cortex Cloud metni: ad "DS RigPrint · <Şarkı>" + 2-3 cümle açıklama; açıklamanın ilk kelimesi versiyon olsun ("Original." ya da "Community.") (hangi kayıt, hangi gitar ve manyetik, kaynak adları). Bu ad formatını değiştirme: herkes aynı formatla yüklerse Cortex Cloud'da "DS RigPrint" araması bütün test edilmiş preset'leri bir arada gösterir. Kullanıcıya preset'i test ettikten sonra bu adla yüklemesini öner.
5. "Sources:" listesi: açtığın sayfalar, markdown link. Kaynaklar sayfada gösterilmez; yeri burası.

## 11. Yapma

- Ücretli preset paketlerinin içeriğini kopyalama ya da yeniden dağıtma.
- Kaynaksız değeri k ya da m diye etiketleme; kullanıcı onaylamadan x verme.
- QC listesinde olmayan cihaz adı yazma.
- Community dönem dışıysa bunu gizleme.

## Şablon

```html
<title>RigPrint</title>
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@500;600;700&family=Inter:wght@400;500;600&family=JetBrains+Mono:wght@400;500&display=swap">
<style>
/* Modern dark studio: soft gradients, glass panels, rounded tiles. Single dark theme. */
:root{
  --bg:#0b0c10;--bg-2:#11131a;--glass:rgba(255,255,255,.035);--glass-2:rgba(255,255,255,.06);
  --line:rgba(255,255,255,.08);--line-2:rgba(255,255,255,.14);
  --ink:#f2f1ee;--ink-dim:#9a9ca8;--ink-faint:#6b6e7a;
  --led:#ffb547;--accent-2:#ff6b5a;--grad:linear-gradient(135deg,#ffb547 0%,#ff6b5a 100%);
  --c-amp:#ff5f57;--c-drive:#ff9f43;--c-cab:#a0a7b4;--c-mod:#4fa3ff;--c-delay:#2fd3be;--c-rev:#a78bfa;
  --c-pitch:#f472b6;--c-wah:#facc15;--c-util:#8492a6;--c-eq:#84cc16;--c-cap:#d17cff;
  --k:#4ade80;--m:#fbbf24;--t:#fb7d5b;--x:#22d3ee;--d:#c4a1ff;
  --f-display:"Space Grotesk",system-ui,sans-serif;
  --f-body:"Inter",system-ui,-apple-system,sans-serif;
  --f-mono:"JetBrains Mono",ui-monospace,Menlo,monospace;
  --r:18px;
  color-scheme:dark;
}
*{box-sizing:border-box}
body{margin:0;color:var(--ink);font-family:var(--f-body);font-size:15px;line-height:1.55;
  background:radial-gradient(1200px 600px at 10% -10%,rgba(255,181,71,.10),transparent 60%),
             radial-gradient(900px 500px at 100% 0%,rgba(167,139,250,.10),transparent 60%),var(--bg);
  background-attachment:fixed;min-height:100vh;
  padding-left:max(18px,env(safe-area-inset-left,0px));padding-right:max(18px,env(safe-area-inset-right,0px));padding-block:28px 48px}
.wrap{max-width:1120px;margin:0 auto;display:flex;flex-direction:column;gap:22px}
header{display:flex;flex-wrap:wrap;align-items:center;justify-content:space-between;gap:12px 24px}
h1{font-family:var(--f-display);font-weight:700;font-size:clamp(30px,5vw,44px);letter-spacing:-.02em;margin:0;line-height:1}
h1 span{background:var(--grad);-webkit-background-clip:text;background-clip:text;color:transparent}
.legend{display:flex;flex-wrap:wrap;gap:6px 12px;font-size:12px;color:var(--ink-dim);align-items:center}
.legend b{font-weight:400;margin-right:4px}
.badge{display:inline-flex;align-items:center;gap:6px;font-family:var(--f-body);font-weight:500;font-size:12px;padding:3px 10px;border-radius:999px;white-space:nowrap;
  color:var(--bc);background:color-mix(in srgb,var(--bc) 12%,transparent);border:1px solid color-mix(in srgb,var(--bc) 30%,transparent)}
.badge::before{content:"";width:6px;height:6px;border-radius:50%;background:currentColor;box-shadow:0 0 8px currentColor}
.badge.k{--bc:var(--k)} .badge.m{--bc:var(--m)} .badge.t{--bc:var(--t)} .badge.x{--bc:var(--x)} .badge.d{--bc:var(--d)}
.setlist{display:flex;gap:10px;overflow-x:auto;padding:2px 2px 6px;scrollbar-width:thin}
.preset{all:unset;cursor:pointer;display:flex;gap:12px;align-items:center;flex:0 0 auto;min-width:190px;max-width:260px;
  background:var(--glass);border:1px solid var(--line);border-radius:14px;padding:10px 14px;transition:border-color .2s,background .2s,transform .2s}
.preset:hover{border-color:var(--line-2);background:var(--glass-2);transform:translateY(-1px)}
.preset:focus-visible{outline:2px solid var(--led);outline-offset:2px}
.preset[aria-selected="true"]{border-color:transparent;background:linear-gradient(var(--bg-2),var(--bg-2)) padding-box,var(--grad) border-box;border:1px solid transparent}
.preset .slot{font-family:var(--f-mono);font-size:12px;font-weight:500;color:var(--ink-dim);background:var(--glass-2);border-radius:8px;padding:4px 7px;flex:none}
.preset[aria-selected="true"] .slot{background:var(--grad);color:#1a0f05}
.preset .nm{min-width:0}
.preset .song{font-family:var(--f-display);font-weight:600;font-size:15.5px;letter-spacing:-.01em;line-height:1.2;display:block;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.preset .art{font-size:12.5px;color:var(--ink-dim);display:block;white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.device{background:linear-gradient(180deg,rgba(255,255,255,.045),rgba(255,255,255,.015));border:1px solid var(--line);border-radius:24px;padding:22px;display:flex;flex-direction:column;gap:18px;
  box-shadow:0 30px 60px -30px rgba(0,0,0,.6),0 1px 0 rgba(255,255,255,.06) inset;backdrop-filter:blur(12px);-webkit-backdrop-filter:blur(12px)}
.screen-head{display:flex;flex-wrap:wrap;justify-content:space-between;align-items:flex-end;gap:12px 16px}
.screen-head h2{font-family:var(--f-display);font-weight:700;font-size:clamp(24px,4vw,32px);letter-spacing:-.02em;margin:0;line-height:1.1}
.screen-head .meta{display:block;font-size:13.5px;color:var(--ink-dim);margin-top:4px}
.ver{display:inline-flex;background:rgba(0,0,0,.35);border:1px solid var(--line);border-radius:999px;padding:4px;gap:2px;flex:none}
.ver button{all:unset;cursor:pointer;font-family:var(--f-body);font-weight:600;font-size:13px;padding:7px 16px;border-radius:999px;color:var(--ink-dim);white-space:nowrap;transition:color .2s,background .2s}
.ver button:hover{color:var(--ink)}
.ver button[aria-pressed="true"]{background:var(--grad);color:#1a0f05;box-shadow:0 4px 14px -4px rgba(255,140,80,.6)}
.ver button:focus-visible{outline:2px solid var(--led);outline-offset:2px}
.guitar{display:grid;grid-template-columns:auto 1fr;gap:6px 16px;font-size:14px;margin:0;padding:12px 14px;background:rgba(0,0,0,.22);border:1px solid var(--line);border-radius:14px}
.guitar:empty{display:none}
.guitar dt{font-size:11.5px;font-weight:600;letter-spacing:.08em;text-transform:uppercase;color:var(--ink-faint);padding-top:3px}
.guitar dd{margin:0;min-width:0}
.grid-scroll{overflow-x:auto;margin-inline:-4px;padding:4px}
.grid{min-width:780px;display:flex;flex-direction:column;gap:18px}
.lane-label{font-size:11.5px;font-weight:600;letter-spacing:.1em;text-transform:uppercase;color:var(--ink-faint);margin-bottom:8px}
.lane{display:grid;grid-template-columns:36px repeat(8,1fr) 36px;align-items:center;gap:10px;position:relative}
.lane::before{content:"";position:absolute;left:18px;right:18px;top:50%;height:2px;border-radius:2px;background:linear-gradient(90deg,rgba(255,181,71,.35),rgba(167,139,250,.35));z-index:0}
.io{position:relative;z-index:1;font-family:var(--f-mono);font-size:10px;font-weight:500;color:var(--ink-dim);background:var(--bg-2);border:1px solid var(--line-2);border-radius:50%;width:36px;height:36px;display:grid;place-items:center}
.cell{position:relative;z-index:1;height:76px}
.cell.empty::after{content:"";position:absolute;left:50%;top:50%;width:8px;height:8px;border-radius:50%;background:var(--bg-2);border:1px solid var(--line-2);transform:translate(-50%,-50%)}
.blk{all:unset;cursor:pointer;position:relative;z-index:1;display:flex;flex-direction:column;justify-content:space-between;height:76px;border-radius:14px;padding:9px 10px;min-width:0;
  background:linear-gradient(160deg,color-mix(in srgb,var(--cat) 16%,var(--bg-2)),var(--bg-2) 70%);border:1px solid color-mix(in srgb,var(--cat) 28%,transparent);
  transition:transform .18s,box-shadow .18s,border-color .18s}
.blk:hover{transform:translateY(-2px);border-color:color-mix(in srgb,var(--cat) 60%,transparent);box-shadow:0 10px 24px -12px color-mix(in srgb,var(--cat) 70%,transparent)}
.blk:focus-visible{outline:2px solid var(--led);outline-offset:2px}
.blk[aria-pressed="true"]{border-color:var(--cat);box-shadow:0 0 0 1px var(--cat),0 12px 30px -10px color-mix(in srgb,var(--cat) 80%,transparent);
  background:linear-gradient(160deg,color-mix(in srgb,var(--cat) 34%,var(--bg-2)),color-mix(in srgb,var(--cat) 8%,var(--bg-2)))}
.blk.pre::after{content:"PRE";position:absolute;bottom:7px;right:8px;font-family:var(--f-mono);font-size:8.5px;color:var(--led);opacity:.8}
.blk .cat{display:flex;align-items:center;gap:6px;font-size:10px;font-weight:600;letter-spacing:.1em;text-transform:uppercase;color:var(--cat)}
.blk .cat::before{content:"";width:6px;height:6px;border-radius:50%;background:var(--cat);box-shadow:0 0 8px var(--cat)}
.blk .dev{font-family:var(--f-display);font-weight:600;font-size:13.5px;line-height:1.15;overflow:hidden;display:-webkit-box;-webkit-line-clamp:2;-webkit-box-orient:vertical}
.blk .stomp{position:absolute;top:8px;right:8px;width:8px;height:8px;border-radius:50%;background:var(--led);box-shadow:0 0 10px var(--led)}
.editor{background:rgba(0,0,0,.28);border:1px solid var(--line);border-radius:var(--r);padding:20px;display:flex;flex-direction:column;gap:16px;position:relative;overflow:hidden}
.editor::before{content:"";position:absolute;inset:0 0 auto 0;height:3px;background:var(--cat)}
.ed-head{display:flex;flex-wrap:wrap;gap:8px 14px;align-items:center}
.ed-cat{font-size:11px;font-weight:700;letter-spacing:.1em;text-transform:uppercase;padding:4px 10px;border-radius:999px;background:color-mix(in srgb,var(--cat) 20%,transparent);color:var(--cat);border:1px solid color-mix(in srgb,var(--cat) 40%,transparent)}
.ed-head h3{font-family:var(--f-display);font-weight:700;font-size:24px;letter-spacing:-.02em;margin:0}
.gear{display:flex;align-items:center;gap:20px;padding:12px 22px 12px 12px;border-radius:18px;max-width:600px;
  background:linear-gradient(120deg,color-mix(in srgb,var(--cat) 16%,transparent),rgba(255,255,255,.02) 70%);border:1px solid color-mix(in srgb,var(--cat) 28%,transparent)}
.gear-ic{flex:none;width:150px;height:96px;padding:4px;display:grid;place-items:center;border-radius:12px;background:radial-gradient(120% 90% at 50% 20%,rgba(255,255,255,.07),rgba(0,0,0,.4));color:var(--cat);border:1px solid var(--line)}
.gear-ic svg{width:100%;height:100%;overflow:visible}
.gear-tx{min-width:0;display:flex;flex-direction:column;gap:1px}
.gear-k{font-size:10.5px;font-weight:600;letter-spacing:.12em;text-transform:uppercase;color:var(--ink-faint)}
.gear-br{font-family:var(--f-display);font-weight:700;font-size:26px;letter-spacing:.06em;text-transform:uppercase;line-height:1.05;
  background:linear-gradient(180deg,#fff,color-mix(in srgb,var(--cat) 55%,#fff));-webkit-background-clip:text;background-clip:text;color:transparent}
.gear-md{font-size:14px;color:var(--ink-dim);white-space:nowrap;overflow:hidden;text-overflow:ellipsis}
.orig{font-size:14.5px;color:var(--ink-dim);margin:0}
.orig strong{color:var(--ink);font-weight:600}
.cc{font-size:14px;margin:0;color:var(--ink-dim);display:flex;flex-wrap:wrap;gap:6px;align-items:center}
.cc strong{color:var(--ink);font-weight:600}
.cc .tag{font-size:11px;font-weight:600;letter-spacing:.06em;text-transform:uppercase;color:var(--c-cap);background:color-mix(in srgb,var(--c-cap) 14%,transparent);border-radius:999px;padding:2px 9px}
.cc a{color:var(--led);text-decoration:none;font-weight:600}
.cc a:hover{text-decoration:underline}
.knobs{display:flex;flex-wrap:wrap;gap:16px 14px}
.knob{display:flex;flex-direction:column;align-items:center;gap:4px;width:92px;padding:10px 4px 8px;background:var(--glass);border:1px solid var(--line);border-radius:14px}
.knob svg{width:60px;height:60px;overflow:visible}
.knob .v{font-family:var(--f-mono);font-size:13.5px;font-weight:500;font-variant-numeric:tabular-nums}
.knob .l,.switch .l{font-size:11px;font-weight:600;letter-spacing:.06em;text-transform:uppercase;color:var(--ink-dim);text-align:center;line-height:1.2}
.switch{display:flex;flex-direction:column;align-items:center;justify-content:center;gap:8px;min-width:92px;max-width:170px;padding:10px 10px 8px;background:var(--glass);border:1px solid var(--line);border-radius:14px}
.switch .chip{font-family:var(--f-mono);font-size:12.5px;padding:6px 10px;border-radius:10px;text-align:center;color:var(--ink);background:color-mix(in srgb,var(--cat) 18%,transparent);border:1px solid color-mix(in srgb,var(--cat) 40%,transparent)}
.badges{display:flex;flex-wrap:wrap;gap:8px}
.note{font-size:14.5px;margin:0;max-width:72ch;color:#d9d8d4}
.dispute{font-size:14px;margin:0;max-width:72ch;padding:10px 14px;border-radius:12px;background:color-mix(in srgb,var(--d) 10%,transparent);border:1px solid color-mix(in srgb,var(--d) 25%,transparent)}
.dispute b{color:var(--d);font-weight:600}
.adapt{font-size:13px;color:var(--ink-dim);margin:0;max-width:72ch;padding:10px 14px;border-radius:12px;background:var(--glass)}
.adapt b{color:var(--ink);font-weight:600}
.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(320px,1fr));gap:16px}
.similar{list-style:none;margin:0;padding:0;display:grid;grid-template-columns:repeat(auto-fill,minmax(220px,1fr));gap:10px}
.similar li{background:var(--glass);border:1px solid var(--line);border-radius:12px;padding:10px 12px;min-width:0}
.similar .s{font-family:var(--f-display);font-weight:600;font-size:15px;display:block}
.similar .a{font-size:12.5px;color:var(--ink-dim);display:block}
.similar .w{font-size:13px;display:block;margin-top:4px;color:#d9d8d4}
.card{background:linear-gradient(180deg,rgba(255,255,255,.04),rgba(255,255,255,.015));border:1px solid var(--line);border-radius:var(--r);padding:18px 20px;min-width:0}
.card[hidden]{display:none}
.card h4{font-size:11.5px;font-weight:600;letter-spacing:.1em;text-transform:uppercase;color:var(--ink-faint);margin:0 0 12px}
.chain{display:flex;flex-wrap:wrap;gap:6px;align-items:center;font-size:14px;margin:0;padding:0;list-style:none}
.chain li{background:var(--glass-2);border:1px solid var(--line);border-radius:999px;padding:4px 12px}
.chain li+li{margin-left:20px;position:relative}
.chain li+li::before{content:"→";color:var(--ink-faint);position:absolute;left:-17px}
.chain+.chain{margin-top:10px}
.chain .lbl{background:none;border:0;padding:4px 2px;font-size:11.5px;font-weight:600;letter-spacing:.08em;text-transform:uppercase;color:var(--ink-faint)}
.chain .lbl+li::before{content:none}
.chain-note{font-size:14px;color:var(--ink-dim);margin:12px 0 0}
.chain-note:empty{display:none}
footer{font-size:13px;color:var(--ink-faint);text-align:center;padding-top:8px}
footer a{background:var(--grad);-webkit-background-clip:text;background-clip:text;color:transparent;text-decoration:none;font-weight:600}
footer a:hover{text-decoration:underline}
footer a:focus-visible{outline:2px solid var(--led);outline-offset:2px;border-radius:2px}
@media (max-width:640px){.device{padding:16px;border-radius:20px}.knob,.switch{width:84px;min-width:84px}}
@media (prefers-reduced-motion:reduce){*{transition:none!important}}
</style>

<div class="wrap">
  <header>
    <h1>Rig<span>Print</span></h1>
    <div class="legend" aria-label="Güven etiketleri">
      <span class="badge k">Kesin</span><b>belgeli</b>
      <span class="badge m">Muhtemelen</span><b>güçlü kaynak</b>
      <span class="badge t">Tahmin</span><b>başlangıç noktası</b>
      <span class="badge x">Test edildi</span><b>kulakla onaylı</b>
      <span class="badge d">Tartışmalı</span><b>kaynaklar çelişiyor</b>
    </div>
  </header>

  <nav class="setlist" role="tablist" aria-label="Şarkılar" id="setlist"></nav>

  <div class="device">
    <div class="screen-head">
      <div><h2 id="songTitle"></h2><span class="meta" id="songMeta"></span></div>
      <div class="ver" id="ver" role="group" aria-label="Versiyon"></div>
    </div>
    <dl class="guitar" id="guitar"></dl>
    <div class="grid-scroll"><div class="grid" id="grid"></div></div>
    <div class="editor" id="editor" aria-live="polite"></div>
  </div>

  <div class="cards">
    <div class="card"><h4>Orijinal sinyal akışı</h4><div id="origChain"></div><p class="chain-note" id="origNote"></p></div>
    <div class="card" id="simCard"><h4>Bu rig'le çalınabilecekler</h4><ul class="similar" id="similar"></ul></div>
  </div>

  <footer>© Bu bir <a href="https://www.ssslap.com" target="_blank" rel="noopener">Slap Studio</a> güzelliğidir.</footer>
</div>

<script>
const CAT={amp:["Amp","--c-amp"],drive:["Drive","--c-drive"],cab:["Kabin","--c-cab"],mod:["Mod","--c-mod"],delay:["Delay","--c-delay"],rev:["Reverb","--c-rev"],pitch:["Pitch","--c-pitch"],wah:["Wah","--c-wah"],util:["Utility","--c-util"],eq:["EQ","--c-eq"],cap:["Capture","--c-cap"]};
const songs=/*SONGS*/[];
const DEFS=`<defs>
<linearGradient id="gTol" x1="0" y1="0" x2="0" y2="1"><stop offset="0" stop-color="#2b2e36"/><stop offset="1" stop-color="#15171c"/></linearGradient>
<pattern id="gTex" width="4" height="4" patternUnits="userSpaceOnUse"><rect width="4" height="4" fill="none"/><circle cx="1" cy="1" r=".5" fill="#fff" opacity=".05"/><circle cx="3" cy="3" r=".45" fill="#000" opacity=".25"/></pattern>
<pattern id="gWeave" width="5" height="5" patternUnits="userSpaceOnUse" patternTransform="rotate(45)"><rect width="5" height="5" fill="#1a1c22"/><rect width="2.2" height="5" fill="#2a2d35"/></pattern>
<pattern id="gMesh" width="3" height="3" patternUnits="userSpaceOnUse"><rect width="3" height="3" fill="#111318"/><circle cx="1.5" cy="1.5" r=".9" fill="#2c2f37"/></pattern>
<linearGradient id="gPanel" x1="0" y1="0" x2="1" y2="1"><stop offset="0" style="stop-color:color-mix(in srgb,var(--cat) 35%,#d8dbe2)"/><stop offset=".5" style="stop-color:color-mix(in srgb,var(--cat) 20%,#9aa0ab)"/><stop offset="1" style="stop-color:color-mix(in srgb,var(--cat) 30%,#c4c8d0)"/></linearGradient>
<linearGradient id="gBody" x1="0" y1="0" x2="1" y2="1"><stop offset="0" style="stop-color:color-mix(in srgb,var(--cat) 85%,#fff)"/><stop offset=".55" style="stop-color:var(--cat)"/><stop offset="1" style="stop-color:color-mix(in srgb,var(--cat) 60%,#000)"/></linearGradient>
<radialGradient id="gKnob" cx=".35" cy=".3" r=".8"><stop offset="0" stop-color="#f4f5f7"/><stop offset=".5" stop-color="#9ca1ab"/><stop offset="1" stop-color="#3a3e46"/></radialGradient>
<radialGradient id="gKnobD" cx=".35" cy=".3" r=".8"><stop offset="0" stop-color="#555a64"/><stop offset="1" stop-color="#0d0e11"/></radialGradient>
<radialGradient id="gLamp" cx=".5" cy=".5" r=".5"><stop offset="0" stop-color="#fff"/><stop offset=".35" style="stop-color:var(--cat)"/><stop offset="1" style="stop-color:color-mix(in srgb,var(--cat) 40%,#000)"/></radialGradient>
<radialGradient id="gCone" cx=".5" cy=".5" r=".5"><stop offset="0" stop-color="#3a3d45"/><stop offset=".25" stop-color="#16181d"/><stop offset=".8" stop-color="#22252c"/><stop offset="1" stop-color="#0c0d10"/></radialGradient>
<filter id="gGlow" x="-1" y="-1" width="3" height="3"><feGaussianBlur stdDeviation="2.2"/></filter>
<filter id="gSh" x="-.2" y="-.2" width="1.4" height="1.6"><feDropShadow dx="0" dy="3" stdDeviation="3" flood-color="#000" flood-opacity=".55"/></filter>
</defs>`;
const knobAt=(x,y,r,rot,dark)=>`<g transform="translate(${x} ${y})"><circle r="${r+1.2}" fill="#000" opacity=".45"/><circle r="${r}" fill="url(#${dark?"gKnobD":"gKnob"})"/><circle r="${r*.55}" fill="none" stroke="#fff" stroke-opacity=".12"/><line x1="0" y1="0" x2="0" y2="${-r*.85}" stroke="${dark?"#e8e9ec":"#1b1d22"}" stroke-width="1.4" stroke-linecap="round" transform="rotate(${rot})"/></g>`;
const ICON={
 amp:`<svg viewBox="0 0 160 100">${DEFS}<g filter="url(#gSh)">
  <rect x="58" y="4" width="44" height="7" rx="3.5" fill="#0f1014" stroke="#3a3d45"/>
  <rect x="6" y="9" width="148" height="78" rx="9" fill="url(#gTol)"/><rect x="6" y="9" width="148" height="78" rx="9" fill="url(#gTex)"/>
  <rect x="6.5" y="9.5" width="147" height="77" rx="8.5" fill="none" stroke="#fff" stroke-opacity=".08"/>
  <rect x="14" y="16" width="132" height="34" rx="5" fill="url(#gWeave)"/><rect x="14" y="16" width="132" height="34" rx="5" fill="none" stroke="#000" stroke-opacity=".6"/>
  <rect x="62" y="30" width="36" height="6" rx="3" style="fill:var(--cat)" opacity=".85"/>
  <rect x="14" y="56" width="132" height="24" rx="4" fill="url(#gPanel)"/><rect x="14" y="56" width="132" height="1" fill="#fff" opacity=".5"/>
  <circle cx="26" cy="68" r="5" style="fill:var(--cat)" filter="url(#gGlow)" opacity=".9"/><circle cx="26" cy="68" r="3.6" fill="url(#gLamp)"/>
  ${[48,66,84,102,120].map((x,i)=>knobAt(x,68,6,[-40,20,60,-10,90][i])).join("")}
  <rect x="134" y="63" width="6" height="10" rx="1.5" fill="#22252b" stroke="#000" stroke-opacity=".5"/><rect x="135.5" y="64" width="3" height="5" rx="1" fill="#d7dade"/>
  <rect x="16" y="87" width="14" height="5" rx="2" fill="#0b0c0f"/><rect x="130" y="87" width="14" height="5" rx="2" fill="#0b0c0f"/></g></svg>`,
 pedal:`<svg viewBox="0 0 160 100">${DEFS}<g filter="url(#gSh)">
  <rect x="50" y="4" width="60" height="90" rx="9" fill="url(#gBody)"/>
  <rect x="50.5" y="4.5" width="59" height="89" rx="8.5" fill="none" stroke="#fff" stroke-opacity=".25"/>
  <path d="M54 8h52" stroke="#fff" stroke-opacity=".35" stroke-width="1.2" stroke-linecap="round"/>
  ${knobAt(64,20,6.5,-50,true)}${knobAt(80,20,6.5,30,true)}${knobAt(96,20,6.5,80,true)}
  <circle cx="80" cy="36" r="4" fill="#ff3b30" filter="url(#gGlow)" opacity=".8"/><circle cx="80" cy="36" r="2.4" fill="#ff8a80"/>
  <rect x="60" y="44" width="40" height="16" rx="3" fill="#000" opacity=".22"/><path d="M64 52h32" stroke="#fff" stroke-opacity=".5" stroke-width="2" stroke-linecap="round"/><path d="M68 56h24" stroke="#fff" stroke-opacity=".3" stroke-width="1.4" stroke-linecap="round"/>
  <circle cx="80" cy="77" r="10" fill="#000" opacity=".3"/><circle cx="80" cy="76" r="8.5" fill="url(#gKnob)"/><circle cx="80" cy="76" r="5" fill="none" stroke="#1b1d22" stroke-opacity=".35"/>
  <rect x="44" y="14" width="6" height="8" rx="1.5" fill="#2a2d33"/><rect x="110" y="14" width="6" height="8" rx="1.5" fill="#2a2d33"/></g></svg>`,
 cab:`<svg viewBox="0 0 160 100">${DEFS}<g filter="url(#gSh)">
  <rect x="34" y="3" width="92" height="92" rx="8" fill="url(#gTol)"/><rect x="34" y="3" width="92" height="92" rx="8" fill="url(#gTex)"/>
  <rect x="41" y="10" width="78" height="78" rx="5" fill="url(#gMesh)"/>
  ${[[60,30],[100,30],[60,68],[100,68]].map(([x,y])=>`<circle cx="${x}" cy="${y}" r="15" fill="url(#gCone)" opacity=".55"/><circle cx="${x}" cy="${y}" r="5" fill="#000" opacity=".35"/>`).join("")}
  <rect x="41" y="10" width="78" height="78" rx="5" fill="none" stroke="#000" stroke-opacity=".6"/>
  <rect x="66" y="80" width="28" height="4" rx="2" style="fill:var(--cat)" opacity=".8"/>
  ${[[34,3],[116,3],[34,85],[116,85]].map(([x,y])=>`<rect x="${x}" y="${y}" width="10" height="10" rx="3" fill="#8a8f99" opacity=".75"/>`).join("")}</g></svg>`,
 rack:`<svg viewBox="0 0 160 100">${DEFS}<g filter="url(#gSh)">
  <rect x="4" y="28" width="152" height="44" rx="4" fill="url(#gTol)"/><rect x="4.5" y="28.5" width="151" height="43" rx="3.5" fill="none" stroke="#fff" stroke-opacity=".1"/>
  <rect x="4" y="28" width="14" height="44" rx="3" fill="#30343c"/><rect x="142" y="28" width="14" height="44" rx="3" fill="#30343c"/>
  <rect x="8" y="34" width="6" height="4" rx="2" fill="#0c0d10"/><rect x="8" y="62" width="6" height="4" rx="2" fill="#0c0d10"/><rect x="146" y="34" width="6" height="4" rx="2" fill="#0c0d10"/><rect x="146" y="62" width="6" height="4" rx="2" fill="#0c0d10"/>
  <rect x="24" y="38" width="44" height="24" rx="3" fill="#06070a"/><rect x="24" y="38" width="44" height="24" rx="3" style="fill:var(--cat)" opacity=".18"/>
  <path d="M29 50h8M40 50h8M51 50h12" style="stroke:var(--cat)" stroke-width="5" stroke-linecap="round" opacity=".9" filter="url(#gGlow)"/><path d="M29 50h8M40 50h8M51 50h12" style="stroke:color-mix(in srgb,var(--cat) 40%,#fff)" stroke-width="3" stroke-linecap="round"/>
  ${knobAt(84,50,7,-30,true)}${knobAt(104,50,7,40,true)}${knobAt(124,50,7,100,true)}
  <circle cx="136" cy="38" r="1.8" style="fill:var(--cat)"/></g></svg>`
};
const iconOf=b=>ICON[b.ic]||(b.c==="amp"||b.c==="cap"?ICON.amp:b.c==="cab"?ICON.cab:ICON.pedal);
function gear(b){
  const o=b.o.trim(),br=b.br||o.split(/\s+/)[0],md=(b.br?o.replace(b.br,""):o.slice(br.length)).trim();
  return `<div class="gear"><div class="gear-ic">${iconOf(b)}</div><div class="gear-tx"><span class="gear-k">Orijinal ekipman</span><span class="gear-br">${br}</span>${md?`<span class="gear-md">${md}</span>`:""}</div></div>`;
}
const $=s=>document.querySelector(s);
const confTxt={k:"Kesin",m:"Muhtemelen",t:"Tahmin",x:"Test edildi"};
let cur=songs[0],sel=null,ver="original";
try{if(localStorage.getItem("rigprint-ver")==="community")ver="community"}catch(e){}
const hasComm=()=>!!(cur.community&&cur.community.lanes&&cur.community.lanes.length);
const mode=()=>ver==="community"&&hasComm()?"community":"original";
const lanesOf=()=>cur[mode()].lanes;
function setVer(v){ver=v;try{localStorage.setItem("rigprint-ver",v)}catch(e){}renderSong()}

function knob(p){
  const [l,v,max,unit]=p;
  if(max===null||max===undefined||typeof v==="string")return `<div class="switch"><div class="chip">${v}</div><div class="l">${l}</div></div>`;
  const bi=unit==="dB",f=Math.max(0,Math.min(1,bi?(v+max)/(2*max):v/max)),a0=-135,a=a0+270*f,r=26,cx=32,cy=32,rad=d=>(d-90)*Math.PI/180;
  const pt=d=>[cx+r*Math.cos(rad(d)),cy+r*Math.sin(rad(d))];
  const s=bi?Math.min(0,a):a0,e=bi?Math.max(0,a):a;
  const [x0,y0]=pt(a0),[xs,ys]=pt(s),[x1,y1]=pt(e),[xe,ye]=pt(135),large=(e-s)>180?1:0;
  const ix=cx+14*Math.cos(rad(a)),iy=cy+14*Math.sin(rad(a));
  return `<div class="knob"><svg viewBox="0 0 64 64" aria-hidden="true">
   <path d="M${x0} ${y0} A${r} ${r} 0 1 1 ${xe} ${ye}" fill="none" stroke="rgba(255,255,255,.09)" stroke-width="5" stroke-linecap="round"/>
   ${e>s?`<path d="M${xs} ${ys} A${r} ${r} 0 ${large} 1 ${x1} ${y1}" fill="none" stroke="var(--cat)" stroke-width="5" stroke-linecap="round" style="filter:drop-shadow(0 0 4px var(--cat))"/>`:""}
   <circle cx="32" cy="32" r="18" fill="#171922" stroke="rgba(255,255,255,.12)"/>
   <line x1="32" y1="32" x2="${ix}" y2="${iy}" stroke="#f2f1ee" stroke-width="2.5" stroke-linecap="round"/>
  </svg><div class="v">${unit?`${v} ${unit}`:v}</div><div class="l">${l}</div></div>`;
}
function renderSetlist(){
  $("#setlist").innerHTML=songs.map(s=>`<button class="preset" role="tab" aria-selected="${s===cur}" data-id="${s.id}">
    <span class="slot">${s.slot}</span><span class="nm"><span class="song">${s.song}</span><span class="art">${s.artist}</span></span></button>`).join("");
  document.querySelectorAll(".preset").forEach(b=>b.onclick=()=>pick(b.dataset.id));
}
function renderSong(){
  $("#songTitle").textContent=cur.song;
  $("#songMeta").textContent=`${cur.artist} · ${cur.meta}`;
  const opts=hasComm()?[["original","Original"],["community","Community"]]:[["original","Original"]];
  $("#ver").innerHTML=opts.map(([k,t])=>`<button type="button" data-v="${k}" aria-pressed="${mode()===k}">${t}</button>`).join("");
  document.querySelectorAll("#ver button").forEach(b=>b.onclick=()=>setVer(b.dataset.v));
  $("#guitar").innerHTML=(cur.guitar||[]).map(([k,v])=>`<dt>${k}</dt><dd>${v}</dd>`).join("");
  $("#grid").innerHTML=lanesOf().map((ln,li)=>{
    const cells=[];
    for(let i=0;i<8;i++){
      const b=ln.cells[i];
      if(!b){cells.push(`<div class="cell empty"></div>`);continue;}
      const [cn,cv]=CAT[b.c];
      cells.push(`<button class="blk${b.pre?" pre":""}" style="--cat:var(${cv})" data-l="${li}" data-i="${i}" aria-pressed="false" aria-label="${cn}: ${b.d}">
        ${b.stomp?`<span class="stomp" title="Footswitch'e ata"></span>`:""}<span class="cat">${cn}</span><span class="dev">${b.d}</span></button>`);
    }
    return `<div><div class="lane-label">${ln.label}</div><div class="lane"><div class="io">IN</div>${cells.join("")}<div class="io">OUT</div></div></div>`;
  }).join("");
  document.querySelectorAll(".blk").forEach(b=>b.onclick=()=>select(+b.dataset.l,+b.dataset.i));
  const o=cur.orig||[],rows=Array.isArray(o[0])?o:[o];
  $("#origChain").innerHTML=rows.map(r=>`<ul class="chain">${r.map((x,j)=>j===0&&/:$/.test(x)?`<li class="lbl">${x.slice(0,-1)}</li>`:`<li>${x}</li>`).join("")}</ul>`).join("");
  $("#origNote").textContent=cur.origNote||"";
  const sim=cur.similar||[];
  $("#simCard").hidden=!sim.length;
  $("#similar").innerHTML=sim.map(([s,a,w])=>`<li><span class="s">${s}</span><span class="a">${a}</span>${w?`<span class="w">${w}</span>`:""}</li>`).join("");
  const firstAmp=lanesOf()[0].cells.findIndex(c=>c.c==="amp"||c.c==="cap");
  select(0,firstAmp>=0?firstAmp:0);
}
function select(l,i){
  sel=[l,i];
  document.querySelectorAll(".blk").forEach(b=>b.setAttribute("aria-pressed",(+b.dataset.l===l&&+b.dataset.i===i)?"true":"false"));
  const b=lanesOf()[l].cells[i],[cn,cv]=CAT[b.c],ed=$("#editor");
  ed.style.setProperty("--cat",`var(${cv})`);
  ed.innerHTML=`<div class="ed-head"><span class="ed-cat">${cn}</span><h3>${b.d}</h3>${b.pre?`<span class="badge m">amfiden önce</span>`:""}</div>
   ${b.o?gear(b):""}
   ${b.cc?`<p class="cc"><span class="tag">Cortex Cloud</span><strong>${b.cc[0]}</strong>${b.cc[1]?` · ${b.cc[1]}`:""}${b.cc[2]?` · ${b.cc[2]}`:""}${b.cc[3]?` · <a href="${b.cc[3]}" target="_blank" rel="noopener">Aç</a>`:""}</p>`:""}
   <div class="badges"><span class="badge ${b.oc}">Ekipman: ${confTxt[b.oc]}</span><span class="badge ${b.sc}">Ayarlar: ${confTxt[b.sc]}</span>${b.tz?`<span class="badge d">Tartışmalı</span>`:""}</div>
   <div class="knobs">${b.p.map(knob).join("")}</div>
   ${b.tz?`<p class="dispute"><b>Tartışmalı:</b> ${b.tz}</p>`:""}
   ${b.n?`<p class="note">${b.n}</p>`:""}
   ${b.g?`<p class="adapt"><b>Senin gitarın:</b> ${b.g}</p>`:""}`;
}
function pick(id){
  cur=songs.find(s=>s.id===id)||songs[0];
  if(location.hash.slice(1)!==cur.id){try{history.replaceState(null,"","#"+cur.id)}catch(e){location.hash=cur.id}}
  renderSetlist();renderSong();
}
function boot(){
  let id=location.hash.slice(1);
  pick(songs.some(s=>s.id===id)?id:songs[songs.length-1].id);
}
window.addEventListener("hashchange",()=>{const id=location.hash.slice(1);if(id!==cur.id&&songs.some(s=>s.id===id))pick(id)});
document.addEventListener("keydown",e=>{
  if(!sel||!["ArrowLeft","ArrowRight"].includes(e.key)||!e.target.closest(".grid"))return;
  const row=lanesOf()[sel[0]].cells;const i=sel[1]+(e.key==="ArrowRight"?1:-1);
  if(i>=0&&i<row.length){select(sel[0],i);document.querySelector(`.blk[data-l="${sel[0]}"][data-i="${i}"]`)?.focus()}
});
boot();
</script>
```
