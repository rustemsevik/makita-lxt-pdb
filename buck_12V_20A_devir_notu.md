# 12 V / 20 A Senkron Buck — Ayrıntılı Tasarım ve Devir Notu

Güncelleme: 02.12.2026 · Proje: makita_pdb
Bu not, önceki sohbetteki tüm tasarım sürecinin özetidir. Yeni bir sohbette bağlam olarak kullanılmak üzere hazırlandı.

---

## 0. Yeni sohbet için kısa bağlam

- Konuşma dili Türkçe. Kullanıcı tasarımı TI WEBENCH ve TI'nin **LM25139 Quickstart Calculator (Excel)** ile yapıyor; WEBENCH'te bu kontrolcü için elektriksel simülasyon kullanılamıyor.
- Tasarımın hesap ve parça seçimi aşaması **tamamlandı**. Sıradaki aşama: şematik, layout, ardından prototip testleri.
- Durum özeti: **LM25139-Q1 + 2× Infineon IAUCN04S7L028 + Bourns SRP1513CA-4R7M, 250 kHz, FPWM.** Hesaplanan verim %98.6 (≈10 A) / %97.8 (20 A); faz payı tüm giriş aralığında ≈65°.
- Açık kararlar: kart boyutu, Cout (220 / 280 µF), bobin çekirdek kaybının doğrulanması.
- Not: Bazı MOSFET parametreleri (Qoss, 4.5 V'taki Qg, gFS) datasheet'te verilmediği için tahmindir; aşağıda işaretlendi.

---

## 1. Sistem gereksinimleri

| Parametre | Değer |
|---|---|
| Giriş | 5S Li-ion batarya, **15–21 V** (max 21 V) |
| Çıkış | **12 V** |
| Akım | Nominal **6–10 A**, tepe **20 A**; tasarım 20 A için yapıldı (20 A sürekli de değerlendirildi) |
| Kart | 4 katman, **tüm katmanlar 2 oz**; boyut henüz belirlenmedi (başlangıçta 60×70 mm konuşuldu, büyüyecek) |
| Kartta başka regülatörler | Var (EMI / senkronizasyon / ısı açısından önemli) |
| Ortam | Kapalı kutu içinde; hesaplarda **Ta = 60 °C** kullanıldı (iyimser senaryo 40–45 °C) |
| Soğutma | Fan yok; kasaya termal bağlantı ve/veya heatsink düşünülüyor |
| UVLO | **Bu kartın kapsamı dışında**; sistemin başka bir parçası yapacak |
| Bobin yüksekliği | 12.7–13 mm sorun değil (kullanıcı onayladı) |

---

## 2. Mimari ve kontrolcü

### 2.1 Seçim: TI LM25139-Q1 (senkron buck kontrolcüsü, harici MOSFET)
- Peak current-mode kontrol, harici N-kanal high-side + low-side MOSFET, Rsense ile akım algılama.
- **VIN / SW mutlak maksimum 45 V**, önerilen çalışma ≤42 V. → 60 V MOSFET kullanmak girişi korumaz; giriş koruması TVS ile yapılmalı.
- Gate sürüşü ≈ **5 V** (VCC). High-side'ın gerçek gate gerilimi bootstrap diyot düşümü yüzünden ≈ 4.2–4.6 V → MOSFET'lerin Rds(on) değeri **4.5 V'ta** tanımlı olmalı (logic level).
- Gate sürücü: **1.65 A source / 2.4 A sink**.
- FPWM_SYNC pini: GND = diode emulation / PFM, **VCC = FPWM**, harici saat = senkronizasyon. **Seçim: FPWM → pini VCC'ye bağla** (opsiyonel: 0 Ω / jumper ile VCC'ye, yanına test noktası; ileride harici saat için).
- **Spread spectrum: açık** (harici senkronizasyon kullanılmayacaksa). Harici saat bağlanırsa spread spectrum genelde devre dışı kalır; datasheet'ten teyit.

### 2.2 Neden bu mimari (karar geçmişi)
1. İlk soru: 15–21 V → 12 V, 10–12 A. Giriş/çıkış farkı küçük (3–9 V), duty %57–81 → yüksek duty desteği gerekli. Entegre FET'li 12 A çiplerin çoğu 16–17 V girişte kalıyor → **harici MOSFET'li kontrolcü** tercih edildi.
2. WEBENCH önce **LMQ644A2-Q1 ×2 (4 fazlı)** önerdi: iki entegre, COMP paylaşımı + SYNC ile 90° kaydırmalı 4 faz. Pahalı ve karmaşık bulunarak elendi.
3. WEBENCH **"Balanced"** (LM25139, 443 kHz, 3 µH) ve **"Efficient"** (274 kHz, 4.7 µH Würth 74436410470, 1.44 mΩ, ~23×23 mm, CUSTOM ideal kapasitörler) karşılaştırıldı. Efficient'in bobini kart için çok büyük ve kapasitörleri gerçek dışı olduğu için **Balanced temel alındı**, sonra Excel ile 250 kHz'e optimize edildi.

