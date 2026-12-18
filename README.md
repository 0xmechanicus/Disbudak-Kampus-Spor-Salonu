# Disbudak-Kampus-Spor-Salonu

## Hafta 10 - Şevval - Kayıt Formu ve Şifre Gücü

Kullanıcı adı: trim + küçük harfe çevirme + boşluk temizleme yapıldı.
E-posta: Kayıttan sonra maskeli gösterildi. Örn: se****@gmail.com
Şifre Puanı: Uzunluk≥8=1, Büyük Harf=1, Küçük Harf=1, Rakam=1, Özel Karakter=1 Toplam 5

```php
function sifre_puani($s){
  $puan=0;
  if(strlen($s)>=8) $puan++;
  if(preg_match("/[A-Z]/",$s)) $puan++;
  if(preg_match("/[a-z]/",$s)) $puan++;
  if(preg_match("/[0-9]/",$s)) $puan++;
  if(preg_match("/[^A-Za-z0-9]/",$s)) $puan++;
  return $puan;
}
// 0-2 Zayıf, 3 Orta, 4-5 Güçlü
```
Denemeler:
1. 123 -> 1/5 Zayıf - Reddedildi
2.sevval123 -> 3/5 Orta - Kabul edildi
3.Sevval123! -> 5/5 Güçlü - Kabul edildi
4.SEVVAL -> 1/5 Zayıf - Reddedildi

## Hafta 10 - Test Sonuçları

### Deneme 1
<img width="658" height="557" alt="Ekran görüntüsü 2026-12-18 122247" src="https://github.com/user-attachments/assets/e7230757-647d-4f92-8497-f6a8ad3317eb" />
Şifre: 123
Sonuç: Zayıf (1/5)
Açıklama: Çok kısa, sadece rakam

### Deneme 2
<img width="658" height="562" alt="Ekran görüntüsü 2026-12-18 122310" src="https://github.com/user-attachments/assets/c5ca32ee-4d60-4402-b815-8d1ffbc99683" />
Şifre: sevval123
Sonuç: Orta
Açıklama: Harf + rakam var ama büyük harf ve sembol yok

### Deneme 3
<img width="682" height="573" alt="Ekran görüntüsü 2026-12-18 122341" src="https://github.com/user-attachments/assets/09a30225-fa54-4ce6-aedc-9193ef673d38" />
Şifre: Sevval123!
Sonuç: Güçlü (5/5)
Açıklama: Büyük harf + küçük harf + rakam + sembol + 8'den uzun

### Deneme 4
<img width="706" height="588" alt="Ekran görüntüsü 2026-12-18 122441" src="https://github.com/user-attachments/assets/e741d636-0afb-477c-bd8e-716b924fdfad" />
Şifre: svl123
Sonuç: Zayıf (2/5)
Açıklama: Kısa, büyük harf ve sembol yok
