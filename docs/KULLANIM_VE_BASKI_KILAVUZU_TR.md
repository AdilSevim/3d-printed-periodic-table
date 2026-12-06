# Mühendislik, Baskı ve Montaj Kılavuzu (Türkçe)

## 1. Referans Ölçü Sistemi ve Tolerans Zinciri

3D Periyodik Tablo'nun tüm bileşenleri ortak bir Kartezyen referans sistemine göre boyutlandırılmıştır. Bu sayede 18 sütun ve 7 satır boyunca birikimli boyut hatası oluşmadan tüm parçalar zımpara gerektirmeden yerine oturur.

| Bileşen | X (Genişlik) | Y (Yükseklik) | Z (Derinlik / Yükseklik) | Mekanik Özellikler |
|---|---|---|---|---|
| **Element Kapağı** | `30.00 mm` | `40.00 mm` | `8.00 mm` | Dış köşe `R 2.50 mm`; `2.00 mm` çevre duvarı; `26.0 × 36.0 × 5.0 mm` iç oyuk; `1.00 mm` girintili Arial Bold yazı |
| **İçi Boş Yükselti** | `25.00 mm` | `35.00 mm` | `10.00 – 30.00 mm` | Dış köşe `R 0.50 mm`; `1.50 mm` duvar kalınlığı (`22.0 × 32.0 mm` iç boşluk) |
| **Kapak–Yükselti Payı** | `0.50 mm / kenar` | `0.50 mm / kenar` | `5.00 mm` oturma | `0.40 mm` nozul toleranslarında sürtünmesiz ve dengeli oturma |
| **Izgara Adımı** | `6.00 mm` kapak | `6.00 mm` kapak | — | `11.00 mm` yükselti kanalı (`Merkez Adım X = 36.00 mm`, `Y = 46.00 mm`) |
| **Tam Zemin Şasisi** | `670.00 mm` | `344.00 mm` | `2.50 mm` (+`1.50 mm` başlık) | `14.00 mm` kapak çerçevesi (`16.50 mm` yükselti kenar payı); `R 12.0 mm` dış köşeler |

---

## 2. 8 Parçalı Sıkı Geçmeli Şasi Matrisi (`<= 200 × 200 mm` Tabla)

Kesim düzlemleri `X = 155.0, 335.0, 515.0 mm` (`4 + 5 + 5 + 4` sütun) ve `Y = 195.0 mm` (`3 + 4` satır) hatlarına yerleştirilmiştir. Her kesim hattı komşu yükselti duvarlarına tam `5.50 mm` mesafededir. Kırlangıç kuyruğu dişler `4.20 mm` derinliğindedir (komşu yükseltiye `1.30 mm` sağlam zemin payı kalır) ve dişi yuvalarda **`0.15 mm`** sabit sıkı geçme toleransı bulunur.

| Parça | Kapsam | Ölçüler (`X × Y × Z`) | Male (Erkek) | Female (Dişi) |
|---|---|---|---|---|
| **A1** | Üst-Sol (`H, Li, Be, Na, Mg`) | `159.2 × 153.2 × 22.4 mm` | Sağ, Alt | Yok |
| **A2** | Üst-Orta-Sol (Başlık Sol) | `184.1 × 153.2 × 4.0 mm` | Sağ, Alt | Sol |
| **A3** | Üst-Orta-Sağ (Başlık Sağ, `B, C, Al, Si`) | `184.1 × 153.2 × 18.9 mm` | Sağ, Alt | Sol |
| **A4** | Üst-Sağ (`He, N–Ne, P–Ar`) | `154.9 × 153.2 × 16.3 mm` | Alt | Sol |
| **B1** | Alt-Sol (`K–Fr, La-Lu, Ac-Lr, Hf, Rf`) | `159.2 × 194.9 × 30.0 mm` | Sağ | Üst |
| **B2** | Alt-Orta-Sol (`V–Co, Nb–Rh, Ta–Ir, Db–Mt`) | `184.1 × 194.9 × 19.7 mm` | Sağ | Sol, Üst |
| **B3** | Alt-Orta-Sağ (`Ni–Ge, Pd–Sn, Pt–Pb, Ds–Fl`) | `184.1 × 194.9 × 21.7 mm` | Sağ | Sol, Üst |
| **B4** | Alt-Sağ (`As–Kr, Sb–Xe, Bi–Rn, Mc–Og`) | `154.9 × 194.9 × 20.7 mm` | Yok | Sol, Üst |

---

## 3. Üretim ve Montaj Prosedürü

