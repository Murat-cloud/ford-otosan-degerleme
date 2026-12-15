# Ford Otosan (FROTO) Şirket Değerleme Çalışması

SPL Düzey 3 değerleme konularına çalışırken İndirgenmiş Nakit Akımları (İNA / DCF) ve emsal çarpan analizini gerçek BIST verisi üzerinde uygulamak için yazdığım Python modeli.

## Veri ve Yöntem
- KAP konsolide mali tabloları (`2024/12`, `2025/12`, `2026/09` son 12 aylık TTM) ve BIST Otomotiv rakiplerinin (`TOASO`, `OTKAR`, `TTRAK`, `DOAS`, `KARSN`) Aralık 2026 çarpanları kullanıldı.
- 5 yıllık projeksiyonda (`2027T-2031T`) dezenflasyon sürecine uyumlu azalan WACC patikası (`%23,0 -> %16,0`), uç dönemde ise `%15,5` WACC ve `%5,5` büyüme varsayıldı.
- Sektör medyan `FD/FAVÖK` (`10,29x`) ve `PD/DD` (`1,53x`) çarpanlarıyla `%60 İNA + %40 Çarpan` ağırlıklı değer hesaplandı.

## Sonuçlar
- İNA (DCF) Hisse Değeri: `77,79 TL` (Firma Değeri: `430.098 Mn TL`, Net Borç: `157.142 Mn TL`)
- Emsal Çarpan Ortalaması: `94,49 TL`
- Ağırlıklı Model Değeri: `84,47 TL` (Referans kapanış: `62,50 TL`)

Çalıştırmak için: `python degerleme.py` (ders ve öğrenme amaçlıdır, yatırım tavsiyesi değildir).
