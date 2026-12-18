# Dərs 1: Praktiki nümunələr

Bütün rəqəmlər tədris üçün uydurulub. Bunlar iş avadanlığı və ya ödəniş sistemi üçün sazlama təlimatı deyil.

## 1. SCADA: eyni nasos, iki yanaşma

| Vaxt | Temperatur | Vibrasiya | Cərəyan |
| --- | ---: | ---: | ---: |
| 10:00 | 64°C | 2 mm/s | 6 A |
| 10:10 | 68°C | 4 mm/s | 7 A |
| 10:20 | 73°C | 7 mm/s | 9 A |

**Hazır qayda:** Temperatur 80°C-ni keçmədiyi üçün xəbərdarlıq yoxdur. **Maşın öyrənməsi:** Sağlam rejimdən öyrənən model birgə dəyişimi qeyri-adi saya bilər. **Qərar:** Bu siqnal operatora yoxlama üçün ötürülə bilər, amma nasazlıq sübut olunmur.

## 2. Ev qiyməti: model rəqəm çıxarır

Məşq üçün sadə əlaqə götür: təxmin = 25 000 AZN + hər kvadratmetr üçün 1 500 AZN. 80 kvadratmetr üçün nəticə 145 000 AZN-dir. Real xətti reqressiyada əmsallar əvvəlki satış nümunələrindən qiymətləndirilir. Burada düstur ancaq ideyanı göstərmək üçün hazır verilib.

## 3. Pişik: eyni şəkil, iki ayrı tapşırıq

- «Şəkildə pişik varmı?» → təsnifat; nəticə bir sinif və ya ehtimaldır.
- «Şəkildəki pişiklər haradadır?» → obyekt aşkarlama; nəticə hər obyektin mövqeyi ola bilər. Sonra onları saymaq mümkündür.

Qismən örtülü pişikdə tam siluet görünməsə də, dərin görüntü modeli görünən yerli naxışlardan istifadə edə bilər. Görünməyən hissəni tapdığı və ya nəticənin həmişə doğru olduğu mənasına gəlmir.

## 4. Kart ödənişi: risk balı qərar deyil

Eyni model iki əməliyyata 0,82 və 0,60 risk balı verir. Tutaq ki, hədd 0,75-dir. Birinci əməliyyatı yoxlamaya göndərirsən; ikincisini başqa qayda müdaxilə etmirsə buraxırsan. Həddi 0,85 etsən, bu qayda ilə ikisi də yoxlamaya düşməyəcək. **Model dəyişmədi, qərar qaydası dəyişdi.**

[Dərs qeydi](../../doc/ders-01.md) · [AI xəritəsi](../../diagrams/ders-01-ai-xeritesi.drawio)
