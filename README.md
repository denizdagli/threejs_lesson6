# Ders 6: Para Toplama (Mesafe ve Carpisma)

## Bu derste yeni olan tek sey: MESAFE OLCMEK
Iki nesne birbirine ne kadar yakin? Three.js bunu bizim yerimize hesaplar:

    const uzaklik = araba.position.distanceTo(para.position);

Uzaklik kucukse (ornegin 1.8'den az) araba paraya DEGDI demektir.
Degdiyse parayi gizleriz (para.visible = false) ve skoru artiririz.

Diger her sey (klavye, kamera, paralar, if) onceki derslerden.
Skor yazisi icin kucuk bir ek: bilgi.textContent = "..." (ekrandaki yaziyi degistirir).

## Dosyalar
- baslangic.html : BURADAN BASLA. Gorevleri sirayla yap.
- index.html     : Tam oyun. Takilirsan bak.
- three.min.js   : Silme, tasima.
- ogretmen/      : Odev cozumleri (ogretmene ozel).

## Gorevler
1. Skor degiskeni ve yazi alani
2. Araba ile para arasindaki uzakligi olc
3. Yeterince yakinsa parayi topla (gizle + skor artir)
4. Hepsi toplaninca "Tebrikler" yaz
5. (bonus) Para toplaninca araba sari olsun
6. (bonus) Daha fazla para ekle

## Konsol deneyi
Oyunu ac, F12 > Console'a su satiri yaz:

    araba.position.distanceTo(paralar[0].position)

Arabayi sur, sonra satiri tekrar yaz (ok yukari tusuyla onceki komut gelir).
Paraya yaklastikca sayi kuculur!

## Bozma oyunu
- 1.8 -> 5 (cok uzaktan toplar)
- 1.8 -> 0.3 (neredeyse imkansiz)
- para.visible = false satirini sil: para kaybolmaz, skor hizla artar!
- skor += 1 -> skor += 100
- && para.visible kismini sil: para gorunmez ama skor artmaya devam eder

## Odev
- Kolay: Her para 10 puan olsun (ogretmen/puan_cozum.html)
- Orta: 12 para, hepsi rastgele yerde (ogretmen/cok_para_cozum.html)
- Zor: 30 saniye suren olsun, sure bitince oyun dursun (ogretmen/sure_cozum.html)