### 2.3 WEBENCH "Balanced" tasarımın ilk sonuçları (referans, 21 V / 20 A, Ta 40 °C)
| Parametre | Değer |
|---|---|
| fsw | 443 kHz (Rt 53.6 kΩ) |
| Verim | %97.5, toplam kayıp 6.12 W |
| Vout ripple / Vin ripple | 19.2 mV / **836 mV** (girişte 4× 10 µF yetersizdi) |
| fc / PM / GM | 41.3 kHz / 61.4° / −10.3 dB |
| 10 A adım: aşım / çökme | 61.5 mV / 129.6 mV |
| Bobin ripple | 3.85 A (%19.2), L kaybı 1.04 W |
| M1 | 2.35 W (iletim 1.62, anahtarlama 0.73), Tj 108 °C |
| M2 | 1.61 W (iletim 1.16, anahtarlama 0.45), Tj 120 °C |
| Rsense | 0.80 W |
| IC | 0.254 W, Tj 44 °C |
| Cin Irms | 9.91 A |
| BOM | $7.24, 26 parça, 746 mm² |

WEBENCH Balanced BOM'daki orijinal MOSFET'ler: M1 40 V/100 A, M2 30 V/60 A (sonradan değiştirildi). Cout: 3× 56 µF polimer (30 mΩ) + 5× 22 µF seramik.

---

## 3. GÜNCEL TASARIM — Parça listesi

| Ref | Parça / Değer | Ayrıntı ve gerekçe |
|---|---|---|
| U1 | **TI LM25139-Q1 (LM25139QRGTRQ1)** | Senkron buck kontrolcü |
| M1 (high-side) | **Infineon IAUCN04S7L028** | 40 V OptiMOS 7, logic level, PG-TDSON-8-33 (SSO8 5×6), AEC-Q101, Tj 175 °C |
| M2 (low-side) | **Infineon IAUCN04S7L028** | Aynı parça (bilinçli seçim, bkz. §7) |
| L1 | **Bourns SRP1513CA-4R7M** | 4.7 µH ±%20, DCR **3.3 mΩ max**, Isat **44 A**, Irms **31 A**, 16.5×15.5×12.7–13 mm, yassı tel, metal alaşım tozu çekirdek, −55…+155 °C, AEC-Q200, ~$5.4 (1 adet), DigiKey 18 hafta |
| Rs (Rsense) | **2 mΩ, 2512, ≥3 W**, %1 | Akım limiti ≈ 28 A; Kelvin bağlantı şart |
| Rt | **95.3 kΩ** | fsw = 250 kHz |
| Rfbt / Rfbb | **210 kΩ / 15 kΩ, %0.1** | Vref 0.8 V → Vout = 12.000 V; %1 dirençle tolerans %3.16, %0.1 ile ≈%1.5 |
| Rc (Rcomp) | **9.53 kΩ** | Cout = 280 µF için |
| Cc (Ccomp) | **8.2 nF** (C0G) | Cout = 280 µF için |
| Chf (Ccomp2) | **68 pF** (C0G) | Cout = 280 µF için |
| Cout | **≈ 280 µF derated** — örn. 4× 56 µF polimer + 5× 22 µF 25 V X7R | Şimdilik; 220 µF'a inebilir (bkz. §5.4) |
| Cin | **≈ 200 µF derated** — örn. 8× 10 µF 50 V X7R 1210 + 2× 100 µF polimer / düşük ESR | Irms ≈ 10 A; seramikler MOSFET'lere bitişik |
| Cin (VIN pini) | 22 nF | Kontrolcü VIN pin dekuplajı (Excel şematiği) |
| Cvcc | 2.2 µF (Excel) / 4.7 µF (WEBENCH) | Datasheet önerisine göre kesinleştir |
| Cboot | 0.1 µF | |
| Rpg | 100 kΩ | PG pull-up (WEBENCH) |
| D_TVS | 24 V standoff TVS (SMBJ24A / SMCJ24A sınıfı) | Clamp ≈ 39 V < 40 V MOSFET ve < 45 V kontrolcü; datasheet'ten teyit |
| Snubber | RC footprint (SW → PGND), DNP | Ölçümde ringing fazlaysa takılır |
| UVLO bölücü | Yok (EN doğrudan / kapsam dışı) | |

Not: Kompanzasyon değerleri **Cout'a bağlıdır.** Cout kesinleşince Excel'e gerçek (DC bias ve tolerans sonrası) değer girilip FIX VALUES'a basılmalı. Cout = 220 µF için değerler: Rc 7.5 kΩ, Cc 10 nF, Chf 100 pF.

