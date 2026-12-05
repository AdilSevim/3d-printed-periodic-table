# 📘 3D Baskı Periyodik Tablo — Detaylı Baskı ve Montaj Kılavuzu (Türkçe)

## 1. Tasarım Mimarisi ve Kesin Ölçüler

Bu 3D Periyodik Tablo, her element taşının kendi atom yarıçapı yükseltisine sıfır zımpara gerektirerek kusursuz oturması için tam parametrik bir koordinat sistemiyle tasarlanmıştır.

### Temel Ölçü Sistemi
| Bileşen | X (Genişlik) | Y (Yükseklik) | Z (Derinlik / Yükseklik) | Teknik Özellikler |
|---|---|---|---|---|
| **Element Kapağı (Taş)** | `30.0 mm` | `40.0 mm` | `8.0 mm` | Dış köşe `R = 2.5 mm`, `2.0 mm` duvar, `26 × 36 × 5 mm` iç oyuk, `1.0 mm` girintili Arial Bold yazı |
| **Zemin Yükseltisi (Kutu)** | `25.0 mm` | `35.0 mm` | `10.0 – 30.0 mm` | Dış köşe `R = 0.5 mm`, `1.5 mm` içi boş duvar (`22 × 32 mm` iç boşluk) |
| **Kapak–Yükselti Geçme Payı** | `0.5 mm/kenar` | `0.5 mm/kenar` | `5.0 mm` oturma | Her element taşı kendi yükseltisine pürüzsüz geçer |
| **Komşu Boşlukları** | `6.0 mm` kapak | `6.0 mm` kapak | — | Yükseltiler arası net **`11.0 mm`** kanal (`Adım X = 36 mm, Y = 46 mm`) |
| **Tam Zemin Tablası** | `670.0 mm` | `344.0 mm` | `2.5 mm` (+`1.5 mm` başlık) | Dış çerçeve `14.0 mm` simetrik, dış köşeler `R = 12.0 mm` |

---

## 2. 200 × 200 mm Yazıcılar İçin 8 Parçalı Sıkı Geçmeli Sistem

Tüm bölme çizgileri, yükseltiler arasındaki `11.0 mm`'lik boşlukların **tam ortasından** (`5.5 mm` uzaklıktan) geçer; hiçbir yükselti veya duvar kesilmez. `4.2 mm` derinliğindeki kırlangıç kuyruğu (dovetail) dişler **`0.15 mm` sıkı geçme toleransı** ile yapıştırıcı gerektirmeden kilitlenir.

| Parça | Kapsadığı Alan | Ölçüler (X × Y × Z) | Male (Erkek) | Female (Dişi) |
|---|---|---|---|---|
| **A1** | Üst-Sol (`H, Li, Be, Na, Mg`) | `159.2 × 153.2 × 22.4 mm` | Sağ, Alt | — |
| **A2** | Üst-Orta-Sol (Başlık Sol) | `184.1 × 153.2 × 4.0 mm` | Sağ, Alt | Sol |
| **A3** | Üst-Orta-Sağ (Başlık Sağ, `B, C, Al, Si`) | `184.1 × 153.2 × 18.9 mm` | Sağ, Alt | Sol |
| **A4** | Üst-Sağ (`He, N–Ne, P–Ar`) | `154.9 × 153.2 × 16.3 mm` | Alt | Sol |
| **B1** | Alt-Sol (`K–Fr, La-Lu, Ac-Lr, Hf, Rf`) | `159.2 × 194.9 × 30.0 mm` | Sağ | Üst |
| **B2** | Alt-Orta-Sol (`V–Co, Nb–Rh, Ta–Ir, Db–Mt`) | `184.1 × 194.9 × 19.7 mm` | Sağ | Sol, Üst |
| **B3** | Alt-Orta-Sağ (`Ni–Ge, Pd–Sn, Pt–Pb, Ds–Fl`) | `184.1 × 194.9 × 21.7 mm` | Sağ | Sol, Üst |
| **B4** | Alt-Sağ (`As–Kr, Sb–Xe, Bi–Rn, Mc–Og`) | `154.9 × 194.9 × 20.7 mm` | — | Sol, Üst |

---

## 3. Adım Adım Baskı ve Montaj

### Adım 1: Test Baskısı (Önerilir)
1. Önce `Base_TR_A1.stl`, `Base_TR_A2.stl` ve `001_H_Hidrojen.stl` dosyalarını basın.
2. Düz bir masada `A1` (Male) parçasını yukarıdan aşağıya doğru `A2` (Female) yuvasına bastırarak kilitleyin.
3. Dilimleyicinizde **Fil Ayağı Telafisi (Elephant's Foot Compensation)** ayarını `0.15 mm` tutmanız geçmeyi çok rahatlatır.

### Adım 2: 8 Zemin Parçasının Basılması
- Katman yüksekliği: **`0.20 mm`** | Duvar sayısı: **`3`** | Dolgu: **`%15`** | Destek: **KAPALI**
- **Çift Renk İpucu:** `A1`, `A2` ve `A3` parçalarında **`Z = 2.6 mm`** seviyesinde filament değişimi yaparsanız **`PERİYODİK TABLO`** başlığı zemin renginden çarpıcı bir kontrastla öne çıkar!

### Adım 3: Element Taşlarının Basılması (Ana Tablo 90 Adet / Tümü 118 Adet)
- Tüm element STL'leri **ön yüzü tablaya bakacak (`Z = 0`) şekilde** hazırdır — döndürmeden doğrudan basın!
- `200 × 200 mm` tablaya tek seferde **16–25 adet element** sığdırabilirsiniz.
- **Sınıf Bazlı Renk Kodlama Önerisi:** Alkali metaller (kırmızı), toprak alkali metaller (turuncu), geçiş metalleri (mavi/gri), yarı metaller (yeşil), ametaller & halojenler (sarı), soygazlar (mor), Lantanit/Aktinit yer tutucuları (gümüş/pembe).

### Adım 4: Birleştirme
1. Parçaların alt yüzündeki (`Z = 0..0.4 mm`) **`A1`–`B4`** kodlarına bakarak önce üst sırayı (`A1–A4`) ve alt sırayı (`B1–B4`) kendi içinde birleştirin.
2. Ardından üst bloğu alt bloğa yatay kırlangıç kuyruğu kanalından (`Y = 195 mm`) bastırarak kilitleyin.
3. Element kapaklarını `docs/ELEMENT_HEIGHTS_AND_SPECS.csv` tablosuna göre ilgili yükseltilere oturtun.