### Aşama 1: İlk Parça Tolerans Doğrulaması
1. İlk olarak `Base_TR_A1.stl`, `Base_TR_A2.stl` ve `001_H_Hidrojen.stl` dosyalarını basın.
2. Düz bir yüzeyde `A1` (Male) parçasını dikey baskıyla `A2` (Female) yuvasına oturtun.
3. İlk katman yayılması geçmeyi sertleştirirse dilimleyicide **Fil Ayağı Telafisi (`0.15 mm`)** veya `-0.05 mm` XY dış kontur telafisi uygulayın.
4. `001_H` kapağını `10.0 mm` Hidrojen yükseltisine oturtarak boşluk payını kontrol edin.

### Aşama 2: 8 Zemin Parçasının Basılması (`A1`–`B4`)
- **Katman yüksekliği:** `0.20 mm` | **Duvar:** `3` | **Dolgu:** `%15` Grid | **Destek:** Kapalı
- **Çift renk başlık tekniği:** `A1`, `A2` ve `A3` parçalarında **`Z = 2.60 mm`** yüksekliğinde filament değişimi yaparak **`PERİYODİK TABLO`** başlığını kontrast renkte basabilirsiniz.

### Aşama 3: Element Taşlarının Basılması (`stl/elements/`)
- Tüm 122 STL dosyası pürüzsüz PEI ön yüzey için **`Z = 0` yüzüstü baskıya hazır** konumlanmıştır.
- `200 × 200 mm` tablada tek seferde `16–25` element taşı basılabilir (`0.16 – 0.20 mm` katman, `3` duvar, `%15` dolgu, desteksiz).
- **Endüstriyel mat renk paleti önerisi:** Mat antrasit/grafit zemin üzerine kimyasal sınıflara göre mat mimari tonlar (terakota, kum beji, arduvaz mavisi, adaçayı yeşili, grafit).

### Aşama 4: Nihai Montaj
1. Parçaların alt yüzeyine işli (`0.40 mm` derinlik) **`A1`–`B4`** kodlarını kontrol edin.
2. Önce üst grubu (`A1` → `A2` → `A3` → `A4`) ve alt grubu (`B1` → `B2` → `B3` → `B4`) kendi içinde düz bir masada dikey bastırarak kilitleyin.
3. Üst bloğu `Y = 195.0 mm` yatay kırlangıç kuyruğu hattından alt bloğa geçirin.
4. `docs/ELEMENT_HEIGHTS_AND_SPECS.csv` tablosunu referans alarak 90 element kapağını ilgili yükseltilere yerleştirin.

---

## 4. Lantanit ve Aktinit Sürümleri (Sürüm 2 ve Sürüm 3)

### Sürüm 2 — Bağımsız 30 Gözlü f-Bloğu Tablası (`562.0 × 130.0 mm`)
- **Klasör:** `stl/fblock_standalone_tr/` (ve `fblock_standalone_en/`)
- **3 Parçalı Sıkı Geçmeli Sistem (`<= 200 × 200 mm`):**
  - `F1` (`La–Pm`, `Ac–Np`): `195.2 × 130.0 × 23.2 mm` (Sağ Male)
  - `F2` (`Sm–Dy`, `Pu–Cf`): `184.1 × 130.0 × 22.3 mm` (Sol Female, Sağ Male)
  - `F3` (`Ho–Lu`, `Es–Lr`): `190.9 × 130.0 × 21.8 mm` (Sol Female)
- **Çift renk ipucu:** `Z = 2.60 mm` seviyesinde filament değiştirerek üstteki `LANTANİTLER (57-71) · AKTİNİTLER (89-103)` başlığını kontrast renkte basabilirsiniz.

### Sürüm 3 — Ana Zemine Entegre 120 Gözlü Tam Şasi (`670.0 × 458.0 mm`)
- **Klasör:** `stl/base_integrated_tr/` (ve `base_integrated_en/`)
- **11 Parçalı Tuğla Örgülü Geçmeli Sistem (`<= 200 × 200 mm`):**
  - `A1`–`A4` ve `B1`–`B4` ana `670 × 344 mm` şasiyi oluşturur (`B1`–`B4` alt kenarında `C` sırası için Female yuvalar bulunur).
  - `C1` (`194.9 × 118.2 mm`, Üst Male / Sağ Female), `C2` (`188.4 × 118.2 mm`, Üst-Sol-Sağ kilit taşı Male) ve `C3` (`194.9 × 118.2 mm`, Üst Male / Sol Female) parçaları `B1|B2`, `B2|B3` ve `B3|B4` dikey ek yerlerini çapraz köprüleyerek tüm tabloyu tek parça rijitliğinde kilitler.
  - Lantanit ve Aktinit yükseklikleri için `docs/FBLOCK_HEIGHTS_AND_SPECS.csv` dosyasını referans alabilirsiniz (`21.2 – 23.1 mm`).