---

## 4. TI Quickstart Excel — Girişler ve çıktılar (son hali, 250 kHz)

### Step 1 — Operating Specifications
| Giriş | Değer |
|---|---|
| Vin min / nom / max | 15 / 18 / 21 V |
| Vout | 12 V |
| Iout (full load) | 20 A |
| Fsw | 250 kHz → Rt = **95.3 kΩ** |
| Ta | 60 °C |

### Step 2 — Current Sense Resistor
| | Değer |
|---|---|
| Required IOCP setpoint @Vin(nom) | **25 A** (başta 18 A girilmişti; 20 A tepe için yanlıştı, düzeltildi) |
| Recommended shunt | 2.2 mΩ |
| Rs (seçilen) | **2 mΩ** |
| Min inductor Isat | 30.0 A |
| Max shunt loss | 1.68 W |
| Iout(typ) at OCP inception | 29.0 A @15 V, 28.3 A @18 V, 27.8 A @21 V |

### Step 3 — Buck Inductance
| | Değer |
|---|---|
| Inductance for ideal slope comp | **4.23 µH** (L bunun ≥'ü olmalı; ≈ 2.4 µH × 440 kHz / fsw) |
| L | 4.7 µH |
| DCR | 3.3 mΩ (max değer girildi) |
| ΔIL @Vin(nom) | %17 |
| Core loss (tahmin) | 0.2 W (**doğrulanmadı**) |

### Step 4 — Output Capacitors
| | 220 µF | 280 µF (güncel) |
|---|---|---|
| Ripple spec | 50 mVpp | 50 mVpp |
| Minimum Cout (sadece ripple için) | 34.3 µF | 34.3 µF |
| Cout (derated) | 220 µF | **280 µF** |
| Max permitted ESR | 14 mΩ | 14 mΩ |
| ESR girilen | 1 mΩ | 1 mΩ |
| Çıkış ripple | 9 mVpp | **7 mVpp** |
| Cout Irms | 1.27 A | 1.27 A |

### Step 5 — Input Capacitors
| | Değer |
|---|---|
| Ripple spec | 200 mVpp |
| Minimum Cin | 100 µF |
| Cin (derated) | 200 µF |
| Max ESR / girilen | 4.5 mΩ / 1 mΩ |
| Giriş ripple | **122 mVpp** |
| Cin Irms | **10.0 A** |

### Step 6 — Enable / Mode
- "No UVLO Divider" (kapsam dışı), **FPWM** → "Tie SYNC to VCC".

### Step 7 — Compensation
| | 220 µF | 280 µF (güncel) |
|---|---|---|
| Load pole | 1551 Hz | 1219 Hz |
| ESR zero | 723 kHz | 568 kHz |
| Desired crossover | 20 kHz | 20 kHz |
| EA pole | 1.59 Hz | 1.94 Hz |
| Upper FB / Lower FB | 210 kΩ / 15 kΩ | 210 kΩ / 15 kΩ |
| Vout setpoint | 12.000 V | 12.000 V |
| Rc / Cc / Chf | 7.5 kΩ / 10 nF / 100 pF | **9.53 kΩ / 8.2 nF / 68 pF** |
| Fzcomp / Fpcomp | 2.1 kHz / 125 kHz | 2.0 kHz / 121 kHz |
| Sonuç fc / PM | 19 kHz / 65° | 19 kHz / 65° |

Bode, Cout = 220 µF iken giriş gerilimine göre: **15 V → 65°, 18 V → 65°, 21 V → 66°** (fc her üçünde 19 kHz). Peak current-mode'da döngü Vin'den neredeyse bağımsız; beklenen davranış.

### Step 8 — MOSFET girişleri (iki sütun aynı: IAUCN04S7L028)
| Alan | Değer | Kaynak |
|---|---|---|
| RDS(on) | 3.6 mΩ | Datasheet, 4.5 V typ |
| QG | 9 nC | **Tahmin** — gate şarj grafiğinden 4.5 V için teyit edilmeli |
| QGD | 3.3 nC | Datasheet (0–10 V testi; plato bölgesi) |
| QGS | 3.6 nC | Datasheet |
| QOSS | 18 nC | **Tahmin** (Coss'tan) |
| COSS | 606 pF | Datasheet @20 V |
| RG | 1.3 Ω | Datasheet |
| gFS | 100 S | **Tahmin** |
| VTH | 1.5 V | Datasheet typ |
| VBD | 0.8 V | Datasheet |
| QRR | 7 nC | Datasheet max (muhafazakâr) |
| θJA | 30 °C/W | 4 katman 2 oz kart varsayımı |
| Schottky | 0 / 0 | Harici diyot yok |

### Step 8/9 — Sonuçlar (250 kHz, Vin = 18 V, Ta = 60 °C, Cout 220 µF ile)
| | Değer |
|---|---|
| Verim @≈10 A | **%98.6** (≈1.7 W toplam kayıp) |
| Verim @20 A | **%97.8** (≈5.4 W) |
| @20 A kayıp dağılımı | Bobin ≈1.9 W, M1 (control) ≈1.8 W, M2 (sync) ≈0.7 W, Rsense ≈0.8 W |
| IC kaybı / Tj | 0.08 W / 62.8 °C |
| M1 Tj tahmini | ≈115 °C @20 A sürekli; ≈75–80 °C @10 A (Ta 60 °C, θJA 30) |

### Önceki Excel çalışmaları (karşılaştırma için)
| Senaryo | Verim 10 A / 20 A | fc / PM | Not |
|---|---|---|---|
| 443 kHz, XAL1580-302 (3 µH, 2.6 mΩ), IAUCN ×2 | %98.3 / %97.6 | 41 kHz / 51° | Rc 16.9 kΩ, Cc 2.2 nF, IC 0.14 W / 64.9 °C; @20 A M1 ≈2.25 W, L ≈1.5 W, M2 ≈0.8 W |
| 100 kHz, 11 µH (DCR 2.6 mΩ — gerçek dışı), Cout 100 µF | %98.9 / %98.1 | 9 kHz / 78° | **Elendi**: gerçek 11 µH'nin DCR'si 5–8 mΩ; 10 A adımda ≈1.8 V çökme; Cin min 250 µF, ripple 439 mV |
| **250 kHz, SRP1513CA-4R7M (seçilen)** | **%98.6 / %97.8** | 19 kHz / 65° | 443 kHz'e göre −0.4 W @10 A, −0.5 W @20 A |

---

## 5. Temel hesaplar ve formüller

### 5.1 Akımlar (20 A tasarım)
- Duty: D ≈ Vout/Vin → %57 (21 V) … %80–81 (15 V, kayıplarla).
- Bobin ripple: ΔI = (Vin−Vout)·Vout / (Vin·L·fsw). 250 kHz, 4.7 µH: ≈4.4 A @21 V (%22), ≈%17 @18 V.
- Tepe akım ≈ 20 + ΔI/2 ≈ 22 A; akım limitinde ≈28 A → **bobin Isat ≥30 A** (seçilen 44 A).
- Bobin Irms ≈ √(Iout² + ΔI²/12) ≈ 20 A → Irms rating ≥22 A (seçilen 31 A).
- MOSFET RMS akımları (20 A): M1 = 20·√D → 15 A @21 V, 18 A @15 V; M2 = 20·√(1−D) → 13 A @21 V, 9 A @15 V. M1'in en kötü durumu 15 V; M2'nin en kötü durumu kısa devre (D→0, ≈28 A).
- Giriş kapasitörü: I_rms ≈ Iout·√(D(1−D)) ≈ **10 A** @20 A.

### 5.2 Kayıp ve sıcaklık
- İletim: P = I_rms² × Rds(on)_sıcak (Rds(on) 100 °C'de ×1.4–1.7).
- Anahtarlama (M1): P ≈ ½·Vin·I·fsw·(t_on + t_off), t ≈ Qsw / I_gate; I_gate = min(1.65 A, (V_HO − Vplateau)/(R_drv + Rg)) açılışta, min(2.4 A, Vplateau/(R_drv + Rg)) kapanışta.
- M2'nin Qoss ve Qrr kayıpları M1 her açıldığında **M1 üzerinde** oluşur: P ≈ Vin·(Qoss + Qrr)·fsw.
- Kontrolcünün gate sürüş kaybı: P ≈ Vin × (Qg1 + Qg2) × fsw → hedef toplam Qg ≤ ~40–50 nC. Güncel: 21 V × 18 nC × 250 kHz ≈ 0.1 W.
- Jonksiyon: Tj ≈ Ta + P × θJA.

### 5.3 Kontrol döngüsü kuralları
- fc ≤ fsw/10 … fsw/12 (duty %81'e çıktığı için fsw/12 tercih).
- L ≥ ideal slope-comp endüktansı (subharmonik osilasyona karşı).
- PM: <45° salınım riski, **50–70° ideal**, >80° yavaş. GM ≥10 dB.
- Cout değişince güç katı kazancı ∝ 1/Cout değişir; Excel Rc'yi aynı oranda değiştirerek fc'yi sabit tutar, Cc ve Chf sıfır/kutup konumlarını korur.

### 5.4 Cout seçimi (açık karar)
- Ripple için ~34 µF yeter; Cout'u belirleyen **yük adımı**: ΔV ≈ ΔI / (2π·fc·Cout), fc = 19 kHz.

| Cout | 10 A adım | 5 A adım |
|---|---|---|
| 150 µF | 0.56 V (%4.7) | 0.28 V (%2.3) |
| 220 µF | 0.38 V (%3.2) | 0.19 V (%1.6) |
| 280 µF | 0.30 V (%2.5) | 0.15 V (%1.3) |

- 220→280 µF'ın tek anlamlı kazancı ≈80 mV daha az çökme (ripple farkı 9→7 mV önemsiz). Karar, 12 V'un beslediği yükün (motor/PWM yükü mü, başka regülatörler mi) adım büyüklüğüne ve toleransına göre verilecek.

---

## 6. Gerilim tepeleri ve giriş koruması

- **Anahtarlama tepeleri:** Sıcak döngü (Cin → M1 → M2 → GND) parazitik endüktansı × di/dt + Coss ile LC ringing. Örnek (20 A / 5 ns): 1 nH → ≈4 V tepe (MOSFET ≈25 V görür); 5 nH → ≈20 V tepe (≈41 V). **Belirleyici olan layout.**
- **Batarya takılırken:** Kablo endüktansı + düşük ESR'li seramikler → giriş kısa süre ≈2× Vbat (≈40 V) olabilir → bulk polimer/elektrolitik kapasitör sönümler (TI datasheet de öneriyor).
- **Diğer:** BMS'in yük altında kesmesi; FPWM'de ters akım + enerji geri veren yük (motor) varken batarya ayrılırsa giriş yükselir.
- **Önlemler:** 40 V MOSFET (≈2× Vin), küçük sıcak döngü, girişte bulk kapasitör, **24 V standoff TVS**, SW RC snubber footprint'i, ilk kartta SW düğümünü kısa ground spring ile ölç (hedef <30 V).

---

## 7. MOSFET araştırması (özet)

### 7.1 Seçim kriterleri
- 40 V (60 V gereksiz: kontrolcü 45 V'ta sınırlı, 60 V parçaların Qg/Qgd'si ≈2× → M1 anahtarlama kaybı ≈2×).
- Rds(on) **4.5 V'ta** tanımlı (logic level); Vth max ≤ ~2 V, plato ≈2.5–3 V.
- Bu tasarımda duty yüksek (%57–81) → **M1'de düşük Rds(on) önemli**, M2'de **düşük Qoss/Qrr** önemli (klasik düşük duty kuralının tersi). Aşırı büyük M2 (ör. BSC010N04LS6: Qoss 73 nC, Qrr 97 nC) M1'e ≈1.6 W ek kayıp yükler.
- Low-side'da Qgd/Qgs < 1 (dV/dt kaynaklı istem dışı açılma).
- Toplam Qg ≤ ~40–50 nC (kontrolcü VCC kaybı).
- Kılıf 5×6 mm, Tj 175 °C tercih.
- Datasheet'teki ID @25 °C anlamsız; ID @Tc 100 °C ≥30 A, IDM ≥60 A yeterli — asıl sınır ısı.

### 7.2 Seçilen: Infineon IAUCN04S7L028 (M1 ve M2)
| Parametre | Değer |
|---|---|
| Rds(on) @4.5 V | 3.60 typ / 4.25 max mΩ (50 A) |
| Rds(on) @10 V | 2.51 / 2.82 mΩ |
| Qgs / Qgd | 3.6 / 3.3 nC (Qgd/Qgs ≈0.92) |
| Qg (0–10 V) | 18 typ / 24 max nC (4.5 V'ta ≈9 nC tahmini) |
| Plato / Vth | 3.0 V / 1.2–1.5–1.8 V |
| Qrr | 3.6 typ / 7.1 max nC |
| Coss | 606 pF @20 V |
| Rg | 1.3 Ω |
| Vgs max | ±16 V |
| RthJA | 29 K/W (JEDEC 2s2p) |
| Kılıf | PG-TDSON-8-33 (SSO8 5×6), AEC-Q101, 175 °C |
| Fiyat / stok | ≈€0.56 (1 adet), ≈€0.33 (1000); DigiKey, element14, LCSC/JLCPCB'de var |

- Parça adındaki "**L**" = logic level (S7L). Infineon ürün sayfasında "Normal Level" yazması hata gibi; datasheet (Rev 1.0, 2023-11-30) logic level ve 4.5 V Rds(on) veriyor. DigiKey/Farnell sadece 10 V değerini öne çıkarıyor.
- Neden aynı parça: tek parça numarası, iyi stok, düşük Qrr/Qoss; nominal 10 A'de daha iyi M1 alternatifleriyle fark ≈0.15–0.2 W.

### 7.3 40 V aday karşılaştırması (aynı kayıp modeli, 443 kHz, en kötü Vin)
Toplam MOSFET kaybı (M1 + M2):

| M1 + M2 | 10 A | 20 A | M1 @20 A | Not |
|---|---|---|---|---|
| IQE020N04LM6CGSC + IAUCN04S7L028 | 1.32 W | 2.92 W | 1.80 W | M1 3.3×3.3 source-down, 4.5 V Rds teyit edilemedi |
| ISC011N04LM7SC + IAUCN04S7L028 | 1.52 W | 3.08 W | 1.88 W | En iyi pratik çift ama **bulunamadı** |
| **IAUCN04S7L028 ×2 (seçilen)** | 1.54 W | 3.62 W | 2.63 W | |
| NVMFS5C456NL ×2 | 1.58 W | 4.06 W | 3.01 W | |
| IAUC60N04S6L039 ×2 | 1.65 W | 4.25 W | 3.16 W | TI LM25139 referans tasarımındaki parça; stok yok (~35 hafta) |
| AON6232 ×2 | 2.05 W | 3.79 W | 2.58 W | Qrr yüksek |
| BSC010N04LS6 ×2 | 3.39 W | 4.93 W | 3.77 W | Gereğinden büyük |

M1 alternatifleri (M2 = IAUCN04S7L028 sabit, M1 kaybı):

| M1 | Kılıf | 20 A | 10 A | Durum |
|---|---|---|---|---|
| ISC011N04LM7SC | 5×6 WSON source-down | 1.60 W | 0.71 W | Bulunamadı (datasheet Haziran 2026) |
| IQE013N04LM6 | 3.3×3.3 SD | 1.67 W | 0.71 W | Küçük kılıf, ısıl risk |
| AON6232 | 5×6 DFN | 1.95 W | 0.68 W | En iyi pratik alternatif; 150 °C, tüketici sınıfı, 2011 datasheet |
| IAUCN04S7L028 | 5×6 SSO8 | 2.43 W | 0.82 W | Seçilen |
| PSMN1R7-40YLD | LFPAK56 | 2.44 W | 1.06 W | Qgd yüksek |
| IAUCN04S7L006 | 5×6 SSO8 | 3.68 W | 1.78 W | 0.84 mΩ ama Qg 95 nC |

Diğer bakılan 40 V parçalar: TI CSD18503Q5A (4.7 mΩ, Qgd 4.3 nC), CSD18504Q5A (7.5/9.8 mΩ — yüksek), Infineon BSC022N04LS6 (2.2 mΩ @10 V; stok yok), onsemi NTMFS5C442NL (≤3.7 mΩ @4.5 V), Toshiba TPH3R704PL.

Opsiyon (kullanılmadı): IAUCN ve AON6232 aynı Power-SO8 pin dizilimi → M1 için iki land pattern'i kabul eden ortak footprint ile prototipte karar verilebilir (teyit edilmeli).

### 7.4 Elenen 60 V adaylar
| Parça | Neden elendi |
|---|---|
| Nexperia BUK9Y4R8-60E | Otomotiv yük anahtarı; Qgd ≈18 nC, Qg 50 nC → M1 anahtarlama ≈4–5 W |
| Nexperia BUK963R3-60E | D2PAK, Qgd ≈31 nC, Qg 95 nC; Qgd/Qgs ≈1.5 |
| onsemi NTMFS5C646NL | 5.0/6.3 mΩ, Qgd 5.1 nC — iyi ama 60 V gereksiz; 20 A'de M1 ≈4.7 W |
| onsemi NTMFS5C628NL | ≤3.3 mΩ, Qgd 4.5 nC, Qgs 12 nC |
| Infineon BSZ040N06LS5 / BSC027N06LS5 / BSC065N06LS5 | SMPS için iyi; 60 V gereksiz |
| TI CSD18540Q5B | Qoss 83 nC, Qrr 145 nC |
| TI CSD18563Q5A, onsemi NTMFS5C670NL | 4.5 V'ta 9–11 mΩ |
| Nexperia PSMN5R2-60YL | Qgd 11.1 nC |

"Anahtarlama MOSFET'i" nasıl anlaşılır: uygulama listesi (SMPS / sync rectification vs. load switch / motor / linear mode), FOM = Rds(on)×Qg ve Rds(on)×Qgd (aynı gerilim sınıfında, 4.5 V'ta karşılaştır), Qgd/Qgs < 1, düşük Qoss/Qrr/Rg, üretici seri adı (Infineon OptiMOS vs StrongIRFET; Nexperia NextPower vs TrenchMOS/ASFET).

---

## 8. Bobin araştırması (≤20×20 mm sınırıyla yapıldı)

| Bobin | L | DCR typ / max | Isat | Boyut (mm) |
|---|---|---|---|---|
| **Bourns SRP1513CA-4R7M (seçilen)** | 4.7 µH | – / 3.3 mΩ | 44 A | 16.5×15.5×12.7 |
| Coilcraft XAL1580-302ME | 3.0 µH | 2.62 / 3.10 mΩ | 43 A | 16.2×15.2×8 |
| Coilcraft XAL1510-472 | 4.7 µH | 3.35 / 3.80 mΩ | 39 A | 16.2×15.2×10 |
| Würth WE-HCI 1890 (7443556450) | 4.5 µH | 3.4 mΩ | 37 A | 18.3×18.2×8.9 |
| Coilcraft XAL1580-452 | 4.5 µH | 3.82 / 4.58 mΩ | 34.2 A | 16.2×15.2×8 |
| Coilcraft XAL1510-682 | 6.8 µH | 4.17 / 4.60 mΩ | 36 A | 16.2×15.2×10 |
| Eaton HCM1A1707-4R7 | 4.7 µH | 4.72 mΩ max | – | ~17×17 |
| Vishay IHLP-6767GZ 4.7 µH | 4.7 µH | 4.84 / 5.11 mΩ | 41 A | 17×17×7 |
| Bourns SRP1770TA-4R7M | 4.7 µH | 5.5 mΩ max | – | 17×17 |
| Würth WE-HCF 7443640470 | 4.7 µH | 2.4 mΩ | 78 A (MnZn ferrit) | **28.5×19.5×18.5** — sınır dışı |
| Würth 74436410470 (WEBENCH Efficient) | 4.7 µH | 1.44 mΩ | IDC 36 A | ~23×23 — sınır dışı |

Frekans/bobin karşılaştırması (18 V, max DCR, frekansa/bobine bağlı kayıplar):

| Seçenek | 10 A | 20 A |
|---|---|---|
| XAL1580-302 @443 kHz | 0.79 W | 2.82 W |
| XAL1580-302 @350 kHz | 0.70 W | 2.54 W |
| **SRP1513CA-4R7M @250 kHz** | **0.63 W** | **2.37 W** |

Bulgu: Bu boyutta DCR'yi çekirdek hacmi belirliyor; aynı gövdede L artınca DCR de artıyor ve frekans düşüşünün kazancı geri gidiyor. SRP1513CA'nın yassı teli sayesinde 4.7 µH'de 3.3 mΩ max mümkün oldu. **Kart büyürse** daha büyük gövdeli, ≤2–2.5 mΩ'luk 4.7 µH bobinlere tekrar bakılmalı (20 A'de ≈1 W'a varan kazanç).

Bobin seçim kuralları: Irms ≥22 A, **Isat ≥30 A (sıcakta, tanımına dikkat: %10/%20/%30 düşüş)**, metal composite / powder çekirdek (yumuşak doyum), Isat sıcaklıkla düşer.

---

## 9. Isıl değerlendirme

- Kabaca PCB doğal konveksiyon: 10–15 W/m²K; küçük kartta ≈8–10 °C/W tüm kart için.
- Pratik eşik: kart toplamı <4–5 W pasif yeterli; 5–8 W sınırda (kutuda yardım gerekir); >8 W fan veya kasaya ısı iletimi.
- Bu buck: nominal 10 A'de ≈1.7 W (rahat), 20 A sürekli ≈5.4 W (+ diğer regülatörler) → **kasaya termal bağlantı önerilir.**
- 20 A tepeleri kısa süreliyse (saniyeler) ısıl kütle sönümler; dakikalarca sürüyorsa sürekli yük gibi tasarla.
- Kutu içindeki heatsink ısıyı sadece kutu havasına taşır → tercih sırası: (1) MOSFET altından maskesiz bakır + termal via + termal pad ile metal kasaya; (2) plastik kutuda kasa dışına taşan soğutucu veya havalandırma; (3) iç heatsink + üstten soğutmalı MOSFET.
- WEBENCH verimleri iyimser: gerçekte %1–2 düşük beklenebilir (layout, ESR, sıcak Rds(on)).

---

## 10. Layout kuralları (şematik/layout aşaması için)

1. **Sıcak döngü minimum:** Cin seramikleri M1 drain ile M2 source arasına, bitişik; dönüş yolu hemen alt katmanda kesintisiz GND.
2. **SW bakırı küçük:** sadece M1 source, M2 drain ve bobin pad'i; bobin altından sinyal geçirme. Çıkış tarafındaki bobin pad'i geniş poligon.
3. **Rsense Kelvin:** ISNS ve VOUT hatları dirence Kelvin bağlı, diferansiyel çift olarak SW ve bobinden uzak (ripple küçük olduğu için algılama sinyali ≈7 mV düzeyinde, gürültüye hassas).
4. **Gate hatları:** HO/SW ve LO/PGND kısa ve geniş; LO'ya seri direnç koyma (M2 Vth min 1.2 V, Qgd/Qgs 0.92).
5. **MOSFET'ler:** altlarında termal via dizisi; iç katmanlarda kesintisiz GND/güç düzlemi; kasaya termal bağlantı için alt yüzde maskesiz bakır alan.
6. **Kontrolcü:** AGND/PGND ayrımı datasheet'e göre; COMP, FB, RT bileşenleri entegreye yakın ve sessiz bölgede; FB bölücüsü çıkışı uzak noktadan (yük tarafı) alabilir.
7. **Ayrım:** buck'ı kartın bir kenarına, diğer regülatörleri diğer kenara; ısı kaynaklarını üst üste bindirme.
8. **Footprint'ler:** SW snubber (RC) DNP, Chf, FPWM_SYNC için 0 Ω/jumper + test noktası, giriş TVS.
9. Rsense 2512 ve ≥3 W; bobin için 16.5×15.5 mm land pattern (Bourns datasheet).

---

## 11. Test planı (ilk prototip)

1. Boşta açılış, Vout = 12.00 V, soft-start.
2. **SW düğümü ringing:** kısa ground spring ile; tepe <30 V hedef; fazlaysa snubber tak.
3. **Yük adımı** (örn. 2 A → 12 A) 15 V ve 21 V'ta: çökme/aşım, ≤1–2 dalga salınım → faz payı yeterli.
4. Verim: 6, 10, 15, 20 A; 15 / 18 / 21 V.
5. Termal kamera: 10 A ve 20 A sürekli, kutu içinde; M1, M2, bobin, Rsense.
6. Akım limiti / kısa devre davranışı (≈28 A, hiccup).
7. Batarya takma (hot-plug) sırasında giriş tepesi (TVS ve bulk kapasitör etkinliği).
8. EMI ön kontrol (spread spectrum açık/kapalı).

---

## 12. Açık işler

- [ ] Kart boyutu (büyüyecek) → bobin seçimini yeniden değerlendirme fırsatı
- [ ] Cout kararı: 220 vs 280 µF (yükün adım davranışına göre); kesinleşince Excel'de FIX VALUES ile Rc/Cc/Chf
- [ ] Bobin çekirdek kaybı (0.2 W varsayım) → Bourns verisi/hesaplayıcı ile doğrula; Isat tanımını datasheet'ten teyit
- [ ] IAUCN04S7L028 Qg @4.5 V'u gate şarj grafiğinden teyit
- [ ] Cvcc değeri (2.2 vs 4.7 µF) ve diğer küçük parçaları LM25139 datasheet'ine göre kesinleştir
- [ ] TVS parça seçimi ve clamp geriliminin teyidi
- [ ] Gerçek Cin/Cout parça numaraları (DC bias sonrası kapasite)
- [ ] Şematik → layout → prototip → §11 testleri

---

## 13. Kaynaklar

- LM25139 datasheet (TI): https://www.ti.com/lit/gpn/lm25139
- LM25139-Q1 EVM User's Guide: https://www.ti.com/document-viewer/lit/html/SLVUDZ7
- IAUCN04S7L028 datasheet (Infineon): https://www.infineon.com/assets/row/public/documents/10/49/infineon-iaucn04s7l028-datasheet-cn.pdf
- IAUCN04S7L028 – DigiKey: https://www.digikey.de/en/products/detail/infineon-technologies/IAUCN04S7L028ATMA1/22239754
- IAUCN04S7L028 – JLCPCB: https://jlcpcb.com/partdetail/31269374-IAUCN04S7L028ATMA1/C29536843
- SRP1513CA-4R7M – DigiKey: https://www.digikey.com/en/products/detail/bourns-inc/SRP1513CA-4R7M/13902036
- SRP1513CA series – Mouser: https://www.mouser.sg/new/bourns/bourns-srp1513ca-inductors
- XAL1580 datasheet: https://www.coilcraft.com/en-us/files/datasheet/xal1580
- XAL1510 datasheet: https://www.coilcraft.com/pdfs/xal1510.pdf
- ISC011N04LM7SC datasheet: https://www.infineon.com/assets/row/public/documents/24/49/infineon-isc011n04lm7sc-datasheet-datasheet-en.pdf
- OptiMOS 7 40 V switching-optimized AN: https://www.infineon.com/assets/row/public/documents/24/42/infineon-optimos-7-40-v-switching-optimized-power-mosfets-applicationnotes-en.pdf
- AON6232 datasheet: https://www.aosmd.com/pdfs/datasheet/AON6232.pdf
- IAUCN04S7L006 datasheet: https://www.infineon.com/assets/row/public/documents/10/49/infineon-iaucn04s7l006-datasheet-cn.pdf
- Würth 7443640470 (WE-HCF) – DigiKey: https://www.digikey.it/en/products/detail/würth-elektronik/7443640470/4865749
