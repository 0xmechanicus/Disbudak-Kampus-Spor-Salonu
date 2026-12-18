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
Şifre: 123
Sonuç: Zayıf (1/5)
Açıklama: Çok kısa, sadece rakam

### Deneme 2
Şifre: sevval123
Sonuç: Orta
Açıklama: Harf + rakam var ama büyük harf ve sembol yok

### Deneme 3
Şifre: Sevval123!
Sonuç: Güçlü (5/5)
Açıklama: Büyük harf + küçük harf + rakam + sembol + 8'den uzun

### Deneme 4
Şifre: svl123
Sonuç: Zayıf (2/5)
Açıklama: Kısa, büyük harf ve sembol yok
